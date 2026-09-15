# Cooldown and rearrange: test coverage

This documents the testing approach and measured coverage for the two behaviours built on top of
`CardInstance` identity: card cooldown (`CardCooldownTracker`) and hand rearranging
(`CardPlayService.rearrangeHand` / `BattleDeck.setHandInstances`). 

## Methodology

Tests were designed against each method's control flow graph (CFG): for
every if/loop condition in the methods under test, at least one test was written to exercise each
outcome (true and false, or "found" and "not found"). Coverage numbers below are JaCoCo branch
coverage, gathered from a fresh `./gradlew :core:test :core:jacocoTestReport` run. Branch coverage
is the relevant metric here since the logic in both features is almost entirely decision-driven
(guards, membership checks, loop termination) rather than long straight-line computation.

## Cooldown: `CardCooldownTracker`

```mermaid
flowchart TD
    A["trackDiscard(instance, rounds)"] --> B{"rounds &gt; 0?"}
    B -- yes --> C["add Entry(instance, rounds)"]
    B -- no --> D["do nothing"]

    E["tickRoundAndRetrieve()"] --> F{"more entries?"}
    F -- no --> G["return retrieved"]
    F -- yes --> H["roundsRemaining--"]
    H --> I{"roundsRemaining &lt;= 0?"}
    I -- no --> F
    I -- yes --> J{"retrieveInstanceFromDiscard succeeds?"}
    J -- yes --> K["add cardId to retrieved, remove entry"]
    J -- no --> L["remove entry only"]
    K --> F
    L --> F

    M["isOnCooldown(instance)"] --> N{"any entry.instance.equals(instance)?"}
    N -- yes --> O["return true"]
    N -- no --> P["return false"]
```

| Branch | Covered by | Outcome tested |
| --- | --- | --- |
| `rounds > 0` → true | `shouldTrackCooldownPerInstanceNotPerCardId` | entry gets tracked |
| `rounds > 0` → false | *(not directly tested)* | never reached via the public API: `CardPlayService` always calls `trackDiscard` with `CardCooldown.roundsFor(card)`, which is always ≥ 1 by construction. A defensive guard, not a live code path. |
| `roundsRemaining <= 0` → false (still counting) | `shouldOnlyRetrieveTheSpecificInstanceOnCooldown` (first tick of a 2-round cooldown returns empty) | tick decrements without retrieving |
| `roundsRemaining <= 0` → true | both cooldown tests | retrieval fires once the count reaches zero |
| `retrieveInstanceFromDiscard` succeeds | both cooldown tests | normal retrieval path |
| `retrieveInstanceFromDiscard` fails | *(not tested)* | would require the instance to have left the discard pile through some other path between `trackDiscard` and the tick; not currently reachable in normal play |
| `isOnCooldown` match / no match | `shouldTrackCooldownPerInstanceNotPerCardId` | asserts `true` for the discarded instance, `false` for its still-in-hand duplicate |

**Measured coverage:** `CardCooldownTracker` 24/25 lines (96%), 11/14 branches (78%), 4/4 methods
(100%). The two uncovered branches are the `rounds > 0 → false` guard and the
`retrieveInstanceFromDiscard` failure path, both defensive and not reachable through the code paths
`CardPlayService` actually exercises.

## Rearrange: `CardPlayService.rearrangeHand` and `BattleDeck.setHandInstances`

```mermaid
flowchart TD
    A["rearrangeHand(newHand)"] --> B{"newHand == null?"}
    B -- yes --> C["throw IllegalArgumentException"]
    B -- no --> D["filter out on-cooldown instances"]
    D --> E{"playableSelection == current hand?"}
    E -- yes --> F["return false, no-op"]
    E -- no --> G{"canAfford &amp;&amp; spendEnergy?"}
    G -- no --> H["throw IllegalStateException"]
    G -- yes --> I["battleDeck.setHandInstances(playableSelection)"]
    I --> J{"threw?"}
    J -- yes --> K["restoreEnergy, rethrow"]
    J -- no --> L["return true"]

    M["setHandInstances(newHand)"] --> N{"newHand == null?"}
    N -- yes --> O["throw IllegalArgumentException"]
    N -- no --> P["for each instance in newHand"]
    P --> Q{"instance available in hand/drawPile?"}
    Q -- no --> R["throw IllegalArgumentException"]
    Q -- yes --> S["move to resolved hand"]
    S --> P
    P -- done --> T["commit: hand = resolved, rest reshuffled into drawPile"]
```

| Branch | Covered by | Outcome tested |
| --- | --- | --- |
| filter: instance on cooldown | `shouldAllowSelectingAnInstanceOnCooldownWithoutMovingItOrItsSiblingCard` | discarded pick is excluded from the physical hand, left untouched |
| filter: instance not on cooldown | `shouldRearrangeHandToExactSelectedInstancesAndChargeOneEnergy` | playable pick moves into the hand |
| `playableSelection == current hand` → true (no-op) | `shouldNotChargeEnergyWhenRearrangedHandMatchesCurrentHand` | returns `false`, no energy spent |
| → false (genuine change) | `shouldRearrangeHandToExactSelectedInstancesAndChargeOneEnergy` | returns `true`, 1 energy spent |
| `canAfford && spendEnergy` → false (can't afford) | *(not tested)* | no test constructs a low/zero-energy `EnergyComponent` and attempts a genuine rearrange, this path (and the `IllegalStateException`) is unverified |
| `setHandInstances` throws → rollback | *(not tested)* | no test forces `setHandInstances` to throw mid-`rearrangeHand` to verify `restoreEnergy` actually runs; the rollback branch exists in code but isn't exercised |
| `newHand == null` (both methods) | *(not tested)* | defensive guards, not exercised by name |
| instance not available (`setHandInstances`) | `shouldRejectSettingHandToAnInstanceOnCooldownInDiscard`, `shouldRejectSettingHandToAnUnknownInstance` | rejects a discarded instance and a wholly foreign instance respectively |
| instance available | `shouldSetHandToExactChosenInstances`, `shouldLeaveDiscardPileUntouchedWhenSettingHand` | accepts and commits the selection |

**Measured coverage:** `BattleDeck` 86/99 lines (87%), 38/44 branches (86%), 22/25 methods (88%);
`CardPlayService` 101/114 lines (89%), 60/88 branches (68%) across the whole class (the
rearrange-specific branches are more fully covered than that number suggests, it's diluted by the
unrelated card-play code in the same class).


