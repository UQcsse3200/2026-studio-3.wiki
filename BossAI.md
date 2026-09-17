

## Overview

The Boss AI provides a stateful and adaptive decision-making system for the Boss Knight encounter.

Unlike regular enemies that mainly follow fixed or repeating action patterns, the Boss changes its behaviour according to:

- Its current health percentage
- The player's current health
- The number of turns elapsed
- Its current armour
- Its previous action
- The number of consecutive attacks it has performed

The Boss currently supports four actions:

- `ATTACK`
- `DEFEND`
- `SILENCE`
- `DAMAGE_ON_CARD_PLAY`

The selected action is converted into an `EnemyIntent`, allowing it to use the existing enemy intent and battle execution systems.

Main implementation:

- `BossAI.java`
- `BossAITest.java`
- `EnemyAIFactory.java`
- `EnemyBehaviourComponent.java`
- `EnemyAIContext.java`
- `enemies.json`

---

## Design Goals

The Boss AI was designed with the following goals:

1. Make the Boss more complex than normal enemies.
2. Allow the Boss to become more aggressive as the battle progresses.
3. Prevent completely predictable action patterns.
4. Prevent undesirable random behaviour, such as repeatedly defending while already having high armour.
5. Keep the implementation compatible with the existing enemy intent system.
6. Make random behaviour deterministic and testable during unit testing.

---

## System Architecture

The Boss uses the same general enemy architecture as other enemies.

```mermaid
flowchart TD
    A[enemies.json] --> B[EnemyFactory]
    B --> C[EnemyBehaviourComponent]
    C --> D[EnemyAIFactory]
    D --> E[BossAI]
    F[BattleController] --> C
    C --> G[EnemyAIContext]
    G --> E
    E --> H[EnemyIntent]
    H --> C
    C --> I[Execute Attack or Defend]
```

The configuration selects the Boss behaviour:

```json
{
  "id": "boss_knight",
  "name": "Boss Knight",
  "health": 150,
  "baseAttack": 14,
  "armour": 8,
  "tier": "BOSS",
  "behaviour": "boss",
  "sprite": "images/enemies/boss_knight.atlas"
}
```

`EnemyAIFactory` maps the behaviour identifier to a new `BossAI` instance:

```java
case BOSS -> new BossAI();
```

Each Boss receives its own AI instance so that phase, previous-action and consecutive-attack state are not shared between enemies.

---

## Decision-Making Process

The main decision entry point is:

```java
EnemyIntent decide(EnemyAIContext context)
```

Each decision follows these steps:

```
1. Update the Boss phase
2. Count down the debuff cooldown
3. Calculate the current pressure level
4. Load the phase's base action weights
5. Adjust weights according to pressure
6. Apply behavioural constraints
7. Randomly select an action using the final weights
8. Record the selected action
9. Convert the action into an EnemyIntent
```

The implementation is:

```java
updatePhase(context);
tickDebuffCooldown();

PressureLevel pressure = calculatePressure(context);
EnumMap<BossMove, Integer> weights = getBaseWeights(currentPhase);

applyPressure(weights, pressure);
applyConstraints(weights, context);

BossMove selectedMove = selectWeightedMove(weights);
recordMove(selectedMove);

return createIntent(selectedMove, context);
```

This separates the AI into small decision stages and makes each part easier to understand and test.
Action weights are relative selection weights, not percentages. The final probability of an action is its weight divided by the sum of all currently available weights. Constraints and pressure adjustments may change these values before selection.
---

## Battle Context

The Boss receives battle information through `EnemyAIContext`.

The context currently provides:

| Value | Description |
| -- | -- |
| playerHealth | Player's current health |
| enemyHealth | Boss's current health |
| enemyMaxHealth | Boss's maximum health |
| enemyAttack | Boss's current base attack |
| enemyArmor | Boss's current armour |
| previousIntent | Intent selected during the previous round |
| turnNumber | Number of decisions made by this enemy |

This means `BossAI` is stateful. A new `BossAI` object must therefore be created for every Boss enemy.

---

## Intent Integration

After selecting an internal `BossMove`, the Boss converts it into the existing `EnemyIntent` format:

```java
private EnemyIntent createIntent(
    BossMove move,
    EnemyAIContext context
) {
  return switch (move) {
    case ATTACK ->
        EnemyIntent.attack(
            context.getEnemyAttack()
        );

    case DEFEND ->
        EnemyIntent.defend(
            getDefendAmount(currentPhase)
        );

    case SILENCE ->
        EnemyIntent.debuff(
            IntentEffectType.SILENCE,
            SILENCE_VALUE,
            SILENCE_DURATION
        );

    case DAMAGE_ON_CARD_PLAY ->
        EnemyIntent.debuff(
            IntentEffectType.DAMAGE_ON_CARD_PLAY,
            CARD_PLAY_DAMAGE,
            CARD_PLAY_DAMAGE_DURATION
        );
  };
}
```

This allows the Boss to reuse the existing execution system in `EnemyBehaviourComponent`.

Attack intents apply the telegraphed damage:

```java
targetStats.takeDamage(
    currentIntent.getValue()
);
```

Defend intents add armour:

```java
stats.addArmor(
    currentIntent.getValue()
);
```

Debuff intents apply a status effect to the player:

```java
targetStats.applyStatusEffect(
    currentIntent.getEffectType().name(),
    currentIntent.getValue(),
    currentIntent.getDuration()
);
```

As a result, the value shown in the Boss intent matches the value used during action resolution.

---

## Animation Integration

The Boss supports additional action animations:

- `idle`
- `hurt`
- `cast`
- `defend`
- `death`

The enemy behaviour triggers action events such as:

```java
entity.getEvents().trigger("enemyDefend");
entity.getEvents().trigger("enemyCast");
```

`EnemyAnimationController` listens for these events and starts the corresponding animation.

If a Boss-specific animation is unavailable, the controller uses an appropriate fallback animation instead.

The death animation remains on its final frame, while other non-looping action animations return to idle after completion.

---

## Testing

Boss AI behaviour is covered by `BossAITest`.

The test suite currently contains 19 tests covering:

- Initial Phase One state
- Transition into Phase Two at 65% health
- Transition into Enraged at 30% health
- Forward-only phase transitions
- Attack intent generation
- Phase One defence strength
- Phase Two defence strength
- High-armour attack restriction
- Increased aggression under high pressure
- Previous move tracking
- Consecutive attack tracking
- Resetting the attack counter after defending
- Null context rejection
- No debuffs during Phase One
- Silence intent generation in Phase Two
- Damage-on-card-play intent generation while Enraged
- No two debuffs on consecutive turns
- Debuffs becoming available again once the cooldown expires
- Resetting the attack counter after debuffing

Randomness is injected through the constructor:

```java
BossAI(Random random)
```

Tests use deterministic random implementations such as `FixedRollRandom` and `SequenceRandom`. This allows weighted decisions to be tested without flaky results.

For example:

```java
BossAI ai =
    new BossAI(new FixedRollRandom(0));
```

A fixed low roll selects an action near the beginning of the weighted table, while a sufficiently high roll selects an action near the end.

Factory integration is also tested to confirm that:

```java
EnemyAIFactory.create("boss")
```

returns a `BossAI`, and that separate calls return separate stateful instances.

---

## Example Decision

Consider the following battle state:

```
Boss health:       60 / 100
Boss attack:       10
Boss armour:       0
Player health:     15
Turn number:       6
Previous action:   ATTACK
```

The decision process is:

1. At 60% health, the Boss enters Phase Two.
2. Phase Two starts with attack weight 65 and defend weight 35.
3. Battle duration adds 15 pressure.
4. Health loss adds approximately 16 pressure.
5. Player health is within twice the Boss attack, adding 15 pressure.
6. Total pressure is approximately 46, producing `HIGH` pressure.
7. High pressure changes the weights to approximately 80 attack and 20 defend.
8. Constraints are applied according to the previous move history.
9. One action is selected using the final weights.
10. The action becomes an `EnemyIntent` and is shown before execution.

The result is usually an attack, but the system retains some unpredictability.

---

## Current Limitations and Future Work

Potential future extensions include:

- Multi-turn charged attacks
- Player deck or hand awareness
- Separate attack types
- Phase-transition animations
- Difficulty-based weight configuration
- Moving thresholds and weights into JSON configuration
- Exposing the current Boss phase to the UI
- Adding integration tests covering a complete Boss encounter

The current architecture supports these extensions because internal Boss actions are separated from the shared `EnemyIntent` representation.

---

## Relevant Files

- [[BossAI.java](https://github.com/UQcsse3200/2026-studio-3/blob/main/source/core/src/main/com/csse3200/game/components/enemy/EnemyAI/BossAI.java)](https://github.com/UQcsse3200/2026-studio-3/blob/main/source/core/src/main/com/csse3200/game/components/enemy/EnemyAI/BossAI.java)
- [[BossAITest.java](https://github.com/UQcsse3200/2026-studio-3/blob/main/source/core/src/test/com/csse3200/game/components/enemy/EnemyAI/BossAITest.java)](https://github.com/UQcsse3200/2026-studio-3/blob/main/source/core/src/test/com/csse3200/game/components/enemy/EnemyAI/BossAITest.java)
- [[EnemyAIFactory.java](https://github.com/UQcsse3200/2026-studio-3/blob/main/source/core/src/main/com/csse3200/game/components/enemy/EnemyAI/EnemyAIFactory.java)](https://github.com/UQcsse3200/2026-studio-3/blob/main/source/core/src/main/com/csse3200/game/components/enemy/EnemyAI/EnemyAIFactory.java)
- [[EnemyAIContext.java](https://github.com/UQcsse3200/2026-studio-3/blob/main/source/core/src/main/com/csse3200/game/components/enemy/EnemyAI/EnemyAIContext.java)](https://github.com/UQcsse3200/2026-studio-3/blob/main/source/core/src/main/com/csse3200/game/components/enemy/EnemyAI/EnemyAIContext.java)
- [[EnemyBehaviourComponent.java](https://github.com/UQcsse3200/2026-studio-3/blob/main/source/core/src/main/com/csse3200/game/components/enemy/EnemyBehaviourComponent.java)](https://github.com/UQcsse3200/2026-studio-3/blob/main/source/core/src/main/com/csse3200/game/components/enemy/EnemyBehaviourComponent.java)
- [[EnemyAnimationController.java](https://github.com/UQcsse3200/2026-studio-3/blob/main/source/core/src/main/com/csse3200/game/components/enemy/EnemyAnimationController.java)](https://github.com/UQcsse3200/2026-studio-3/blob/main/source/core/src/main/com/csse3200/game/components/enemy/EnemyAnimationController.java)
- [[enemies.json](https://github.com/UQcsse3200/2026-studio-3/blob/main/source/core/assets/configs/enemies.json)](https://github.com/UQcsse3200/2026-studio-3/blob/main/source/core/assets/configs/enemies.json)