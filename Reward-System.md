Team 7 | Issues: #143, #133, #144
 
## Overview
 
This page describes the post-battle reward system: how rewards are generated, displayed to the player, claimed, and applied. The system is split across two owners:
 
- **Rewards Logic & Data** (Team 7 / Keira) — `RewardService`, `RewardGenerator`, `GoldReward`, `RewardOption`, `RewardType`, `ItemEffectApplier`. Decides what gets rewarded and how the selected reward is written into `InventoryComponent` / `PlayerRunState`.
- **Settlement UI & Process Link** (Team 7 / Celeste) — `RewardDisplay`, plus the `PlayerRunState`/`BattleScreen` wiring. Decides how the reward is shown, claimed, and carried across screens.
## Quick Start
 
**Real game (from `EndBattleScreen`)**
 
```java
RewardService rewardService = new RewardService();
ui.addComponent(new RewardDisplay(rewardRecord, rewardService, game.getRunState()));
```
 
**Tests / isolated usage — apply an item effect directly, no screen flow needed**
 
```java
Entity player = new Entity().addComponent(new EnergyComponent(3));
player.create();
 
new EnergyCrystalEffect().apply(player);   // +1 max energy, fires updateEnergy
```
 
**Tests / isolated usage — reward claiming without a screen flow**
 
```java
Entity player = new Entity();
player.addComponent(new InventoryComponent(0));
 
RewardService rewardService = new RewardService(new RewardGenerator(new Random(1)));
RewardOption option = new RewardOption(RewardType.GOLD);
option.goldAmount = 25;
 
rewardService.claimReward(player, option);
```
 
## Core Reward API
 
| Method | Description |
|---|---|
| `List<RewardOption> RewardService.generateRewardOptions()` | Returns exactly one `GOLD` option and one `ITEM` option. No-arg — not a random count |
| `void RewardService.claimReward(Entity player, RewardOption selected)` | Applies the chosen option to a live player entity. `GOLD` adds gold (with bonus applied) via `InventoryComponent`; `ITEM` dispatches to `ItemEffectApplier` |
| `RewardOption RewardGenerator.generateGoldRewardOption()` | Rolls a random gold amount within a fixed range (20–30, seeded and reproducible) |
| `RewardOption RewardGenerator.generateItemRewardOption()` | Picks uniformly from `ItemType.values()` |
| `int GoldReward.calculateFinalGold(Entity player, int baseAmount)` | ⚠️ *Formula changed — verify exact method/location with Keira.* Now: `subtotal = currentGold + baseAmount`; if the player owns a `LUCKY_COIN`, one copy is consumed and `bonus = min(subtotal * 0.10, 20)` is added, giving `finalGold = subtotal + bonus`. Without a `LUCKY_COIN`, `finalGold = subtotal` |
| `void ItemEffectApplier.applyItemEffect(ItemType id, Entity player)` | Dispatches to the matching `ItemEffect` implementation |
 
## Data Structures
 
| Type | Fields |
|---|---|
| `RewardOption` | `type` (`GOLD` / `ITEM`), `goldAmount` (`GOLD` only), `itemId` (`ITEM` only) |
| `RewardType` | `GOLD`, `ITEM` — `CARD_UPGRADE` was **removed**; card/relic rewards confirmed out of scope this sprint (Team 6's card pool isn't ready, confirmed #134) |
| `ItemType` | `LUCKY_COIN`, `ENERGY_CRYSTAL`, `MERCHANTS_FAVOR`, `IRON_AEGIS`, `WARRIORS_CREST` — drawn with equal probability *(pool expanded to 5 in Sprint 3)* |
 
## Item Categories & Effects
 
All items implement the shared `ItemEffect` interface (`void apply(Entity player)`), dispatched by `ItemEffectApplier.applyItemEffect(ItemType, Entity)`. They fall into two functional categories based on what they modify:
 
> **Note (Sprint 3 redesign)**: `ENERGY_CRYSTAL` and `MERCHANTS_FAVOR` still follow this pattern — their effect is replayed via `ItemEffectApplier` every time `PlayerRunState.applyTo()` runs. `LUCKY_COIN` no longer does: it's now consumed and applied directly in the gold-reward-claim path (see below), not through the standard replay loop. ⚠️ *Confirm with Keira whether `LuckyCoinEffect`/`ItemEffect` still exists for `LUCKY_COIN` at all, or whether its dispatch entry was removed from `ItemEffectApplier`.*
 
### Category: Combat Resource (affects the next battle's starting stats)
 
**ENERGY_CRYSTAL**
- **Effect**: Permanently increases the player's maximum energy by +1.
- **Implementation**: `EnergyCrystalEffect` calls `energy.setMaxEnergy(energy.getMaxEnergy() + 1)` on the player's `EnergyComponent`.
- **Stacking**: Yes — each additional crystal adds another +1. No upper cap currently enforced.
- **When it takes effect**: Persists across the whole run via `PlayerRunState.ownedItems`, replayed on every new player entity.
- **Player-facing feedback**: Fires the `updateEnergy` event so `PlayerStatsDisplay` refreshes the HUD immediately once applied.
**IRON_AEGIS** *(added Sprint 3)*
- **Effect**: Grants the player 5 Armour at the start of each battle.
- **Implementation**: ⚠️ *Not yet verified against code — likely an `IronAegisEffect` calling `stats.addArmour(5)` on `CombatStatsComponent`; confirm exact class/method with Keira.*
- **Stacking**: Yes — two copies grant 10 Armour at battle start, and so on.
- **When it takes effect**: Reapplied every time a new player entity is created (via the `PlayerRunState.applyTo()` replay loop), so it starts fresh each battle rather than incorrectly compounding on top of Armour left over from the previous battle.
### Category: Combat Power (affects card damage)
 
**WARRIORS_CREST** *(added Sprint 3)*
- **Effect**: Start each battle with +1 Strength. Each stack adds +1 damage to damaging cards.
- **Implementation**: ⚠️ *Not yet verified against code — needs confirming with Keira how "Strength" is represented (a stat on `CombatStatsComponent`, or a status effect) and how it's read when a damaging card resolves.*
- **Stacking**: Yes — each additional copy adds another +1 damage to damaging cards.
- **When it takes effect**: Same replay pattern as the other persistent items above — the player entity is recreated every battle, so this fits the existing `applyTo()` mechanism without extra plumbing.
### Category: Economy (affects gold and shop pricing)
 
**MERCHANTS_FAVOR**
- **Effect**: Permanently increases the player's shop discount by **+10%** per copy, capped at a maximum of 50%. *(Updated Sprint 3 — was originally +5%.)*
- **Implementation**: `MerchantsFavorEffect` calls `inventory.addShopDiscount(0.10f)`. The cap is enforced via `PlayerRunState.getShopDiscount()` (`Math.min(count * MERCHANTS_FAVOR_DISCOUNT, MAX_SHOP_DISCOUNT)`).
- **Stacking**: Yes, up to the 50% cap.
- **Verification status**: Unit-tested (`MerchantsFavorEffectTest`), confirmed reachable end-to-end via `claimReward()`, **and confirmed working in the live Shop UI** — the discounted price and item count are now both displayed in `ShopDisplay` (Sprint 3).
**LUCKY_COIN**
- **Effect (redesigned)**: No longer a permanent stacking multiplier. Instead, it is a **consumable, one-time bonus applied only when a `GOLD` reward is claimed**: `subtotal = currentGold + baseGoldReward`; `bonus = min(subtotal * 0.10, 20)`; `finalGold = subtotal + bonus`.
  - Example: current gold 50, base reward 25 → subtotal 75 → bonus 8 (10% of 75) → final 83.
  - Example: current gold 100, base reward 25 → subtotal 125 → bonus 13 (rounded) → final 138.
  - Example: current gold 200, base reward 25 → subtotal 225 → bonus 20 (capped, since 10% of 225 = 22.5 > 20) → final 245.
- **Consumption**: One copy of `LUCKY_COIN` is removed from `PlayerRunState`'s owned items **only when the player chooses the `GOLD` reward**. Choosing the `ITEM` reward instead does **not** consume it.
- **Stacking**: At most **one** Lucky Coin is used per claim, even if the player owns several — they don't combine into a bigger bonus on a single claim.
- **Persistence**: Unlike `ENERGY_CRYSTAL`/`MERCHANTS_FAVOR`, Lucky Coin does **not** auto-apply when entering a battle (it isn't replayed via `applyTo()`). It only ever does anything at the moment a `GOLD` reward is claimed, and only consumes one copy at that moment.
## Item Pool Summary
 
| Item | Category | Stacks? | Cap | Live in-game? |
|---|---|---|---|---|
| `LUCKY_COIN` | Economy | No — single-use per `GOLD` claim, consumed from inventory | 20 gold (flat cap on the bonus amount) | Yes — redesigned Sprint 3 |
| `ENERGY_CRYSTAL` | Combat Resource | Yes | None | Yes |
| `MERCHANTS_FAVOR` | Economy | Yes | 50% discount | Yes — visible in Shop UI (Sprint 3) |
| `IRON_AEGIS` | Combat Resource | Yes | None | ⚠️ Added Sprint 3, implementation unverified |
| `WARRIORS_CREST` | Combat Power | Yes | None | ⚠️ Added Sprint 3, implementation unverified |
 
All five are drawn with equal probability (uniform random pick from `ItemType.values()`) whenever `RewardGenerator.generateItemRewardOption()` is called.
 
## Gold Generation Details
 
- **Range**: 20–30, weighted-random, currently Normal encounters only
- **Seeding**: `RewardGenerator` accepts an injected `Random`, so tests can assert reproducible output (`new RewardGenerator(new Random(seed))`)
- **Elite/Boss weighting**: not implemented — architecture leaves the range extensible by encounter type once Team 1 confirms that data (#136)
## Settlement Flow (PlayerRunState-based, Sprint 3)
 
| Step | What happens | Where |
|---|---|---|
| 1. Battle ends | `BattleController` fires `BATTLE_ENDED_EVENT` | `BattleController.enterVictory()` |
| 2. Screen switches | `BattleActions.onBattleEnd()` calls `game.setScreen(VICTORY)`, constructing `EndBattleScreen` | `BattleActions` |
| 3. Options shown | `RewardDisplay.create()` calls `generateRewardOptions()` and renders two buttons | `RewardDisplay` |
| 4. Player claims | `claimOption()` calls `playerState.addGold(...)` (GOLD) or `playerState.addOwnedItem(...)` (ITEM) directly on `PlayerRunState` — no intermediate pending state needed | `RewardDisplay` |
| 5. Next battle starts | `BattleScreen`/`PlayerFactory` creates the new player entity, calls `playerState.applyTo(player)`, which replays **every** owned item's effect from `ItemInventory` | `PlayerFactory` / `BattleScreen` |
 
```java
// RewardDisplay.claimOption() — Sprint 3
switch (option.type) {
  case GOLD -> playerState.addGold(option.goldAmount);
  case ITEM -> playerState.addOwnedItem(option.itemId);
}
```
 
> Note: this replaces the earlier `RunState.pendingReward` single-slot bridge described in older docs — that approach only reapplied the single most recently claimed reward, so effects were lost after one battle. `PlayerRunState.ownedItems` (backed by `ItemInventory`) now stores every collected item and replays all of them on `applyTo()`.
 
## Events
 
Reward-side components don't emit their own events — they write directly into existing player components, which broadcast the change. Listen on those instead:
 
| Event | Payload | Fired when |
|---|---|---|
| `updateEnergy` | current, max energy | `EnergyCrystalEffect` calls `setMaxEnergy()` |
| `updateGold` | current gold | `GOLD` rewards call `addGold()` |
| `REWARD_CLAIMED_EVENT` | — | Fired on the settlement UI entity once a reward is claimed |
| `EndBattleDisplay.RETURN_TO_MENU_EVENT` | — | Fired by `RewardDisplay` immediately after claiming, to return to the map in one click |
 
```java
entity.getEvents().addListener("updateEnergy", (Integer current, Integer max) -> refreshHud(current, max));
```
 
## Testing
 
| Test Class | Coverage |
|---|---|
| `GoldRewardTest` | Base gold without bonus, bonus multiplier calculation, base amount retrieval |
| `RewardGeneratorTest` | Generated gold stays within the configured range; reproducible with a seeded `Random` |
| `RewardServiceTest` | Correct number and type of options generated (1 GOLD + 1 ITEM); claiming applies only the selected option, leaving the other untouched |
| `RewardIntegrationTest` | Full `PlayerRunState` → `RewardService` → owned-item flow |
| `PlayerRunStateTest` | Item persistence across multiple battles, stacking, discount cap, immutability of `getOwnedItems()` |
| `ItemInventoryTest` | Add/remove/count operations on the durable item list |
| `MerchantsFavorEffectTest` / `ItemEffectTest` | Per-effect discount/bonus stacking and cap behaviour |
| `IntegratedShopTransactionGatewayTest` | Discounted price calculation and purchase flow with/without discount |
 
## Design Decisions
 
- **Fixed pair (1 GOLD + 1 ITEM), not a random count**: originally designed as a configurable N-option draw (`generateRewardOptions(int numOptions)`); changed to a fixed pair after team discussion, since card/relic pools weren't ready and the simpler shape matched what was actually needed this sprint.
- **`CARD_UPGRADE` removed, not left as a stub**: card-upgrade rewards were part of the original plan, but Team 6's card pool/deck system wasn't ready this sprint. Rather than leaving an unreachable `UnsupportedOperationException` branch, `CARD_UPGRADE` was removed entirely from `RewardType`, `RewardOption`, and `RewardService` to keep the API honest about what it actually supports.
- **`claimReward` takes a single selected option, not a list + index**: keeps the UI layer's responsibility limited to "know which option was clicked" rather than requiring it to pass the full candidate list back for a lookup.
- **`ItemInventory` as a separate class, not a raw list on `PlayerRunState`**: encapsulates add/remove/count/hasItem behind a small dedicated type, so `PlayerRunState` doesn't own low-level list manipulation directly (Sprint 3 refactor).
## Current Limitations
 
| Item | Current state |
|---|---|
| ~~Cross-battle persistence~~ | **Resolved in Sprint 3.** Items, gold, and shop discount now persist across the whole run via `PlayerRunState.ownedItems` / `ItemInventory`, replayed on every new player entity via `applyTo()`. The earlier "resets every battle, deferred to next sprint" note in Keira's Logic & Data page was written before this fix landed and has been superseded. |
| Elite/Boss weighting | Not implemented — pending encounter-type data from Team 1 (#136) |
| Card/relic rewards | Out of scope this sprint — confirmed with Team 6 (#134) |
| `spendGold` vs `subtractGold` | `InventoryComponent.spendGold()` (used by the shop's `purchaseCard()`) duplicates `subtractGold()` but doesn't guard against negative input the same way `subtractGold()` does. Pre-existing (Sprint 1 shop integration), flagged but not addressed this sprint |
| Shop UI polish | Discount and item count now display in `ShopDisplay`, but a pre-existing viewport/window-sizing issue causes UI elements (title text, popup close buttons) to render outside the visible window on some screen sizes. Raised to the team separately — not caused by Sprint 3 changes, confirmed present on `Card Inventory` (untouched this sprint) as well |
 
## Open Questions
 
- **Lucky Coin's new formula/consumption logic (above) is based on Keira's description, not a verified code read** — confirm the exact class/method names, and whether `hasOwnedItem`/`removeOwnedItem` on `PlayerRunState` are what actually implement the "consume one copy only on GOLD claim" behaviour, before publishing.
- Does the Lucky Coin bonus round up, down, or to nearest on non-integer results (e.g. 10% of 125 = 12.5)? The examples above assume rounding to 13, but this should be confirmed against the actual implementation.
- **`IRON_AEGIS` and `WARRIORS_CREST` implementation details are unverified** — the class names, method calls, and (for Warrior's Crest specifically) how "Strength" is represented in the combat/card system are all based on description only, not a code read. Confirm with Keira before publishing.
## Contact & Location
 
- **Branch**: `Feature7-Inventory`
- **Contact**: Keira0206 (Logic & Data), Celeste116 (Settlement UI, Shop UI integration)
## Related Pages
 
- Economy System
- Energy System
- Game Screens
- Event System