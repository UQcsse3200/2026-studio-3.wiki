# Team 7 — Inventory and Item Persistence

## Overview

This feature introduces a reusable inventory structure for storing the items owned by the player during a run.

Previously, reward items were applied as temporary effects through a single pending reward value. This meant that item effects could be lost when the current player entity or battle screen was disposed. The new implementation stores all owned items in the shared run state. Persistent passive effects are replayed whenever a new player entity is created, while active combat items remain in the inventory until the player chooses to use them.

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
4. Reapply persistent passive effects whenever the player entity is recreated.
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

`ItemEffectApplier` maps each `ItemType` to its gameplay effect. Persistent passive items are applied during player creation, while battle consumables call the same effect mapping only after a valid player-turn use action.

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

inventory.addItem(ItemType.LUCKY_COIN);
inventory.addItem(ItemType.LUCKY_COIN);
inventory.addItem(ItemType.ENERGY_CRYSTAL);

int luckyCoins = inventory.getItemCount(ItemType.LUCKY_COIN);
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
- Persistent passive item effects

Each owned item is passed through `ItemEffectApplier`:

```java
for (ItemType item : itemInventory.getItems()) {
  if (item != ItemType.LUCKY_COIN && !item.isBattleConsumable()) {
    ItemEffectApplier.applyItemEffect(item, player);
  }
}
```

This replay is required because a new player entity and new components are created for each battle.

The player state must only be applied once during player creation. Applying it again in another game area or screen would cause stackable item effects to be counted twice.

---

## Reward Claiming

Rewards can be either gold or items.

### Gold Rewards

When a gold reward is claimed:

1. The base reward is added to the player's current gold to form a subtotal.
2. If at least one Lucky Coin is owned, one copy is consumed.
3. The Lucky Coin bonus is 10% of the subtotal, rounded to the nearest integer and capped at 20 gold.
4. The subtotal and bonus are stored directly in `PlayerRunState`.
5. The reward card previews the base reward, Lucky Coin bonus and final total before selection.

```text
subtotal = currentGold + baseReward
luckyBonus = min(round(subtotal × 10%), 20)
finalGold = subtotal + luckyBonus
```

### Item Rewards

When an item reward is claimed:

1. The selected `ItemType` is added to `ItemInventory`.
2. Passive items remain owned for the run; consumable items remain owned until they are used.
3. Persistent passive effects are replayed whenever a new player entity is created.
4. Active battle items remain stored until the player uses them during a valid player turn.
5. The inventory popup displays the updated item count and action state.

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

**Effect:** A reward consumable that is used only when the player selects a gold reward.

- Selecting an item reward does not consume Lucky Coin.
- A gold claim consumes at most one Lucky Coin.
- Multiple copies are used across separate future gold claims rather than stacking on one claim.
- The bonus is 10% of `currentGold + baseReward`, capped at +20 gold.

```java
int subtotal = currentGold + baseReward;
int luckyBonus = Math.min(Math.round(subtotal * 0.10f), 20);
int finalGold = subtotal + luckyBonus;
```

The reward card displays the calculated gain and resulting total before the player selects it.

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

**Effect:** A player-turn combat consumable that grants +5 Armour when used.

- It remains in the inventory until the player presses **USE**.
- It cannot be used during the enemy turn.
- One successful use removes one copy from the inventory.
- A pixel-style notification confirms **IRON AEGIS USED — +5 ARMOUR**.

### Warrior's Crest

**Effect:** A player-turn combat consumable that grants +1 Strength for the current battle when used.

- It remains in the inventory until the player presses **USE**.
- It cannot be used during the enemy turn.
- One successful use removes one copy from the inventory.
- The effect adds to existing Strength rather than replacing it.
- A pixel-style notification confirms **WARRIOR'S CREST USED — +1 STRENGTH**.

---

## Inventory UI

The inventory popup is available from the battle interface and displays the items currently owned by the player.

Each item entry contains:

- Item icon
- Formatted item name
- Number of copies owned
- Short effect description
- Quantity displayed beside the item name
- A right-side action state: `USE`, `PASSIVE`, or `ON GOLD`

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

Lucky Coin x2                         ON GOLD
+10% Total Gold on claim | Max +20

Energy Crystal x1                       PASSIVE
+1 Max Energy

Merchant's Favor x2                     PASSIVE
+10% Shop Discount | Max 50%

Iron Aegis x2                               USE
+5 Armour when used

Warrior's Crest x1                         USE
+1 Strength when used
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

Health, maximum health and gold are stored directly in `PlayerRunState`. Owned items remain in the run-scoped `ItemInventory` while screens and player entities are recreated. Maximum-energy and shop-discount effects are rebuilt from passive items. Lucky Coin is evaluated during a gold claim, while Iron Aegis and Warrior's Crest apply only when actively used.

```text
Direct run values:
- Health
- Maximum health
- Gold
- Owned items

Derived item values:
- Lucky Coin claim bonus
- Shop discount
- Maximum energy
- Armour granted by an active Iron Aegis use
- Strength granted by an active Warrior's Crest use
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
Animation&item&cardupgrade
```

Changes to shared event names, player-state gateways or item-effect values should be coordinated with the owners of the battle UI and shop systems before merging.

---

## Sprint 3 Contributions

The following work was completed as part of this Sprint 3 task:

- [x] Fixed gold UI updates by standardising the `updateMoney` event.
- [x] Connected gold rewards and item ownership to `PlayerRunState`.
- [x] Added the reusable `ItemInventory` structure with add, remove, count and immutable query operations.
- [x] Added support for duplicate and stackable items.
- [x] Reapplied persistent passive effects once when a new player entity is created.
- [x] Implemented Lucky Coin claim preview, +10% subtotal calculation, +20 cap and one-copy consumption.
- [x] Integrated Energy Crystal and Merchant's Favor as persistent passive items.
- [x] Connected Merchant's Favor to the shop system with a 10% per-copy discount and 50% cap.
- [x] Added Iron Aegis and Warrior's Crest to the reward pool.
- [x] Added player-turn `USE` actions and one-copy consumption for both combat items.
- [x] Added +5 Armour and +1 current-battle Strength effects with pixel-style feedback.
- [x] Added a themed battle inventory popup with icons, quantities, descriptions and action states.
- [x] Redesigned the victory reward screen with item-specific presentation and real Lucky Coin totals.
- [x] Added close-button and ESC-key support.
- [x] Added and updated unit and integration tests.
- [x] Ran the complete test suite, Spotless check and desktop compilation successfully.
- [x] Updated Wiki documentation.

## Dependencies

- [x] Builds on the Team 7 inventory UI and shop integration work from `Feature7-Inventory`.
- [x] Coordinates with the shop system through the existing player-state gateway.
- [x] Uses `PlayerRunState` as the shared state between rewards, battles and shops.
- [x] Uses `ItemEffectApplier` to apply passive item effects.
- [x] Uses the existing battle UI skin and resource-loading system.

---

## Current Limitations

- Iron Aegis and Warrior's Crest can be consumed during the player turn; other items cannot be manually discarded.
- Item order is based on acquisition order rather than category or rarity.
- Energy Crystal and Merchant's Favor are persistent passives; Lucky Coin is consumed on a gold claim.
- New item types still require explicit registration in `ItemEffectApplier`.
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
Animation&item&cardupgrade
```

---

## Checklist

- [x] My code follows the style guidelines of this project.
- [x] I have performed a self-review of my code.
- [x] My changes generate no new warnings.
- [x] I have added tests that prove the inventory and item effects work.
- [x] New and existing unit tests pass locally.
- [x] Wiki documentation has been updated.