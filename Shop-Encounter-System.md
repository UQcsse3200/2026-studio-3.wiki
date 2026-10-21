# Shop Encounter System

## Sprint 4 Overview and Delivery Status

**Final integration update (21 October 2026):** [PR #531](https://github.com/UQcsse3200/2026-studio-3/pull/531) has merged into `main` at `da7bf888`. The baseline and acceptance notes below record the earlier backend checkpoint, rather than the current PR state. Jun Xu's subsequent merchant-scene, uninterrupted shopping, grouped card inspection and acquisition-feedback upgrades are documented in [Chance and Shop Encounter UI](Chance-and-Shop-Encounter-UI#sprint-4-final-presentation-upgrades--jun-xu). These extend the shared backend contracts without transferring transaction ownership into the display.

At integration commit `4436c3df`, the full project suite passed 2,705 tests with zero failures, errors or skips; Desktop compilation and formatting checks also passed. This automated evidence does not substitute for screenshot-based visual acceptance. [Current gameplay screenshots](Chance-and-Shop-Encounter-UI#current-gameplay-screenshots), supplied by Jun Xu on 21 October, document the merchant entry, post-purchase Shop state, SHOP RESULTS and mixed Event result layout; they do not by themselves verify the complete end-to-end lifecycle.

**Owner:** Zixuan Yang (@yangzixuan840-gif), Shop logic and shared acquisition contract. Related work: [personal ticket #441](https://github.com/UQcsse3200/2026-studio-3/issues/441), [team feature #439](https://github.com/UQcsse3200/2026-studio-3/issues/439), and [personal PR #453](https://github.com/UQcsse3200/2026-studio-3/pull/453).

**Source baseline:** `Feature-2-Sprint4` at [4af84db9](https://github.com/UQcsse3200/2026-studio-3/commit/4af84db9b21c7e4d2f17cd4c61616ad6c6fcdda0), checked on 20 October 2026. The backend and shared contract are connected to the production Shop and Event screens. PR #453 was approved by Jun and merged into the group branch. [Team integration PR #531](https://github.com/UQcsse3200/2026-studio-3/pull/531) is still open; this page does not claim that the group branch has merged into main or passed complete manual acceptance.

Sprint 4 extends the original purchase system with complete stock refresh, versioned transaction commands, immutable UI snapshots, purchase receipts and shared presentation of already-applied results. The Sprint 1 sections below are retained as historical foundation, not the current production stock-loading or UI specification.

## Current Player Flow and Rules

1. Enter a Shop from a production Map node and browse three generated card offers. The merchant scene and controls are Jun's UI work.
2. Buy an affordable, stocked card. A successful transaction charges the displayed price, adds the card to the shared PlayerDeck and updates stock and UI state. An unsuccessful transaction returns a failure instead of a success receipt.
3. Optionally refresh all three offers, including their base prices and stock. Existing purchased cards stay owned. Refresh is a new random draw; it does not guarantee that every card differs from the previous batch.
4. Continue shopping without an acquisition popup interrupting each purchase. Leave opens combined SHOP RESULTS if cards were bought; leaving with no purchases skips the result view.
5. Continue from the result screen finishes the existing Shop exit flow without another purchase, payment or reward grant.

| Rule | Integrated behaviour |
| --- | --- |
| Refresh fees | First successful refresh is free, then 2, 4, 8, 16 gold and doubling thereafter within that Shop encounter. The original 10-gold base in PR #453 was superseded during team integration. |
| Card prices | Generated base ranges are Common 8-12, Uncommon 15-20 and Rare 25-30 gold before applicable discounts. |
| Discount | Existing player discount applies only to initial stock. Refreshed batches use full prices; owned discount items are not removed. The refresh service fee itself is not discounted. |
| Whole-stock replacement | A refresh prepares three valid, distinct card offers before payment and replaces the entire batch only after successful payment. |
| Failure | Insufficient gold, invalid stock generation or failed payment does not replace the current batch or consume a successful refresh. An unrecoverable payment rollback failure blocks further payment attempts. |
| Fee limits | Integer overflow disables a further refresh quote rather than wrapping the fee or creating a negative price. |

Demo Shop and Demo Event entry points were removed in the integrated build. Use the normal Map Shop/Event routes for final checks; the earlier demo's 200 gold is not a normal-game starting-gold rule.

## Architecture and Source Map

Paths are relative to the game repository at the source baseline above.

| Component | Responsibility and source |
| --- | --- |
| `ShopEncounter` | Owns current stock, revision, successful refresh count, command replay records and encounter completion. `source/core/src/main/com/csse3200/game/shop/ShopEncounter.java` |
| `ShopRefreshPolicy`, `ShopRefreshResult` | Calculate the next fee and report refresh success/failure. `source/core/src/main/com/csse3200/game/shop/` |
| `ShopService` | Validates purchases, resolves effective prices and stock, and delegates payment/card delivery to the transaction gateway. Same `shop/` package. |
| `ShopSnapshot`, `ShopPurchaseReceipt` | Immutable UI state and confirmed purchase output. A receipt includes actual charge, revision and optional acquisition data. Same `shop/` package. |
| `ShopInventoryGenerator`, `IntegratedShopTransactionGateway` | Generate offers and adapt shared player currency/Card/PlayerDeck APIs. Existing systems are reused, not replaced. |
| `AcquisitionResult`, `AcquisitionView`, `AcquisitionPresentation` | Immutable result data, view boundary and encounter-scoped one-shot presentation. `source/core/src/main/com/csse3200/game/encounters/results/` |
| `ShopDisplay` | Uses snapshots and versioned purchase/refresh calls, collects successful purchases and opens results on Leave. `source/core/src/main/com/csse3200/game/components/shop/ShopDisplay.java` |
| `ChanceAcquisitionResults`, `ChanceAcquisitionSession` | Map committed Event outcomes to result data and connect presentation to the existing Event session. `encounters/results/` and `encounters/integration/` packages. |
| `AcquisitionResultDisplay` | Shared read-only Shop/Event result UI, card previews and presentation feedback. `source/core/src/main/com/csse3200/game/components/encounters/AcquisitionResultDisplay.java` |

### Purchase and Refresh Commands

The UI reads `ShopEncounter.snapshot()` and submits the displayed `stockRevision` with a fresh `actionId` for a new purchase or refresh. A successful mutation increments the revision, so a click from an old stock view cannot buy from a replacement batch.

- `purchase(itemId, expectedRevision, actionId)` returns a `ShopPurchaseReceipt`.
- `refresh(expectedRevision, actionId)` returns a `ShopRefreshResult`.
- Replaying the same command ID and parameters within the encounter returns the recorded result rather than charging again. Reusing an ID with different parameters or across command types is rejected.
- Stale revisions, closed encounters and busy/payment-blocked state return explicit failures.
- Refresh validates the complete replacement before charging through `chargeServiceFee`. It commits the new batch, count and revision only after payment succeeds.
- Snapshot offer lists and result data are copied for the UI; the display does not mutate backend stock directly.
- Encounter completion is guarded against repeat callbacks and clears its command replay records.

This protection is scoped to the retained Shop encounter. It is not a durable payment ledger or a guarantee that pending Shop actions survive save/load.

## Shared Acquisition Result Contract

Zixuan's original contract was introduced in #453 and extended with Gold/HP in [commit 0b8a7c9c](https://github.com/UQcsse3200/2026-studio-3/commit/0b8a7c9c40e141aa102255b0eed3cae0c4be9fbe). It describes results already applied by the owning transaction or Event system. It never grants a card/item, changes currency/HP or applies a status effect.

`AcquisitionResult` contains a nonblank `resultId` and a copied, nonempty list of entries. Each entry has `kind`, `id`, `quantity`, `name`, `description` and optional `durationTurns`.

| Kind | Data meaning |
| --- | --- |
| `CARD`, `ITEM` | Positive copy count with no duration; repeated copies may be represented together. |
| `POSITIVE_EFFECT`, `NEGATIVE_EFFECT` | Positive magnitude/count with an optional positive duration. The kind identifies effect polarity. |
| `GOLD`, `HP` | Nonzero signed display amount, not final balance; no duration. `Entry.gold(delta)` and `Entry.hp(delta)` provide constructors. |

**Current healing-display convention:** positive Event HP entries show configured healing, including at full health; settlement independently caps actual recovery at maximum HP. Gold and damage use committed amounts. Do not describe every positive HP tile as actual HP gained. This later integrated presentation rule does not apply healing a second time.

`AcquisitionPresentation.show(result, onDismiss)` suppresses duplicate result IDs, a second active presentation and calls after disposal. Continue/Close invalidates the active presentation before invoking its owner callback. `close()` hides the view and invalidates late callbacks without completing the encounter. A failed view opening removes its presentation reservation so it can be retried.

The contract retains both `CONTINUE` and `CLOSE` reasons, but the current visible result screen has Continue only. Card thumbnails open a read-only preview; Back returns to the same results, and Continue is ignored while that preview is open. Result animation and preview navigation are presentation only.

## Integration and Ownership

| Contributor | Responsibility |
| --- | --- |
| Zixuan Yang | Refresh/transaction backend, snapshots/receipts, shared acquisition schema and one-shot presentation contract, focused tests and handoff documentation. |
| Jun Xu | Merchant/Shop scene and controls, purchase/refresh UI integration, later pricing and result-presentation refinements. |
| Yihan Wu | Actual Event outcome/item/Curse application and committed result mapping/session integration. |
| Guoqing Sun | Shared acquisition display and Event/Shop result UI integration, with later Jun refinements. |
| Shared-system teams | Existing Card/PlayerDeck/player-state and Item/Curse APIs and rules reused by the integration. |

Shop: `ShopDisplay` -> versioned `ShopEncounter` command -> transaction/generation -> receipt and snapshot -> collected purchases -> acquisition presentation on Leave -> normal Map completion.

Event: choice -> existing Event settlement -> cached result mapping -> acquisition presentation -> existing completion callback. Empty or failed results retain the original Outcome/Continue fallback. Showing or dismissing results must not repeat settlement.

See [Chance Encounter System](Chance-Encounter-System), [Chance and Shop Encounter UI](Chance-and-Shop-Encounter-UI), and [Map-to-Encounter Lifecycle](Map-to-Encounter-Lifecycle) for collaborators' components.

## Sprint 4 Verification

| Coverage | Representative test classes |
| --- | --- |
| Free/paid progression, overflow, complete replacement, initial-only discounts, invalid generation and payment recovery | `ShopRefreshPolicyTest`, `ShopRefreshTest` |
| Snapshot/receipt behaviour, revision mismatch, duplicate commands and guarded completion | `ShopEncounterTest`, `ShopRefreshTest` |
| Real player/deck purchases, remaining currency and ownership across the next node | `ShopRefreshIntegrationTest`, `ShopServiceIntegrationTest` |
| Mixed entries, signed resources, validation, immutable data and one-shot/late callbacks | `AcquisitionResultTest`, `AcquisitionPresentationTest` |
| Committed Event results, mixed Item/Gold outcomes, cached presentation and no second settlement | `ChanceAcquisitionResultsTest`, `ChanceAcquisitionSessionTest`, `ChanceCurseChoiceDispatchTest` |
| Purchase does not open results; Leave aggregates purchases; no-purchase exit and read-only dismissal | `ShopDisplayTest`, `AcquisitionResultDisplayTest` |

- #453 records the original implementation verification and Jun's approval; it is merged into the group branch.
- #531 reports 2,618 passing Core tests across 333 suites at `4af84db9`, with zero failures, errors or skips, plus Desktop compilation and formatting checks. GitHub Game Unit Tests, Java Format, Javadoc Test Build and SonarCloud Check succeeded for that commit.
- These are retained PR/CI records, not tests rerun for this Wiki edit. A passed SonarCloud check does not resolve the outstanding review request: the integration PR reports 78 new issues across all changed components, whose ownership must be assessed by file.
- Complete manual Map -> Shop/Event -> Map acceptance on the final build remains unrecorded for this ticket. Do not treat automated results or earlier demo play as that final acceptance.

For manual verification, run from the repository's `source` directory using JDK 21:

```powershell
.\gradlew.bat desktop:run
```

Check initial discounts; full three-offer replacement; free then 2/4 gold fees; insufficient gold; stale/repeated input; purchased-card ownership after leaving; empty/nonempty Shop results; mixed Event results; card preview/Back/Continue; and exiting/disposal without duplicate completion or reward application. Record build, actual result and evidence, rather than marking unexecuted cases passed. Current Sprint 4 screenshots are not supplied by this documentation update.

## Limitations and Related Documentation

- Purchasable positive-effect items were not added to the Shop for this ticket. Result support for `ITEM` is not evidence of new Shop item stock.
- Refreshed stock, refresh count and command replay IDs are not persisted across save/load by this feature. Durable owned cards/items and player resources use existing systems.
- Presentation duplicate suppression is scoped to the current encounter/presentation owner, not reconstructed sessions after loading.
- Final manual checks, review fixes and integration into main remain open under #441 and #531. Do not close the whole feature merely because the personal PR merged into the group branch.
- [Current integrated result behaviour and test notes](https://github.com/UQcsse3200/2026-studio-3/blob/4af84db9b21c7e4d2f17cd4c61616ad6c6fcdda0/docs/encounter-acquisition-results.md).
- [Original backend/interface handoff](https://github.com/UQcsse3200/2026-studio-3/blob/4af84db9b21c7e4d2f17cd4c61616ad6c6fcdda0/docs/shop-refresh-and-acquisition-integration.md). Its original 10-gold price and provisional display notes are historical; use the integrated rules above for current behaviour.

---

## Historical Sprint 1 Foundation

The following sections preserve the original Sprint 1 design and verification. Fixed JSON stock, prototype UI and proposed integration methods below are historical, not the current Sprint 4 implementation.

## Overview

The Shop Encounter System handles shop items, prices, stock, purchase validation, and purchase results for Team 2's non-battle encounter feature.

This system provides the core transaction logic for shop encounters. It makes sure that a purchase only succeeds when the item exists, the item data is valid, the item has stock, and the player has enough gold.

## Main Classes

- `ShopItem`: Stores shop item data, including item ID, card ID, display name, price, and stock.
- `ShopConfig`: Stores the shop item list loaded from config data.
- `ShopService`: Handles shop item lookup, validation, stock checks, and transaction-safe purchases.
- `PurchaseResult`: Represents the result of a purchase attempt, including success or failure reason.
- `ShopEncounter`: Connects the shop flow to the non-battle encounter/map callback framework.
- `ShopDisplay`: A prototype UI component used to test the shop flow.

## Shop Item Data

Shop item data is stored in `core/assets/configs/shopItems.json`.

Each shop item contains:

- `id`: the shop item ID
- `cardId`: the card ID added to the player's deck or card collection after purchase
- `name`: the display name shown to the player
- `price`: the gold cost
- `stock`: how many times the item can be bought

Current Sprint 1 shop card IDs:

- `strike`
- `defend`
- `poison_dagger`
- `expose`
- `inner_focus`
- `bandage`

## Purchase Flow

1. The player selects a shop item.
2. `ShopService` checks whether the item exists.
3. `ShopService` checks whether the item data is valid.
4. `ShopService` checks whether the item has stock.
5. `ShopService` checks whether the player inventory is valid.
6. `ShopService` checks whether the player has enough gold.
7. If all checks pass, the player pays gold and receives the card.
8. The shop item stock is reduced.
9. A `PurchaseResult` is returned to describe the purchase result.

## Transaction Safety

The purchase flow is designed to avoid inconsistent transactions.

If a purchase fails, the shop system should not deduct gold, add a card, or reduce stock.

This prevents cases such as:

- gold being deducted but no card being added
- stock being reduced when the purchase fails
- an invalid item being purchased
- an out-of-stock item being purchased

## Purchase Results

`PurchaseResult` is used to return the result of a purchase attempt.

Possible outcomes include:

- purchase available
- purchase success
- item not found
- invalid item
- out of stock
- invalid inventory
- insufficient gold
- transaction failed

## Encounter Integration

`ShopEncounter` connects the shop system with the non-battle encounter framework.

When the shop encounter finishes, it calls the encounter callback to report whether the encounter was completed successfully.

## Integration With Other Teams

The shop system stores a `cardId` for each shop item.

For Sprint 1, the shop can pass this `cardId` as a string to the PlayerDeck/Card API.

Expected future methods from Team 5:

- `canAddCard(cardId)`
- `addCard(cardId)`

The purchased card should be added to the player's permanent PlayerDeck or card collection, not directly to the BattleDeck.

For Sprint 1, the shop system does not require a deck-size limit or duplicate-card limit.

## Testing

Unit tests cover:

- successful purchases
- insufficient gold
- out-of-stock items
- invalid items
- unknown item IDs
- transaction failure
- stock changes after purchase
- no gold/card/stock changes after failed purchases
- encounter callback behaviour when the shop encounter completes

The following checks were run successfully:

- `.\gradlew.bat format`
- `.\gradlew.bat :core:test`

## Related Pull Request

Shop system framework PR: `#40 - [Team 2] Add shop encounter transaction framework (#6)`
