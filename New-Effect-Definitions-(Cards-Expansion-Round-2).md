<p><strong>Status:</strong> Definitions confirmed by Team 5.
<strong>Maintainer:</strong> Team 6 coordinator (hezhenyu / Vincent).
<strong>Code baseline:</strong> <code>main</code> at <code>6f5574ab</code> (2026-09-16). File:line references are against this commit.</p>
<p>This page is the single source of truth for SUNDER, PIERCE, ENERGY_GAIN, CLEANSE and FORTIFY, plus FEEBLE (an existing effect used by a Round 2 card). It supersedes the earlier "New effects request" PDF.</p>
<hr>
<h2>1. How card effects actually resolve in live combat</h2>
<p>Live path (verified on <code>main</code>):</p>
<ol>
<li><code>Team3CardPlayAdapter</code> → <code>BattleController.submitCardPlayRequest(...)</code></li>
<li><code>BattleController.resolvePlayerCard()</code> → <code>CardPlayService.playCard(...)</code> → <code>EffectExecutor</code> produces resolved effects</li>
<li><code>BattleController.dispatchCardEffects()</code> (<code>BattleController.java:650</code>) routes:
<ul>
<li>enemy-targeted effects → <code>CardEffectHandler.applyEnemyEffects(...)</code></li>
<li>SELF effects → <code>CardEffectHandler.applyPlayerEffects(...)</code></li>
</ul>
</li>
</ol>
<p><code>Team1EnemyStateAdapter.applyEnemyEffects()</code> and <code>Team7PlayerStateAdapter.applyPlayerEffects()</code> also contain effect implementations, but <strong>no production code calls them</strong>. Only <code>CardEffectHandler</code> changes game state in live combat. A test that only exercises an adapter does not prove the effect works in battle.</p>
<p>Effects on the same card resolve in <code>effects</code> array order.</p>
<h3>Target validation</h3>
<p><code>CardValidator.isCompatibleWithTarget()</code> (<code>CardValidator.java:208</code>) runs for base cards and upgrades (called at lines 54, 126, 192):</p>
<ul>
<li><strong>SELF</strong> accepts: BLOCK, HEAL, STRENGTH, ENERGY_GAIN, CLEANSE, FORTIFY</li>
<li><strong>SINGLE_ENEMY / ALL_ENEMIES</strong> accept: DAMAGE, PIERCE, SUNDER, and any effect where <code>usesDuration()</code> is true</li>
</ul>
<hr>
<h2>2. Live integration summary</h2>

Effect | Target | Live combat (CardEffectHandler) | Card(s)
-- | -- | -- | --
SUNDER | Enemy | ❌ Dropped (empty default branch, CardEffectHandler.java:45). Fix in progress. | unseal_the_breach
PIERCE | Enemy | ❌ Dropped (same default branch). Fix in progress. | poison_blade
ENERGY_GAIN | SELF | ✅ Applied (CardEffectHandler.java:72) | astral_ward
CLEANSE | SELF | ✅ Applied (CardEffectHandler.java:78) | purify
FORTIFY | SELF | ✅ Applied (CardEffectHandler.java:79) | iron_oath
FEEBLE | Enemy | ⚠️ Status is stored (CardEffectHandler.java:41), but enemy attacks ignore it | sentinels_rebuke


<hr>
<h2>5. Change log</h2>
<ul>
<li><strong>2026-09-20</strong> — Replaces the "New effects request" PDF. Updated validator behaviour (base cards are now validated), corrected <code>unseal_the_breach</code> order to SUNDER → DAMAGE, replaced branch commits with <code>main</code> references, added FEEBLE, and documented the live <code>CardEffectHandler</code> path and open issues.</li>
</ul></body></html>