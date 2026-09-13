<html>
<body>
<h1>Boss AI System</h1>
<h2>Overview</h2>
<p>The Boss AI provides a stateful and adaptive decision-making system for the Boss Knight encounter.</p>
<p>Unlike regular enemies that mainly follow fixed or repeating action patterns, the Boss changes its behaviour according to:</p>
<ul>
<li>Its current health percentage</li>
<li>The player's current health</li>
<li>The number of turns elapsed</li><li>Its current armour</li>
<li>Its previous action</li><li>The number of consecutive attacks it has performed</li></ul><p>The Boss currently supports two actions:</p><ul><li><code dir="ltr">ATTACK</code></li><li><code dir="ltr">DEFEND</code></li></ul><p>The selected action is converted into an <code dir="ltr">EnemyIntent</code>, allowing it to use the existing enemy intent and battle execution systems.</p><p>Main implementation:</p><ul><li><code dir="ltr">BossAI.java</code></li><li><code dir="ltr">BossAITest.java</code></li><li><code dir="ltr">EnemyAIFactory.java</code></li><li><code dir="ltr">EnemyBehaviourComponent.java</code></li><li><code dir="ltr">EnemyAIContext.java</code></li><li><code dir="ltr">enemies.json</code></li></ul><hr><h2>Design Goals</h2><p>The Boss AI was designed with the following goals:</p><ol start="1"><li>Make the Boss more complex than normal enemies.</li><li>Allow the Boss to become more aggressive as the battle progresses.</li><li>Prevent completely predictable action patterns.</li><li>Prevent undesirable random behaviour, such as repeatedly defending while already having high armour.</li><li>Keep the implementation compatible with the existing enemy intent system.</li><li>Make random behaviour deterministic and testable during unit testing.</li></ol><hr><h2>System Architecture</h2><p>The Boss uses the same general enemy architecture as other enemies.</p><div><div><div><pre dir="ltr"><code>```mermaid
flowchart TD
    A[enemies.json] --&gt; B[EnemyFactory]
    B --&gt; C[EnemyBehaviourComponent]
    C --&gt; D[EnemyAIFactory]
    D --&gt; E[BossAI]
    F[BattleController] --&gt; C
    C --&gt; G[EnemyAIContext]
    G --&gt; E
    E --&gt; H[EnemyIntent]
    H --&gt; C
    C --&gt; I[Execute Attack or Defend]
```</code></pre></div></div></div><p>The configuration selects the Boss behaviour:</p><pre dir="ltr"><code>{
  "id": "boss_knight",
  "name": "Boss Knight",
  "health": 100,
  "baseAttack": 10,
  "armour": 0,
  "tier": "BOSS",
  "behaviour": "BOSS",
  "sprite": "images/enemies/boss_knight.atlas"
}</code></pre><p><code dir="ltr">EnemyAIFactory</code> maps the behaviour identifier to a new <code dir="ltr">BossAI</code> instance:</p><pre dir="ltr"><code>case BOSS -&gt; new BossAI();</code></pre><p>Each Boss receives its own AI instance so that phase, previous-action and consecutive-attack state are not shared between enemies.</p><hr><h2>Decision-Making Process</h2><p>The main decision entry point is:</p><pre dir="ltr"><code>EnemyIntent decide(EnemyAIContext context)</code></pre><p>Each decision follows these steps:</p><pre dir="ltr"><code>1. Update the Boss phase
2. Calculate the current pressure level
3. Load the phase's base action weights
4. Adjust weights according to pressure
5. Apply behavioural constraints
6. Randomly select an action using the final weights
7. Record the selected action
8. Convert the action into an EnemyIntent</code></pre><p>The implementation is:</p><pre dir="ltr"><code>updatePhase(context);

PressureLevel pressure = calculatePressure(context);
EnumMap&lt;BossMove, Integer&gt; weights = getBaseWeights(currentPhase);

applyPressure(weights, pressure);
applyConstraints(weights, context);

BossMove selectedMove = selectWeightedMove(weights);
recordMove(selectedMove);

return createIntent(selectedMove, context);</code></pre><p>This separates the AI into small decision stages and makes each part easier to understand and test.</p><hr><h2>Battle Context</h2><p>The Boss receives battle information through <code dir="ltr">EnemyAIContext</code>.</p><p>The context currently provides:</p><div><div><div>
Value | Description
-- | --
playerHealth | Player's current health
enemyHealth | Boss's current health
enemyMaxHealth | Boss's maximum health
enemyAttack | Boss's current base attack
enemyArmor | Boss's current armour
previousIntent | Intent selected during the previous round
turnNumber | Number of decisions made by this enemy

</div></div></div><p>This means <code dir="ltr">BossAI</code> is stateful. A new <code dir="ltr">BossAI</code> object must therefore be created for every Boss enemy.</p><hr><h2>Intent Integration</h2><p>After selecting an internal <code dir="ltr">BossMove</code>, the Boss converts it into the existing <code dir="ltr">EnemyIntent</code> format:</p><pre dir="ltr"><code>private EnemyIntent createIntent(
    BossMove move,
    EnemyAIContext context
) {
  return switch (move) {
    case ATTACK -&gt;
        EnemyIntent.attack(
            context.getEnemyAttack()
        );

    case DEFEND -&gt;
        EnemyIntent.defend(
            getDefendAmount(currentPhase)
        );
  };
}</code></pre><p>This allows the Boss to reuse the existing execution system in <code dir="ltr">EnemyBehaviourComponent</code>.</p><p>Attack intents apply the telegraphed damage:</p><pre dir="ltr"><code>targetStats.takeDamage(
    currentIntent.getValue()
);</code></pre><p>Defend intents add armour:</p><pre dir="ltr"><code>stats.addArmor(
    currentIntent.getValue()
);</code></pre><p>As a result, the value shown in the Boss intent matches the value used during action resolution.</p><hr><h2>Animation Integration</h2><p>The Boss supports additional action animations:</p><ul><li><code dir="ltr">idle</code></li><li><code dir="ltr">hurt</code></li><li><code dir="ltr">cast</code></li><li><code dir="ltr">defend</code></li><li><code dir="ltr">death</code></li></ul><p>The enemy behaviour triggers action events such as:</p><pre dir="ltr"><code>entity.getEvents().trigger("enemyDefend");
entity.getEvents().trigger("enemyCast");</code></pre><p><code dir="ltr">EnemyAnimationController</code> listens for these events and starts the corresponding animation.</p><p>If a Boss-specific animation is unavailable, the controller uses an appropriate fallback animation instead.</p><p>The death animation remains on its final frame, while other non-looping action animations return to idle after completion.</p><hr><h2>Testing</h2><p>Boss AI behaviour is covered by <code dir="ltr">BossAITest</code>.</p><p>The test suite currently contains 13 tests covering:</p><ul><li>Initial Phase One state</li><li>Transition into Phase Two at 65% health</li><li>Transition into Enraged at 30% health</li><li>Forward-only phase transitions</li><li>Attack intent generation</li><li>Phase One defence strength</li><li>Phase Two defence strength</li><li>High-armour attack restriction</li><li>Increased aggression under high pressure</li><li>Previous move tracking</li><li>Consecutive attack tracking</li><li>Resetting the attack counter after defending</li><li>Null context rejection</li></ul><p>Randomness is injected through the constructor:</p><pre dir="ltr"><code>BossAI(Random random)</code></pre><p>Tests use deterministic random implementations such as <code dir="ltr">FixedRollRandom</code> and <code dir="ltr">SequenceRandom</code>. This allows weighted decisions to be tested without flaky results.</p><p>For example:</p><pre dir="ltr"><code>BossAI ai =
    new BossAI(new FixedRollRandom(0));</code></pre><p>A fixed low roll selects an action near the beginning of the weighted table, while a sufficiently high roll selects an action near the end.</p><p>Factory integration is also tested to confirm that:</p><pre dir="ltr"><code>EnemyAIFactory.create("BOSS")</code></pre><p>returns a <code dir="ltr">BossAI</code>, and that separate calls return separate stateful instances.</p><hr><h2>Example Decision</h2><p>Consider the following battle state:</p><pre dir="ltr"><code>Boss health:       60 / 100
Boss attack:       10
Boss armour:       0
Player health:     15
Turn number:       6
Previous action:   ATTACK</code></pre><p>The decision process is:</p><ol start="1"><li>At 60% health, the Boss enters Phase Two.</li><li>Phase Two starts with attack weight 65 and defend weight 35.</li><li>Battle duration adds 15 pressure.</li><li>Health loss adds approximately 16 pressure.</li><li>Player health is within twice the Boss attack, adding 15 pressure.</li><li>Total pressure is approximately 46, producing <code dir="ltr">HIGH</code> pressure.</li><li>High pressure changes the weights to approximately 80 attack and 20 defend.</li><li>Constraints are applied according to the previous move history.</li><li>One action is selected using the final weights.</li><li>The action becomes an <code dir="ltr">EnemyIntent</code> and is shown before execution.</li></ol><p>The result is usually an attack, but the system retains some unpredictability.</p><hr><h2>Current Limitations and Future Work</h2><p>The current Boss AI only directly selects <code dir="ltr">ATTACK</code> and <code dir="ltr">DEFEND</code>.</p><p>Potential future extensions include:</p><ul><li>Boss-specific debuff actions</li><li>Multi-turn charged attacks</li><li>Player deck or hand awareness</li><li>Separate attack types</li><li>Phase-transition animations</li><li>Difficulty-based weight configuration</li><li>Moving thresholds and weights into JSON configuration</li><li>Exposing the current Boss phase to the UI</li><li>Adding integration tests covering a complete Boss encounter</li></ul><p>The current architecture supports these extensions because internal Boss actions are separated from the shared <code dir="ltr">EnemyIntent</code> representation.</p><hr><h2>Relevant Files</h2><ul><li><span data-prompt-link-label="BossAI.java" data-prompt-link-href="D:/git_demo/2026-studio-3/source/core/src/main/com/csse3200/game/components/enemy/EnemyAI/BossAI.java">[BossAI.java](D:/git_demo/2026-studio-3/source/core/src/main/com/csse3200/game/components/enemy/EnemyAI/BossAI.java)</span></li><li><span data-prompt-link-label="BossAITest.java" data-prompt-link-href="D:/git_demo/2026-studio-3/source/core/src/test/com/csse3200/game/components/enemy/EnemyAI/BossAITest.java">[BossAITest.java](D:/git_demo/2026-studio-3/source/core/src/test/com/csse3200/game/components/enemy/EnemyAI/BossAITest.java)</span></li><li><span data-prompt-link-label="EnemyAIFactory.java" data-prompt-link-href="D:/git_demo/2026-studio-3/source/core/src/main/com/csse3200/game/components/enemy/EnemyAI/EnemyAIFactory.java">[EnemyAIFactory.java](D:/git_demo/2026-studio-3/source/core/src/main/com/csse3200/game/components/enemy/EnemyAI/EnemyAIFactory.java)</span></li><li><span data-prompt-link-label="EnemyAIContext.java" data-prompt-link-href="D:/git_demo/2026-studio-3/source/core/src/main/com/csse3200/game/components/enemy/EnemyAI/EnemyAIContext.java">[EnemyAIContext.java](D:/git_demo/2026-studio-3/source/core/src/main/com/csse3200/game/components/enemy/EnemyAI/EnemyAIContext.java)</span></li><li><span data-prompt-link-label="EnemyBehaviourComponent.java" data-prompt-link-href="D:/git_demo/2026-studio-3/source/core/src/main/com/csse3200/game/components/enemy/EnemyBehaviourComponent.java">[EnemyBehaviourComponent.java](D:/git_demo/2026-studio-3/source/core/src/main/com/csse3200/game/components/enemy/EnemyBehaviourComponent.java)</span></li><li><span data-prompt-link-label="EnemyAnimationController.java" data-prompt-link-href="D:/git_demo/2026-studio-3/source/core/src/main/com/csse3200/game/components/enemy/EnemyAnimationController.java">[EnemyAnimationController.java](D:/git_demo/2026-studio-3/source/core/src/main/com/csse3200/game/components/enemy/EnemyAnimationController.java)</span></li><li><span data-prompt-link-label="enemies.json" data-prompt-link-href="D:/git_demo/2026-studio-3/source/core/assets/configs/enemies.json">[enemies.json](D:/git_demo/2026-studio-3/source/core/assets/configs/enemies.json)</span></li></p></body></html><!--EndFragment-->
</body>
</html>