Team 7 | Issues: [#10](https://github.com/UQcsse3200/2026-studio-3/issues/10), [#144](https://github.com/UQcsse3200/2026-studio-3/issues/144), [#271](https://github.com/UQcsse3200/2026-studio-3/issues/271), [#311](https://github.com/UQcsse3200/2026-studio-3/issues/311), [#446](https://github.com/UQcsse3200/2026-studio-3/issues/446), [#447](https://github.com/UQcsse3200/2026-studio-3/issues/447) | Current implementation: 20 Oct 2026

## Overview

This page follows a reward from **offer → player choice → run-state claim → save → feedback → next screen**. Seeing an offer does not grant it. Gold, Item and (when eligible) Card are mutually exclusive options; the Card option opens a second choice of fixed candidates before a card is added. The ordinary item pool is separate from curses and event-only items.

The reward data/generation, settlement UI, persistent run state, Item Library discovery and shop transaction are distinct responsibilities. Team 7's related personal work is tracked in #144, #271, #311, #446 and #447; Team 5 owns the Library discovery rules and Team 2 owns Chance Event grants/shop purchase flow. This page describes integration without attributing another team's implementation to one person.

For the final visual/animation sequence, see [Victory Screen and Reward Feedback](Victory-Screen-and-Reward-Feedback). For item ownership across battles, see [Inventory and Item Persistence](Inventory-and-Item-Persistence).

## Quick Start: the real game path

1. `EndBattleScreen` creates the normal post-battle UI and connects `RewardDisplay`.
2. `RewardDisplay.create()` calls `RewardService.generateRewardOptions()` once and shows the returned choices.
3. `RewardDisplay.selectOption()` claims Gold/Item. A Card click first calls `openCardSelection()`; only `claimCard()` grants the chosen card.
4. `RewardService.claimRunReward(runState, selected, cardId)` writes the chosen result to the persistent run/deck.
5. `completeReward()` runs the post-claim save callback before the short visual cue; `finishFeedbackAndNavigate()` routes onward after the cue.

Do not use the legacy `claimReward(Entity, ...)` overload as the model for the full screen flow: it applies directly to one live entity and does not handle Card rewards or the current run-state Shard rule.

## Core Reward API

| Method | Current responsibility |
| --- | --- |
| `RewardService.generateRewardOptions()` | One Gold option and one ordinary Item option, plus a Card option when an eligible candidate set is available. |
| `RewardService.claimRunReward(RunState, RewardOption, String)` | Applies exactly the selected Gold/Item/Card result to the persistent run; validates the chosen Card ID. |
| `RewardGenerator.generateGoldOption()` | Uniform integer roll from 20 to 30 inclusive; injected `Random` makes tests reproducible. |
| `RewardGenerator.generateItemRewardOption()` | Draws from the nine-slot ordinary item pool (see Drop Weights). |
| `PlayerRunState.calculateLuckyCoinBonus(baseAmount)` | Read-only preview: 10% of current Gold plus base reward, rounded and capped at 20 when a Shard is owned. |
| `PlayerRunState.claimGoldReward(baseAmount, true)` | Adds the base amount, adds the same Shard bonus and consumes one Shard. |
| `GoldReward.calculateFinalGold(Entity, baseAmount)` | Older live-entity multiplier helper: `round(baseAmount × (1 + inventory multiplier))`. It is **not** the current run-state Shard claim formula and does not consume an item. |
| `ItemEffectApplier.applyItemEffect(ItemType, Entity)` | Dispatches a live-entity item effect. Ownership and timing are controlled by the run/battle callers. |

## Data Structures

| Type | Important fields / purpose |
| --- | --- |
| `RewardOption` | `type`; Gold amount for Gold; item ID for Item; fixed candidate IDs for Card. |
| `RewardType` | `GOLD`, `ITEM`, `CARD`. |
| `ItemType` | Five ordinary reward items, four curses, Ambrosia and Eternal Vitality. `isBattleConsumable()` / `isCurse()` classify them. |
| `ItemInventory` | Run-owned copies; duplicates are kept and `getItems()` returns an immutable snapshot. |

Player-facing names come from `ItemFormatting.formatItemName(ItemType)`; saved enum IDs remain stable. The five ordinary reward names are:

| Display name | Code name |
| --- | --- |
| Shard of Fortune | `LUCKY_COIN` |
| Ember of the Divine | `ENERGY_CRYSTAL` |
| Relic of Commerce | `MERCHANTS_FAVOR` |
| Aegis Fragment | `IRON_AEGIS` |
| Blessed Crest | `WARRIORS_CREST` |

See [Curse Items](Curse-Items) and [Inventory and Item Persistence](Inventory-and-Item-Persistence) for the other items and their UI.

## Item Categories & Effects

The reward pool has five ordinary items. Owning an item and *using* it are different actions: selecting an item reward records one copy in the run inventory; battle consumables act only when the player presses USE.

| Code name / player name | What it does | When it acts |
|---|---|---|
| `LUCKY_COIN` / Shard of Fortune | Adds 10% of the **post-base-reward balance**, rounded and capped at 20 Gold; consumes **one** copy | When a Gold reward is claimed |
| `ENERGY_CRYSTAL` / Ember of the Divine | +1 maximum Energy per copy, subject to the global maximum of 5 | Reconstructed on each new battle player |
| `MERCHANTS_FAVOR` / Relic of Commerce | 10% shop discount per copy, capped at 50% | When shop prices are calculated |
| `IRON_AEGIS` / Aegis Fragment | +5 Armour; consumes one copy | USE during battle |
| `WARRIORS_CREST` / Blessed Crest | Attempts +1 Strength; Brand of the Damned may reduce the actual gain to 0; consumes one copy | USE during battle |

`PlayerRunState` keeps the owned-item list in an `ItemInventory`. In `applyTo()`, it copies durable health/Gold to a newly created player, reapplies always-on effects such as Relic of Commerce, and calculates Ember of the Divine together with Ashen Ember as a **net** maximum-Energy change. It does **not** replay Shard of Fortune or battle consumables. The Energy limit is enforced by `EnergyComponent`.

**Shop pricing is applied once.** `ShopService` computes the discounted price, then `IntegratedShopTransactionGateway` charges that received price. The shop UI shows the discount next to offers; it does not need a battle popup. This avoids double-discounting the same purchase.

**Shard example.** With 50 Gold and a 25 Gold base reward, the subtotal is 75, `Math.round(75 × 0.10) = 8`, and the new balance is 83. With 200 + 25, the 23-Gold rounded bonus is capped at 20, for a final balance of 245. The preview is read-only; only the claim changes Gold and removes one Shard. See [Economy System](Economy-System) for the detailed formula and [Inventory and Item Persistence](Inventory-and-Item-Persistence) for save/restore.

## Item Pool Summary

| Item | Reward-pool slots | Approximate draw chance | Important limit |
|---|---:|---:|---|
| Shard of Fortune | 2 | 22.2% | Bonus capped at 20 Gold |
| Ember of the Divine | 1 | 11.1% | Maximum Energy capped at 5 |
| Relic of Commerce | 2 | 22.2% | Shop discount capped at 50% |
| Aegis Fragment | 2 | 22.2% | One copy per USE |
| Blessed Crest | 2 | 22.2% | One copy per USE |

`RewardGenerator` chooses uniformly from a nine-entry list; repeated entries are the simple weights. These are **conditional probabilities for the Item option**, not the chance of getting a reward at all. Curse items and event-only Ambrosia/Eternal Vitality do not enter this pool. The code establishes the weights; this page does not assume an undocumented design-committee agreement.

## Gold Generation Details

- `RewardGenerator.generateGoldAmount()` draws a **uniform integer from 20 through 30 inclusive**. It does not generate negative amounts.
- The generator accepts an injected `Random` so tests can reproduce specific draws.
- Encounter-tier-specific Gold amounts are **not implemented in this generator**. Do not describe the current value as weighted or as an Elite/Boss rule.
- `RewardDisplay` previews the generated base amount and, if one Shard is owned, the extra bonus. Seeing the option does not credit Gold.

## Settlement Flow (PlayerRunState-based)

`RewardDisplay` uses `RewardService` for the actual claim. This separates preview/UI from durable changes. The save callback runs **after** the claim and **before** the short feedback animation; feedback does not hold up the reward grant or save.

```mermaid
flowchart LR
    A[Battle victory] --> B[RewardDisplay shows generated Gold / Item / optional Card]
    B --> C{Player chooses}
    C -->|Gold| D[RewardService.claimRunReward]
    C -->|Item| D
    C -->|Card| E[Card-choice screen]
    E -->|Specific card selected| D
    D --> F[PlayerRunState updated]
    F --> G[Save callback]
    G --> H[Short claim feedback]
    H --> I[Return / navigation]
```

| Case | Durable change | Protection |
|---|---|---|
| Gold | Add base amount, calculate optional Shard bonus and consume one Shard | Claim-in-progress/already-claimed guards prevent duplicate credit |
| Item | Add one `ItemType` to the run inventory | Claim guard prevents duplicate item |
| Card | Opening choices grants nothing; selecting a specific card adds it to the deck | Claim finalises only after a card is selected |

When a later screen creates a fresh player entity, `PlayerRunState.applyTo()` restores health/Gold and derives the owned-item effects. Defeat has its **own** return-to-menu UI; it is not the old click-anywhere screen. See [Victory Screen and Reward Feedback](Victory-Screen-and-Reward-Feedback) and [Defeat Screen and Return Flow](Defeat-Screen-and-Return-Flow).

## Events and UI feedback

The run-state claim changes durable data first; the visual cue follows. The current events and callbacks have different jobs:

| Name | Purpose |
|---|---|
| `updateMoney` | `InventoryComponent.setGold()` notifies the HUD on a live player entity. The event is **not** `updateGold`. |
| `updateEnergy` | Energy UI reacts when a live player's Energy changes. |
| `REWARD_CLAIMED_EVENT` | Settlement UI announces that the chosen reward has been finalised. |
| `EndBattleDisplay.RETURN_TO_MENU_EVENT` | Navigation after the claim-feedback sequence. |
| Save callback | Persists the claim before its non-blocking animation finishes. |

Gold, item and card feedback use distinct short flight cues. They communicate the result, but are not the source of truth for the player's balance, inventory or deck.

## Inventory and Item Library

- **Inventory popup:** displays what the current run owns, aggregated by `ItemType`. It shows icon, count, concise effect and CURSE/PASSIVE/USE state. USE is actionable for battle consumables during the player's battle turn; the map view is read-only. See [Inventory and Item Persistence](Inventory-and-Item-Persistence).
- **Item Library:** a separate, read-only catalogue/discovery feature maintained by Team 5. It is not the same data as the player's current run inventory. See [Item Library and Discovery](Item-Library-and-Discovery).
- **Grant boundary:** the Gold/Item/Card reward option and its claim path are in `RewardService`/`RewardDisplay`. Do not infer that every item is granted by the same service: Curse and event-only items have their own acquisition routes.

The previous diagram on this page claimed that `RewardService` directly calls `ItemAcquisitionService.grant(NORMAL_REWARD)`. The current source does not show that direct call: normal Item claims call `PlayerRunState.addOwnedItem()`. The Team 5 page documents its own discovery integration separately.

## Testing

The following test files exist in the current repository; use them to explain a behaviour rather than claiming universal/full coverage:

| Area | Focused test file(s) |
|---|---|
| Gold amount and item draw | `source/core/src/test/com/csse3200/game/rewards/GoldRewardTest.java`, `RewardGeneratorTest.java` |
| Options and claiming | `source/core/src/test/com/csse3200/game/rewards/RewardServiceTest.java` |
| Persistent run state and items | `source/core/src/test/com/csse3200/game/maps/PlayerRunStateTest.java`, `source/core/src/test/com/csse3200/game/rewards/ItemInventoryTest.java` |
| Item effects and names | `EnergyCrystalEffectTest.java`, `MerchantsFavorEffectTest.java`, `ItemFormattingTest.java` in the reward test package |
| Shop transaction boundary | `source/core/src/test/com/csse3200/game/encounters/integration/IntegratedShopTransactionGatewayTest.java` |
| UI-specific checks | `source/core/src/test/com/csse3200/game/components/shop/ShopDisplayTest.java`, `source/core/src/test/com/csse3200/game/screens/ItemLibraryScreenTest.java`, `source/core/src/test/com/csse3200/game/components/library/ItemLibraryDisplayTest.java` |

The visual entry/claim animations are best shown with [the Victory Wiki's gameplay GIFs](Victory-Screen-and-Reward-Feedback); the tests above primarily verify state and interaction rules.

## Design Decisions

| Decision | Why it matters |
|---|---|
| Generate options before any click | Players can compare Gold, Item and optional Card; preview does not mutate the run. |
| Apply only the chosen option | A visible but unselected item/card must not be granted. Card selection finalises only after a specific card is chosen. |
| Keep `ItemInventory` inside `PlayerRunState` | A fresh player entity can be rebuilt across screens without losing owned items. |
| Rebuild derived effects from durable items | Avoids storing a second, potentially inconsistent copy of shop discount or maximum-Energy modifiers. |
| Distinguish passive and consumable timing | Passive effects are automatic; USE items remain owned until a valid battle use; Shard acts only on a Gold claim. |
| Repeat entries in the item pool | Makes the intentionally lower Ember draw rate visible and easy to test. |
| Discount once at the shop boundary | The displayed discounted price is the charged price. |
| Save before visual feedback completes | Interruption of the animation cannot revoke an already claimed reward. |

Display names are centralised in `ItemFormatting`; the stable enum IDs remain in `ItemType` for logic and saved data.

## Current Boundaries

- This generator currently has a uniform 20–30 Gold range; it does not implement encounter-tier-specific amounts.
- Ordinary reward items are only the five entries in the nine-slot pool. Curse and event-only items are deliberately outside it.
- This page documents the **reward claim** route, not every possible item grant or the Team 5 discovery rules; follow the linked pages for those systems.
- The separate Elite Light Gate/Ancient Temple vitality grant is implemented. A live Chance Event grant of Ambrosia is not evidenced by the current local source, so this page does not claim it is playable.

## Code Map and Ownership

| Question | Jump to code |
|---|---|
| How are Gold and Item options generated? | [RewardGenerator.java](https://github.com/UQcsse3200/2026-studio-3/blob/main/source/core/src/main/com/csse3200/game/rewards/RewardGenerator.java), [RewardService.java](https://github.com/UQcsse3200/2026-studio-3/blob/main/source/core/src/main/com/csse3200/game/rewards/RewardService.java#L88) |
| What happens when a reward/card is clicked? | [RewardDisplay.java](https://github.com/UQcsse3200/2026-studio-3/blob/main/source/core/src/main/com/csse3200/game/components/spritedisplay/displaying/RewardDisplay.java#L570) |
| Where is the durable result stored? | [PlayerRunState.java](https://github.com/UQcsse3200/2026-studio-3/blob/main/source/core/src/main/com/csse3200/game/maps/PlayerRunState.java#L82), [ItemInventory.java](https://github.com/UQcsse3200/2026-studio-3/blob/main/source/core/src/main/com/csse3200/game/rewards/ItemInventory.java) |
| How does a new player get the run state? | [PlayerRunState.applyTo()](https://github.com/UQcsse3200/2026-studio-3/blob/main/source/core/src/main/com/csse3200/game/maps/PlayerRunState.java#L190) |
| How are names and pictures resolved? | [ItemFormatting.java](https://github.com/UQcsse3200/2026-studio-3/blob/main/source/core/src/main/com/csse3200/game/rewards/ItemFormatting.java), [ItemArtwork.java](https://github.com/UQcsse3200/2026-studio-3/blob/main/source/core/src/main/com/csse3200/game/ui/ItemArtwork.java) |
| Where is the animation/claim sequence explained? | [Victory Screen and Reward Feedback](Victory-Screen-and-Reward-Feedback), [Issue #446](https://github.com/UQcsse3200/2026-studio-3/issues/446) |

The related Team 7 work is tracked in Issues [#10](https://github.com/UQcsse3200/2026-studio-3/issues/10), [#144](https://github.com/UQcsse3200/2026-studio-3/issues/144), [#271](https://github.com/UQcsse3200/2026-studio-3/issues/271), [#311](https://github.com/UQcsse3200/2026-studio-3/issues/311), [#446](https://github.com/UQcsse3200/2026-studio-3/issues/446) and [#447](https://github.com/UQcsse3200/2026-studio-3/issues/447). Team 5 owns Item Library discovery; Team 2 owns Chance Event grant paths and shared result UI. This page describes the interfaces between those systems without claiming their implementations as one person's work.

## Related Pages

- Victory Screen and Reward Feedback
- Defeat Screen and Return Flow
- Economy System
- Energy System
- Game Screens
- Event System
- [Item Library and Discovery](Item-Library-and-Discovery)
