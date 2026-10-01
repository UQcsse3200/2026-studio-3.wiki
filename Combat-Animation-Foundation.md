<html>
<body>
<!--StartFragment--><h3 dir="ltr">1. Overview</h3>
<p dir="ltr">When a card is played, a short visual plays on the target based on the resolved effect type. The system is split into two layers:</p>
<ul dir="ltr">
<li><strong>Rendering components</strong> — reusable "how to draw" logic. Not tied to any specific effect; any teammate's effect can use any of these.</li>
<li><strong>Registration files</strong> — each teammate's own file, where they decide which rendering component to use for which effect type, and with what parameters (colour, size, duration, etc.).</li>
</ul>
<p dir="ltr">This split means rendering logic is shared and rarely changes, while each person's own design choices live in their own file with no risk of conflicts.</p>
<h3 dir="ltr">2. Core files (shared foundation — do not edit directly; ask before adding a new one)</h3>
<p dir="ltr"><strong><code dir="ltr">EffectVisualStyle.java</code></strong><br>
A plain data record describing how one visual looks: icon path (or null for a generated glow), colour, duration, start/end scale, and upward drift. Used by the Icon Scale &amp; Fade rendering component below.</p>
<p dir="ltr"><strong><code dir="ltr">EffectVisualRegistry.java</code></strong><br>
A lookup table mapping <code dir="ltr">EffectType</code> → its visual style. Each teammate registers their own effect types into this shared registry from their own file. Unregistered types fall back to a default glow instead of crashing.</p>
<p dir="ltr"><strong><code dir="ltr">BattleAnimationCoordinator.java</code></strong><br>
Listens to the battle system's existing card-effect events. When a card resolves, it looks up each effect's style from the registry, spawns the right visual on the right target (single enemy, all enemies, or the player), staggers multiple effects in time so they don't overlap, and cleans up finished visuals automatically. Already wired into <code dir="ltr">BattleScreen</code>; nothing else needs to touch it.</p>
<h3 dir="ltr">3. Rendering styles — one file per style</h3>
<p dir="ltr">Each style is its own independent component file. If your effect fits one of these, reuse it (just register your own parameters — colour, size, duration — in your own registration file). <strong>Before building a new rendering style, check this table first and post in the group chat</strong> — don't build a new one without checking, so we don't end up with two components doing the same thing.</p>
<div dir="ltr">
| Style | File | Good for |
|---|---|---|
| Icon Scale & Fade | `EffectVisualComponent.java` | A single icon that grows and fades — most status/buff effects (shield for Block, heart for Heal, etc.) |

</div>
<p dir="ltr">More styles will be added to this table as they're built — if what you need isn't here yet, that's expected; just check with the group before starting one.</p>
<h3 dir="ltr">4. How to register your own effect</h3>
<div><div role="group" aria-label="java code" tabindex="0" dir="ltr"><div><div></div></div><div>java</div><div><pre style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono);"><code class="language-java" style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono); white-space: pre;"><span><span><span style="color: rgb(204, 123, 244);">public</span> <span style="color: rgb(204, 123, 244);">final</span> <span style="color: rgb(204, 123, 244);">class</span> <span style="color: rgb(251, 173, 96);">YourEffectVisuals</span> <span style="color: rgb(211, 215, 222);">{</span>
</span><span>  <span style="color: rgb(204, 123, 244);">public</span> <span style="color: rgb(204, 123, 244);">static</span> <span style="color: rgb(204, 123, 244);">void</span> <span style="color: rgb(112, 184, 255);">registerAll</span><span style="color: rgb(211, 215, 222);">(</span><span style="color: rgb(204, 123, 244);">EffectVisualRegistry</span> <span style="color: rgb(247, 171, 95);">registry</span><span style="color: rgb(211, 215, 222);">)</span> <span style="color: rgb(211, 215, 222);">{</span>
</span><span>    registry<span style="color: rgb(211, 215, 222);">.</span><span style="color: rgb(112, 184, 255);">register</span><span style="color: rgb(211, 215, 222);">(</span>
</span><span>        EffectType<span style="color: rgb(211, 215, 222);">.</span>YOUR_TYPE<span style="color: rgb(211, 215, 222);">,</span>
</span><span>        <span style="color: rgb(204, 123, 244);">new</span> <span style="color: rgb(112, 184, 255);">EffectVisualStyle</span><span style="color: rgb(211, 215, 222);">(</span><span style="color: rgb(155, 233, 99);">"icon/path.png"</span><span style="color: rgb(211, 215, 222);">,</span> Color<span style="color: rgb(211, 215, 222);">.</span>YOUR_COLOUR<span style="color: rgb(211, 215, 222);">,</span> duration<span style="color: rgb(211, 215, 222);">,</span> startScale<span style="color: rgb(211, 215, 222);">,</span> endScale<span style="color: rgb(211, 215, 222);">,</span> rise<span style="color: rgb(211, 215, 222);">));</span>
</span><span>  <span style="color: rgb(211, 215, 222);">}</span>
</span><span><span style="color: rgb(211, 215, 222);">}</span></span></span></code></pre></div></div></div>
<p dir="ltr">Then in <code dir="ltr">BattleScreen</code>, add one line calling your <code dir="ltr">registerAll(effectVisualRegistry)</code> next to the existing registration calls — nothing else to change.</p><!--EndFragment-->
</body>
</html>