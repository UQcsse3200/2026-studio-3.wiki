<h1 dir="ltr">Map to Encounter Lifecycle</h1>

<p dir="ltr">How the map connects to the rest of the game, so that a run behaves as one continuous
session instead of a series of unrelated screens.</p>

<p dir="ltr">Related: <span>Map Graph System</span>,
<span>Node Pool and Room Distribution</span></p>

<h2 dir="ltr">Overview</h2>

<p dir="ltr">A run works like this:</p>

<div role="group" aria-label="Code" tabindex="0"><div><div></div></div><div><pre style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono);"><code style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono); white-space: pre-wrap;">Start run -&gt; generate map -&gt; pick a room -&gt; that room plays out
    -&gt; report the result -&gt; back to the same map -&gt; pick the next room</code></pre></div></div>

<p dir="ltr">The map is generated once at the start of a run and kept for the whole run. Picking a room
launches the matching encounter. When the encounter finishes it reports back, the room is
marked completed, and the rooms it connects to become available. A failed encounter reports
back too, but nothing unlocks and the run ends.</p>

<h2 dir="ltr">Why run state exists</h2>

<p dir="ltr">The engine disposes a screen as soon as you switch away from it. <code>GdxGame.setScreen()</code>
disposes the outgoing screen and builds a new one, and <code>MainGameScreen.dispose()</code> also clears
the <code>ServiceLocator</code>. Anything a screen owns is destroyed when the player leaves it.</p>

<p dir="ltr">That is a problem for the map. If the map were owned by whichever screen draws it, entering a
room would destroy it, and coming back would build a brand new map with no progress on it.</p>

<p dir="ltr" style=""><code>RunState</code> solves this by being owned by <code>GdxGame</code> rather than by any screen. <code>GdxGame</code> lives
for as long as the game is running, so the map survives every screen change.</p>

<p dir="ltr" style=""><code>RunState</code> also records which node the player is currently in. New screens are constructed
without arguments, so an encounter screen cannot be told which node it belongs to. It reads
the active node from <code>RunState</code> instead.</p>

<h2 dir="ltr" style="">Classes</h2>

<div dir="ltr" style="">
Class | Responsibility
-- | --
RunState | Holds the map and the active node for the length of a run
EncounterScreen | Stand-in encounter, reports the result and returns to the map

</div>

<p dir="ltr" style=""><code>ScreenType</code> gained <code>ENCOUNTER</code> so the encounter screen can be reached.</p>

<p dir="ltr" style=""><code>MapGraph</code> gained <code>startRun(nodeId)</code>, which sets the first current node and unlocks its
connections. Before this there was no way to set a current node at the start of a run, since
<code>moveToNode</code> needs one already set in order to check connections, so the first selection of
every run failed. This resolved the existing <code>TODO</code> in <code>moveToNode</code>.</p>

<h2 dir="ltr" style="">Starting a run</h2>

<p dir="ltr" style=""><code>RunState.startRun(mapGraph, startNodeId)</code> takes a generated map, marks the start node as
<code>CURRENT</code> and unlocks its connections so the player has something to select. Until this is
called there is no run in progress and <code>getMapGraph()</code> returns null.</p>

<h2 dir="ltr" style="">Choosing a room</h2>

<p dir="ltr" style="">Whichever screen draws the map does not decide whether a move is legal. Clicks go to
<code>MapSelectionController</code>, which checks with <code>MapGraph</code> and fires <code>nodeSelected</code> when a move is
accepted. The node id is then passed to <code>RunState.enterEncounter(nodeId)</code> and the game
switches to the encounter screen.</p>

<h2 dir="ltr" style="">Finishing a room</h2>

<p dir="ltr" style="">The encounter reports its result through the interface agreed with Team 2:</p>

<div role="group" aria-label="java code" tabindex="0" style=""><div><div></div></div><div>java</div><div><pre style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono);"><code class="language-java" style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono); white-space: pre;"><span><span><span style="color: rgb(204, 123, 244);">void</span> <span style="color: rgb(112, 184, 255);">onEncounterComplete</span><span style="color: rgb(211, 215, 222);">(</span><span style="color: rgb(204, 123, 244);">Integer</span> nodeId<span style="color: rgb(211, 215, 222);">,</span> <span style="color: rgb(204, 123, 244);">boolean</span> success<span style="color: rgb(211, 215, 222);">);</span></span></span></code></pre></div></div>

<p dir="ltr" style=""><code>RunState.completeEncounter(success)</code> passes the active node and the result to <code>MapGraph</code>.
On success the node becomes <code>COMPLETED</code> and its connections become <code>AVAILABLE</code>. On failure
nothing changes on the map, so progression does not advance, and the run ends.</p>

<h2 dir="ltr" style="">Placeholders</h2>

<p dir="ltr" style=""><code>EncounterScreen</code> stands in for combat (Team 3) and event/shop (Team 2) until those can be
entered from a map node. Replacing it means launching their screen instead, and having it call
<code>onEncounterComplete</code> when it is done. Nothing else has to change.</p>

<p dir="ltr" style="">A placeholder map screen and a temporary map builder were also used during development, so the
full loop could be built and tested before the real graph generation and map rendering
existed. Both were removed once the real map UI landed.</p>

<h2 dir="ltr" style="">Testing</h2>

<p dir="ltr" style=""><code>RunStateTest</code> covers starting a run, valid and invalid start nodes, completing an encounter,
failing an encounter, clearing the active node, ending a run, and that the same map is
returned after an encounter rather than a newly generated one.</p>

<p dir="ltr" style=""><code>EncounterScreen</code> is not unit tested. It is a libGDX screen and needs a live graphics context,
and the logic it relies on sits in <code>RunState</code> and <code>MapGraph</code>, which are both tested. To check
it by hand, enter a room from the map and confirm:</p>

<ul dir="ltr" style="">
<li>completing the encounter marks the room completed and unlocks the rooms it connects to</li>
<li>failing the encounter unlocks nothing and ends the run</li>
<li>returning from a room shows the same map with the same progress, not a new map</li></ul>