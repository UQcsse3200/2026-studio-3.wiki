# Reward System

**Team 7**  
**Related work:** #271, #281, #311, #316

## Overview

The reward system creates one gold option and one item option after a battle. The victory screen displays both choices, and the selected reward is written directly to the run-scoped `PlayerRunState` before returning to the map.

The player entity is recreated for each battle. Base values such as health and gold are stored directly in `PlayerRunState`. Item-derived values are reconstructed from the shared `ItemInventory`: every owned item is replayed through `ItemEffectApplier` exactly once when the new player entity is created.

This replaces the previous single-`pendingReward` design. Items now remain active across battle and screen transitions for the whole live run.

## Responsibilities

- **Reward generation:** `RewardService`, `RewardGenerator`, `RewardOption`, and `RewardType` decide which rewards are offered.
- **Reward presentation and claiming:** `RewardDisplay` renders the victory panel and stores the selected reward in `PlayerRunState`.
- **Owned-item data:** `ItemInventory` stores all `ItemType` entries, including duplicate copies used for stacking.
- **Effect application:** `PlayerRunState.applyTo(Entity)` restores base values and dispatches every owned item through `ItemEffectApplier`.
- **Inventory presentation:** `InventoryPopupComponent` displays item icons, names, quantities, and effect descriptions.

## Reward Generation API

| Method | Behaviour |
|---|---|
| `RewardService.generateRewardOptions(float)` | Returns one finalised gold option and one item option. |
| `RewardGenerator.generateGoldRewardOption(float)` | Rolls 20–30 base gold and applies the supplied Lucky Coin multiplier once. |
| `RewardGenerator.generateItemRewardOption()` | Selects uniformly from the explicit five-item reward pool. |
| `RewardService.claimReward(Entity, RewardOption)` | Applies a reward to a live entity for isolated use and tests. The live victory-screen flow writes to `PlayerRunState` instead. |
| `ItemEffectApplier.applyItemEffect(ItemType, Entity)` | Dispatches an item to its matching `ItemEffect` implementation. |

### Gold calculation

`RewardDisplay.create()` reads the current multiplier from `PlayerRunState.getGoldBonusMultiplier()` and passes it into reward generation:

`finalGold = round(baseGold * (1 + luckyCoinMultiplier))`

The generated `RewardOption.goldAmount` is already final. Claiming adds that value directly to `PlayerRunState`, so the multiplier is not applied a second time.

## Generic Item Inventory

`ItemInventory` is the shared run-scoped collection for all reward items. It supports:

- adding one item;
- removing one copy;
- checking whether an item is owned;
- counting duplicate copies;
- returning a read-only item list for UI and effect replay.

`PlayerRunState` owns one `ItemInventory`. Gold bonus and shop discount are derived from item counts instead of being independent mutable state:

- Lucky Coin multiplier: `count(LUCKY_COIN) * 0.10`;
- Merchant's Favor discount: `min(count(MERCHANTS_FAVOR) * 0.10, 0.50)`.

## Item Pool and Effects

| Item | Category | Effect per copy | Stacking |
|---|---|---|---|
| `LUCKY_COIN` | Economy | +10% gold from generated post-battle gold rewards | Unlimited |
| `ENERGY_CRYSTAL` | Combat resource | +1 maximum energy | Unlimited |
| `MERCHANTS_FAVOR` | Economy | +10% shop discount | Capped at 50% |
| `IRON_AEGIS` | Defence | +5 Armour at battle start | Unlimited |
| `WARRIORS_CREST` | Offence | +1 Strength at battle start | Unlimited |

### Lucky Coin

`LuckyCoinEffect` updates the live inventory multiplier when item effects are replayed. Gold generation uses the durable item count through `PlayerRunState.getGoldBonusMultiplier()`. The bonus is included exactly once in the displayed and claimed gold amount.

### Energy Crystal

`EnergyCrystalEffect` increases maximum energy by one for each owned copy. Replaying the effect on every newly created battle entity keeps the bonus active across battles.

### Merchant's Favor

`MerchantsFavorEffect` adds a 10% shop discount for each copy. The effective value is capped at 50%. The map shop reads the real value through the existing player-state gateway.

### Iron Aegis

`IronAegisEffect` adds five Armour to `CombatStatsComponent` when the battle entity is created. Multiple copies add their bonuses independently.

### Warrior's Crest

`WarriorsCrestEffect` adds one Strength at battle start. If Strength already exists, the effect adds to its current value. Card-granted Strength is also additive, so card effects do not overwrite the item bonus.

## Runtime Flow

| Step | Behaviour | Main class |
|---|---|---|
| 1. Battle ends | The game opens the victory screen. | `BattleActions` / `EndBattleScreen` |
| 2. Rewards are generated | Current Lucky Coin multiplier is supplied; one gold and one item option are produced. | `RewardDisplay` / `RewardService` |
| 3. Options are shown | The themed victory panel displays the correct title, icon, description, and final gold value. | `RewardDisplay` |
| 4. Reward is claimed | Gold calls `PlayerRunState.addGold()`; an item calls `PlayerRunState.addOwnedItem()`. | `RewardDisplay.claimOption()` |
| 5. Map resumes | `rewardClaimed` and `RETURN_TO_MENU_EVENT` are emitted. | `RewardDisplay` |
| 6. A new battle starts | The player factory creates an entity and calls `PlayerRunState.applyTo()` once. | `PlayerFactory` |
| 7. Effects are rebuilt | Health and gold are restored, derived economy values are reset, and every owned item effect is replayed. | `PlayerRunState` / `ItemEffectApplier` |

### Important invariant

`PlayerRunState.applyTo(Entity)` must run exactly once for each newly created player entity. Calling it twice on the same entity would replay stackable effects twice.

## UI

### Victory reward screen

The victory screen uses a dark metal and gold theme. Each option is rendered as a selectable card with:

- a reward-specific icon;
- the final generated value or item name;
- a concise effect description;
- hover feedback and a centred SELECT label.

Gold uses its own gold-bag icon. Lucky Coin has a separate coin icon. All five item types have dedicated assets.

### Inventory popup

The inventory popup groups duplicate items and displays:

- icon;
- formatted name;
- quantity;
- concise effect text based on the total owned count.

The popup supports both its close button and the ESC key.

## Events

| Event | Purpose |
|---|---|
| `updateMoney` | Refreshes gold UI when `InventoryComponent` gold changes. |
| `updateEnergy` | Refreshes energy UI after maximum/current energy changes. |
| `rewardClaimed` | Signals that the player selected a reward. |
| `EndBattleDisplay.RETURN_TO_MENU_EVENT` | Returns from the victory screen to the map. |

## Persistence Scope

### Implemented

Owned items and their effects persist across screen disposal and battle transitions during the current run. Duplicate copies remain in the run-scoped `ItemInventory` and are replayed on each new player entity.

### Pending save/load integration

The save DTO currently stores health, maximum health, gold, and piety, but it does not serialize owned items. Saving, closing the game, and loading therefore loses the item list.

The remaining integration work is to:

1. add owned item identifiers to the player save data with an empty-list default for older saves;
2. capture the item list when creating a save snapshot;
3. validate and restore the complete item list during load;
4. preserve duplicate copies;
5. test round trips, legacy saves, and invalid item identifiers.

This work must be coordinated with the save-system owner because it changes the shared save schema.

## Validation

Automated coverage includes:

- inventory add/remove/count behaviour;
- duplicate item stacking;
- cross-battle effect replay;
- Lucky Coin gold calculation;
- Merchant's Favor cap;
- Iron Aegis Armour stacking;
- Warrior's Crest Strength stacking and card integration;
- reward option generation and claiming;
- inventory formatting and UI-supporting data.

The full automated test suite passes locally. Final manual regression testing remains for the complete reward → inventory → next battle → shop → save/load flow.

## Related Documentation

- [Economy System](/UQcsse3200/2026-studio-3/wiki/Economy-System)
- [Energy System](/UQcsse3200/2026-studio-3/wiki/Energy-System)
- [Combat Stats System](/UQcsse3200/2026-studio-3/wiki/Combat%E2%80%90Stats%E2%80%90System)
- [Game Screens](/UQcsse3200/2026-studio-3/wiki/Game-Screens)
- [Event System](/UQcsse3200/2026-studio-3/wiki/Events)
