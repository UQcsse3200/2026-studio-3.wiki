# Reward System — Logic & Data

Team 7 | Issues: #144, #133

## Overview

This page describes the reward generation and data logic side of the post-battle reward system — deciding what gets rewarded and applying it to the player's actual state. For how rewards are displayed, claimed, and carried across screens, see the Reward System (Settlement UI & Process Link) page.

**Rewards Logic & Data (Team 7 / Keira)** — `RewardService`, `RewardGenerator`, `GoldReward`, `RewardOption`, `RewardType`, `ItemEffectApplier`. Owns what gets rewarded and how the selected reward is written into `InventoryComponent`.

## Quick Start

**Real game (called from RewardDisplay / BattleScreen)**

```java
RewardService rewardService = new RewardService();
List<RewardOption> options = rewardService.generateRewardOptions(); // [GOLD, ITEM]

// later, once a live player entity exists (see Settlement UI page):
rewardService.claimReward(player, options.get(0));
```

**Tests / isolated usage — no screen flow needed**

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
| `List<RewardOption> RewardService.generateRewardOptions()` | Returns exactly one GOLD option and one ITEM option. No-arg — not a random count |
| `void RewardService.claimReward(Entity player, RewardOption selected)` | Applies only the selected option to a live player entity. GOLD adds gold (with bonus applied) via `InventoryComponent`; ITEM dispatches to `ItemEffectApplier` |
| `RewardOption RewardGenerator.generateGoldRewardOption()` | Rolls a random gold amount within a fixed range (20–30, seeded and reproducible) |
| `RewardOption RewardGenerator.generateItemRewardOption()` | Picks uniformly from `ItemType.values()` |
| `int GoldReward.calculateFinalGold(Entity player, int baseAmount)` | Computes `baseAmount * (1 + goldBonusMultiplier)`, reading the player's `InventoryComponent` |

## Usage

```java
RewardService rewardService = new RewardService();
List<RewardOption> options = rewardService.generateRewardOptions(); // [GOLD, ITEM]

// player picks one in the UI, stored via RunState (see Settlement UI page)

// once a live player entity exists:
rewardService.claimReward(player, selectedOption);
```

## Data Structures

| Type | Fields |
|---|---|
| `RewardOption` | `type` (`GOLD` / `ITEM`), `goldAmount` (GOLD only), `itemId` (ITEM only) |
| `RewardType` | `GOLD`, `ITEM` — `CARD_UPGRADE` was removed; card/relic rewards confirmed out of scope this sprint (Team 6's card pool isn't ready) |
| `ItemType` | `LUCKY_COIN`, `ENERGY_CRYSTAL`, `MERCHANTS_FAVOR` — drawn with equal probability |

## Gold Generation Details

- **Range**: 20–30, weighted-random, currently Normal encounters only
- **Seeding**: `RewardGenerator` accepts an injected `Random`, so tests can assert reproducible output (`new RewardGenerator(new Random(seed))`)
- **Elite/Boss weighting**: not implemented — architecture leaves the range extensible by encounter type once Team 1 confirms that data (#136)
- **Bonus application**: `goldBonusMultiplier` (written by `LuckyCoinEffect`, owned by the Settlement UI page's Item Effects section) is read and applied by `calculateFinalGold()` on every GOLD claim — the bonus is consumed, not just stored

## Testing

| Test Class | Coverage |
|---|---|
| `GoldRewardTest` | Base gold without bonus, bonus multiplier calculation, base amount retrieval |
| `RewardGeneratorTest` | Generated gold stays within the configured range; reproducible with a seeded `Random` |
| `RewardServiceTest` | Correct number and type of options generated (1 GOLD + 1 ITEM); claiming applies only the selected option, leaving the other untouched |
| `RewardIntegrationTest` | Full `RunState` → `RewardService` → `InventoryComponent` flow, mirroring the real logic in `BattleScreen`; also reproduces and documents the cross-battle persistence limitation |

## Design Decisions

- **Fixed pair (1 GOLD + 1 ITEM), not a random count**: originally designed as a configurable N-option draw (`generateRewardOptions(int numOptions)`); changed to a fixed pair after team discussion, since card/relic pools weren't ready and the simpler shape matched what was actually needed this sprint.
- **CARD_UPGRADE removed, not left as a stub**: card-upgrade rewards were part of the original plan, but Team 6's card pool/deck system wasn't ready this sprint. Rather than leaving an unreachable `UnsupportedOperationException` branch, `CARD_UPGRADE` was removed entirely from `RewardType`, `RewardOption`, and `RewardService` to keep the API honest about what it actually supports.
- **`claimReward` takes a single selected option, not a list + index**: keeps the UI layer's responsibility limited to "know which option was clicked" rather than requiring it to pass the full candidate list back for a lookup.

## Current Limitations

| Item | Current state |
|---|---|
| Cross-battle persistence | Both `gold` and `goldBonusMultiplier` reset every battle, because `InventoryComponent` is rebuilt with a fresh player entity each time a new `BattleScreen` is constructed — not just item bonuses, the player's actual accumulated gold too. Root cause and full chain documented below |
| Elite/Boss weighting | Not implemented — pending encounter-type data from Team 1 (#136) |
| Card/relic rewards | Out of scope this sprint — confirmed with Team 6 (#134) |
| `spendGold` vs `subtractGold` | `InventoryComponent.spendGold()` (used by the shop's `purchaseCard()`) duplicates `subtractGold()` but doesn't guard against negative input the same way `subtractGold()` does. Pre-existing (Sprint 1 shop integration), flagged but not addressed this sprint |

## Persistence — Root Cause

Confirmed via code inspection:

> `GdxGame.java:97` → `new BattleScreen(this)`  
> `BattleScreen.java:107` → `new ForestGameArea(terrainFactory)`  
> `ForestGameArea.java:130` → `PlayerFactory.createPlayer()`

### Impact & Proposed Fix

`PlayerFactory.createPlayer()` runs fresh every battle, rebuilding `InventoryComponent` (`gold`, `goldBonusMultiplier`, `shopDiscount`) and `EnergyComponent` (`maxEnergy`) from `PlayerConfig` defaults each time.

This affects the core reward economy, not just item bonuses — reproduced and documented in `RewardIntegrationTest.demonstratesTheKnownPersistenceIssue()`.

This has been raised to the team as an architecture issue beyond this task's scope. The fix likely requires either:
* Reusing the `Player` entity across battles.
* Implementing a save/restore step (possibly via Team 5's save/load system) when a new battle starts.

---

## Open Questions

* **Where should the gold bonus multiplier persist, once cross-battle persistence is solved?**  
  Currently lives on `InventoryComponent`, same as gold itself. If the fix ends up being *"reapply a list of granted bonuses to each new player entity"* (per the Settlement UI page's Open Questions), `goldBonusMultiplier` would need to be part of that reapplied state alongside `maxEnergy` and `shopDiscount`.

---

## Contact & Location

* **Branch**: `Feature-7`
* **Contact**: `Keira0206` (Team 7)

---

## Related Pages

* Reward System (Settlement UI & Process Link)
* Economy System
* Energy System
* Game Screens
* Event System## Persistence — Root Cause

Confirmed via code inspection:

> `GdxGame.java:97` → `new BattleScreen(this)`  
> `BattleScreen.java:107` → `new ForestGameArea(terrainFactory)`  
> `ForestGameArea.java:130` → `PlayerFactory.createPlayer()`

### Impact & Proposed Fix

`PlayerFactory.createPlayer()` runs fresh every battle, rebuilding `InventoryComponent` (`gold`, `goldBonusMultiplier`, `shopDiscount`) and `EnergyComponent` (`maxEnergy`) from `PlayerConfig` defaults each time.

This affects the core reward economy, not just item bonuses — reproduced and documented in `RewardIntegrationTest.demonstratesTheKnownPersistenceIssue()`.

This has been raised to the team as an architecture issue beyond this task's scope. The fix likely requires either:
* Reusing the `Player` entity across battles.
* Implementing a save/restore step (possibly via Team 5's save/load system) when a new battle starts.

---

## Open Questions

* **Where should the gold bonus multiplier persist, once cross-battle persistence is solved?**  
  Currently lives on `InventoryComponent`, same as gold itself. If the fix ends up being *"reapply a list of granted bonuses to each new player entity"* (per the Settlement UI page's Open Questions), `goldBonusMultiplier` would need to be part of that reapplied state alongside `maxEnergy` and `shopDiscount`.

---

## Contact & Location

* **Branch**: `Feature-7`
* **Contact**: `Keira0206` (Team 7)

---

## Related Pages

* Reward System (Settlement UI & Process Link)
* Economy System
* Energy System
* Game Screens
* Event System