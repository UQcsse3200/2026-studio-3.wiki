Team 7 | Core API: stable, Settlement flow: stable, Card upgrade: not implemented | Issues: #143, #133
 
Overview
 
This page describes the post-battle reward system: how rewards are generated, displayed to the player, claimed, and applied. The system is split across two owners:
 
- **Rewards Logic & Data** (Keira) — `RewardService`, `RewardGenerator`, `RewardOption`, `RewardType`. Decides *what* gets rewarded.
- **Settlement UI & Process Link** (Team 7 / Celeste) — `RewardDisplay`, plus the `RunState`/`BattleScreen`/`EndBattleScreen` wiring. Decides *how* the reward is shown, claimed, and carried across screens.
There is no live player entity at the point a reward is claimed — switching screens destroys the player entity (confirmed with Team 3). The reward is therefore stashed in `RunState` and only actually applied once the *next* battle's player entity exists. This is the single most important thing to know before touching this system.
 
Quick Start
 
Real game (from EndBattleScreen)
 
```java
RewardService rewardService = new RewardService();
ui.addComponent(new RewardDisplay(rewardRecord, rewardService, game.getRunState()));
```
 
Tests / isolated usage — apply an item effect directly, no screen flow needed
 
```java
Entity player = new Entity().addComponent(new EnergyComponent(3));
player.create();
 
new EnergyCrystalEffect().apply(player);   // +1 max energy, fires updateEnergy
```
 
Core Reward API
 
| Method | Description |
|---|---|
| `List<RewardOption> RewardService.generateRewardOptions()` | Returns exactly one `GOLD` option and one `ITEM` option. No-arg — not a random count |
| `void RewardService.claimReward(Entity player, RewardOption selected)` | Applies the chosen option to a live player entity. `GOLD` adds gold via `InventoryComponent`; `ITEM` dispatches to `ItemEffectApplier`; `CARD_UPGRADE` throws `UnsupportedOperationException` (not yet implemented, see Limitations) |
| `RewardOption RewardGenerator.generateGoldRewardOption()` | Rolls a random gold amount within a fixed range |
| `RewardOption RewardGenerator.generateItemRewardOption()` | Picks uniformly from `ItemType.values()` |
| `void ItemEffectApplier.applyItemEffect(ItemType id, Entity player)` | Dispatches to the matching `ItemEffect` implementation |
 
Usage
 
```java
RewardService rewardService = new RewardService();
List<RewardOption> options = rewardService.generateRewardOptions(); // [GOLD, ITEM]
 
// later, once a live player entity exists:
rewardService.claimReward(player, options.get(0));
```
 
---
 
## Item Categories & Effects
 
All items implement the shared `ItemEffect` interface (`void apply(Entity player)`), dispatched by `ItemEffectApplier.applyItemEffect(ItemType, Entity)`. They fall into two functional categories based on what they modify:
 
### Category: Combat Resource (affects the next battle's starting stats)
 
**`ENERGY_CRYSTAL`**
- **Effect:** Permanently increases the player's maximum energy by +1.
- **Implementation:** `EnergyCrystalEffect` calls `energy.setMaxEnergy(energy.getMaxEnergy() + 1)` on the player's `EnergyComponent`.
- **Stacking:** Yes — each additional crystal adds another +1. No upper cap currently enforced.
- **When it takes effect:** Only on the *next* battle. Because the player entity is rebuilt from `PlayerConfig` defaults each time a new `BattleScreen` is constructed, this bonus does not persist across more than one battle unless re-applied (see Limitations).
- **Player-facing feedback:** Fires the `updateEnergy` event so `PlayerStatsDisplay` refreshes the HUD to show the new max energy immediately once applied.
### Category: Economy (affects gold and shop pricing)
 
**`MERCHANTS_FAVOR`**
- **Effect:** Permanently increases the player's shop discount by +5%, capped at a maximum of 50%.
- **Implementation:** `MerchantsFavorEffect` calls `inventory.addShopDiscount(0.05f)` on the player's `InventoryComponent`. The cap is enforced inside `InventoryComponent.addShopDiscount()` itself (`Math.min(shopDiscount + amount, 0.5f)`), not in the effect class.
- **Stacking:** Yes, up to the 50% cap — applying it 10+ times has no further effect once capped.
- **When it takes effect:** Same "next battle only" caveat as Energy Crystal — the discount lives on `InventoryComponent`, which is rebuilt with the new player entity each battle.
- **Verification status:** Unit-tested (`MerchantsFavorEffectTest`) and confirmed reachable end-to-end via `claimReward()`. The actual discounted price has **not** been observed in a real purchase yet, because the shop UI isn't wired into the map. Once it is, `ShopService.canPurchaseWithGateway`/`purchaseWithGateway` should apply this via `getShopDiscount()`.
**`LUCKY_COIN`** *(Keira)*
- **Effect:** Permanently increases the player's gold bonus multiplier by +0.1 (10%).
- **Implementation:** `LuckyCoinEffect` calls `inventory.addGoldBonusMultiplier(0.1f)` on the player's `InventoryComponent`.
- **Stacking:** Yes — each additional coin adds another +0.1. No upper cap currently enforced (unlike `MERCHANTS_FAVOR`, which is capped at 0.5).
- **When it takes effect:** Same "next battle only" caveat as the other two items — `goldBonusMultiplier` lives on `InventoryComponent`, which is rebuilt with the new player entity each battle.
- **Note:** `getGoldBonusMultiplier()` is exposed on `InventoryComponent` but nothing currently reads it to actually scale gold rewards or drops — the multiplier is stored but not yet consumed anywhere. Confirm with Keira whether this is expected to hook into `RewardGenerator.generateGoldRewardOption()` (e.g. scaling `GoldReward.getBaseAmount()`) or a different gold-earning path.
### Item Pool Summary
 
| Item | Category | Stacks? | Cap | Live in-game? |
|---|---|---|---|---|
| `LUCKY_COIN` | Economy | Yes | None | Effect logic yes; multiplier not yet consumed by anything |
| `ENERGY_CRYSTAL` | Combat Resource | Yes | None | Yes |
| `MERCHANTS_FAVOR` | Economy | Yes | 50% discount | Effect logic yes; discount unverified in real purchase (shop not on map yet) |
 
All three are drawn with **equal probability** (uniform random pick from `ItemType.values()`) whenever `RewardGenerator.generateItemRewardOption()` is called. There is currently no weighting or rarity system — adding one would require changing `generateItemRewardOption()` from a flat `random.nextInt(items.length)` pick to a weighted selection.
 
### Adding a new item
 
To add a new item type without touching the UI or settlement flow:
 
1. Add the new constant to `ItemType`.
2. Write a class implementing `ItemEffect` (`void apply(Entity player)`).
3. Add a `case` for it in `ItemEffectApplier.applyItemEffect()`.
4. It is automatically included in the random pool — no changes needed in `RewardGenerator` since it draws from `ItemType.values()`.
5. If it needs a nicer display name than the raw enum constant, `RewardDisplay.formatItemName()` already converts `SOME_ITEM` → `Some Item` automatically; no per-item changes needed there either.
---
 
Settlement Flow (RunState bridge)
 
| Step | What happens | Where |
|---|---|---|
| 1. Battle ends | `BattleController` fires `BATTLE_ENDED_EVENT` | `BattleController.enterVictory()` |
| 2. Screen switches | `BattleActions.onBattleEnd()` calls `game.setScreen(VICTORY)`, constructing `EndBattleScreen` | `BattleActions` |
| 3. Options shown | `RewardDisplay.create()` calls `generateRewardOptions()` and renders two buttons | `RewardDisplay` |
| 4. Player claims | `claimOption()` stores the choice in `RunState.pendingReward` — **not applied yet, no live player exists** — then returns to the map | `RewardDisplay` |
| 5. Next battle starts | `BattleScreen`'s constructor creates the new player entity, reads `RunState.getPendingReward()`, calls `claimReward()`, then clears it | `BattleScreen` |
 
Usage
 
```java
// RewardDisplay.claimOption()
runState.setPendingReward(option);
entity.getEvents().trigger(REWARD_CLAIMED_EVENT);
entity.getEvents().trigger(EndBattleDisplay.RETURN_TO_MENU_EVENT);
 
// BattleScreen constructor, after the new player entity exists
RewardOption pendingReward = game.getRunState().getPendingReward();
if (pendingReward != null) {
  rewardService.claimReward(player, pendingReward);
  game.getRunState().clearPendingReward();
}
```
 
Events
 
Reward-side components don't emit their own events — they write directly into existing player components, which broadcast the change. Listen on those instead:
 
| Event | Payload | Fired when |
|---|---|---|
| `updateEnergy` | current, max energy | `EnergyCrystalEffect` calls `setMaxEnergy()` |
| `updateGold` | current gold | `GOLD` rewards call `addGold()` |
| `REWARD_CLAIMED_EVENT` | — | Fired on the settlement UI entity once a reward is claimed |
| `EndBattleDisplay.RETURN_TO_MENU_EVENT` | — | Fired by `RewardDisplay` immediately after claiming, to return to the map in one click |
 
Usage
 
```java
entity.getEvents().addListener("updateEnergy", (Integer current, Integer max) -> refreshHud(current, max));
```
 
Current Limitations
 
| Item | Current state |
|---|---|
| `CARD_UPGRADE` | Not implemented — `claimReward()` throws `UnsupportedOperationException`. `BattleScreen` catches and logs it so the game doesn't crash, but the reward is silently lost. Blocked on celia0419's card upgrade data structure |
| Cross-battle persistence | Permanent-sounding effects (Energy Crystal, Merchant's Favor) only actually carry into the *next* battle, not the whole run — because the player entity, and therefore `maxEnergy`/`shopDiscount`, is rebuilt from `PlayerConfig` defaults every time a new `BattleScreen` is constructed. This is an accepted design, not a bug — see Open Questions |
| Merchant's Favor end-to-end verification | `addShopDiscount()` is unit-tested and confirmed reachable from `claimReward()`, but the shop UI isn't wired into the map yet, so the discount has never been observed applied to an actual purchase in-game |
| Lucky Coin gold bonus | `addGoldBonusMultiplier()` correctly stores the bonus, but nothing currently reads `getGoldBonusMultiplier()` to apply it — the multiplier has no observable effect yet. Needs a decision from Keira on where it should hook in (e.g. scaling gold reward generation) |
| Reward pool size | Only `GOLD` and `ITEM` (3 item types) currently reachable — `CARD_UPGRADE` exists in the type enum but nothing generates it yet |
| Item rarity/weighting | All items are drawn with equal probability. No rarity tiers exist yet |
 
Open Questions
 
Should permanent-sounding item effects (Energy Crystal, Merchant's Favor) actually persist across the whole run, not just the next battle?
 
Confirmed with the team — the current "next battle only" behaviour is accepted as-is. If this needs to change, it requires a separate persisted list of granted bonuses in `RunState`, reapplied to every newly created player entity, rather than a single `pendingReward` slot.
 
Related Pages
 
- Energy Component API
- Combat Stats System
- Game Screens
- Event System