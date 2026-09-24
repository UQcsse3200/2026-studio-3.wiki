# Team 7 — Inventory and Item Persistence

## Overview

This feature introduces a reusable inventory structure for storing the items owned by the player during a run.

Previously, reward items were applied as temporary effects through a single pending reward value. This meant that item effects could be lost when the current player entity or battle screen was disposed. The new implementation stores all owned items in the shared run state and reapplies their effects whenever a new player entity is created.

The feature currently supports:

- Lucky Coin
- Energy Crystal
- Merchant's Favor
- Iron Aegis
- Warrior's Crest
- Persistent item effects between battles
- Multiple copies of the same item
- Gold reward bonuses
- Shop discounts
- Maximum energy bonuses
- An inventory popup displaying owned items

---

## Goals

The main goals of this Sprint 3 work are:

1. Introduce a reusable inventory data structure.
2. Persist owned items for the duration of a run.
3. Support multiple copies of the same item.
4. Reapply item effects whenever the player entity is recreated.
5. Connect Lucky Coin to the gold reward system.
6. Connect Merchant's Favor to the shop system.
7. Display the player's items through the battle inventory UI.
8. Provide a foundation for expanding the reward item pool.

---

## Architecture

The inventory system is divided into four main responsibilities:

```text
Reward selection
      |
      v
PlayerRunState
      |
      v
ItemInventory
      |
      v
ItemEffectApplier
      |
      v
Player components
```

### Reward Selection

When the player claims an item reward, the selected `ItemType` is added to the player's persistent inventory.

### PlayerRunState

`PlayerRunState` owns the inventory for the current run. It provides the integration point between rewards, battle screens, shops and the player entity.

### ItemInventory

`ItemInventory` stores the ordered collection of items currently owned by the player. It is independent of any specific item effect and can therefore support new item types added in later sprints.

### ItemEffectApplier

`ItemEffectApplier` maps an `ItemType` to its gameplay effect and applies that effect to a newly created player entity.

---

## ItemInventory

`ItemInventory` is the shared data structure used to represent the items held by the player during a run.

It supports:

- Adding an item
- Removing one copy of an item
- Checking whether an item is owned
- Counting copies of an item
- Retrieving an immutable item snapshot
- Preserving item acquisition order
- Storing duplicate items for stacking effects

Example:

```java
ItemInventory inventory = new ItemInventory();

inventory.add(ItemType.LUCKY_COIN);
inventory.add(ItemType.LUCKY_COIN);
inventory.add(ItemType.ENERGY_CRYSTAL);

int luckyCoins = inventory.count(ItemType.LUCKY_COIN);
// luckyCoins == 2
```

The returned item list is immutable so external code cannot accidentally modify the persistent run state.

---

## PlayerRunState Integration

`PlayerRunState` owns the `ItemInventory` and exposes inventory operations to the rest of the game.

Important operations include:

```java
addOwnedItem(ItemType item);
removeOwnedItem(ItemType item);
hasOwnedItem(ItemType item);
getOwnedItemCount(ItemType item);
getOwnedItems();
```

When a gameplay screen creates a new player entity, the persisted state is applied using:

```java
playerState.applyTo(player);
```

This restores:

- Current health
- Maximum health
- Gold
- Owned item effects

Each owned item is passed through `ItemEffectApplier`:

```java
for (ItemType item : ownedItems) {
  ItemEffectApplier.applyItemEffect(item, player);
}
```

This replay is required because a new player entity and new components are created for each battle.

The player state must only be applied once during player creation. Applying it again in another game area or screen would cause stackable item effects to be counted twice.

---

## Reward Claiming

Rewards can be either gold or items.

### Gold Rewards

When a gold reward is claimed:

1. The current Lucky Coin multiplier is read.
2. The final gold amount is calculated.
3. The result is added directly to `PlayerRunState`.
4. The updated amount persists when the player changes screens.

```text
Base reward
    +
Lucky Coin bonus
    |
    v
PlayerRunState gold
```

### Item Rewards

When an item reward is claimed:

1. The selected `ItemType` is added to `ItemInventory`.
2. The item remains owned for the rest of the run.
3. Its effect is reapplied whenever a new player entity is created.
4. The inventory popup displays the updated item count.

The persistent inventory replaces the earlier single-item `pendingReward` approach for durable item ownership.

---

## Gold UI Event

Gold changes are communicated to the player UI through the following event:

```text
updateMoney
```

`InventoryComponent` triggers the event whenever its gold value changes:

```java
entity.getEvents().trigger("updateMoney", gold);
```

`PlayerStatsTopDisplay` listens for the same event and updates the visible gold amount.

Using one shared event name prevents the stored gold value and the displayed value from becoming inconsistent.

---

## Supported Items

### Lucky Coin

**Effect:** Increases gold received from rewards by 10% per copy.

```text
1 Lucky Coin  = +10% gold rewards
2 Lucky Coins = +20% gold rewards
3 Lucky Coins = +30% gold rewards
```

Lucky Coin affects future gold rewards and persists between battles.

The final reward is calculated once:

```java
finalGold = Math.round(baseGold * (1 + goldBonusMultiplier));
```

The bonus must not be applied again when the gold value is restored to a new player entity.

### Energy Crystal

**Effect:** Increases the player's maximum energy by 1 per copy.

```text
1 Energy Crystal  = +1 maximum energy
2 Energy Crystals = +2 maximum energy
```

The effect is reapplied each time the player entity is created.

Energy Crystal affects energy rather than health.

### Merchant's Favor

**Effect:** Applies a 10% shop discount per copy.

```text
1 Merchant's Favor   = 10% discount
2 Merchant's Favors  = 20% discount
3 Merchant's Favors  = 30% discount
4 Merchant's Favors  = 40% discount
5+ Merchant's Favors = 50% discount
```

The maximum discount is 50%.

```java
discount = Math.min(itemCount * 0.10f, 0.50f);
```

The map shop reads the discount through the shared player-state gateway. This ensures the shop uses the same persistent run state as the reward and battle systems.

### Iron Aegis

**Effect:** Grants 5 Armour at the start of each battle per copy.

```text
1 Iron Aegis = +5 starting Armour
2 Iron Aegis = +10 starting Armour
```

`IronAegisEffect` applies the bonus to `CombatStatsComponent` when the player entity is created. Duplicate copies stack.

### Warrior's Crest

**Effect:** Grants 1 Strength at the start of each battle per copy.

```text
1 Warrior's Crest  = +1 starting Strength
2 Warrior's Crests = +2 starting Strength
```

`WarriorsCrestEffect` adds to existing Strength instead of replacing it. Card-granted Strength is also additive, so card effects do not overwrite the item bonus.

---

## Inventory UI

The inventory popup is available from the battle interface and displays the items currently owned by the player.

Each item entry contains:

- Item icon
- Formatted item name
- Number of copies owned
- Current stacked effect
- A quantity badge

The popup also displays:

- Total number of items
- Total number of distinct item types
- A close button
- An ESC-key close action
- A scrollable item list

Example:

```text
INVENTORY

5 Items | 3 Types

Lucky Coin                         x2
+20% Gold Rewards

Energy Crystal                     x1
+1 Max Energy

Merchant's Favor                   x2
+20% Shop Discount | Max 50%
```

The UI reads directly from `PlayerRunState` whenever it opens, ensuring it does not display stale inventory information.

### Visual Design

The inventory popup uses a dark pixel-art style consistent with the battle screen.

Its visual elements include:

- A dark navy textured panel
- A thin antique-copper frame
- Small metal corner decorations
- Dedicated item icons
- Low-contrast separators
- Muted cream text
- Copper quantity badges
- A centred title and item summary
- A centred ESC close prompt

The UI artwork is stored under:

```text
core/assets/images/ui/
```

Current inventory assets include:

```text
inventory-panel.png
lucky-coin.png
energy-crystal.png
merchants-favor.png
iron-aegis.png
warriors-crest.png
```

---

## Screen Integration

The inventory popup is created in `BattleScreen`.

The required inventory textures are loaded before the UI is created. The popup then receives the current `RunState`.

```java
PopupDisplay itemInventory = new PopupDisplay("");
itemInventory.setMinSize(470f, 360f);

InventoryPopupComponent inventoryPopup =
    new InventoryPopupComponent(game.getRunState(), itemInventory);
```

The popup uses its own entity so that its component lifecycle does not interfere with another popup or battle UI entity.

The popup supports two close interactions:

```text
On-screen close button
ESC keyboard input
```

---

## Save and Load Considerations

### Live-run persistence

Health, maximum health and gold are stored directly in `PlayerRunState`. Owned items remain in the run-scoped `ItemInventory` while screens and player entities are recreated. Gold bonus, shop discount, maximum-energy, Armour and Strength bonuses are derived by replaying the owned items.

```text
Direct run values:
- Health
- Maximum health
- Gold
- Owned items

Derived item values:
- Gold bonus multiplier
- Shop discount
- Maximum energy
- Starting Armour
- Starting Strength
```

### Pending save-file integration

The current save DTO does **not** serialize the owned-item list. Items persist across battles during a live run, but saving, closing the application and loading will lose them.

The remaining save integration must:

1. store item identifiers with an empty-list default for older saves;
2. preserve duplicate copies and acquisition order;
3. validate unknown or null item identifiers before changing live state;
4. restore the complete list before the next player entity is created;
5. test save/load round trips, legacy saves and invalid item data.

This change affects the shared save schema and must be coordinated with the save-system owner.

---

## Adding a New Item

To add another reward item:

1. Add the item to `ItemType`.

```java
public enum ItemType {
  LUCKY_COIN,
  ENERGY_CRYSTAL,
  MERCHANTS_FAVOR,
  NEW_ITEM
}
```

2. Implement its item effect.

```java
public final class NewItemEffect {
  public static void apply(Entity player) {
    // Apply the item effect.
  }
}
```

3. Register the effect in `ItemEffectApplier`.

```java
case NEW_ITEM -> NewItemEffect.apply(player);
```

4. Add the item to the reward item pool.

5. Add its formatted display name.

6. Add its effect description to the inventory UI.

7. Add its icon to:

```text
core/assets/images/ui/
```

8. Load the icon before the inventory popup is created.

9. Add tests covering:

- First application
- Multiple copies
- Persistence across battles
- Interaction with related systems
- Any stacking limit

---

## Testing

The implementation is covered by tests for:

- Adding items
- Removing one item copy
- Counting duplicate items
- Rejecting null items
- Returning immutable inventory snapshots
- Preserving acquisition order
- Reapplying items to newly created player entities
- Persisting item effects across multiple battles
- Stacking multiple items
- Lucky Coin gold bonuses
- Energy Crystal maximum-energy increases
- Merchant's Favor discounts
- Merchant's Favor's 50% cap
- Gold reward integration
- Gold UI update events
- Shop discount integration
- Iron Aegis Armour application and stacking
- Warrior's Crest Strength application and stacking
- Additive interaction between item Strength and card Strength
- Five-item reward-pool generation
- Item-specific inventory and reward UI data

Tests can be run with:

```bash
./gradlew test
```

Formatting can be applied with:

```bash
./gradlew spotlessApply
```

---

## Team Coordination

This work integrates several Team 7 systems:

- Reward generation
- Reward claiming
- Player run state
- Item persistence
- Battle player creation
- Gold UI updates
- Shop discounts
- Inventory display

The inventory UI and initial shop gateway integration were developed on:

```text
Feature7-Inventory
```

The reusable inventory structure, reward integration, Lucky Coin persistence and inventory UI improvements were completed on:

```text
feature/reward-item-pool-expansion
```

Changes to shared event names, player-state gateways or item-effect values should be coordinated with the owners of the battle UI and shop systems before merging.

---

## Sprint 3 Contributions

The following work was completed as part of this Sprint 3 task:

- [x] Fixed gold UI updates by standardising the `updateMoney` event.
- [x] Connected gold rewards to `PlayerRunState`.
- [x] Added the reusable `ItemInventory` structure.
- [x] Added item add, remove, count and query operations.
- [x] Added support for duplicate and stackable items.
- [x] Reapplied owned item effects when a new player entity is created.
- [x] Connected Lucky Coin to gold reward calculation.
- [x] Persisted Lucky Coin across battles.
- [x] Integrated Energy Crystal with the shared inventory.
- [x] Integrated Merchant's Favor with the shared inventory.
- [x] Connected Merchant's Favor to the shop discount system.
- [x] Applied a 10% discount per Merchant's Favor.
- [x] Applied a maximum shop discount of 50%.
- [x] Added a battle inventory popup.
- [x] Added item names, descriptions, quantities and icons.
- [x] Added dedicated artwork for the supported items.
- [x] Added Iron Aegis and Warrior's Crest to the reward pool.
- [x] Implemented stackable Armour and Strength effects.
- [x] Made card-granted Strength additive with item Strength.
- [x] Added icons and descriptions for both new items.
- [x] Redesigned the victory reward screen with item-specific presentation.
- [x] Added close-button and ESC-key support.
- [x] Added and updated unit and integration tests.
- [x] Updated Wiki documentation.

---

## Dependencies

- [x] Builds on the Team 7 inventory UI and shop integration work from `Feature7-Inventory`.
- [x] Coordinates with the shop system through the existing player-state gateway.
- [x] Uses `PlayerRunState` as the shared state between rewards, battles and shops.
- [x] Uses `ItemEffectApplier` to apply passive item effects.
- [x] Uses the existing battle UI skin and resource-loading system.

---

## Current Limitations

- The inventory currently displays items but does not allow the player to equip, consume or discard them.
- Item order is based on acquisition order rather than category or rarity.
- All existing items are passive and remain active for the entire run.
- New item types still require explicit registration in `ItemEffectApplier`.
- Inventory data must be included in the final save schema to survive a complete application restart.
- Owned items are not yet included in the save-file schema, so they do not survive a complete application restart.

---

## Future Work

Planned follow-up work includes:

- Saving and loading the complete item inventory
- Adding item rarity or reward weighting
- Adding tooltips or longer item descriptions
- Adding categories or sorting if the item pool becomes larger
- Extending the item pool in later sprints
- Updating tests and documentation as new items are added

---

## Related Issues

- Team 7 feature issue: #267
- Gold reward and Lucky Coin integration: #271
- Inventory UI and item-effect persistence: #281
- Generic item inventory and reward item pool: #311
- Persistent item inventory integration: #316

---

## Related Branches

```text
Feature7-Inventory
feature/reward-item-pool-expansion
```

---

## Checklist

- [x] My code follows the style guidelines of this project.
- [x] I have performed a self-review of my code.
- [x] My changes generate no new warnings.
- [x] I have added tests that prove the inventory and item effects work.
- [x] New and existing unit tests pass locally.
- [x] Wiki documentation has been updated.