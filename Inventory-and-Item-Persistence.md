# Team 7 — Inventory and Item Persistence

**Current implementation (20 Oct 2026)** · Issues [#271](https://github.com/UQcsse3200/2026-studio-3/issues/271), [#311](https://github.com/UQcsse3200/2026-studio-3/issues/311), [#447](https://github.com/UQcsse3200/2026-studio-3/issues/447) · Related [Reward System](Reward-System), [Curse Items](Curse-Items), [Item Library and Discovery](Item-Library-and-Discovery)

## Overview: why the inventory is run-scoped
A battle creates a new player entity. If an item lived only on the old entity, it could disappear when that screen ended. `PlayerRunState` therefore keeps **ownership** for the run, backed by a separate `ItemInventory`. When a new player is made, `applyTo(player)` restores direct values (Health and Gold) and rebuilds applicable derived effects from the owned copies. The Item Library's permanent *discovery* record is a different system; looking at a reward offer does not mean the player owns or has discovered it.

```mermaid
flowchart LR
  A[Reward or event grants item] --> B[PlayerRunState.addOwnedItem]
  B --> C[ItemInventory keeps copies]
  C --> D[Inventory popup reads count and effect]
  C --> E[Save snapshot stores item names]
  C --> F[Next battle creates player]
  F --> G[PlayerRunState.applyTo]
  G --> H[Passive effects rebuilt]
  C --> I[Player-turn USE]
  I --> J[Apply effect then remove one copy]
```

## Data and lifecycle
| Responsibility | Final code | Important rule |
| --- | --- | --- |
| Owned copies | `ItemInventory.addItem()`, `removeItem()`, `getItemCount()`, `getItems()`, `replaceItems()` | Duplicates and acquisition order are retained. `getItems()` returns an immutable snapshot. |
| Run bridge | `PlayerRunState.addOwnedItem()`, `getOwnedItemCount()`, `getOwnedItems()`, `useBattleItem()`, `applyTo()` | The run holds ownership; a new entity receives effects once, not on every UI refresh. |
| Normal reward | `RewardService.claimRunReward()` adds the chosen item after selection. | A displayed offer is not an acquisition. The normal pool is the five items listed below, not curses/event health items. |
| Save/load | `GameStateSnapshotProvider` writes enum names to `PlayerSaveData.ownedItems`; `SaveGameRestoreService` validates and restores them. | Copies survive a save/reload; a legacy save with no item field restores an empty list. Save implementation has its own team ownership. |

The old single `pendingReward` slot and the old claim that `PlayerRunState` directly owns a raw `List<ItemType>` are historical. Current production code uses `ItemInventory` as its collection.

## The five ordinary reward items
| Player name (code name) | When it acts | Effect / limit | Popup state |
| --- | --- | --- | --- |
| Shard of Fortune (`LUCKY_COIN`) | On a chosen Gold reward | One copy adds 10% of the balance **after** the base reward, rounded and capped at +20; consumes that one copy. | `ON GOLD` |
| Ember of the Divine (`ENERGY_CRYSTAL`) | Each new battle entity | +1 max Energy per copy; overall max Energy at most 5. | `PASSIVE` |
| Relic of Commerce (`MERCHANTS_FAVOR`) | Shop pricing | 10% discount per copy, maximum 50%; applied once to the price. | `PASSIVE` |
| Aegis Fragment (`IRON_AEGIS`) | Successful player-turn use | +5 Armour; remove one copy. | `USE` |
| Blessed Crest (`WARRIORS_CREST`) | Successful player-turn use | Attempt +1 Strength; Brand of the Damned may reduce the actual gain to 0. Remove one copy. | `USE` |

`RewardGenerator` rolls Gold uniformly from 20–30 and draws an ordinary item from nine pool slots: two each for Shard, Relic, Aegis and Crest, one for Ember. A Card option can be offered separately. Curses, Draught of Ambrosia and Eternal Vitality are **not** in this normal item pool. For the event/curse item rules, see [Curse Items](Curse-Items) and [#447](https://github.com/UQcsse3200/2026-studio-3/issues/447).

### Shard of Fortune: preview and claim
`PlayerRunState.calculateLuckyCoinBonus(baseAmount)` is a **read-only preview**. `claimGoldReward(baseAmount, true)` applies the same formula and consumes exactly one Shard. Two Shards do not double a single Gold claim; the second remains for a future claim. Choosing Item/Card consumes none.

| Starting Gold | Base Gold reward | Subtotal | Bonus | Result |
| ---: | ---: | ---: | ---: | ---: |
| 50 | 30 | 80 | 8 | **88 Gold, one Shard consumed** |
| 200 | 25 | 225 | 20 (cap) | **245 Gold, one Shard consumed** |

## Inventory popup: what the player sees
`InventoryPopupComponent.refresh()` reads current copies from `PlayerRunState` whenever it opens. Rows use a fixed compact layout: 590-wide panel, 56-size cutout icon, name, short **effective stacked value**, quantity and a status/action. Three rows are visible before scrolling. Curse values are distinguished by colour and `CURSE`; positive passive items use `PASSIVE`; Shard uses `ON GOLD`; consumables show `USE`, enabled only when their turn/condition permits it. A disabled `USE` action has a muted label and cannot consume an item.

<img src="images/team7-inventory/inventory-popup-statuses.png" width="520" alt="In-game inventory showing Shard of Fortune x3 with ON GOLD, Relic of Commerce x1 with PASSIVE, and Blessed Crest x2 with a disabled USE button">

*In-game inventory example: owned counts and three activation states. The muted USE button is unavailable in this context. This image shows positive items, not CURSE styling or curse-effect verification.*

The brief use cue reports the **actual** applied gain. For example, if Brand cancels Blessed Crest's +1 Strength, the cue shows +0 rather than claiming +1. The curse reduction cue is temporary and non-modal. The popup is available in battle and read-only where there is no valid player-turn use; the Item Library supplies longer descriptions.

Artwork is mapped through `ItemArtwork`: inventory/reward UI use transparent `images/ui/item-cutouts/` assets, while the Item Library uses the framed `images/ui/` versions. This avoids a second item border inside reward cards.

## Event-only items and ownership boundary
- `ETERNAL_VITALITY`: the elite Ancient Temple outcome calls `PlayerRunState.grantEternalVitality()`; each copy adds 20 max Health and immediately fully heals. It is retained in inventory. The UI displays it, but the random event selection is not a normal battle reward.
- `AMBROSIA_FLASK`: battle `USE` restores up to 20 Health, consumes one copy and is unavailable at full Health. The item/use/UI/save path is implemented. A particular Chance Event grant for it was **not verified in the current main source** when this page was updated; Team 2 owns that event path. Do not present it as an end-to-end event demo without checking the latest integration.
- Four curse items are labelled `CURSE`, stack their penalties and are documented on [Curse Items](Curse-Items). Their penalty logic is not produced by opening the inventory UI.

## Save, restore and avoiding double effects
The save file stores owned enum names (not pre-applied passive bonuses). Restore validates names before changing the run. When `applyTo()` runs for a newly created player, it rebuilds derived effects. Eternal Vitality already changed the durable max-Health snapshot when acquired, so it must **not** add another 20 on every recreation. Ember and Ashen Ember are combined as one net Energy adjustment to avoid order-dependent results. Combat consumables remain owned until successful use, then one copy is removed. This is why the popup reads state rather than applying effects.

## Code and tests for an interview

| Interview question | Jump to source |
|---|---|
| Where are owned copies stored? | [ItemInventory.java](https://github.com/UQcsse3200/2026-studio-3/blob/main/source/core/src/main/com/csse3200/game/rewards/ItemInventory.java) |
| Where are item claims, uses and restoration handled? | [PlayerRunState.java](https://github.com/UQcsse3200/2026-studio-3/blob/main/source/core/src/main/com/csse3200/game/maps/PlayerRunState.java#L82) — `claimGoldReward()`, `addOwnedItem()`, `grantEternalVitality()`, `useBattleItem()`, `applyTo()`, `captureFrom()` |
| How are normal reward options generated and claimed? | [RewardGenerator.java](https://github.com/UQcsse3200/2026-studio-3/blob/main/source/core/src/main/com/csse3200/game/rewards/RewardGenerator.java), [RewardService.java](https://github.com/UQcsse3200/2026-studio-3/blob/main/source/core/src/main/com/csse3200/game/rewards/RewardService.java#L88) |
| How is an item's effect dispatched? | [ItemEffectApplier.java](https://github.com/UQcsse3200/2026-studio-3/blob/main/source/core/src/main/com/csse3200/game/rewards/ItemEffectApplier.java) |
| How is the popup built and refreshed? | [InventoryPopupComponent.java](https://github.com/UQcsse3200/2026-studio-3/blob/main/source/core/src/main/com/csse3200/game/components/battle/InventoryPopupComponent.java) |
| Which icon variant appears? | [ItemArtwork.java](https://github.com/UQcsse3200/2026-studio-3/blob/main/source/core/src/main/com/csse3200/game/ui/ItemArtwork.java), [ItemIconView.java](https://github.com/UQcsse3200/2026-studio-3/blob/main/source/core/src/main/com/csse3200/game/ui/ItemIconView.java) |
| How are items saved/restored? | [PlayerSaveData.java](https://github.com/UQcsse3200/2026-studio-3/blob/main/source/core/src/main/com/csse3200/game/save/PlayerSaveData.java), [GameStateSnapshotProvider.java](https://github.com/UQcsse3200/2026-studio-3/blob/main/source/core/src/main/com/csse3200/game/save/GameStateSnapshotProvider.java), [SaveGameRestoreService.java](https://github.com/UQcsse3200/2026-studio-3/blob/main/source/core/src/main/com/csse3200/game/save/SaveGameRestoreService.java) |

Focused tests include `ItemInventoryTest`, `PlayerRunStateTest`, `RewardGeneratorTest`, `RewardServiceTest`, `ItemEffectApplierTest`, `InventoryPopupComponentTest`, `PlayerSaveDataTest` and `PlayerItemEffectsSaveTest`. These verify logic/UI units; use a current gameplay capture for the final visual layout.

**Related integration:** [PR #327](https://github.com/UQcsse3200/2026-studio-3/pull/327) (Sprint 3) and [PR #479](https://github.com/UQcsse3200/2026-studio-3/pull/479) (Sprint 4 UI/event items). The in-game capture above documents the current positive-item popup layout; no older mockup is presented as final visual evidence here.
