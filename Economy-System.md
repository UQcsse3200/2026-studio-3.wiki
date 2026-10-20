# Economy System

**Team 7 | Gold API and cross-screen state** · Issues [#10](https://github.com/UQcsse3200/2026-studio-3/issues/10), [#271](https://github.com/UQcsse3200/2026-studio-3/issues/271) · Related: [Reward System](Reward-System), [Inventory and Item Persistence](Inventory-and-Item-Persistence)

## Why this exists
The player needs one reliable Gold balance: rewards increase it, purchases spend it, and the HUD must show the same number. The initial Sprint 1 API lives in `InventoryComponent`; the later run-wide source of truth is `PlayerRunState` because a battle can create a **new player entity**. The old assumption that the same entity survives every room is not the final implementation.

## The two layers
| Layer | Purpose | Key operations |
| --- | --- | --- |
| `PlayerRunState` | Holds Gold for the current run and carries it between screens. Save/load serialises this value. | `getGold()`, `addGold()`, `claimGoldReward()`, `applyTo()`, `captureFrom()` |
| `InventoryComponent` | Holds Gold on the current live player entity and notifies the HUD when it changes. | `getGold()`, `hasGold()`, `setGold()`, `addGold()`, `spendGold()`, `subtractGold()` |

`PlayerRunState.applyTo(player)` copies the durable balance to a newly created entity. `InventoryComponent.setGold()` clamps the live value at zero and triggers **`updateMoney`**, which `PlayerStatsTopDisplay.updatePlayerMoneyUI()` listens to. There is no `updateGold` event in the current component.

```mermaid
flowchart LR
  A[Reward claim or shop transaction] --> B[PlayerRunState Gold]
  B --> C[New player entity: applyTo]
  C --> D[InventoryComponent.setGold]
  D --> E[updateMoney event]
  E --> F[PlayerStatsTopDisplay HUD]
  B --> G[Save snapshot]
```

## Gold API: what each call means
| Method | Changes Gold? | Rule |
| --- | --- | --- |
| `getGold()` | No | Return current value. |
| `hasGold(amount)` | No | Return whether a non-negative amount is affordable. |
| `setGold(value)` | Yes | Set directly, floor at zero, emit `updateMoney` on an attached entity. |
| `addGold(delta)` | Yes | Add a signed delta, then use `setGold()`; a large negative delta bottoms out at zero. Not a purchase validator. |
| `spendGold(amount)` / `subtractGold(amount)` | Only on success | Return `false` without changing Gold when invalid or unaffordable. |

**Simple example:** 20 Gold + `addGold(5)` = 25. `hasGold(50)` returns `false` without spending. `subtractGold(50)` also returns `false` and leaves 25. This is why a read-only affordability check is different from an attempted spend.

## Gold rewards and Shard of Fortune
A normal Gold reward starts with a uniformly generated **20–30** base amount. Merely displaying the offer does not grant it. The code item `LUCKY_COIN` is shown to players as **Shard of Fortune**. When one is owned and Gold is actually selected, `PlayerRunState.claimGoldReward()` adds the base amount first, calculates `min(20, Math.round(0.10 × post-reward balance))`, adds that bonus and consumes **one** Shard. Multiple copies do not all fire on one claim. Choosing Item/Card leaves the Shard untouched.

| Starting Gold | Base reward | Post-reward subtotal | Shard bonus | Final Gold |
| ---: | ---: | ---: | ---: | ---: |
| 50 | 30 | 80 | 8 | **88** |
| 200 | 25 | 225 | 20 (cap) | **245** |

The Gold card previews the same calculation via `calculateLuckyCoinBonus()`; the claim path uses it again when applying the reward. See [Reward System](Reward-System) for option generation and settlement.

## Shop boundary
The shop reads the run's balance through its transaction gateway and charges the price produced by `ShopService`. Relic of Commerce (`MERCHANTS_FAVOR`) gives 10% off per copy, capped at 50%; `ShopService` discounts once, while the gateway charges the already-discounted price. Team 2 owns shop purchasing and UI; Team 7's Gold/run-state API supplies the consistent balance.

## Where to look in code and tests
- [InventoryComponent.java](https://github.com/UQcsse3200/2026-studio-3/blob/main/source/core/src/main/com/csse3200/game/components/player/InventoryComponent.java#L30) — Gold API and `updateMoney` event.
- [PlayerStatsTopDisplay.java](https://github.com/UQcsse3200/2026-studio-3/blob/main/source/core/src/main/com/csse3200/game/components/player/PlayerStatsTopDisplay.java#L42) — HUD listener/`updatePlayerMoneyUI()`.
- [PlayerRunState.java](https://github.com/UQcsse3200/2026-studio-3/blob/main/source/core/src/main/com/csse3200/game/maps/PlayerRunState.java#L60) — durable Gold, Shard formula, `applyTo()` and `captureFrom()`.
- [RewardService.java](https://github.com/UQcsse3200/2026-studio-3/blob/main/source/core/src/main/com/csse3200/game/rewards/RewardService.java#L88) / [RewardGenerator.java](https://github.com/UQcsse3200/2026-studio-3/blob/main/source/core/src/main/com/csse3200/game/rewards/RewardGenerator.java#L33) — offer and claim paths.
- [IntegratedShopTransactionGateway.java](https://github.com/UQcsse3200/2026-studio-3/blob/main/source/core/src/main/com/csse3200/game/encounters/integration/IntegratedShopTransactionGateway.java) — shop transaction boundary.
- Tests: `InventoryComponentTest`, `PlayerRunStateTest`, `RewardServiceTest`, `RewardGeneratorTest`, `IntegratedShopTransactionGatewayTest`.

**History:** [PR #60](https://github.com/UQcsse3200/2026-studio-3/pull/60) delivered the initial Gold component. [PR #296](https://github.com/UQcsse3200/2026-studio-3/pull/296) covered later reward/run integration. The proposed standalone `MoneyComponent` and `savePersistentPlayerState()` / `loadPersistentPlayerState()` stubs were not part of the delivered API.
