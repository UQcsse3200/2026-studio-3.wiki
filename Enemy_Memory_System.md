# Enemy Memory System

## Overview

The Enemy Memory System introduces per-combat memory that allows selected enemies to react to the player's previous card-playing habits.

Previously, enemy AI decisions were effectively stateless. Each enemy received an `EnemyAIContext` containing only the current battle snapshot, including:

- Player health
- Enemy health
- Enemy maximum health
- Enemy attack
- Enemy armour
- Previous intent
- Turn number

This meant that an enemy could react to the current state of combat, but could not remember how the player had behaved during earlier turns.

The memory system records a small set of player behaviour statistics and includes an immutable snapshot in `EnemyAIContext`. Selected enemy AI implementations may read this data and adjust their decisions.

Memory is treated as **data rather than a new AI behaviour**. Enemies that do not use memory continue to behave exactly as before.

---

## Design Goals

The system was designed to:

1. Allow enemies to react to repeated player strategies.
2. Make selected encounters less dependent on memorising fixed patterns.
3. Keep memory limited to the current combat.
4. Avoid giving enemies access to the player's full deck.
5. Preserve the behaviour of enemies that do not use memory.
6. Keep AI classes independent of `BattleController` and the card system.
7. Provide immutable snapshots so enemy AI cannot modify recorded player data.
8. Keep balancing thresholds in one central location.

---

## System Architecture

```mermaid
flowchart TD
    A[Player successfully plays a card] --> B[BattleController]
    B -->|cardPlayed event| C[EnemyMemoryComponent]
    C --> D[Classify card]
    D --> E[Update current combat counters]

    F[Player turn ends] --> G[Battle phase changes]
    G --> C
    C --> H[Settle completed turn]

    H --> I[PlayerMemory snapshot]
    I --> J[EnemyBehaviourComponent]
    J --> K[EnemyAIContext]
    K --> L[Enemy AI decides intent]

    L --> M[Dark Acolyte]
    L --> N[Void Knight]
    L --> O[Boss Knight]
```

The main data flow is:

```text
Successful card play
    ↓
BattleController emits "cardPlayed"
    ↓
EnemyMemoryComponent records the card
    ↓
Player turn ends
    ↓
EnemyMemoryComponent settles the turn
    ↓
snapshot() creates immutable PlayerMemory
    ↓
EnemyBehaviourComponent builds EnemyAIContext
    ↓
Selected enemy AI reads the memory
```

---

## Main Components

The feature consists of three main parts:

- `PlayerMemory`
- `EnemyMemoryComponent`
- `EnemyAIContext` extension

Memory-aware decision branches are then added to selected enemy AI classes.

---

## PlayerMemory

`PlayerMemory` is an immutable record representing the player's observed behaviour during the current combat.

```java
public record PlayerMemory(
    int attackCardsPlayed,
    int skillCardsPlayed,
    int consecutiveTurnsWithoutBlock,
    int cardsPlayedLastTurn
) {
}
```

### Stored fields

| Field | Description |
|---|---|
| `attackCardsPlayed` | Total number of attack cards played during the combat |
| `skillCardsPlayed` | Total number of skill cards played during the combat |
| `consecutiveTurnsWithoutBlock` | Number of consecutive completed player turns without gaining block |
| `cardsPlayedLastTurn` | Number of cards played during the previous completed player turn |

Only aggregated statistics are stored. The system does not retain a list of individual cards or complete turn history.

### Immutability

Enemy AI receives only immutable `PlayerMemory` snapshots.

This prevents AI implementations from:

- Changing recorded card counts
- Resetting memory
- Affecting another enemy's decision
- Modifying the active per-turn counters

The mutable tracking state remains owned by `EnemyMemoryComponent`.

---

## Derived Behaviour Checks

`PlayerMemory` provides higher-level checks that encapsulate balancing thresholds.

### favoursAttack()

```java
public boolean favoursAttack() {
  return attackCardsPlayed >= 4
      && attackCardsPlayed > 2 * skillCardsPlayed;
}
```

This returns `true` when:

1. The player has played at least four attack cards; and
2. The number of attack cards is more than twice the number of skill cards.

Examples:

| Attack cards | Skill cards | Result |
|---:|---:|---|
| 3 | 0 | `false` |
| 4 | 0 | `true` |
| 4 | 1 | `true` |
| 4 | 2 | `false` |
| 7 | 3 | `true` |

The minimum threshold prevents the AI from classifying the player's strategy too early.

### isUndefended()

```java
public boolean isUndefended() {
  return consecutiveTurnsWithoutBlock >= 3;
}
```

This returns `true` after the player completes three consecutive turns without gaining block.

Playing a card with a `BLOCK` effect during a later turn resets the streak when that turn is settled.

### Centralised thresholds

The thresholds are stored inside `PlayerMemory`:

```java
private static final int ATTACK_FAVOUR_THRESHOLD = 4;
private static final int ATTACK_TO_SKILL_RATIO = 2;
private static final int UNDEFENDED_TURN_THRESHOLD = 3;
```

This keeps balance rules in one location instead of duplicating numerical conditions across several AI classes.

---

## Empty Memory

`PlayerMemory.empty()` is used as a null object:

```java
public static PlayerMemory empty() {
  return new PlayerMemory(0, 0, 0, 0);
}
```

Empty memory represents an enemy that has not observed any player behaviour.

It is used when:

- A combat has just started
- No `EnemyMemoryComponent` is attached
- An existing test uses the original `EnemyAIContext` constructor
- An AI does not need player memory

This avoids nullable memory values and prevents `buildContext()` from throwing a `NullPointerException`.

---

## EnemyMemoryComponent

`EnemyMemoryComponent` is the mutable tracking component responsible for collecting player behaviour during combat.

It is attached to the **player entity**, not to individual enemies.

```text
Player Entity
└── EnemyMemoryComponent
```

One component is created per combat and shared as the memory source for all enemies.

This design avoids maintaining separate, potentially inconsistent copies of the same player history on every enemy.

### Responsibilities

`EnemyMemoryComponent` is responsible for:

- Receiving successful card-play events
- Classifying cards as attacks or skills
- Detecting whether the player gained block
- Counting cards played during the current turn
- Settling counters when the player turn finishes
- Tracking consecutive turns without block
- Returning immutable `PlayerMemory` snapshots

The public API exposes only:

```java
PlayerMemory snapshot()
```

The internal counters are not exposed directly.

---

## Card-Played Event

After a card is successfully played, `BattleController` emits:

```text
"cardPlayed"
```

`EnemyMemoryComponent` subscribes to this event.

Only successful card plays are counted. Rejected card plays should not update memory because:

- The card was not resolved
- Energy was not spent
- The card did not leave the hand
- No effect was applied

The component uses the card's `CardConfig` to classify it.

### Card type classification

The card type is used to update cumulative counters:

```text
ATTACK card → attackCardsPlayed increases
SKILL card  → skillCardsPlayed increases
```

### Block detection

The component also examines `CardConfig.effects`.

If the played card contains a `BLOCK` effect, the current turn is marked as having gained block.

This is based on the card effect rather than the card name, allowing newly added defensive cards to work without special-case logic.

---

## Turn Settlement

The component listens to battle phase changes through:

```java
BattleController.addPhaseChangeListener(...)
```

A turn is settled when the battle leaves `PLAYER_TURN`.

At that point, the component:

1. Copies the current turn's card count into `cardsPlayedLastTurn`.
2. Checks whether any played card granted block.
3. Resets `consecutiveTurnsWithoutBlock` if block was gained.
4. Otherwise increments `consecutiveTurnsWithoutBlock`.
5. Resets the current turn card counter.
6. Resets the current turn block flag.

Conceptually:

```java
cardsPlayedLastTurn = cardsPlayedThisTurn;

if (gainedBlockThisTurn) {
  consecutiveTurnsWithoutBlock = 0;
} else {
  consecutiveTurnsWithoutBlock++;
}

cardsPlayedThisTurn = 0;
gainedBlockThisTurn = false;
```

### Why settlement happens at turn end

`cardsPlayedLastTurn` must describe the previous completed turn when enemies make their next decision.

It must not expose the running count of the current player turn.

For example:

```text
Player Turn 1:
    Player plays 5 cards
    ↓
Turn 1 settles:
    cardsPlayedLastTurn = 5
    ↓
Enemy decision:
    Boss reads cardsPlayedLastTurn == 5
```

---

## EnemyAIContext Integration

`EnemyAIContext` is extended with a `PlayerMemory` field:

```java
private final PlayerMemory playerMemory;
```

A getter exposes the immutable snapshot:

```java
public PlayerMemory getPlayerMemory() {
  return playerMemory;
}
```

The new constructor accepts memory alongside the existing battle data.

The original seven-argument constructor remains available:

```java
public EnemyAIContext(
    int playerHealth,
    int enemyHealth,
    int enemyMaxHealth,
    int enemyAttack,
    int enemyArmour,
    EnemyIntent previousIntent,
    int turnNumber
)
```

It delegates to the new constructor using:

```java
PlayerMemory.empty()
```

This preserves backward compatibility for:

- Existing AI classes
- Existing unit tests
- Enemies that do not use memory
- Contexts created without a memory component

---

## Context Construction

`EnemyBehaviourComponent` builds the context before asking the AI to select an intent.

The memory integration follows this pattern:

```java
PlayerMemory memory =
    memoryComponent == null
        ? PlayerMemory.empty()
        : memoryComponent.snapshot();

EnemyAIContext context = new EnemyAIContext(
    playerHealth,
    enemyHealth,
    enemyMaxHealth,
    enemyAttack,
    enemyArmour,
    previousIntent,
    turnNumber,
    memory
);
```

The AI continues to receive a single read-only `EnemyAIContext`.

It does not directly access:

- `BattleController`
- The player entity
- The card library
- `EnemyMemoryComponent`
- The player's deck

---

## Memory-Aware Enemies

Only three enemies use memory during this sprint.

| Enemy | AI class | Memory condition | Reaction |
|---|---|---|---|
| Dark Acolyte | `ArmourScalingAI` | `favoursAttack()` | Prioritises defence and stacking armour |
| Void Knight | `EnrageLowHealthAI` | `isUndefended()` | Enters enrage before reaching the normal health threshold |
| Boss Knight | `BossAI` | `cardsPlayedLastTurn >= 4` | Prioritises `SILENCE`, subject to its cooldown |

Memory augments each enemy's existing identity rather than replacing its normal behaviour.

---

## Dark Acolyte

The Dark Acolyte normally alternates between:

- Gaining armour
- Attacking for base damage plus its current armour

This creates a scaling threat: leaving its armour intact increases both its defence and future damage.

When:

```java
context.getPlayerMemory().favoursAttack()
```

returns `true`, the Acolyte interprets the player's strategy as highly aggressive.

It responds by increasing the priority of its defensive action and stacking more armour before attacking.

### Example

```text
Player card history:
    Attack
    Attack
    Skill
    Attack
    Attack

attackCardsPlayed = 4
skillCardsPlayed  = 1
favoursAttack()   = true
```

The Acolyte prioritises armour instead of immediately converting its existing armour into offensive pressure.

This encourages the player to diversify their card choices rather than relying entirely on attacks.

---

## Void Knight

The Void Knight normally becomes enraged after falling below its health threshold.

While enraged, its attack intents deal increased damage.

The memory system adds a second enrage condition:

```java
context.getPlayerMemory().isUndefended()
```

If the player completes three consecutive turns without gaining block, the Void Knight may enter enrage even while it still has healthy HP.

### Example

```text
Turn 1: no block
Turn 2: no block
Turn 3: no block

consecutiveTurnsWithoutBlock = 3
isUndefended() = true
```

The Void Knight reads this as a pure damage-race strategy and becomes more aggressive early.

If the player gains block on the following turn, the no-block streak resets.

---

## Boss Knight

The Boss Knight already uses:

- Health-based phases
- Weighted action selection
- A global pressure level
- Attack and defence constraints
- `SILENCE`
- Damage-on-card-play
- A three-turn debuff cooldown

The memory system adds a burst-play reaction.

When:

```java
context.getPlayerMemory().cardsPlayedLastTurn() >= 4
```

the Boss prioritises `SILENCE` for its next decision.

### Example

```text
Previous player turn:
    5 cards played

cardsPlayedLastTurn = 5
```

The Boss attempts to respond with `SILENCE`, interrupting repeated high-volume card turns.

### Cooldown rule

Memory must not bypass the existing debuff cooldown.

The priority rule is therefore:

```text
If cardsPlayedLastTurn >= 4
AND SILENCE is currently available
    → prioritise SILENCE
ELSE
    → use the normal Boss weighting system
```

If the Boss has recently used `SILENCE` or another debuff and its three-turn cooldown is still active, it must continue using its normal legal actions.

This prevents the player from being permanently silenced.

---

## Enemies That Do Not Use Memory

The following enemies intentionally ignore `PlayerMemory`.

### Lesser Shade

The Lesser Shade uses random attack/defend selection.

Its role is to introduce unpredictability. Adding memory would weaken its simple random identity.

### Bone Crawler

The Bone Crawler uses a fixed defensive pattern.

Its role is closer to an introductory enemy, so its behaviour should remain readable.

### Tomb Guardian

The Tomb Guardian already uses shield-break retaliation and shield restoration.

Its existing behaviour provides a clear counterplay rule. Adding memory would make it difficult for the player to understand whether an action was caused by:

- Shield state
- Retaliation state
- Taunt
- Player history

Keeping it memory-independent preserves clarity.

---

## Backward Compatibility

The memory system is opt-in.

An AI that does not call:

```java
context.getPlayerMemory()
```

continues to behave exactly as it did previously.

The original `EnemyAIContext` constructor supplies `PlayerMemory.empty()`, ensuring existing AI tests and behaviours remain valid.

With empty memory:

```java
favoursAttack() == false
isUndefended() == false
cardsPlayedLastTurn() == 0
```

Therefore, memory-aware branches do not activate unless actual player behaviour has been recorded.

---

## Per-Combat Lifecycle

Memory exists only for one combat encounter.

```text
Combat starts
    ↓
EnemyMemoryComponent begins with PlayerMemory.empty()
    ↓
Player behaviour is recorded
    ↓
Enemies read memory snapshots
    ↓
Combat ends
    ↓
Component and memory are discarded
```

A new combat starts with no knowledge of previous encounters.

This keeps the feature independent of the save system and prevents an enemy in a later room from reading actions performed in an earlier battle.

---







## Future Extensions

Possible future improvements include:

- Persisting selected behaviour across a complete run
- Tracking healing or energy-spending habits
- Tracking repeated use of individual effect categories
- Adding difficulty-dependent memory thresholds
- Displaying visual feedback when an enemy reacts to memory
- Adding bestiary descriptions that explain memory-driven counterplay
- Allowing bosses to forget older behaviour gradually
- Recording several recent turns using a bounded rolling window

These extensions should preserve the same principle: AI receives an immutable summary rather than direct access to the player's deck or full history.

---

## Relevant Files

The feature is implemented across the following areas:

```text
components/enemy/Memory/
    PlayerMemory.java
    EnemyMemoryComponent.java

components/enemy/EnemyAI/
    EnemyAIContext.java
    ArmourScalingAI.java
    EnrageLowHealthAI.java
    BossAI.java

components/enemy/
    EnemyBehaviourComponent.java

components/combat/
    BattleController.java
```

Associated tests should include:

```text
PlayerMemoryTest.java
EnemyMemoryComponentTest.java
EnemyAIContextTest.java
ArmorScalingAITest.java
EnrageLowHealthAITest.java
BossAITest.java
```

---

## Summary

The Enemy Memory System allows selected enemies to respond to how the player has behaved earlier in the same combat.

The system deliberately stores only four aggregate values:

```text
Attack cards played
Skill cards played
Turns without block
Cards played last turn
```

This provides enough information to create adaptive behaviour without exposing the player's complete deck or maintaining an expensive action history.

The central design principle is:

> Memory supplies data; individual AI classes decide whether and how to react to it.

As a result, existing enemies remain stable, memory-aware enemies gain distinct counterplay, and future behaviours can be added without coupling AI directly to the card or battle systems.