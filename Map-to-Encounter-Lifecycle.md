<html><head></head><body><h1>Map to Encounter Lifecycle</h1>
<p>How the map connects to the rest of the game, so a run behaves as one continuous session
rather than a series of unrelated screens.</p>
<p>Related: <a href="https://claude.ai/wiki/Map-Graph-System">Map Graph System</a>,
<a href="https://claude.ai/wiki/Map-Display-System">Map Display System</a>,
<a href="https://claude.ai/wiki/Node-Pool-and-Room-Distribution-System">Node Pool and Room Distribution</a></p>
<h2>Overview</h2>
<pre><code>Start run -&gt; generate map -&gt; pick a room -&gt; the room's screen plays out
    -&gt; report the result -&gt; back to the same map -&gt; pick the next room
</code></pre>
<p>The map is generated once when a run begins and kept for the whole run. Picking a room
opens the screen that owns it. When that screen finishes it reports the result back, the
room is marked completed, and the rooms it connects to become available. A failed
encounter reports back too, but nothing unlocks.</p>
<h2>Why run state exists</h2>
<p>The engine disposes a screen as soon as the game switches away from it. <code>GdxGame.setScreen</code>
disposes the outgoing screen, and <code>MainGameScreen.dispose</code> also clears the <code>ServiceLocator</code>.
Anything a screen owns is destroyed when the player leaves it.</p>
<p>That is a problem for the map. If the map were owned by whichever screen draws it, entering
a room would destroy it, and coming back would build a new map with no progress on it.</p>
<p><code>RunState</code> solves this by being owned by <code>GdxGame</code> rather than by any screen. <code>GdxGame</code> lives
for as long as the game is running, so the map survives every screen change. <code>MapScreen</code> reads
the map out of <code>RunState</code> and only generates a new one when no run is in progress.</p>
<p><code>RunState</code> also records which node the player is currently in. New screens are constructed
without arguments, so an encounter screen cannot be told which node it belongs to. It reads
the active node from <code>RunState</code> instead.</p>
<h2>What RunState holds</h2>
<p>Since Sprint 1 this has become the shared place for anything that has to last a whole run,
not just the map. Other teams store their own per-run values here so they survive the same
screen changes.</p>

Held | Used by
-- | --
The generated MapGraph and the active node | Map progression
Player health, max health and max energy | Team 7's player system
The player's persistent state (PlayerRunState) | Team 2's encounters
The player's deck (PlayerDeck) | Team 5 and Team 6's card systems


<h2>Choosing a room</h2>
<p><code>MapScreen</code> does not decide whether a move is legal. Clicks go to <code>MapSelectionController</code>,
which checks with <code>MapGraph</code> and fires one of four events:</p>
<ul>
<li><code>nodeSelected</code> when the move is accepted</li>
<li><code>nodeLocked</code> when the room is not reachable yet</li>
<li><code>nodeCompleted</code> when the room has already been played</li>
<li><code>nodeSelectionRejected</code> when <code>MapGraph</code> refuses the move</li>
</ul>
<p><code>MapScreen</code> only listens for <code>nodeSelected</code>. The node id is stored in <code>RunState</code> and the
game switches to the owning screen.</p>
<h2>Finishing a room</h2>
<p>The encounter reports its result through the interface agreed with Team 2:</p>
<pre><code class="language-java">void onEncounterComplete(Integer nodeId, boolean success);
</code></pre>
<p><code>RunState.completeEncounter(success)</code> passes the active node and the result to <code>MapGraph</code>.
On success the node becomes <code>COMPLETED</code> and its connections become <code>AVAILABLE</code>. On failure
nothing changes on the map.</p>
<p>Losing a battle ends the run: <code>EndBattleScreen</code> calls <code>RunState.endRun()</code> and returns to the
main menu. Winning returns to the map.</p>
<p>Leaving a battle through the pause menu is different from losing it.
<code>RunState.abandonEncounter()</code> reverts the map to the player's position before they entered,
so abandoning does not consume the room.</p>
<h2>Testing</h2>
<p><code>RunStateTest</code> and <code>MapGraphTest</code> cover the classes individually.
<code>MapProgressionEndToEndTest</code> walks a whole run across <code>MapSelectionController</code>, <code>MapGraph</code>
and <code>RunState</code> together, since the problems in this feature have generally sat between those
classes rather than inside one:</p>
<ul>
<li>starting a run opens only the first choices</li>
<li>a locked node cannot be selected</li>
<li>completing a room returns the same map and unlocks what follows</li>
<li>failing a room leaves progress where it was</li>
<li>a completed room cannot be entered again</li>
<li>the branch not taken is closed off</li>
<li>a run can be played from the start through to the boss</li>
</ul>
<p><code>MapNodeTest</code> covers <code>MapNode</code> itself, including that connections point one way so the
player cannot walk back into a room they skipped.</p>
<p>None of these need a graphics context. <code>MapScreen</code> and <code>EncounterScreen</code> are not unit
tested, as libGDX screens require a live context and the logic they rely on sits in the
classes above. To check them by hand, start a run and confirm the map is the same one after
returning from a room, that completing a room unlocks its connections, and that a failed
room unlocks nothing.</p>
<h2>Known gaps</h2>
<p>The save/load screen is only reachable from the main menu. There is currently no way to
save from inside a run, so a run can be loaded but not created as a save.</p></body></html># Map to Encounter Lifecycle

How the map connects to the rest of the game, so a run behaves as one continuous session
rather than a series of unrelated screens.

Related: [[Map Graph System](https://claude.ai/wiki/Map-Graph-System)](../wiki/Map-Graph-System),
[[Map Display System](https://claude.ai/wiki/Map-Display-System)](../wiki/Map-Display-System),
[[Node Pool and Room Distribution](https://claude.ai/wiki/Node-Pool-and-Room-Distribution-System)](../wiki/Node-Pool-and-Room-Distribution-System)

## Overview

```
Start run -> generate map -> pick a room -> the room's screen plays out
    -> report the result -> back to the same map -> pick the next room
```

The map is generated once when a run begins and kept for the whole run. Picking a room
opens the screen that owns it. When that screen finishes it reports the result back, the
room is marked completed, and the rooms it connects to become available. A failed
encounter reports back too, but nothing unlocks.

## Why run state exists

The engine disposes a screen as soon as the game switches away from it. `GdxGame.setScreen`
disposes the outgoing screen, and `MainGameScreen.dispose` also clears the `ServiceLocator`.
Anything a screen owns is destroyed when the player leaves it.

That is a problem for the map. If the map were owned by whichever screen draws it, entering
a room would destroy it, and coming back would build a new map with no progress on it.

`RunState` solves this by being owned by `GdxGame` rather than by any screen. `GdxGame` lives
for as long as the game is running, so the map survives every screen change. `MapScreen` reads
the map out of `RunState` and only generates a new one when no run is in progress.

`RunState` also records which node the player is currently in. New screens are constructed
without arguments, so an encounter screen cannot be told which node it belongs to. It reads
the active node from `RunState` instead.

## What RunState holds

Since Sprint 1 this has become the shared place for anything that has to last a whole run,
not just the map. Other teams store their own per-run values here so they survive the same
screen changes.

| Held | Used by |
| --- | --- |
| The generated `MapGraph` and the active node | Map progression |
| Player health, max health and max energy | Team 7's player system |
| The player's persistent state (`PlayerRunState`) | Team 2's encounters |
| The player's deck (`PlayerDeck`) | Team 5 and Team 6's card systems |

## Where a room sends you

`MapScreen` reads the selected node's `RoomType` and opens the screen that owns it.

| Room type | Screen | Owner |
| --- | --- | --- |
| `COMBAT`, `ELITE`, `FINAL` | `BATTLE_SCREEN` | Team 3 |
| `EVENT`, `SHOP` | `ENCOUNTER` | Team 2 |
| `START` | none, the run begins here | — |

## Choosing a room

`MapScreen` does not decide whether a move is legal. Clicks go to `MapSelectionController`,
which checks with `MapGraph` and fires one of four events:

- `nodeSelected` when the move is accepted
- `nodeLocked` when the room is not reachable yet
- `nodeCompleted` when the room has already been played
- `nodeSelectionRejected` when `MapGraph` refuses the move

`MapScreen` only listens for `nodeSelected`. The node id is stored in `RunState` and the
game switches to the owning screen.

## Finishing a room

The encounter reports its result through the interface agreed with Team 2:

```java
void onEncounterComplete(Integer nodeId, boolean success);
```

`RunState.completeEncounter(success)` passes the active node and the result to `MapGraph`.
On success the node becomes `COMPLETED` and its connections become `AVAILABLE`. On failure
nothing changes on the map.

Losing a battle ends the run: `EndBattleScreen` calls `RunState.endRun()` and returns to the
main menu. Winning returns to the map.

Leaving a battle through the pause menu is different from losing it.
`RunState.abandonEncounter()` reverts the map to the player's position before they entered,
so abandoning does not consume the room.

## Testing

`RunStateTest` and `MapGraphTest` cover the classes individually.
`MapProgressionEndToEndTest` walks a whole run across `MapSelectionController`, `MapGraph`
and `RunState` together, since the problems in this feature have generally sat between those
classes rather than inside one:

- starting a run opens only the first choices
- a locked node cannot be selected
- completing a room returns the same map and unlocks what follows
- failing a room leaves progress where it was
- a completed room cannot be entered again
- the branch not taken is closed off
- a run can be played from the start through to the boss

`MapNodeTest` covers `MapNode` itself, including that connections point one way so the
player cannot walk back into a room they skipped.

None of these need a graphics context. `MapScreen` and `EncounterScreen` are not unit
tested, as libGDX screens require a live context and the logic they rely on sits in the
classes above. To check them by hand, start a run and confirm the map is the same one after
returning from a room, that completing a room unlocks its connections, and that a failed
room unlocks nothing.

## Known gaps

The save/load screen is only reachable from the main menu. There is currently no way to
save from inside a run, so a run can be loaded but not created as a save.