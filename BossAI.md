## 1. Overview
BossAI implements the decision-making behaviour of the Boss Knight.

🚧 Roadmap — not yet implemented

Memory: cross-session player memory, letting the Boss react to past player behaviour. Currently designed, planned for this week. Not present in bossai yet.It will coming soon in this week.

Unlike normal enemies that follow a short deterministic cycle, the Boss combines several decision systems:

text
Health-based phase state machine
        +
Phase-specific action weights
        +
Global battle pressure
        +
Player-memory reactions
        +
Behaviour constraints
        +
Weighted random selection
The Boss can currently choose between four moves:

ATTACK;

DEFEND;

SILENCE;

DAMAGE_ON_CARD_PLAY.

The AI does not directly modify health, armour or status effects. It returns an EnemyIntent, which is later executed by EnemyBehaviourComponent.



## 2. File Locations

Implementation:

```text
source/core/src/main/com/csse3200/game/components/enemy/EnemyAI/BossAI.java
```

Tests:

```text
source/core/src/test/com/csse3200/game/components/enemy/EnemyAI/BossAITest.java
```

Factory:

```text
source/core/src/main/com/csse3200/game/components/enemy/EnemyAI/EnemyAIFactory.java
```

Enemy configuration:

```text
source/core/assets/configs/enemies.json
```

---

## 3. Boss Configuration

The Boss is connected to `BossAI` through its configuration:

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

`EnemyFactory` creates an `EnemyBehaviourComponent` using:

```java
new EnemyBehaviourComponent(config.behaviour)
```

The behaviour ID is sent to `EnemyAIFactory`:

```java
EnemyAIFactory.create("boss")
```

The factory returns a new instance:

```java
case BOSS -> new BossAI();
```

Each Boss entity owns a separate `BossAI` instance and therefore maintains independent phase, cooldown and action-history state.

---

## 4. High-Level Architecture

```mermaid
flowchart LR
    Config["enemies.json<br/>behaviour: boss"] --> Factory["EnemyFactory"]
    Factory --> Behaviour["EnemyBehaviourComponent"]
    Behaviour --> AIFactory["EnemyAIFactory"]
    AIFactory --> BossAI["BossAI"]

    PlayerStats["Player Combat State"] --> Context["EnemyAIContext"]
    EnemyStats["Boss Combat State"] --> Context
    Memory["PlayerMemory"] --> Context

    Context --> BossAI
    BossAI --> Intent["EnemyIntent"]
    Intent --> Behaviour
    Behaviour --> Combat["CombatStatsComponent"]
```

---

## 5. UML Class Diagram

```mermaid
classDiagram
    class EnemyAI {
        <<interface>>
        +decide(EnemyAIContext context) EnemyIntent
    }

    class BossAI {
        -Random random
        -BossPhase currentPhase
        -BossMove previousMove
        -int consecutiveAttacks
        -int debuffCooldownRemaining

        +BossAI()
        ~BossAI(Random random)
        +decide(EnemyAIContext context) EnemyIntent

        -updatePhase(EnemyAIContext context)
        -tickDebuffCooldown()
        -calculatePressure(EnemyAIContext context) PressureLevel
        -getBaseWeights(BossPhase phase) EnumMap
        -applyPressure(EnumMap weights, PressureLevel pressure)
        -applyPlayerMemory(EnumMap weights, EnemyAIContext context)
        -applyConstraints(EnumMap weights, EnemyAIContext context)
        -selectWeightedMove(EnumMap weights) BossMove
        -createIntent(BossMove move, EnemyAIContext context) EnemyIntent
        -getDefendAmount(BossPhase phase) int
        -recordMove(BossMove move)
        -adjustWeight(EnumMap weights, BossMove move, int adjustment)
        -ensureAvailableMove(EnumMap weights)

        +getCurrentPhase() BossPhase
        +getPreviousMove() BossMove
        +getConsecutiveAttacks() int
        +getDebuffCooldownRemaining() int
    }

    class EnemyAIContext {
        -int playerHealth
        -int enemyHealth
        -int enemyMaxHealth
        -int enemyAttack
        -int enemyArmour
        -EnemyIntent previousIntent
        -int turnNumber
        -PlayerMemory playerMemory

        +getPlayerHealth() int
        +getEnemyHealthRatio() float
        +getEnemyAttack() int
        +getEnemyArmour() int
        +getTurnNumber() int
        +getPlayerMemory() PlayerMemory
    }

    class PlayerMemory {
        <<record>>
        +attackCardsPlayed() int
        +skillCardsPlayed() int
        +consecutiveTurnsWithoutBlock() int
        +cardsPlayedLastTurn() int
        +favoursAttack() boolean
        +isUndefended() boolean
    }

    class EnemyIntent {
        -IntentType type
        -int value
        -IntentEffectType effectType
        -int duration

        +attack(int damage) EnemyIntent
        +defend(int armour) EnemyIntent
        +debuff(IntentEffectType type, int value, int duration) EnemyIntent
    }

    class BossPhase {
        <<enumeration>>
        PHASE_ONE
        PHASE_TWO
        ENRAGED
    }

    class BossMove {
        <<enumeration>>
        ATTACK
        DEFEND
        SILENCE
        DAMAGE_ON_CARD_PLAY
        ~isDebuff() boolean
    }

    class PressureLevel {
        <<enumeration>>
        LOW
        MEDIUM
        HIGH
        CRITICAL
    }

    EnemyAI <|.. BossAI
    BossAI --> EnemyAIContext : reads
    BossAI --> EnemyIntent : creates
    BossAI --> BossPhase : maintains
    BossAI --> BossMove : selects
    BossAI --> PressureLevel : calculates
    EnemyAIContext o-- PlayerMemory : contains
```

---

## 6. Internal State

`BossAI` maintains four mutable state values:

```java
private BossPhase currentPhase =
    BossPhase.PHASE_ONE;

private BossMove previousMove;

private int consecutiveAttacks;

private int debuffCooldownRemaining;
```

### State Responsibilities

| Field | Purpose |
|---|---|
| `currentPhase` | Stores the highest Boss phase reached |
| `previousMove` | Records the most recently selected move |
| `consecutiveAttacks` | Counts uninterrupted attack actions |
| `debuffCooldownRemaining` | Prevents repeated Debuff applications |

These values belong to the individual Boss AI instance.

They are not static and are not shared between different Boss entities.

---

## 7. Complete Decision Pipeline

Every call to:

```java
BossAI.decide(context)
```

performs the following steps:

```mermaid
flowchart TD
    A["decide(context)"] --> B{"context is null?"}

    B -- "Yes" --> C["Throw NullPointerException"]
    B -- "No" --> D["Update Boss phase"]

    D --> E["Tick Debuff cooldown"]
    E --> F["Calculate global pressure"]
    F --> G["Create phase base-weight table"]
    G --> H["Apply pressure adjustment"]
    H --> I["Apply PlayerMemory adjustment"]
    I --> J["Apply behaviour constraints"]
    J --> K["Ensure at least one move is available"]
    K --> L["Select weighted move"]
    L --> M["Record selected move"]
    M --> N["Convert move to EnemyIntent"]
    N --> O["Return EnemyIntent"]
```

Equivalent structure:

```java
updatePhase(context);
tickDebuffCooldown();

PressureLevel pressure =
    calculatePressure(context);

EnumMap<BossMove, Integer> weights =
    getBaseWeights(currentPhase);

applyPressure(weights, pressure);
applyPlayerMemory(weights, context);
applyConstraints(weights, context);

BossMove selectedMove =
    selectWeightedMove(weights);

recordMove(selectedMove);

return createIntent(selectedMove, context);
```

The order is important. In particular, `applyConstraints()` runs after the Player Memory adjustment so that the Debuff cooldown can still disable `SILENCE`.

---

# Boss Phase System

## 8. Boss Phases

The Boss has three health-based phases:

```java
public enum BossPhase {
  PHASE_ONE,
  PHASE_TWO,
  ENRAGED
}
```

### Phase Thresholds

| Phase | Boss health ratio |
|---|---:|
| `PHASE_ONE` | Above 65% |
| `PHASE_TWO` | 30% < health ≤ 65% |
| `ENRAGED` | Health ≤ 30% |

Implementation:

```java
if (healthRatio <= 0.30f) {
  desiredPhase = BossPhase.ENRAGED;
} else if (healthRatio <= 0.65f) {
  desiredPhase = BossPhase.PHASE_TWO;
} else {
  desiredPhase = BossPhase.PHASE_ONE;
}
```

---

## 9. Phase State Diagram

```mermaid
stateDiagram-v2
    [*] --> PHASE_ONE

    PHASE_ONE --> PHASE_TWO: Health ratio <= 65%
    PHASE_ONE --> ENRAGED: Health ratio <= 30%

    PHASE_TWO --> ENRAGED: Health ratio <= 30%

    PHASE_TWO --> PHASE_TWO: Boss heals above 65%
    ENRAGED --> ENRAGED: Boss heals above 30%

    note right of PHASE_TWO
        Phase transitions are irreversible.
        Healing cannot return the Boss
        to PHASE_ONE.
    end note

    note right of ENRAGED
        Once enraged, the Boss remains
        enraged for the rest of combat.
    end note
```

---

## 10. Irreversible Phase Progression

The Boss only updates its phase when the desired phase is later than the current phase:

```java
if (desiredPhase.ordinal()
    > currentPhase.ordinal()) {
  currentPhase = desiredPhase;
}
```

Valid transitions:

```text
PHASE_ONE → PHASE_TWO
PHASE_ONE → ENRAGED
PHASE_TWO → ENRAGED
```

Invalid backward transitions:

```text
PHASE_TWO → PHASE_ONE
ENRAGED → PHASE_TWO
ENRAGED → PHASE_ONE
```

This prevents healing from reducing the Boss’s difficulty after a later phase has already been reached.

---

# Weighted Action System

## 11. Boss Moves

```java
public enum BossMove {
  ATTACK,
  DEFEND,
  SILENCE,
  DAMAGE_ON_CARD_PLAY
}
```

`SILENCE` and `DAMAGE_ON_CARD_PLAY` are classified as Debuffs:

```java
boolean isDebuff() {
  return this == SILENCE
      || this == DAMAGE_ON_CARD_PLAY;
}
```

---

## 12. Base Phase Weights

Each phase starts with a separate action-weight table.

### Phase One

| Move | Weight |
|---|---:|
| `ATTACK` | 45 |
| `DEFEND` | 55 |
| `SILENCE` | 0 |
| `DAMAGE_ON_CARD_PLAY` | 0 |

Phase One is defensive and normally does not use Debuffs.

### Phase Two

| Move | Weight |
|---|---:|
| `ATTACK` | 65 |
| `DEFEND` | 35 |
| `SILENCE` | 20 |
| `DAMAGE_ON_CARD_PLAY` | 10 |

Phase Two becomes more aggressive and introduces Debuffs.

### Enraged

| Move | Weight |
|---|---:|
| `ATTACK` | 90 |
| `DEFEND` | 10 |
| `SILENCE` | 15 |
| `DAMAGE_ON_CARD_PLAY` | 25 |

The Enraged phase strongly favours attacking and increases the chance of punishing card usage.

---

## 13. Phase Weight Comparison

```mermaid
xychart-beta
    title "Boss Base Action Weights"
    x-axis ["P1 Attack", "P1 Defend", "P1 Silence", "P1 Card Punish", "P2 Attack", "P2 Defend", "P2 Silence", "P2 Card Punish", "Enraged Attack", "Enraged Defend", "Enraged Silence", "Enraged Card Punish"]
    y-axis "Weight" 0 --> 100
    bar [45, 55, 0, 0, 65, 35, 20, 10, 90, 10, 15, 25]
```

These values are initial weights. Pressure, memory and constraints may modify them before action selection.

---

# Global Pressure System

## 14. Pressure Overview

Global pressure represents the urgency and aggression of the Boss.

Pressure is calculated from:

- Combat duration;
- Boss health lost;
- Player health relative to Boss attack.

The calculated score is converted into:

```java
public enum PressureLevel {
  LOW,
  MEDIUM,
  HIGH,
  CRITICAL
}
```

---

## 15. Turn-Based Pressure

Longer battles gradually increase pressure:

```java
pressure +=
    Math.min(
        30,
        Math.max(0, turnNumber - 1) * 3);
```

### Examples

| Turn | Added pressure |
|---:|---:|
| 1 | 0 |
| 2 | 3 |
| 3 | 6 |
| 5 | 12 |
| 8 | 21 |
| 11 | 30 |
| 15 | 30 |

The contribution is capped at 30.

---

## 16. Boss Health Pressure

Pressure increases as the Boss loses health:

```java
pressure +=
    Math.round(
        (1f - enemyHealthRatio) * 40f);
```

### Examples

| Boss remaining health | Added pressure |
|---:|---:|
| 100% | 0 |
| 75% | 10 |
| 50% | 20 |
| 30% | 28 |
| 10% | 36 |
| 0% | 40 |

---

## 17. Player Health Pressure

The Boss becomes more aggressive when the player is close to being defeated.

```java
if (playerHealth > 0) {
  if (playerHealth <= enemyAttack) {
    pressure += 30;
  } else if (playerHealth <= enemyAttack * 2) {
    pressure += 15;
  }
}
```

| Player condition | Added pressure |
|---|---:|
| Health greater than two attacks | 0 |
| Health within two attacks | 15 |
| Health within one attack | 30 |

A player health value of zero is treated as unavailable or already resolved and does not add pressure.

---

## 18. Pressure Calculation UML

```mermaid
flowchart TD
    A["pressure = 0"] --> B["Add turn pressure<br/>min(30, (turn - 1) × 3)"]

    B --> C["Add lost-health pressure<br/>(1 - health ratio) × 40"]

    C --> D{"playerHealth > 0?"}

    D -- "No" --> H["Classify total"]
    D -- "Yes" --> E{"playerHealth <= enemyAttack?"}

    E -- "Yes" --> F["Add 30"]
    E -- "No" --> G{"playerHealth <= enemyAttack × 2?"}

    G -- "Yes" --> I["Add 15"]
    G -- "No" --> H

    F --> H
    I --> H

    H --> J{"pressure >= 70?"}
    J -- "Yes" --> K["CRITICAL"]
    J -- "No" --> L{"pressure >= 45?"}

    L -- "Yes" --> M["HIGH"]
    L -- "No" --> N{"pressure >= 20?"}

    N -- "Yes" --> O["MEDIUM"]
    N -- "No" --> P["LOW"]
```

---

## 19. Pressure Thresholds

| Pressure score | Level |
|---:|---|
| 0–19 | `LOW` |
| 20–44 | `MEDIUM` |
| 45–69 | `HIGH` |
| 70+ | `CRITICAL` |

---

## 20. Pressure Weight Adjustments

### Low Pressure

```text
ATTACK −10
DEFEND +10
```

The Boss behaves more defensively.

### Medium Pressure

```text
No change
```

The phase’s original weight table is used.

### High Pressure

```text
ATTACK +15
DEFEND −15
```

The Boss becomes more aggressive.

### Critical Pressure

```text
ATTACK +25
DEFEND −25
```

The Boss strongly prioritises attacking.

Debuff weights are not modified by pressure. This prevents rising pressure from turning the Boss into a permanent Debuff loop.

---

# Player Memory Behaviour

## 21. Memory-Driven SILENCE Priority

The Boss reads:

```java
context
    .getPlayerMemory()
    .cardsPlayedLastTurn();
```

When the player played at least four cards during the previous completed turn:

```text
cardsPlayedLastTurn >= 4
```

the Boss raises the `SILENCE` weight.

Suggested constants:

```java
private static final int HIGH_CARD_PLAY_THRESHOLD = 4;

private static final int PRIORITISED_SILENCE_WEIGHT = 100;
```

Memory adjustment:

```java
private void applyPlayerMemory(
    EnumMap<BossMove, Integer> weights,
    EnemyAIContext context) {

  if (context
      .getPlayerMemory()
      .cardsPlayedLastTurn()
      >= HIGH_CARD_PLAY_THRESHOLD) {

    int currentSilenceWeight =
        weights.getOrDefault(
            BossMove.SILENCE,
            0);

    weights.put(
        BossMove.SILENCE,
        Math.max(
            currentSilenceWeight,
            PRIORITISED_SILENCE_WEIGHT));
  }
}
```

This makes `SILENCE` a high-priority move without directly forcing it.

---

## 22. Memory Behaviour UML

```mermaid
flowchart TD
    A["Read PlayerMemory"] --> B["cardsPlayedLastTurn()"]

    B --> C{"cardsPlayedLastTurn >= 4?"}

    C -- "No" --> D["Keep phase SILENCE weight"]
    C -- "Yes" --> E["Raise SILENCE weight to at least 100"]

    D --> F["Continue to constraints"]
    E --> F

    F --> G{"Debuff cooldown active?"}

    G -- "Yes" --> H["Set SILENCE weight to 0"]
    G -- "No" --> I["Keep prioritised SILENCE weight"]

    H --> J["Weighted selection"]
    I --> J
```

The cooldown check occurs after the Memory adjustment.

Therefore, Player Memory cannot bypass the Debuff cooldown.

---

## 23. Example Memory Weight Calculation

Assume the Boss is in Phase Two:

```text
ATTACK = 65
DEFEND = 35
SILENCE = 20
DAMAGE_ON_CARD_PLAY = 10
```

The player used five cards last turn:

```text
cardsPlayedLastTurn = 5
```

After the Memory adjustment:

```text
ATTACK = 65
DEFEND = 35
SILENCE = 100
DAMAGE_ON_CARD_PLAY = 10
```

If the Debuff cooldown is inactive, SILENCE remains prioritised.

If the Debuff cooldown is active:

```text
ATTACK = 65
DEFEND = 35
SILENCE = 0
DAMAGE_ON_CARD_PLAY = 0
```

The Boss must select a non-Debuff action.

---

# Behaviour Constraints

## 24. High-Armour Constraint

The Boss does not continue defending after reaching substantial armour.

Threshold:

```java
private static final int HIGH_ARMOUR_THRESHOLD = 8;
```

Rule:

```java
if (context.getEnemyArmour()
    >= HIGH_ARMOUR_THRESHOLD) {
  weights.put(BossMove.DEFEND, 0);
}
```

This prevents ineffective repeated defence.

---

## 25. Repeated Defence Constraint

If the previous move was `DEFEND`, the next defence weight is reduced to one quarter:

```java
if (previousMove == BossMove.DEFEND) {
  int defendWeight =
      weights.getOrDefault(
          BossMove.DEFEND,
          0);

  weights.put(
      BossMove.DEFEND,
      defendWeight / 4);
}
```

Example:

```text
DEFEND weight before constraint = 40
DEFEND weight after constraint = 10
```

The action remains possible but becomes much less likely.

---

## 26. Consecutive Attack Constraint

The AI records consecutive attacks.

After at least two uninterrupted attacks:

```text
ATTACK −20
DEFEND +20
```

Implementation:

```java
if (consecutiveAttacks >= 2) {
  adjustWeight(
      weights,
      BossMove.ATTACK,
      -20);

  adjustWeight(
      weights,
      BossMove.DEFEND,
      20);
}
```

This encourages variation without completely forbidding another attack.

---

## 27. Debuff Cooldown Constraint

After selecting either:

```text
SILENCE
DAMAGE_ON_CARD_PLAY
```

the cooldown is set:

```java
debuffCooldownRemaining =
    DEBUFF_COOLDOWN_TURNS;
```

While the cooldown is active, every Debuff receives zero weight:

```java
if (debuffCooldownRemaining > 0) {
  for (BossMove move : BossMove.values()) {
    if (move.isDebuff()) {
      weights.put(move, 0);
    }
  }
}
```

This applies even when Player Memory prioritises `SILENCE`.

---

## 28. Cooldown State Diagram

```mermaid
stateDiagram-v2
    [*] --> Ready

    Ready --> Cooldown3: Select SILENCE
    Ready --> Cooldown3: Select DAMAGE_ON_CARD_PLAY

    Cooldown3 --> Cooldown2: Next decide()
    Cooldown2 --> Cooldown1: Next decide()
    Cooldown1 --> Ready: Next decide()

    Cooldown3 --> Cooldown3: Debuff weights are zero
    Cooldown2 --> Cooldown2: Debuff weights are zero

    note right of Ready
        SILENCE and DAMAGE_ON_CARD_PLAY
        may receive positive weights.
    end note

    note right of Cooldown2
        PlayerMemory cannot override
        the cooldown restriction.
    end note
```

A Debuff selected on the first decision becomes eligible again on the fourth decision in the sequence.

---

## 29. Safe Weight Adjustment

Weight adjustments cannot produce negative values:

```java
private void adjustWeight(
    EnumMap<BossMove, Integer> weights,
    BossMove move,
    int adjustment) {

  int currentWeight =
      weights.getOrDefault(move, 0);

  weights.put(
      move,
      Math.max(
          0,
          currentWeight + adjustment));
}
```

For example:

```text
Current DEFEND weight = 10
Adjustment = −25
Final DEFEND weight = 0
```

It will never become `-15`.

---

## 30. No-Action Safety Fallback

After all constraints are applied, the AI verifies that at least one action still has a positive weight.

```java
boolean hasAvailableMove =
    weights.values()
        .stream()
        .anyMatch(weight -> weight > 0);
```

If all weights are zero:

```java
weights.put(BossMove.ATTACK, 1);
```

This guarantees that the Boss always returns an actionable intent.

---

## 31. Constraint Pipeline UML

```mermaid
flowchart TD
    A["Weights after pressure and memory"] --> B{"Boss armour >= 8?"}

    B -- "Yes" --> C["DEFEND = 0"]
    B -- "No" --> D["Keep DEFEND weight"]

    C --> E{"Previous move was DEFEND?"}
    D --> E

    E -- "Yes" --> F["DEFEND = DEFEND / 4"]
    E -- "No" --> G["Keep weight"]

    F --> H{"Consecutive attacks >= 2?"}
    G --> H

    H -- "Yes" --> I["ATTACK −20<br/>DEFEND +20"]
    H -- "No" --> J["Keep weights"]

    I --> K{"Debuff cooldown active?"}
    J --> K

    K -- "Yes" --> L["SILENCE = 0<br/>DAMAGE_ON_CARD_PLAY = 0"]
    K -- "No" --> M["Keep Debuff weights"]

    L --> N{"Any positive weight?"}
    M --> N

    N -- "No" --> O["ATTACK = 1"]
    N -- "Yes" --> P["Continue"]

    O --> Q["Weighted selection"]
    P --> Q
```

---

# Weighted Random Selection

## 32. Selection Algorithm

After all modifications, the AI calculates total weight:

```java
int totalWeight =
    weights.values()
        .stream()
        .mapToInt(Integer::intValue)
        .sum();
```

It generates a random value:

```java
int roll =
    random.nextInt(totalWeight);
```

It then walks through each weighted entry:

```java
for (Map.Entry<BossMove, Integer> entry
    : weights.entrySet()) {

  roll -= entry.getValue();

  if (roll < 0) {
    return entry.getKey();
  }
}
```

---

## 33. Weighted Range Example

Suppose the final weights are:

| Move | Weight |
|---|---:|
| `ATTACK` | 65 |
| `DEFEND` | 35 |
| `SILENCE` | 20 |
| `DAMAGE_ON_CARD_PLAY` | 10 |

Total:

```text
130
```

Random ranges:

| Roll | Selected move |
|---:|---|
| 0–64 | `ATTACK` |
| 65–99 | `DEFEND` |
| 100–119 | `SILENCE` |
| 120–129 | `DAMAGE_ON_CARD_PLAY` |

```mermaid
flowchart LR
    A["0–64<br/>ATTACK"] --> B["65–99<br/>DEFEND"]
    B --> C["100–119<br/>SILENCE"]
    C --> D["120–129<br/>DAMAGE_ON_CARD_PLAY"]
```

The weights represent relative probability rather than percentages.

For example:

```text
ATTACK probability = 65 / 130 = 50%
```

---

# Intent Creation

## 34. Move-to-Intent Mapping

The internal `BossMove` is converted into an `EnemyIntent`.

```java
private EnemyIntent createIntent(
    BossMove move,
    EnemyAIContext context) {

  return switch (move) {
    case ATTACK ->
        EnemyIntent.attack(
            context.getEnemyAttack());

    case DEFEND ->
        EnemyIntent.defend(
            getDefendAmount(currentPhase));

    case SILENCE ->
        EnemyIntent.debuff(
            IntentEffectType.SILENCE,
            SILENCE_VALUE,
            SILENCE_DURATION);

    case DAMAGE_ON_CARD_PLAY ->
        EnemyIntent.debuff(
            IntentEffectType.DAMAGE_ON_CARD_PLAY,
            CARD_PLAY_DAMAGE,
            CARD_PLAY_DAMAGE_DURATION);
  };
}
```

---

## 35. Attack Intent

```java
EnemyIntent.attack(
    context.getEnemyAttack());
```

The intent’s displayed damage matches the Boss’s current attack value.

---

## 36. Defence Intent

Defence increases by phase:

| Phase | Armour gained |
|---|---:|
| `PHASE_ONE` | 4 |
| `PHASE_TWO` | 6 |
| `ENRAGED` | 8 |

```java
private int getDefendAmount(
    BossPhase phase) {

  return switch (phase) {
    case PHASE_ONE -> 4;
    case PHASE_TWO -> 6;
    case ENRAGED -> 8;
  };
}
```

---

## 37. SILENCE Intent

Configuration:

```java
private static final int SILENCE_VALUE = 1;
private static final int SILENCE_DURATION = 2;
```

Intent:

```java
EnemyIntent.debuff(
    IntentEffectType.SILENCE,
    SILENCE_VALUE,
    SILENCE_DURATION);
```

`SILENCE` prevents the player from performing the affected card action while the status remains active.

---

## 38. Damage-on-Card-Play Intent

Configuration:

```java
private static final int CARD_PLAY_DAMAGE = 3;

private static final int
    CARD_PLAY_DAMAGE_DURATION = 3;
```

Intent:

```java
EnemyIntent.debuff(
    IntentEffectType.DAMAGE_ON_CARD_PLAY,
    CARD_PLAY_DAMAGE,
    CARD_PLAY_DAMAGE_DURATION);
```

The player loses three health for each relevant card play while the effect is active.

---

## 39. Intent UML

```mermaid
flowchart TD
    A["Selected BossMove"] --> B{"Move type"}

    B -- "ATTACK" --> C["EnemyIntent.attack(enemyAttack)"]
    B -- "DEFEND" --> D["EnemyIntent.defend(phase amount)"]
    B -- "SILENCE" --> E["EnemyIntent.debuff(SILENCE, 1, 2)"]
    B -- "DAMAGE_ON_CARD_PLAY" --> F["EnemyIntent.debuff(DAMAGE_ON_CARD_PLAY, 3, 3)"]

    C --> G["EnemyBehaviourComponent"]
    D --> G
    E --> G
    F --> G

    G --> H["Execute against player or Boss"]
```

---

# Move Recording

## 40. Previous Move

Every selected move is recorded:

```java
previousMove = selectedMove;
```

This value influences the next decision, particularly repeated defence.

---

## 41. Consecutive Attack Counter

When the Boss attacks:

```java
consecutiveAttacks++;
```

When the Boss selects any other move:

```java
consecutiveAttacks = 0;
```

Sequence example:

| Move | Counter |
|---|---:|
| `ATTACK` | 1 |
| `ATTACK` | 2 |
| `ATTACK` | 3 |
| `DEFEND` | 0 |
| `ATTACK` | 1 |
| `SILENCE` | 0 |

---

## 42. Debuff Cooldown Activation

If the selected move is a Debuff:

```java
if (selectedMove.isDebuff()) {
  debuffCooldownRemaining =
      DEBUFF_COOLDOWN_TURNS;
}
```

Both Debuffs share the same cooldown.

This means:

```text
SILENCE
```

also temporarily prevents:

```text
DAMAGE_ON_CARD_PLAY
```

and vice versa.

---

# Complete Runtime Sequence

## 43. Boss Decision Sequence Diagram

```mermaid
sequenceDiagram
    participant Battle as BattleController
    participant Behaviour as EnemyBehaviourComponent
    participant Memory as EnemyMemoryComponent
    participant Context as EnemyAIContext
    participant Boss as BossAI
    participant Intent as EnemyIntent

    Battle->>Memory: snapshot()
    Memory-->>Battle: PlayerMemory

    Battle->>Behaviour: setPlayerStats(...)
    Battle->>Behaviour: setPlayerMemory(...)
    Battle->>Behaviour: rollIntent()

    Behaviour->>Context: Create battle snapshot
    Context-->>Behaviour: EnemyAIContext

    Behaviour->>Boss: decide(context)

    Boss->>Boss: updatePhase()
    Boss->>Boss: tickDebuffCooldown()
    Boss->>Boss: calculatePressure()
    Boss->>Boss: getBaseWeights()
    Boss->>Boss: applyPressure()
    Boss->>Context: getPlayerMemory()
    Context-->>Boss: PlayerMemory
    Boss->>Boss: applyPlayerMemory()
    Boss->>Boss: applyConstraints()
    Boss->>Boss: selectWeightedMove()
    Boss->>Boss: recordMove()

    Boss->>Intent: createIntent()
    Intent-->>Boss: EnemyIntent
    Boss-->>Behaviour: EnemyIntent

    Behaviour->>Battle: Telegraph intent
    Battle->>Behaviour: executeIntent(player)
```

---

# Randomness and Testability

## 44. Random Injection

The normal constructor uses runtime randomness:

```java
public BossAI() {
  this(new Random());
}
```

A package-private constructor accepts an injected random source:

```java
BossAI(Random random) {
  this.random =
      Objects.requireNonNull(
          random,
          "random cannot be null");
}
```

Tests can inject deterministic implementations such as:

```text
FixedRollRandom
SequenceRandom
```

This makes weighted random decisions reproducible.

---

## 45. Fixed Random Testing

A fixed random source always returns the same configured roll:

```java
private static class FixedRollRandom
    extends Random {

  private final int fixedRoll;

  @Override
  public int nextInt(int bound) {
    return Math.min(
        fixedRoll,
        bound - 1);
  }
}
```

This allows a test to deliberately select:

```text
Beginning of table → ATTACK
Middle of table    → DEFEND
Later range        → SILENCE
Final range        → DAMAGE_ON_CARD_PLAY
```

---

## 46. Sequence Random Testing

A sequence random source returns a planned series:

```text
0, 0, 99
```

This can generate:

```text
ATTACK
ATTACK
DEFEND
```

It is used to test action-history behaviour such as resetting consecutive attacks.

---

# Testing

## 47. Phase Tests

Boss phase tests verify:

- The Boss starts in `PHASE_ONE`;
- 65% health enters `PHASE_TWO`;
- 30% health enters `ENRAGED`;
- Healing does not return the Boss to an earlier phase.

---

## 48. Action Tests

Action tests verify:

- Attack intent creation;
- Phase One defence intent;
- Stronger Phase Two defence;
- Attack selection at high armour;
- Debuff availability by phase.

---

## 49. Pressure Tests

Pressure tests verify that the same random roll can produce:

```text
Low pressure  → DEFEND
High pressure → ATTACK
```

This confirms that pressure modifies action ranges rather than only being calculated and ignored.

---

## 50. State Tests

Internal-state tests verify:

- `previousMove` is recorded;
- Consecutive attacks are counted;
- Non-attack moves reset the attack counter;
- Different Boss instances do not share state.

---

## 51. Debuff Tests

Debuff tests verify:

- Phase One normally does not select Debuffs;
- Phase Two can select `SILENCE`;
- Enraged phase can select `DAMAGE_ON_CARD_PLAY`;
- Debuffs cannot be selected repeatedly;
- Debuffs become available again after the cooldown expires;
- Selecting a Debuff resets consecutive attacks.

---

## 52. Player Memory Tests

Memory-driven tests should verify:

- Fewer than four cards do not change SILENCE priority;
- Four cards raise SILENCE priority;
- More than four cards raise SILENCE priority;
- High card usage can make SILENCE available in Phase One;
- An active Debuff cooldown still sets SILENCE weight to zero;
- Player Memory does not bypass the cooldown;
- The original seven-argument Context constructor preserves previous behaviour through `PlayerMemory.empty()`.

### Example Memory Test Scenario

```text
Boss phase: PHASE_ONE
Cards played last turn: 4
Cooldown: 0
Fixed roll: 100
Expected move: SILENCE
```

### Example Cooldown Test Scenario

```text
Decision 1:
cardsPlayedLastTurn = 4
SILENCE selected
cooldown = 3

Decision 2:
cardsPlayedLastTurn = 4
Memory prioritises SILENCE
Cooldown sets SILENCE to 0
Expected move is not a Debuff
```

---

# Behaviour Examples

## 53. Example: Early Battle

State:

```text
Boss health: 100%
Turn: 1
Player health: high
Boss armour: 0
Cards played last turn: 1
```

Result:

```text
Phase: PHASE_ONE
Pressure: LOW
Memory trigger: false
```

Weight development:

```text
Base:
ATTACK 45
DEFEND 55

After LOW pressure:
ATTACK 35
DEFEND 65
```

The Boss is more likely to defend.

---

## 54. Example: Player Uses Many Cards

State:

```text
Boss health: 100%
Turn: 2
Cards played last turn: 5
Debuff cooldown: 0
```

Weight development:

```text
Phase One base:
ATTACK 45
DEFEND 55
SILENCE 0

After pressure:
ATTACK 35
DEFEND 65
SILENCE 0

After PlayerMemory:
ATTACK 35
DEFEND 65
SILENCE 100
```

The Boss now prioritises `SILENCE`.

---

## 55. Example: Memory Trigger During Cooldown

State:

```text
Cards played last turn: 6
Debuff cooldown active
```

After memory:

```text
SILENCE = 100
```

After constraints:

```text
SILENCE = 0
DAMAGE_ON_CARD_PLAY = 0
```

The Boss selects attack or defence instead.

---

## 56. Example: High Armour

State:

```text
Boss armour: 8
DEFEND weight before constraints: 55
```

After the high-armour constraint:

```text
DEFEND = 0
```

The Boss cannot waste the turn by adding more armour.

---

## 57. Example: Critical Pressure

State:

```text
Late battle
Boss heavily damaged
Player within one attack of defeat
```

Possible pressure calculation:

```text
Turn pressure: 24
Lost-health pressure: 28
Weak-player pressure: 30
Total: 82
```

Result:

```text
PressureLevel.CRITICAL
ATTACK +25
DEFEND −25
```

The Boss strongly prioritises an attack.

---

# Design Principles

## 58. Separation of Decision and Execution

`BossAI` only decides what should happen:

```java
EnemyIntent decide(
    EnemyAIContext context);
```

It does not directly:

- Damage the player;
- Add Boss armour;
- Apply status effects;
- Play animations;
- Display intent icons.

Execution remains in `EnemyBehaviourComponent`.

---

## 59. Layered Decision Model

Each decision layer has a separate purpose:

| Layer | Responsibility |
|---|---|
| Phase | Defines the Boss’s broad combat style |
| Pressure | Responds to current battle urgency |
| Player Memory | Responds to historical player behaviour |
| Constraints | Prevents undesirable or invalid action sequences |
| Weighted selection | Adds controlled variation |
| Intent conversion | Connects internal moves to the battle system |

---

## 60. Safe Defaults

The system uses safe fallbacks:

- Null Context is rejected;
- Missing Player Memory becomes `PlayerMemory.empty()`;
- Negative weights are clamped to zero;
- Empty action tables fall back to attack;
- Unknown behaviour IDs are handled by `EnemyAIFactory`;
- Debuff cooldown overrides memory priority.

---

## 61. Extensibility

New Boss moves can be added by:

1. Adding a new `BossMove`;
2. Adding phase weights;
3. Adding constraints if required;
4. Adding an `EnemyIntent` mapping;
5. Adding execution support to `EnemyBehaviourComponent`;
6. Adding intent icons and animations;
7. Adding deterministic tests.

The current architecture has already supported expansion from:

```text
ATTACK
DEFEND
```

to:

```text
ATTACK
DEFEND
SILENCE
DAMAGE_ON_CARD_PLAY
```

without replacing the central phase, pressure or weighted-selection systems.

---

## 62. Summary

`BossAI` is a stateful, weighted and memory-aware decision system.

Its complete decision model is:

```text
Boss health
    ↓
Select irreversible phase
    ↓
Battle duration + health states
    ↓
Calculate global pressure
    ↓
Create phase action weights
    ↓
Adjust attack/defence using pressure
    ↓
Read PlayerMemory
    ↓
Prioritise SILENCE after high card usage
    ↓
Apply armour, repetition and cooldown constraints
    ↓
Guarantee at least one valid move
    ↓
Perform deterministic-testable weighted selection
    ↓
Record move history
    ↓
Return EnemyIntent
```

The design provides:

- Distinct Boss phases;
- Increasing battle intensity;
- Controlled randomness;
- Adaptive behaviour;
- Protection against repetitive decisions;
- Shared Debuff cooldown;
- Player-memory reactions;
- Deterministic unit testing;
- Extensibility for future Boss abilities.