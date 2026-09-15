Encounter Acceptance Test Plan

**Feature:** Non-Battle Encounters  
**Owner:** Guoqing Sun (`@Sunqing050114`)  
**Sprint:** 2  
**Parent issue:** [#127 Non-Battle Encounter Expansion and Cross-System Integration](https://github.com/UQcsse3200/2026-studio-3/issues/127)  
**Last updated:** 15 September 2026

## Purpose

This plan validates the integrated Chance and Shop encounter flow after Team 2 is connected to the Map, Player, Card and Deck systems. It focuses on complete player journeys and cross-system state invariants rather than repeating feature-level unit tests owned by individual developers.

The page belongs under the logical **Encounters** documentation group. Test implementation remains in the repository; the test plan and manual execution record live in the Wiki.

## Integration overview

```mermaid
sequenceDiagram
    participant Map as Map Screen
    participant Screen as Encounter Screen
    participant Encounter as Chance or Shop
    participant State as Run State

    Map->>Screen: Open EVENT or SHOP node
    Screen->>Encounter: Start encounter for node
    Encounter->>State: Apply outcome or transaction
    Encounter-->>Screen: Complete once
    Screen-->>Map: Return with updated run state
```

## Acceptance criteria

- An `EVENT` node launches a Chance encounter and a `SHOP` node launches a Shop encounter.
- Encounter completion returns to the same map run and updates node progression exactly once.
- Chance outcomes update the final Player state without partial changes.
- Successful Shop purchases update money, deck and stock together.
- Failed purchases leave money, deck, stock and map progression unchanged.
- Duplicate or stale completion callbacks do not repeat rewards, charges, cards, stock changes or node completion.
- Chance and Shop UI provide clear choice, purchase, failure, leave and return feedback.

## Test environment

- Branch under test: `Feature-2-Sprint2`
- Final integration commit: `e05235a`
- Java: JDK 21
- Automated commands:

```bash
./gradlew spotlessCheck
./gradlew test
```

For the final submission, repeat the commands on the final `main` commit after the feature PR is merged.

## Manual acceptance tests

### M1 EVENT node to Chance encounter to Map

1. Start a new run and select an available `EVENT` node.
2. Confirm that the Chance UI opens for the selected node.
3. Select one valid choice and continue.
4. Confirm that the result is shown and the game returns to the same map.
5. Confirm that the selected node is completed and only valid successor nodes become available.

**Expected result:** The real Chance encounter opens, one outcome is applied, the same run state is retained and map progression advances once.

### M2 SHOP node to purchase or leave to Map

1. Select an available `SHOP` node.
2. Confirm that the Shop UI displays real card data, price and stock.
3. Purchase an affordable card.
4. Confirm that money decreases once, the card is added once and stock decreases once.
5. Leave the Shop and confirm that the game returns to the same map.

**Expected result:** The transaction is atomic, the updated deck persists and the Shop node completes once.

### M3 Chance outcome mapping

1. Run Chance encounters that produce health, money, card and no-effect outcomes.
2. Record Player state before and after each choice.
3. Repeat a boundary case where health or money would reach a limit.

**Expected result:** Each outcome changes only its intended state, respects bounds and is reported once.

### M4 Duplicate completion protection

1. Complete a Chance or Shop encounter.
2. Trigger the Continue or Leave action again before the screen transition finishes, if possible.
3. Inspect Player, deck, stock and map state.

**Expected result:** Only the first completion reaches the map. Rewards, charges, cards, stock changes and node completion are not repeated.

### M5 Failed purchase atomicity and failure progression

1. Enter a Shop with insufficient money for a visible item.
2. Record money, deck size, item stock and current map node.
3. Attempt the purchase.
4. Confirm that a clear failure message is shown.
5. Leave or complete the encounter through the agreed failure path.

**Expected result:** Money, deck and stock remain unchanged; failure does not unlock a new map node; no partial state remains.

## Execution record

Do not mark a row as manual PASS unless the scenario was run against the final integrated build and evidence was retained.

| ID | Current status | Recorded result | Evidence required for final sign-off |
| --- | --- | --- | --- |
| M1 | Team manual PASS | Map to EVENT to Chance to Map was manually verified on the final integration branch. | [PR #228 verification](https://github.com/UQcsse3200/2026-studio-3/pull/228) plus screenshot or short recording |
| M2 | Team manual PASS | Map to SHOP to purchase or leave to Map was manually verified on the final integration branch. | [PR #228 verification](https://github.com/UQcsse3200/2026-studio-3/pull/228) plus screenshot or short recording |
| M3 | Partial manual PASS | Health and currency outcomes were manually verified. Card and no-effect outcomes still require an explicit manual record. | PR #228 plus before and after state screenshots |
| M4 | Automated PASS; manual evidence pending | Exactly-once completion and stale callback protection passed in the acceptance regression test. | [PR #184 unit-test step](https://github.com/UQcsse3200/2026-studio-3/actions/runs/34493583946/job/102926234783?pr=184) and final upstream CI |
| M5 | Automated PASS; manual evidence pending | Insufficient-money purchase leaves money, deck and stock unchanged and does not advance the map. | Acceptance regression test and final UI screenshot |

## Automated regression coverage

The acceptance regression test uses the production `CardLibrary`, `PlayerDeck`, `CombatStatsComponent`, `InventoryComponent`, `MapGraph` and `ShopService` integration components.

| Regression | Invariant |
| --- | --- |
| Chance and Shop round trip | Health, money, deck, stock and map state update once; stale completion is ignored. |
| Failed Shop purchase | Money, deck and stock remain unchanged; the current map node remains current and its successor remains locked. |

Evidence:

- [Acceptance regression PR #184](https://github.com/UQcsse3200/2026-studio-3/pull/184)
- [Java Format passed](https://github.com/UQcsse3200/2026-studio-3/actions/runs/34493583977/job/102926236199?pr=184)
- [Unit-test execution passed](https://github.com/UQcsse3200/2026-studio-3/actions/runs/34493583946/job/102926234783?pr=184)
- [Final integration verification PR #228](https://github.com/UQcsse3200/2026-studio-3/pull/228)

The overall fork workflow on PR #184 is red only because the fork cannot access the repository Discord webhook secret. The test execution and Java formatting steps passed. The regression test must be re-published from an upstream `task/*` branch and re-run on the latest feature commit before merge.

## Known limitations and remaining sign-off

- Team 2's final `Feature-2-Sprint2` to `main` pull request is still required.
- The acceptance regression test is not yet present on the current upstream feature branch because PR #184 was opened from a fork. It must be moved to `task/127-encounter-acceptance-testing`.
- M3 card and no-effect outcomes, M4 double-action behaviour and M5 UI failure feedback need final manual evidence.
- After the final merge, run the complete test suite and formatting checks on `main`, then replace pending evidence with the final PR and commit links.

## Related documentation

- [Non-Battle Encounter Framework](https://github.com/UQcsse3200/2026-studio-3/wiki/Non%E2%80%90Battle-Encounter-Framework)
- [Encounter Resolution and Cross-System Integration](https://github.com/UQcsse3200/2026-studio-3/wiki/Encounter-Resolution-and-Cross-System-Integration)
- [Map to Encounter Lifecycle](https://github.com/UQcsse3200/2026-studio-3/wiki/Map-to-Encounter-Lifecycle)
- [Chance Encounter System](https://github.com/UQcsse3200/2026-studio-3/wiki/Chance-Encounter-System)
- [Shop Encounter System](https://github.com/UQcsse3200/2026-studio-3/wiki/Shop-Encounter-System)
