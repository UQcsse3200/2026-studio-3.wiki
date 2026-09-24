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
| `int GoldReward.calculateFinalGold(Entity player, int baseAmount)` | Computes `baseAmount * (1 + goldBonusMultiplier)`, reading the player's bonus state |
| `void ItemEffectApplier.applyItemEffect(ItemType id, Entity player)` | Dispatches to the matching `ItemEffect` implementation |
 
## Data Structures
 
| Type | Fields |
|---|---|
| `RewardOption` | `type` (`GOLD` / `ITEM`), `goldAmount` (`GOLD` only), `itemId` (`ITEM` only) |
| `RewardType` | `GOLD`, `ITEM` — `CARD_UPGRADE` was **removed**; card/relic rewards confirmed out of scope this sprint (Team 6's card pool isn't ready, confirmed #134) |
| `ItemType` | `LUCKY_COIN`, `ENERGY_CRYSTAL`, `MERCHANTS_FAVOR` — drawn with equal probability |
 
## Item Categories & Effects
 
All items implement the shared `ItemEffect` interface (`void apply(Entity player)`), dispatched by `ItemEffectApplier.applyItemEffect(ItemType, Entity)`. They fall into two functional categories based on what they modify:
 
### Category: Combat Resource (affects the next battle's starting stats)
 
**ENERGY_CRYSTAL**
- **Effect**: Permanently increases the player's maximum energy by +1.
- **Implementation**: `EnergyCrystalEffect` calls `energy.setMaxEnergy(energy.getMaxEnergy() + 1)` on the player's `EnergyComponent`.
- **Stacking**: Yes — each additional crystal adds another +1. No upper cap currently enforced.
- **When it takes effect**: Persists across the whole run via `PlayerRunState.ownedItems`, replayed on every new player entity.
- **Player-facing feedback**: Fires the `updateEnergy` event so `PlayerStatsDisplay` refreshes the HUD immediately once applied.
### Category: Economy (affects gold and shop pricing)
 
**MERCHANTS_FAVOR**
- **Effect**: Permanently increases the player's shop discount by **+10%** per copy, capped at a maximum of 50%. *(Updated Sprint 3 — was originally +5%.)*
- **Implementation**: `MerchantsFavorEffect` calls `inventory.addShopDiscount(0.10f)`. The cap is enforced via `PlayerRunState.getShopDiscount()` (`Math.min(count * MERCHANTS_FAVOR_DISCOUNT, MAX_SHOP_DISCOUNT)`).
- **Stacking**: Yes, up to the 50% cap.
- **Verification status**: Unit-tested (`MerchantsFavorEffectTest`), confirmed reachable end-to-end via `claimReward()`, **and confirmed working in the live Shop UI** — the discounted price and item count are now both displayed in `ShopDisplay` (Sprint 3).
**LUCKY_COIN**
- **Effect**: Permanently increases the player's gold bonus multiplier by +0.1 (10%) per copy.
- **Implementation**: `LuckyCoinEffect` calls `inventory.addGoldBonusMultiplier(0.1f)`.
- **Stacking**: Yes — each additional coin adds another +0.1. No upper cap currently enforced (unlike `MERCHANTS_FAVOR`, which is capped at 0.5).
- **Bonus application**: `goldBonusMultiplier` is read and applied by `calculateFinalGold()` on every `GOLD` claim — the bonus is consumed, not just stored.
## Item Pool Summary
 
| Item | Category | Stacks? | Cap | Live in-game? |
|---|---|---|---|---|
| `LUCKY_COIN` | Economy | Yes | None | Yes — consumed by gold reward generation |
| `ENERGY_CRYSTAL` | Combat Resource | Yes | None | Yes |
| `MERCHANTS_FAVOR` | Economy | Yes | 50% discount | Yes — visible in Shop UI (Sprint 3) |
 
All three are drawn with equal probability (uniform random pick from `ItemType.values()`) whenever `RewardGenerator.generateItemRewardOption()` is called.
 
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
 
- Is `goldBonusMultiplier` correctly wired to `RewardGenerator.generateGoldRewardOption()`, or does it only affect `GoldReward.calculateFinalGold()` on claim? (Confirm the exact hook point with Keira.)
## Contact & Location
 
- **Branch**: `Feature7-Inventory`
- **Contact**: Keira0206 (Logic & Data), Celeste116 (Settlement UI, Shop UI integration)
## Related Pages
 
- Economy System
- Energy System
- Game Screens
- Event System