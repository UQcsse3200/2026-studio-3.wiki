<html>
<body>
<!--StartFragment--><h1 dir="ltr">Enemy System Test Plan (Team 1)</h1>

<p dir="ltr">This page covers the testing approach for the enemy system: the packages
<code>components/enemy</code>, <code>components/enemy/EnemyAI</code>, the <code>Enemy*</code> config classes, and
<code>EnemyFactory</code>.</p>

<h2 dir="ltr">Testing policy</h2>

<p dir="ltr">Every member follows the same rule when contributing to the enemy system:</p>

<ol dir="ltr">
<li><strong>Tests ship with the code.</strong> A pull request that adds or changes behaviour in
the enemy packages must include the unit tests for that behaviour in the same
PR. Code and its tests are not split across separate PRs.</li>
<li><strong>The author writes the tests.</strong> Whoever implements a class is responsible for
testing it, rather than leaving coverage to be filled in by someone else later.</li>
<li><strong>Coverage is checked before merge.</strong> Run the commands below locally and
confirm the enemy packages still meet the project thresholds before opening
the PR.</li>
<li><strong>A final gap review before main.</strong> Before the branch is merged into <code>main</code>,
the team lead reviews the JaCoCo report for the whole enemy package, finds any
class or branch that fell through the cracks, and either writes the missing
tests or records why the gap is deliberate.</li>
</ol>

<h2 dir="ltr">Coverage thresholds</h2>

<p dir="ltr">The project requires <strong>90% instruction coverage</strong> and <strong>80% branch coverage</strong>, as
enforced by JaCoCo.</p>

<p dir="ltr" style="">Run from the <code>source/</code> directory:</p>

<div role="group" aria-label="Code" tabindex="0" style=""><div><div></div></div><div><pre style="color: rgb(20, 24, 31); background: transparent; font-family: var(--font-mono);"><code style="color: rgb(20, 24, 31); background: transparent; font-family: var(--font-mono); white-space: pre-wrap;">./gradlew clean test
./gradlew jacocoTestReport</code></pre></div></div>

<p dir="ltr" style="">The HTML report is written to:</p>

<div role="group" aria-label="Code" tabindex="0" style=""><div><div></div></div><div><pre style="color: rgb(20, 24, 31); background: transparent; font-family: var(--font-mono);"><code style="color: rgb(20, 24, 31); background: transparent; font-family: var(--font-mono); white-space: pre-wrap;">source/core/build/reports/jacoco/test/html/index.html</code></pre></div></div>

<h2 dir="ltr" style="">Components being tested</h2>


| Component under test | Test class |
| --- | --- |
| EnemyConfig, EnemyConfigs, EnemyTier | EnemyConfigsTest |
| EnemyScaling | EnemyScalingTest |
| EnemyStatsComponent | EnemyStatsComponentTest |
| EnemyBehaviourComponent | EnemyBehaviourComponentTest |
| EnemyIntent, IntentType | EnemyIntentTest |
| EnemyAIContext | EnemyAIContextTest |
| CycleAttackDefendAI | CycleAttackDefendAITest |
| CycleFourStanceAI | CycleFourStanceAITest |
| EnemyAIFactory | EnemyAIFactoryTest |
| EnemyAnimationController | EnemyAnimationControllerTest |
| IntentIcons | IntentIconsTest |
| EnemyFactory | EnemyFactoryTest |


<h2 dir="ltr" style="">What the tests cover</h2>

<ul dir="ltr" style="">
<li><strong>Config loading</strong> — <code>enemies.json</code> deserialises into the enemy roster, and
malformed entries (missing id, missing health) are rejected rather than
silently loaded.</li>
<li><strong>Stat scaling</strong> — enemy stats are derived correctly from tier.</li>
<li><strong>Intent resolution</strong> — each AI strategy returns the correct intent for every
turn in its cycle, and the AI factory resolves strategies by the name given in
config, falling back safely on an unknown name.</li>
<li><strong>Behaviour lifecycle</strong> — intents are rolled, telegraphed and executed in the
right order, and calls against a defeated enemy are ignored.</li>
<li><strong>Entity assembly</strong> — <code>EnemyFactory</code> attaches the full component set to a new
enemy entity, and unknown enemy ids fall back to a default config.</li>
</ul>

<h2 dir="ltr" style="">What cannot be unit tested</h2>

<p dir="ltr" style="">Two classes have their logic covered by unit tests, but their visible result can
only be confirmed by running the game:</p>

<ul dir="ltr" style="">
<li><strong><code>EnemyAnimationController</code></strong> — the unit test confirms the correct animation
name is requested in response to combat events, but not what is drawn on
screen. To verify manually: enter the battle screen and damage an enemy. The
enemy should briefly play its <code>hurt</code> animation and then return to looping
<code>idle</code>.</li>
<li><strong><code>IntentIcons</code></strong> — the unit test confirms each <code>IntentType</code> maps to the
correct texture path. The icons are loaded by <code>EnemyFactory.loadAssets()</code> but
are not yet drawn by any HUD component, so there is currently nothing to
verify on screen. This is deferred to the next sprint.</li>
</ul>

<h2 dir="ltr" style="">Known gaps</h2>

<ul dir="ltr" style="">
<li><code>EnemyFactory.create()</code> now depends on <code>DragNDropService</code> and the camera being
registered, so it can only be constructed from the battle screen. The factory
tests do not yet register these services. Tracked for the next sprint.</li></ul><!--EndFragment-->
</body>
</html>