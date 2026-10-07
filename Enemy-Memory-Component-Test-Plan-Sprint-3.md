<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>Enemy Memory Component Test Plan Sprint 3</span></h1><p><strong><span>Scope:</span></strong><span> Per-combat player-behaviour storage and immutable </span><code><span>PlayerMemory</span></code><span> snapshots</span></p><p><strong><span>Implementation and tests:</span></strong><span> </span><a href="https://github.com/UQcsse3200/2026-studio-3/commit/e9d65e7e149c4f1578ecc8dea25fd0bd0d19d4f3"><span>memory-system refactor commit </span></a><code><a href="https://github.com/UQcsse3200/2026-studio-3/commit/e9d65e7e149c4f1578ecc8dea25fd0bd0d19d4f3"><span>e9d65e7e</span></a></code></p><p><strong><span>Package correction:</span></strong><span> </span><a href="https://github.com/UQcsse3200/2026-studio-3/commit/d2840e2c7df9a697697f0e4861b6e6041fce909b"><span>commit </span></a><code><a href="https://github.com/UQcsse3200/2026-studio-3/commit/d2840e2c7df9a697697f0e4861b6e6041fce909b"><span>d2840e2c</span></a></code></p><p><strong><span>Integration:</span></strong><span> </span><a href="https://github.com/UQcsse3200/2026-studio-3/pull/337"><span>PR #337</span></a></p><h2><span>Purpose</span></h2><p><code><span>EnemyMemoryComponent</span></code><span> is the central per-combat storage component of the Enemy Memory System.</span></p><p><code><span>PlayerTrackerComponent</span></code><span> observes successful player actions and calls:</span></p><pre><code><span>recordCardPlayed(
    CardType cardType,
    boolean gainedBlock);</span></code></pre><p><span>When the player turn ends, the tracker calls:</span></p><pre><code><span>settlePlayerTurn();</span></code></pre><p><span>Enemy behaviour reads memory through:</span></p><pre><code><span>PlayerMemory snapshot();</span></code></pre><p><span>The component stores:</span></p><ul><li><p><span>Total attack cards played during the combat;</span></p></li><li><p><span>Total skill cards played during the combat;</span></p></li><li><p><span>Number of cards played during the current turn;</span></p></li><li><p><span>Number of cards played during the previous completed turn;</span></p></li><li><p><span>Whether the player gained Block during the current turn;</span></p></li><li><p><span>Consecutive completed turns without gaining positive Block.</span></p></li></ul><p><span>This test plan covers memory storage and settlement behaviour. Event listening, card-instance resolution and Block-effect detection belong to </span><code><span>PlayerTrackerComponentTest</span></code><span>.</span></p><h2><span>Automated test coverage</span></h2><p><code><span>EnemyMemoryComponentTest</span></code><span> currently contains </span><strong><span>12 JUnit tests</span></strong><span>.</span></p>
Test class | Tests | What they check
-- | -- | --
EnemyMemoryComponentTest | 12 | Initial state, null rejection, card classification, turn settlement, previous-turn counts, no-Block streaks, lifetime totals and immutable snapshot independence.

<h2><span>State-transition coverage</span></h2><pre><code><span>recordCardPlayed()
      |
      +-- every card --&gt; cardsPlayedThisTurn + 1
      |
      +-- ATTACK --&gt; attackCardsPlayed + 1
      |
      +-- SKILL --&gt; skillCardsPlayed + 1
      |
      +-- gainedBlock = true --&gt; gainedBlockThisTurn = true

settlePlayerTurn()
      |
      +-- cardsPlayedLastTurn = cardsPlayedThisTurn
      |
      +-- gained Block --&gt; no-Block streak = 0
      |
      +-- no Block --&gt; no-Block streak + 1
      |
      +-- cardsPlayedThisTurn = 0
      |
      +-- gainedBlockThisTurn = false</span></code></pre><p><span>The tests exercise both settlement branches:</span></p><ul><li><p><span>Turn contained positive Block;</span></p></li><li><p><span>Turn contained no positive Block.</span></p></li></ul><h2><span>Snapshot coverage</span></h2><p><span>The snapshot method creates:</span></p><pre><code><span>new PlayerMemory(
    attackCardsPlayed,
    skillCardsPlayed,
    consecutiveTurnsWithoutBlock,
    cardsPlayedLastTurn);</span></code></pre><p><code><span>shouldReturnIndependentSnapshots()</span></code><span> checks that:</span></p><ol start="1"><li><p><span>A snapshot is created before recording a card;</span></p></li><li><p><span>The component is then modified;</span></p></li><li><p><span>A second snapshot contains the new data;</span></p></li><li><p><span>The first snapshot remains unchanged;</span></p></li><li><p><span>The two snapshots are different instances.</span></p></li></ol><p><span>This verifies that enemy AI receives a point-in-time value rather than direct access to mutable counters.</span></p><h2><span>How to run the tests</span></h2><p><span>Use </span><strong><span>JDK 21</span></strong><span> and run commands from the repository's </span><code><span>source</span></code><span> directory.</span></p><p><span>On Windows PowerShell:</span></p><pre><code><span>.\gradlew.bat :core:test --tests "com.csse3200.game.components.enemy.Memory.EnemyMemoryComponentTest"
.\gradlew.bat test
.\gradlew.bat spotlessCheck
.\gradlew.bat :core:jacocoTestReport</span></code></pre><p><span>On macOS/Linux:</span></p><pre><code><span>./gradlew :core:test --tests "com.csse3200.game.components.enemy.Memory.EnemyMemoryComponentTest"
./gradlew test
./gradlew spotlessCheck
./gradlew :core:jacocoTestReport</span></code></pre><p><span>The JaCoCo HTML report is generated at:</span></p><pre><code><span>source/core/build/reports/jacoco/test/html/index.html</span></code></pre><p><span>The Team 1 test policy targets at least </span><strong><span>90% instruction coverage</span></strong><span> and </span><strong><span>80% branch coverage</span></strong><span>. Coverage should be checked for both </span><code><span>EnemyMemoryComponent</span></code><span> and its integration boundary, </span><code><span>PlayerTrackerComponent</span></code><span>.</span></p><h2><span>Recorded results and limits</span></h2><p><span>The direct component suite contains 12 focused tests. This page does not attach a new Gradle or JaCoCo result for the latest </span><code><span>Feature-1</span></code><span> head, so results should be regenerated after updating the branch.</span></p><p><span>These tests verify storage behaviour through the public component API. They do not directly test:</span></p><ul><li><p><span>Registration of battle-event listeners;</span></p></li><li><p><span>Runtime card-instance resolution;</span></p></li><li><p><span>Detection of </span><code><span>BLOCK</span></code><span> inside </span><code><span>CardConfig</span></code><span>;</span></p></li><li><p><span>Rejection of failed card-play attempts;</span></p></li><li><p><span>Battle phase transitions;</span></p></li><li><p><span>Injection of memory into </span><code><span>EnemyAIContext</span></code><span>;</span></p></li><li><p><span>AI reactions to the returned memory;</span></p></li><li><p><span>Persistence between battles;</span></p></li><li><p><span>Achievement aggregation;</span></p></li><li><p><span>Map-derived memory.</span></p></li></ul><p><span>Those responsibilities are covered by other components or are outside the current feature scope.</span></p><p><code><span>PlayerTrackerComponentTest</span></code><span> provides adjacent coverage for event translation, card classification and real-turn settlement. </span><code><span>EnemyAIContextTest</span></code><span> and individual AI tests provide downstream coverage for memory consumption.</span></p><p><span>Useful follow-up regression tests are:</span></p><ul><li><p><span>A dedicated empty-turn settlement test that checks both previous-turn count and no-Block streak together;</span></p></li><li><p><span>Large counter values near integer limits, if overflow protection becomes a project requirement;</span></p></li><li><p><span>Full integration from a successful </span><code><span>BattleController</span></code><span> card event to an AI decision.</span></p></li></ul></body></html><!--EndFragment-->
</body>
</html># Enemy Memory Component Test Plan Sprint 3

**Scope:** Per-combat player-behaviour storage and immutable `PlayerMemory` snapshots

**Implementation and tests:** [[memory-system refactor commit ](https://github.com/UQcsse3200/2026-studio-3/commit/e9d65e7e149c4f1578ecc8dea25fd0bd0d19d4f3)`[e9d65e7e](https://github.com/UQcsse3200/2026-studio-3/commit/e9d65e7e149c4f1578ecc8dea25fd0bd0d19d4f3)`](https://github.com/UQcsse3200/2026-studio-3/commit/e9d65e7e149c4f1578ecc8dea25fd0bd0d19d4f3)

**Package correction:** [[commit ](https://github.com/UQcsse3200/2026-studio-3/commit/d2840e2c7df9a697697f0e4861b6e6041fce909b)`[d2840e2c](https://github.com/UQcsse3200/2026-studio-3/commit/d2840e2c7df9a697697f0e4861b6e6041fce909b)`](https://github.com/UQcsse3200/2026-studio-3/commit/d2840e2c7df9a697697f0e4861b6e6041fce909b)

**Integration:** [[PR #337](https://github.com/UQcsse3200/2026-studio-3/pull/337)](https://github.com/UQcsse3200/2026-studio-3/pull/337)

## Purpose

`EnemyMemoryComponent` is the central per-combat storage component of the Enemy Memory System.

`PlayerTrackerComponent` observes successful player actions and calls:

```java
recordCardPlayed(
    CardType cardType,
    boolean gainedBlock);
```

When the player turn ends, the tracker calls:

```java
settlePlayerTurn();
```

Enemy behaviour reads memory through:

```java
PlayerMemory snapshot();
```

The component stores:

- Total attack cards played during the combat;
- Total skill cards played during the combat;
- Number of cards played during the current turn;
- Number of cards played during the previous completed turn;
- Whether the player gained Block during the current turn;
- Consecutive completed turns without gaining positive Block.

This test plan covers memory storage and settlement behaviour. Event listening, card-instance resolution and Block-effect detection belong to `PlayerTrackerComponentTest`.

## Automated test coverage

`[EnemyMemoryComponentTest](https://github.com/UQcsse3200/2026-studio-3/blob/d2840e2c7df9a697697f0e4861b6e6041fce909b/source/core/src/test/com/csse3200/game/components/enemy/Memory/EnemyMemoryComponentTest.java)` currently contains **12 JUnit tests**.

| Test class | Tests | What they check |
| --- | ---: | --- |
| [`EnemyMemoryComponentTest`](https://github.com/UQcsse3200/2026-studio-3/blob/d2840e2c7df9a697697f0e4861b6e6041fce909b/source/core/src/test/com/csse3200/game/components/enemy/Memory/EnemyMemoryComponentTest.java) | 12 | Initial state, null rejection, card classification, turn settlement, previous-turn counts, no-Block streaks, lifetime totals and immutable snapshot independence. |

The tests use a real `EnemyMemoryComponent` and do not require mocks. Inputs are provided directly through the component's public API.

## Test groups

| Group | Tests | Coverage |
| --- | ---: | --- |
| Initial state and validation | 2 | Empty memory and null `CardType` rejection |
| Card counting | 3 | Attack/skill totals, other card types and hidden current-turn count |
| Turn settlement | 2 | Previous-turn count and replacement on later turns |
| Block-streak behaviour | 4 | Streak growth, reset, whole-turn Block memory and per-turn flag reset |
| Snapshot and lifetime behaviour | 2 | Totals across turns and independent immutable snapshots |

Some tests cover more than one group, so the grouped count is not intended to be summed as a separate test total.

## Acceptance-criteria traceability

| # | Required behaviour | Automated evidence | Result or gap |
| ---: | --- | --- | --- |
| 1 | A new component begins with empty player memory. | `shouldStartWithEmptyMemory()` compares the first snapshot with `PlayerMemory.empty()`. | Covered. |
| 2 | A null card type is rejected. | `shouldRejectNullCardType()` | Covered. |
| 3 | Attack and skill cards update their respective lifetime counters. | `shouldCountAttackAndSkillCards()` records two attacks and one skill. | Covered. |
| 4 | Other valid card types count toward the current turn without changing attack or skill totals. | `shouldCountOtherTypesAsCardsPlayedDuringTurn()` records `POWER`, `STATUS` and `CURSE`. | Covered. |
| 5 | The current-turn card count is not exposed as `cardsPlayedLastTurn` before settlement. | `shouldNotExposeCurrentTurnCountBeforeSettlement()` | Covered. |
| 6 | Settling a turn copies the current count into `cardsPlayedLastTurn`. | `shouldNotExposeCurrentTurnCountBeforeSettlement()` checks the value before and after settlement. | Covered. |
| 7 | A later settlement replaces, rather than accumulates, the previous-turn card count. | `shouldReplaceLastTurnCardCount()` checks one card followed by a two-card turn. | Covered. |
| 8 | A completed turn without Block increases the no-Block streak. | `shouldIncreaseNoBlockStreak()` settles three empty turns and expects a streak of three. | Covered. |
| 9 | Gaining positive Block resets the no-Block streak. | `shouldResetNoBlockStreakAfterBlock()` | Covered. |
| 10 | Once Block is recorded, later non-Block cards during the same turn do not erase it. | `shouldRememberBlockForEntireTurn()` | Covered. |
| 11 | The per-turn Block flag resets after settlement. | `shouldResetBlockFlagBetweenTurns()` checks a defended turn followed by an undefended turn. | Covered. |
| 12 | Lifetime attack and skill totals persist across multiple turns. | `shouldKeepLifetimeTotalsAcrossTurns()` | Covered. |
| 13 | Every card type contributes to `cardsPlayedLastTurn`. | `shouldCountOtherTypesAsCardsPlayedDuringTurn()` and `shouldKeepLifetimeTotalsAcrossTurns()` | Covered for attack, skill, power, status and curse inputs. |
| 14 | A snapshot is independent of later component mutations. | `shouldReturnIndependentSnapshots()` preserves the first snapshot after recording another card. | Covered. |
| 15 | A returned snapshot cannot mutate the component. | `PlayerMemory` is an immutable Java record. | Structural guarantee; no mutation API exists. |
| 16 | Settlement resets the current card counter. | Later-turn replacement tests imply this behaviour. | Indirectly covered; **there is no dedicated assertion against the private current-turn counter.** |
| 17 | Settlement resets `gainedBlockThisTurn`. | `shouldResetBlockFlagBetweenTurns()` | Covered through observable behaviour. |

## State-transition coverage

```text
recordCardPlayed()
      |
      +-- every card --> cardsPlayedThisTurn + 1
      |
      +-- ATTACK --> attackCardsPlayed + 1
      |
      +-- SKILL --> skillCardsPlayed + 1
      |
      +-- gainedBlock = true --> gainedBlockThisTurn = true

settlePlayerTurn()
      |
      +-- cardsPlayedLastTurn = cardsPlayedThisTurn
      |
      +-- gained Block --> no-Block streak = 0
      |
      +-- no Block --> no-Block streak + 1
      |
      +-- cardsPlayedThisTurn = 0
      |
      +-- gainedBlockThisTurn = false
```

The tests exercise both settlement branches:

- Turn contained positive Block;
- Turn contained no positive Block.

## Snapshot coverage

The snapshot method creates:

```java
new PlayerMemory(
    attackCardsPlayed,
    skillCardsPlayed,
    consecutiveTurnsWithoutBlock,
    cardsPlayedLastTurn);
```

`shouldReturnIndependentSnapshots()` checks that:

1. A snapshot is created before recording a card;
2. The component is then modified;
3. A second snapshot contains the new data;
4. The first snapshot remains unchanged;
5. The two snapshots are different instances.

This verifies that enemy AI receives a point-in-time value rather than direct access to mutable counters.

## How to run the tests

Use **JDK 21** and run commands from the repository's `source` directory.

On Windows PowerShell:

```powershell
.\gradlew.bat :core:test --tests "com.csse3200.game.components.enemy.Memory.EnemyMemoryComponentTest"
.\gradlew.bat test
.\gradlew.bat spotlessCheck
.\gradlew.bat :core:jacocoTestReport
```

On macOS/Linux:

```bash
./gradlew :core:test --tests "com.csse3200.game.components.enemy.Memory.EnemyMemoryComponentTest"
./gradlew test
./gradlew spotlessCheck
./gradlew :core:jacocoTestReport
```

The JaCoCo HTML report is generated at:

```text
source/core/build/reports/jacoco/test/html/index.html
```

The Team 1 test policy targets at least **90% instruction coverage** and **80% branch coverage**. Coverage should be checked for both `EnemyMemoryComponent` and its integration boundary, `PlayerTrackerComponent`.

## Recorded results and limits

The direct component suite contains 12 focused tests. This page does not attach a new Gradle or JaCoCo result for the latest `Feature-1` head, so results should be regenerated after updating the branch.

These tests verify storage behaviour through the public component API. They do not directly test:

- Registration of battle-event listeners;
- Runtime card-instance resolution;
- Detection of `BLOCK` inside `CardConfig`;
- Rejection of failed card-play attempts;
- Battle phase transitions;
- Injection of memory into `EnemyAIContext`;
- AI reactions to the returned memory;
- Persistence between battles;
- Achievement aggregation;
- Map-derived memory.

Those responsibilities are covered by other components or are outside the current feature scope.

`PlayerTrackerComponentTest` provides adjacent coverage for event translation, card classification and real-turn settlement. `EnemyAIContextTest` and individual AI tests provide downstream coverage for memory consumption.

Useful follow-up regression tests are:

- A dedicated empty-turn settlement test that checks both previous-turn count and no-Block streak together;
- Large counter values near integer limits, if overflow protection becomes a project requirement;
- Full integration from a successful `BattleController` card event to an AI decision.