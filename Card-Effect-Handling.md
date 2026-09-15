<html><head></head><body><h1>CardEffectHandler</h1><h2>Overview</h2><p><code inline="">CardEffectHandler</code> is responsible for applying resolved card effects to the <strong>player</strong> and <strong>enemy entities</strong> during battle.</p><p>The class separates the logic for applying effects from the rest of the battle and card-play systems. It receives already-resolved <code inline="">ResolvedCardEffect</code> objects and applies them to the appropriate <code inline="">CombatStatsComponent</code>.</p><p><code inline="">CardEffectHandler</code> also determines which enemy entities should be affected by a card based on the card's <code inline="">CardPlayRequest</code>.</p><h3>Main Responsibilities</h3><ul><li><p>Apply enemy-facing card effects such as <strong>damage</strong>, <strong>poison</strong>, and <strong>vulnerable</strong>.</p></li><li><p>Apply player-facing effects such as <strong>block</strong>, <strong>healing</strong>, and <strong>strength</strong>.</p></li><li><p>Ignore effects that are not appropriate for the current target.</p></li><li><p>Determine which enemies are currently alive and can be targeted.</p></li><li><p>Prevent effects from being applied to entities that do not have combat statistics.</p></li></ul><hr><h2>Class Responsibilities</h2><p>The class is divided into three main operations:</p>
Method | Responsibility
-- | --
applyEnemyEffects() | Applies appropriate card effects to enemy entities.
applyPlayerEffects() | Applies appropriate card effects to the player.
getLivingEnemyTargets() | Determines which enemies can currently be targeted by a card.

<h3>Return Value</h3><p>Returns a <code inline="">List&lt;Entity&gt;</code> containing the enemies that should receive the card's enemy-facing effects.</p><hr><h2>Targeting Behaviour</h2><p>The method currently handles targeting using the following rules:</p><h3>SELF targeting</h3><p>If the card targets itself:</p><pre><code class="language-java">if (request.target().type() == TargetType.SELF) {
    return List.of();
}
</code></pre><p>no enemies are returned.</p><p>This is appropriate for cards that only affect the player.</p><h3>Other Target Types</h3><p>For non-<code inline="">SELF</code> targets, the method checks every enemy and only includes enemies that are alive:</p><pre><code class="language-java">if (!enemy.getComponent(CombatStatsComponent.class).isDead()) {
    targets.add(enemy);
}
</code></pre><p>Therefore, dead enemies are automatically excluded from receiving effects.</p><h3>Current Multi-Enemy Behaviour</h3><p>At present, every living enemy is returned for non-<code inline="">SELF</code> targets.</p><p>This means the method currently supports:</p><ul><li><p>encounters with a single enemy;</p></li><li><p>cards intended to affect all enemies;</p></li><li><p>a simplified targeting model for multi-enemy encounters.</p></li></ul><p>Precise single-enemy targeting can be added later if the game requires the player to select a specific enemy.</p><hr><h1>Effect Flow</h1><p><code inline="">CardEffectHandler</code> operates on <strong>resolved</strong> effects rather than deciding what a card should do.</p><p>A simplified card-play flow is:</p><pre><code class="language-text">Player plays card
       |
       v
CardPlayRequest
       |
       v
Card Effect Resolution
       |
       v
ResolvedCardEffect
       |
       v
CardEffectHandler
       |
       +--------------------+
       |                    |
       v                    v
Player Effects        Enemy Effects
       |                    |
       v                    v
Player CombatStats    Enemy CombatStats
</code></pre><p>This means <code inline="">CardEffectHandler</code> does not need to understand the original card definition or calculate the effects itself. Its responsibility is to take the resolved effects and apply them to the appropriate entities.</p><hr><h1>Relationship with Other Classes</h1><h3><code inline="">CardPlayRequest</code></h3><p><code inline="">CardPlayRequest</code> provides the targeting information required by <code inline="">getLivingEnemyTargets()</code>.</p><p>It allows the handler to determine whether a card is targeting the player themselves or an enemy.</p><h3><code inline="">ResolvedCardEffect</code></h3><p><code inline="">ResolvedCardEffect</code> represents an effect after the card's effect has been resolved.</p><p>The handler uses:</p><ul><li><p><code inline="">effect.type()</code></p></li><li><p><code inline="">effect.value()</code></p></li><li><p><code inline="">effect.duration()</code></p></li></ul><p>to determine how the effect should be applied.</p><h3><code inline="">CombatStatsComponent</code></h3><p><code inline="">CombatStatsComponent</code> performs the actual modification of combat statistics.</p><p>For example:</p><pre><code class="language-text">DAMAGE    → takeDamage()
BLOCK     → addArmor()
HEAL      → heal()
</code></pre><p>This keeps the handler from directly manipulating health, armour, or other combat-stat fields.</p><h3><code inline="">StatusEffect</code></h3><p><code inline="">StatusEffect</code> is used when an effect needs to persist for a duration, such as:</p><ul><li><p>Poison</p></li><li><p>Vulnerable</p></li><li><p>Strength</p></li><li><p>Duration-based healing</p></li></ul><hr><h1>Design Rationale</h1><h2>Separation of Responsibilities</h2><p><code inline="">CardEffectHandler</code> isolates the <strong>application of effects</strong> from the process of playing a card.</p><p>Rather than having the battle controller contain large sections of logic such as:</p><pre><code class="language-text">if damage...
if poison...
if vulnerable...
if block...
if heal...
if strength...
</code></pre><p>the controller can delegate this responsibility to <code inline="">CardEffectHandler</code>.</p><p>This makes the battle flow easier to read and allows effect-related behaviour to be maintained in one location.</p><h2>Reuse of Combat Systems</h2><p>The handler uses existing methods from <code inline="">CombatStatsComponent</code> instead of directly changing health or armour.</p><p>For example:</p><pre><code class="language-java">stats.takeDamage(effect.value());
</code></pre><p>rather than directly modifying a health field.</p><p>This ensures that existing combat behaviour, such as damage mitigation and death handling, remains within the combat-stat system.</p><h2>Defensive Handling</h2><p>The handler checks for missing <code inline="">CombatStatsComponent</code> instances before applying effects.</p><p>This prevents invalid entities from causing the entire card-effect operation to fail.</p><hr><h1>Example</h1><p>Suppose a card resolves to:</p><pre><code class="language-text">DAMAGE: 6
POISON: 2 for 3 turns
</code></pre><p>and the encounter contains two living enemies.</p><p>The battle system can obtain the targets:</p><pre><code class="language-java">List&lt;Entity&gt; targets =
    cardEffectHandler.getLivingEnemyTargets(request, enemies);
</code></pre><p>and then apply the effects:</p><pre><code class="language-java">cardEffectHandler.applyEnemyEffects(targets, effects);
</code></pre><p>The handler will:</p><ol><li><p>Deal <code inline="">6</code> damage to each target.</p></li><li><p>Apply <code inline="">2</code> poison for <code inline="">3</code> turns to each target.</p></li><li><p>Ignore any player-only effects contained in the effect list.</p></li></ol><p>Similarly, if the player receives:</p><pre><code class="language-text">BLOCK: 5
HEAL: 10
STRENGTH: 2 for 3 turns
</code></pre><p><code inline="">applyPlayerEffects()</code> will:</p><ol><li><p>Add <code inline="">5</code> armour.</p></li><li><p>Immediately heal <code inline="">10</code> health.</p></li><li><p>Apply <code inline="">2</code> strength for <code inline="">3</code> turns.</p></li></ol><hr><h1>Future Extensions</h1><p>The current implementation intentionally uses a simplified targeting system. Potential future improvements include:</p><ul><li><p>Allowing the player to select a specific enemy.</p></li><li><p>Supporting <code inline="">ALL_ENEMIES</code> and <code inline="">SINGLE_ENEMY</code> target types explicitly.</p></li><li><p>Supporting additional enemy status effects.</p></li><li><p>Supporting additional player effects.</p></li><li><p>Separating effect application into individual effect handlers if the number of effect types grows significantly.</p></li><li><p>Adding validation for enemies without <code inline="">CombatStatsComponent</code> inside <code inline="">getLivingEnemyTargets()</code>.</p></li></ul><p>Overall, <code inline="">CardEffectHandler</code> provides a single location for translating resolved card effects into actual changes to entities during combat.</p></body></html>