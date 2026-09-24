# Enemy Memory Component

## 1. Overview

`EnemyMemoryComponent` is the event-driven tracking component of the Enemy Memory System.

It is attached to the player entity and records the player's combat behaviour for the duration of one combat encounter. All enemies in the encounter read the same memory snapshot, ensuring they observe a consistent record of the player's actions.

The component tracks:

- Total attack cards played
- Total skill cards played
- Number of cards played during the current turn
- Number of cards played during the previous completed turn
- Whether the player gained block during the current turn
- Consecutive completed turns without gaining block

It listens to events exposed by `BattleController`:

- Successful `cardPlayed` events
- Battle phase-change events

It exposes only one gameplay query:

```java
PlayerMemory snapshot()
```

`snapshot()` returns a new immutable `PlayerMemory` value containing the current settled memory state.

---

## 2. Responsibilities

**Responsible for:**

1. Listening for successful card plays
2. Resolving a runtime card instance into its `CardConfig`
3. Classifying the card using `CardConfig.type`
4. Detecting block effects using `CardConfig.effects`
5. Counting cards played during the current player turn
6. Settling counters when the player turn ends
7. Updating the consecutive no-block streak
8. Returning immutable `PlayerMemory` snapshots

**Not responsible for:**

- Executing cards
- Deciding whether a card play succeeds
- Applying card effects
- Modifying player health, block, or armour
- Choosing enemy actions
- Modifying Boss AI weights
- Displaying memory information in the UI
- Persisting memory between combat encounters

---

## 3. File Locations

```text
source/core/src/main/com/csse3200/game/components/enemy/Memory/EnemyMemoryComponent.java
source/core/src/main/com/csse3200/game/components/enemy/Memory/PlayerMemory.java
source/core/src/test/com/csse3200/game/components/enemy/Memory/EnemyMemoryComponentTest.java
```

```java
package com.csse3200.game.components.enemy;
```

---

## 4. Component Lifetime

One `EnemyMemoryComponent` exists per combat encounter, owned by the player entity:

```text
Player Entity
└── EnemyMemoryComponent
    └── PlayerMemory snapshot

Enemy A ──reads──┐
Enemy B ──reads──┼── PlayerMemory snapshot
Enemy C ──reads──┘
```

All enemies read the same component, which prevents each enemy from maintaining a different interpretation of player behaviour. Counters start at zero, and the component is discarded with the player's combat entity when the encounter ends. Memory is combat-local and does not persist into the next encounter.

---

## 5. High-Level Architecture

```mermaid
flowchart LR
    Player["Player"] -->|"plays card"| Controller["BattleController"]

    Controller -->|"cardPlayed(instanceId, targetId)"| MemoryComponent["EnemyMemoryComponent"]
    Controller -->|"phaseChanged(previous, next)"| MemoryComponent

    MemoryComponent -->|"find runtime instance"| BattleDeck["BattleDeck"]
    BattleDeck -->|"CardInstance"| MemoryComponent

    MemoryComponent -->|"getCard(cardId)"| CardService["CardService"]
    CardService -->|"CardConfig"| MemoryComponent

    MemoryComponent -->|"snapshot()"| PlayerMemory["PlayerMemory"]

    PlayerMemory --> EnemyA["Enemy AI A"]
    PlayerMemory --> EnemyB["Enemy AI B"]
    PlayerMemory --> Boss["Boss AI"]
```

---

## 6. Detailed UML Class Diagram

```mermaid
classDiagram
    class Component {
        <<abstract>>
        #Entity entity
        #boolean enabled

        +create()
        +update()
        +dispose()
        +setEntity(Entity entity)
        +getEntity() Entity
    }

    class EnemyMemoryComponent {
        -BattleController battleController
        -CardService cardService
        -BattleDeck battleDeck

        -int attackCardsPlayed
        -int skillCardsPlayed
        -int consecutiveTurnsWithoutBlock
        -int cardsPlayedThisTurn
        -int cardsPlayedLastTurn
        -boolean gainedBlockThisTurn

        +EnemyMemoryComponent(BattleController battleController, CardService cardService, BattleDeck battleDeck)
        +create()
        +snapshot() PlayerMemory

        -onCardPlayed(String instanceId, String targetId)
        -onPhaseChanged(BattlePhase previousPhase, BattlePhase nextPhase)
        -settleTurn()
        -findCardConfig(String instanceId) CardConfig
        -grantsBlock(CardConfig config) boolean
    }

    class PlayerMemory {
        <<record>>
        +int attackCardsPlayed
        +int skillCardsPlayed
        +int consecutiveTurnsWithoutBlock
        +int cardsPlayedLastTurn

        +PlayerMemory(int attackCardsPlayed, int skillCardsPlayed, int consecutiveTurnsWithoutBlock, int cardsPlayedLastTurn)
        +favoursAttack() boolean
        +isUndefended() boolean
        +empty() PlayerMemory
    }

    class BattleController {
        -EventHandler eventHandler
        -BattlePhase currentPhase

        +addCardPlayedListener(EventListener2 listener)
        +addPhaseChangeListener(EventListener2 listener)
        +getCurrentPhase() BattlePhase
    }

    class BattleDeck {
        -List~CardInstance~ drawPile
        -List~CardInstance~ hand
        -List~CardInstance~ discardPile

        +getAllInstances() List~CardInstance~
        +getHandInstances() List~CardInstance~
        +getDiscardPileInstances() List~CardInstance~
    }

    class CardService {
        <<interface>>
        +getCard(String cardId) Optional~CardConfig~
        +getAllCards() List~CardConfig~
    }

    class CardInstance {
        <<record>>
        +String instanceId
        +String cardId
        +int upgradeLevel

        +instanceId() String
        +cardId() String
        +upgradeLevel() int
        +isUpgraded() boolean
    }

    class CardConfig {
        +String id
        +String name
        +CardType type
        +EffectConfig[] effects
    }

    class EffectConfig {
        +EffectType type
        +int value
        +int duration
    }

    class BattlePhase {
        <<enumeration>>
        SETUP
        REVEAL_INTENTS
        PLAYER_START
        PLAYER_TURN
        CARD_RESOLVING
        PLAYER_END
        ENEMY_TURN
        ENEMY_ATTACK
        ENEMY_DEFEND
        ENEMY_OTHER
        ENEMY_RESOLVED
        VICTORY
        DEFEAT
    }

    Component <|-- EnemyMemoryComponent
    EnemyMemoryComponent --> BattleController : subscribes to
    EnemyMemoryComponent --> BattleDeck : resolves instance
    EnemyMemoryComponent --> CardService : retrieves definition
    EnemyMemoryComponent --> PlayerMemory : creates snapshot
    EnemyMemoryComponent --> BattlePhase : observes
    BattleDeck o-- CardInstance : contains
    CardService --> CardConfig : provides
    CardConfig o-- EffectConfig : contains
```

---

## 7. Constructor Dependencies

```java
public EnemyMemoryComponent(
    BattleController battleController,
    CardService cardService,
    BattleDeck battleDeck)
```

| Dependency | Purpose |
|---|---|
| `BattleController` | Provides successful card-play and phase-change events |
| `CardService` | Retrieves `CardConfig` using a card-definition ID |
| `BattleDeck` | Resolves a runtime instance ID into a `CardInstance` |

All three dependencies are validated with `Objects.requireNonNull`, so the component fails immediately during construction rather than silently operating without access to card or battle information.

---

## 8. Internal State

```java
private int attackCardsPlayed;
private int skillCardsPlayed;
private int consecutiveTurnsWithoutBlock;
private int cardsPlayedThisTurn;
private int cardsPlayedLastTurn;
private boolean gainedBlockThisTurn;
```

| Category | Fields | Behaviour |
|---|---|---|
| Cumulative | `attackCardsPlayed`, `skillCardsPlayed` | Accumulate across the combat; feed `favoursAttack()` |
| Per-turn | `cardsPlayedThisTurn`, `gainedBlockThisTurn` | Describe the active turn; reset after settlement |
| Settled | `cardsPlayedLastTurn`, `consecutiveTurnsWithoutBlock` | Describe completed turns; included in `PlayerMemory` |

---

## 9. Event Subscription

The component subscribes during `create()`:

```java
@Override
public void create() {
  super.create();

  battleController.addCardPlayedListener(this::onCardPlayed);
  battleController.addPhaseChangeListener(this::onPhaseChanged);
}
```

```mermaid
sequenceDiagram
    participant Entity as Player Entity
    participant Memory as EnemyMemoryComponent
    participant Controller as BattleController

    Entity->>Memory: create()
    Memory->>Controller: addCardPlayedListener(onCardPlayed)
    Memory->>Controller: addPhaseChangeListener(onPhaseChanged)
    Controller-->>Memory: Listener registration complete
```

The component does not poll `BattleController` during `update()`. It reacts only when the relevant events fire.

---

## 10. Successful Card-Play Event

`BattleController` triggers `cardPlayed` only after a successful card play. The event provides `instanceId` and `targetId`. `targetId` is not needed for behaviour classification and is intentionally ignored.

The event provides the ID of one physical card copy (`instanceId`), not the shared card-definition ID (`cardId`). The component therefore performs a two-stage lookup:

```text
instanceId
    ↓
BattleDeck
    ↓
CardInstance
    ↓
cardId
    ↓
CardService
    ↓
CardConfig
```

---

## 11. Card Resolution Sequence

```mermaid
sequenceDiagram
    actor Player
    participant Controller as BattleController
    participant Memory as EnemyMemoryComponent
    participant Deck as BattleDeck
    participant Instance as CardInstance
    participant Cards as CardService
    participant Config as CardConfig

    Player->>Controller: Submit card play
    Controller->>Controller: Validate and resolve card

    alt Card play fails
        Controller-->>Player: Reject card play
        Note over Controller,Memory: No cardPlayed event is emitted
    else Card play succeeds
        Controller->>Controller: Apply effects and discard card
        Controller->>Memory: onCardPlayed(instanceId, targetId)

        Memory->>Deck: getAllInstances()
        Deck-->>Memory: List of CardInstance

        Memory->>Instance: Match instanceId
        Instance-->>Memory: cardId

        Memory->>Cards: getCard(cardId)
        Cards-->>Memory: CardConfig

        Memory->>Config: Read type and effects
        Memory->>Memory: Update counters
    end
```

---

## 12. Finding the Card Configuration

The card has already been moved out of the hand before `cardPlayed` is emitted, so the component cannot search only the current hand. It uses `battleDeck.getAllInstances()`, which searches the draw pile, hand, and discard pile.

```java
private CardConfig findCardConfig(String instanceId) {
  if (instanceId == null || instanceId.isBlank()) {
    return null;
  }

  for (CardInstance instance : battleDeck.getAllInstances()) {
    if (instance.instanceId().equals(instanceId)) {
      return cardService
          .getCard(instance.cardId())
          .orElse(null);
    }
  }

  return null;
}
```

Unknown or invalid event data is ignored safely. It does not corrupt existing memory and does not terminate the battle.

---

## 13. Card Classification

After retrieving `CardConfig`, the component increments the current-turn count:

```java
cardsPlayedThisTurn++;
```

It then checks `CardConfig.type`:

```java
if (config.type == CardType.ATTACK) {
  attackCardsPlayed++;
} else if (config.type == CardType.SKILL) {
  skillCardsPlayed++;
}
```

| `CardType` | `cardsPlayedThisTurn` | `attackCardsPlayed` | `skillCardsPlayed` |
|---|---:|---:|---:|
| `ATTACK` | +1 | +1 | No change |
| `SKILL` | +1 | No change | +1 |
| `POWER` | +1 | No change | No change |
| `STATUS` | +1 | No change | No change |
| `CURSE` | +1 | No change | No change |

All successfully played cards contribute to the per-turn total. Only attack and skill cards contribute to the two preference counters.

---

## 14. Block Detection

A card counts as granting block when it contains an effect satisfying `effect.type == EffectType.BLOCK && effect.value > 0`.

```java
private boolean grantsBlock(CardConfig config) {
  if (config.effects == null) {
    return false;
  }

  for (EffectConfig effect : config.effects) {
    if (effect != null
        && effect.type == EffectType.BLOCK
        && effect.value > 0) {
      return true;
    }
  }

  return false;
}
```

When such an effect is found, `gainedBlockThisTurn` is set to `true`.

### Block Detection Flow

```mermaid
flowchart TD
    A["Read CardConfig.effects"] --> B{"effects is null?"}
    B -- "Yes" --> C["Return false"]
    B -- "No" --> D["Inspect next EffectConfig"]
    D --> E{"Effect is non-null?"}
    E -- "No" --> F{"More effects?"}
    E -- "Yes" --> G{"type == BLOCK and value > 0?"}
    G -- "Yes" --> H["Return true"]
    G -- "No" --> F
    F -- "Yes" --> D
    F -- "No" --> C
```

### Example: Skill Card with Block

```json
{
  "id": "basic_defend",
  "type": "SKILL",
  "effects": [
    { "type": "BLOCK", "value": 6, "duration": 0 }
  ]
}
```

Result:

```text
cardsPlayedThisTurn += 1
skillCardsPlayed += 1
gainedBlockThisTurn = true
```

### Example: Attack Card with Block

```json
{
  "id": "counter_strike",
  "type": "ATTACK",
  "effects": [
    { "type": "DAMAGE", "value": 5, "duration": 0 },
    { "type": "BLOCK", "value": 3, "duration": 0 }
  ]
}
```

Result:

```text
cardsPlayedThisTurn += 1
attackCardsPlayed += 1
gainedBlockThisTurn = true
```

Block detection is based on the played card's configuration, not on observing changes to `CombatStatsComponent`.

---

## 15. Complete Card Classification Flow

```mermaid
flowchart TD
    A["cardPlayed(instanceId, targetId)"] --> B["Find CardInstance in BattleDeck"]
    B --> C{"Instance found?"}
    C -- "No" --> D["Ignore event"]
    C -- "Yes" --> E["Read cardId"]
    E --> F["CardService.getCard(cardId)"]
    F --> G{"CardConfig found?"}
    G -- "No" --> D
    G -- "Yes" --> H["cardsPlayedThisTurn++"]
    H --> I{"CardConfig.type"}
    I -- "ATTACK" --> J["attackCardsPlayed++"]
    I -- "SKILL" --> K["skillCardsPlayed++"]
    I -- "Other" --> L["No category counter change"]
    J --> M["Inspect CardConfig.effects"]
    K --> M
    L --> M
    M --> N{"Contains positive BLOCK effect?"}
    N -- "Yes" --> O["gainedBlockThisTurn = true"]
    N -- "No" --> P["Leave block flag unchanged"]
```

---

## 16. Battle Phase Tracking

`BattleController` exposes phase changes with `previousPhase` and `nextPhase`. The component settles the current turn when the battle leaves the real player input phase.

The battle state machine temporarily leaves `PLAYER_TURN` whenever a card is resolved:

```text
PLAYER_TURN
    ↓
CARD_RESOLVING
    ↓
PLAYER_TURN
```

This transition is not the end of the player's turn, so the component excludes transitions into `CARD_RESOLVING`:

```java
private void onPhaseChanged(
    BattlePhase previousPhase,
    BattlePhase nextPhase) {

  boolean leavingPlayerTurn =
      previousPhase == BattlePhase.PLAYER_TURN
          && nextPhase != BattlePhase.PLAYER_TURN
          && nextPhase != BattlePhase.CARD_RESOLVING;

  if (leavingPlayerTurn) {
    settleTurn();
  }
}
```

---

## 17. Relevant Battle Phase UML

```mermaid
stateDiagram-v2
    [*] --> PLAYER_START
    PLAYER_START --> PLAYER_TURN

    PLAYER_TURN --> CARD_RESOLVING: Successful card request
    CARD_RESOLVING --> PLAYER_TURN: Card resolved

    PLAYER_TURN --> PLAYER_END: End-turn request
    PLAYER_END --> ENEMY_TURN: Player cleanup complete

    PLAYER_TURN --> VICTORY: Enemies defeated
    PLAYER_TURN --> DEFEAT: Player defeated

    note right of CARD_RESOLVING
        Temporary transition.
        EnemyMemoryComponent must not
        settle the player turn here.
    end note

    note right of PLAYER_END
        Transition from PLAYER_TURN
        to PLAYER_END settles memory.
    end note
```

---

## 18. Turn Settlement

When the player turn genuinely ends, `settleTurn()` performs three operations.

### 18.1 Carry the Card Count Forward

```java
cardsPlayedLastTurn = cardsPlayedThisTurn;
```

The completed turn's card count becomes visible through the next snapshot.

### 18.2 Update the No-Block Streak

```java
if (gainedBlockThisTurn) {
  consecutiveTurnsWithoutBlock = 0;
} else {
  consecutiveTurnsWithoutBlock++;
}
```

### 18.3 Reset Per-Turn State

```java
cardsPlayedThisTurn = 0;
gainedBlockThisTurn = false;
```

Full implementation:

```java
private void settleTurn() {
  cardsPlayedLastTurn = cardsPlayedThisTurn;

  if (gainedBlockThisTurn) {
    consecutiveTurnsWithoutBlock = 0;
  } else {
    consecutiveTurnsWithoutBlock++;
  }

  cardsPlayedThisTurn = 0;
  gainedBlockThisTurn = false;
}
```

---

## 19. Turn Settlement Flow

```mermaid
flowchart TD
    A["Player turn ends"] --> B["cardsPlayedLastTurn = cardsPlayedThisTurn"]
    B --> C{"gainedBlockThisTurn?"}
    C -- "Yes" --> D["consecutiveTurnsWithoutBlock = 0"]
    C -- "No" --> E["consecutiveTurnsWithoutBlock++"]
    D --> F["cardsPlayedThisTurn = 0"]
    E --> F
    F --> G["gainedBlockThisTurn = false"]
    G --> H["Turn memory settled"]
```

---

## 20. Per-Turn State Diagram

```mermaid
stateDiagram-v2
    [*] --> WaitingForPlayerTurn

    WaitingForPlayerTurn --> TrackingTurn: Enter PLAYER_TURN

    TrackingTurn --> TrackingTurn: Successful cardPlayed
    TrackingTurn --> ResolvingCard: Enter CARD_RESOLVING
    ResolvingCard --> TrackingTurn: Return to PLAYER_TURN

    TrackingTurn --> SettlingTurn: Leave PLAYER_TURN
    SettlingTurn --> WaitingForPlayerTurn: Counters reset

    state TrackingTurn {
        [*] --> CountingCards
        CountingCards --> CountingCards: attack card / attackCardsPlayed++
        CountingCards --> CountingCards: skill card / skillCardsPlayed++
        CountingCards --> CountingCards: block effect / gainedBlockThisTurn = true
    }

    state SettlingTurn {
        [*] --> CopyCardCount
        CopyCardCount --> UpdateBlockStreak
        UpdateBlockStreak --> ResetPerTurnState
        ResetPerTurnState --> [*]
    }
```

---

## 21. Immutable Snapshot

```java
public PlayerMemory snapshot() {
  return new PlayerMemory(
      attackCardsPlayed,
      skillCardsPlayed,
      consecutiveTurnsWithoutBlock,
      cardsPlayedLastTurn);
}
```

A new immutable value is created on every call. The caller cannot mutate the component's internal counters through the returned object.

```mermaid
sequenceDiagram
    participant Enemy as Enemy AI
    participant Player as Player Entity
    participant Component as EnemyMemoryComponent
    participant Snapshot as PlayerMemory

    Enemy->>Player: getComponent(EnemyMemoryComponent.class)
    Player-->>Enemy: EnemyMemoryComponent

    Enemy->>Component: snapshot()
    Component->>Snapshot: new PlayerMemory(current counters)
    Snapshot-->>Component: Immutable value
    Component-->>Enemy: PlayerMemory

    Enemy->>Snapshot: favoursAttack()
    Snapshot-->>Enemy: true or false

    Enemy->>Snapshot: isUndefended()
    Snapshot-->>Enemy: true or false
```

`cardsPlayedThisTurn` is deliberately excluded from `PlayerMemory`. The active turn is incomplete and may still change; exposing only `cardsPlayedLastTurn` ensures enemy AI reads settled data from a completed turn.

---

## 22. Example Combat

### Initial State

```text
attackCardsPlayed = 0
skillCardsPlayed = 0
consecutiveTurnsWithoutBlock = 0
cardsPlayedThisTurn = 0
cardsPlayedLastTurn = 0
gainedBlockThisTurn = false
```

Snapshot: `new PlayerMemory(0, 0, 0, 0)`.

### Player Turn One

Cards played: attack, attack, skill without block.

During the turn:

```text
attackCardsPlayed = 2
skillCardsPlayed = 1
cardsPlayedThisTurn = 3
gainedBlockThisTurn = false
```

After settlement:

```text
attackCardsPlayed = 2
skillCardsPlayed = 1
consecutiveTurnsWithoutBlock = 1
cardsPlayedLastTurn = 3
cardsPlayedThisTurn = 0
gainedBlockThisTurn = false
```

Snapshot: `new PlayerMemory(2, 1, 1, 3)`.

### Player Turn Two

Cards played: attack, skill with block.

During the turn:

```text
attackCardsPlayed = 3
skillCardsPlayed = 2
cardsPlayedThisTurn = 2
gainedBlockThisTurn = true
```

After settlement:

```text
attackCardsPlayed = 3
skillCardsPlayed = 2
consecutiveTurnsWithoutBlock = 0
cardsPlayedLastTurn = 2
cardsPlayedThisTurn = 0
gainedBlockThisTurn = false
```

Snapshot: `new PlayerMemory(3, 2, 0, 2)`.

### Player Turns Three to Five

If the player completes three consecutive turns without a positive Block effect:

```text
consecutiveTurnsWithoutBlock = 3
snapshot().isUndefended(); // true
```

---

## 23. Complete Runtime Sequence

```mermaid
sequenceDiagram
    actor Player
    participant Controller as BattleController
    participant Memory as EnemyMemoryComponent
    participant Deck as BattleDeck
    participant Cards as CardService
    participant Snapshot as PlayerMemory
    participant Enemy as Enemy AI

    Player->>Controller: Play first card
    Controller->>Controller: Resolve successfully
    Controller->>Memory: cardPlayed(instance1, target)

    Memory->>Deck: getAllInstances()
    Deck-->>Memory: CardInstance list
    Memory->>Cards: getCard(cardId)
    Cards-->>Memory: CardConfig
    Memory->>Memory: Classify type and effects

    Controller->>Memory: phaseChanged(PLAYER_TURN, CARD_RESOLVING)
    Note over Memory: Do not settle

    Controller->>Memory: phaseChanged(CARD_RESOLVING, PLAYER_TURN)
    Note over Memory: Continue same turn

    Player->>Controller: Play second card
    Controller->>Memory: cardPlayed(instance2, target)
    Memory->>Memory: Update counters

    Player->>Controller: End turn
    Controller->>Memory: phaseChanged(PLAYER_TURN, PLAYER_END)

    Memory->>Memory: cardsPlayedLastTurn = cardsPlayedThisTurn
    Memory->>Memory: Update no-block streak
    Memory->>Memory: Reset per-turn state

    Enemy->>Memory: snapshot()
    Memory->>Snapshot: new PlayerMemory(...)
    Snapshot-->>Enemy: Immutable memory

    Enemy->>Snapshot: Read behaviour checks
    Snapshot-->>Enemy: Derived results
```

---

## 24. Public API

The component intentionally exposes only one gameplay method:

```java
PlayerMemory snapshot()
```

It does not expose `getAttackCardsPlayed()`, `getSkillCardsPlayed()`, `getCardsPlayedThisTurn()`, `getCardsPlayedLastTurn()`, `getConsecutiveTurnsWithoutBlock()`, `setMemory(...)`, or `resetMemory(...)`.

Keeping counters private ensures that only battle events update memory, enemies cannot modify shared memory, other systems receive an immutable value, counter invariants remain controlled by one component, and tests can verify behaviour through the public snapshot.

---

## 25. Error Handling

| Case | Behaviour |
|---|---|
| Unknown instance ID | Event ignored; memory unchanged |
| Unknown card definition | Event ignored |
| Null or blank instance ID | Event ignored safely |
| Null effects array | Card treated as not granting block |
| Null effect entry | Null effect skipped |
| Non-positive block | Does not count as gaining block |
| Failed card play | No `cardPlayed` event; memory unchanged |

---

## 26. Testing Requirements

`EnemyMemoryComponentTest` should cover the following.

**Construction** — Rejects null `BattleController`, `CardService`, `BattleDeck`.

**Initial state** — Initial snapshot equals `PlayerMemory.empty()`; all counters begin at zero.

**Card classification** — Successful attack card increments `attackCardsPlayed`; successful skill card increments `skillCardsPlayed`; every successful card increments the current-turn count; power, status, and curse cards do not increment attack or skill counters; unknown instances and definitions are ignored.

**Block detection** — A positive `BLOCK` effect marks the turn as defended; cards without `BLOCK`, zero-value `BLOCK`, and negative-value `BLOCK` do not; a block effect among multiple effects is detected; a null effects array and a null effect entry do not fail.

**Phase handling** — `PLAYER_TURN → CARD_RESOLVING` does not settle; `CARD_RESOLVING → PLAYER_TURN` does not settle; `PLAYER_TURN → PLAYER_END` settles; unrelated phase changes do not settle.

**Turn settlement** — Current card count becomes `cardsPlayedLastTurn` and then resets; a turn without block increments the streak; a turn with block resets it; multiple no-block turns accumulate; a later defended turn resets an existing streak.

**Snapshot isolation** — `snapshot()` returns correct values; previously returned snapshots do not change; calling `snapshot()` does not expose mutable internal state.

```mermaid
flowchart TD
    A["Create player entity"] --> B["Attach EnemyMemoryComponent"]
    B --> C["Create entity"]
    C --> D["Listeners registered"]
    D --> E["Trigger successful card event"]
    E --> F["Trigger phase transition"]
    F --> G["Call snapshot()"]
    G --> H["Assert immutable PlayerMemory values"]
    H --> I{"Test category"}
    I --> J["Attack/skill classification"]
    I --> K["Block detection"]
    I --> L["Turn settlement"]
    I --> M["No-block streak"]
    I --> N["Invalid event handling"]
    I --> O["Snapshot isolation"]
```

---

## 27. Integration Considerations

The current `BattleScreen` creates the player entity before it constructs `CardService`, `BattleDeck`, and `BattleController`. `Entity.addComponent()` does not support adding a component after the entity has already been created and registered.

Production integration must therefore ensure one of:

1. `EnemyMemoryComponent` is attached before the player entity is created
2. The component is attached early and its combat dependencies are connected before the battle starts
3. Battle construction is reordered so the required dependencies exist before player registration

Calling `player.addComponent(memoryComponent)` after the player has already been created will be ignored by the current `Entity` implementation. This construction-order issue is separate from the internal memory logic.

---

## 28. Current Limitations

The current design:

- Tracks configured block effects rather than observing actual block changes
- Uses `CardConfig.effects` as the source of block classification
- Does not expose the current-turn card count
- Does not distinguish attack or skill subtypes
- Does not persist memory between battles
- Does not apply memory decay
- Does not maintain separate memory per enemy
- Does not yet inject snapshots into `EnemyAIContext`
- Does not modify Boss AI weights directly
- Does not unsubscribe listeners during disposal, because `BattleController` does not expose matching listener-removal methods

---

## 29. Future Integration With Enemy AI

The shared memory can be added to `EnemyAIContext`:

```java
public class EnemyAIContext {
  private final PlayerMemory playerMemory;

  public PlayerMemory getPlayerMemory() {
    return playerMemory;
  }
}
```

Enemy AI can then read it without directly accessing the player entity:

```java
PlayerMemory memory = context.getPlayerMemory();

if (memory.favoursAttack()) {
  increaseDefencePreference();
}

if (memory.isUndefended()) {
  increaseAttackPreference();
}
```

```mermaid
classDiagram
    class PlayerEntity {
        +getComponent(Class type)
    }

    class EnemyMemoryComponent {
        +snapshot() PlayerMemory
    }

    class PlayerMemory {
        <<record>>
        +favoursAttack() boolean
        +isUndefended() boolean
        +cardsPlayedLastTurn() int
    }

    class EnemyBehaviourComponent {
        -buildContext() EnemyAIContext
        +rollIntent() EnemyIntent
    }

    class EnemyAIContext {
        -PlayerMemory playerMemory
        +getPlayerMemory() PlayerMemory
    }

    class EnemyAI {
        <<interface>>
        +decide(EnemyAIContext context) EnemyIntent
    }

    class BossAI {
        +decide(EnemyAIContext context) EnemyIntent
    }

    PlayerEntity o-- EnemyMemoryComponent
    EnemyMemoryComponent --> PlayerMemory : snapshot
    EnemyBehaviourComponent --> EnemyMemoryComponent : reads
    EnemyBehaviourComponent --> EnemyAIContext : constructs
    EnemyAIContext o-- PlayerMemory : contains
    EnemyAI <|.. BossAI
    BossAI --> EnemyAIContext : evaluates
```

---

## 30. Design Rationale

**Why attach it to the player?** The information belongs to the player's combat behaviour rather than any individual enemy. A shared player-owned component provides one source of truth, consistent observations for all enemies, no duplicated event processing, and clear combat lifetime ownership.

**Why one instance per combat?** The behaviour checks describe the player's strategy during the active encounter. Starting a new combat with empty memory ensures that behaviour from a previous group does not influence a new encounter.

**Why listen only to successful card plays?** Attempted but rejected card plays did not affect game state and should not influence enemy decisions. Examples include insufficient energy, invalid target, missing card instance, and invalid card configuration.

**Why use `CardConfig`?** It provides the card's semantic category and configured effects without requiring the component to inspect UI objects, artwork, or presentation data.

**Why return a new snapshot?** Returning a new immutable record prevents callers from observing partially updated internal state or modifying the shared counters.

**Why ignore `CARD_RESOLVING`?** It is part of playing a card, not the end of the player's turn. Settling during this transition would incorrectly treat every card as a separate turn.

---

## 31. Summary

`EnemyMemoryComponent` is the mutable, event-driven part of the Enemy Memory System.

```text
Listen to successful card plays
        ↓
Resolve CardInstance into CardConfig
        ↓
Classify card type and block effects
        ↓
Track cumulative and per-turn behaviour
        ↓
Observe the end of the player turn
        ↓
Settle card count and no-block streak
        ↓
Return an immutable PlayerMemory snapshot
```

The final relationship:

```text
EnemyMemoryComponent  = mutable event tracking
PlayerMemory          = immutable decision snapshot
EnemyAIContext        = data delivery
EnemyAI / BossAI      = decision-making
```

This separation allows the enemy system to remember player behaviour while keeping card execution, memory tracking, and AI decisions independently testable.