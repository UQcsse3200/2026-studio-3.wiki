## Card Upgrade — Data & Structure

### CombatStatsComponent.applyDirectHealthChange(int)

**What was tested:**
- Positive amount heals, clamped at max health (via existing `heal()` logic)
- Negative amount reduces health directly, bypassing armor and block entirely
- Health reaching 0 correctly triggers the `entityIsDead` event
- Calling again after the entity is already dead does NOT retrigger the death event
  (guard added following Team 2's code review)
- Zero amount is a no-op

**Test coverage:** 5 dedicated unit tests in `CombatStatsComponentTest.java`, all
passing. Full suite: 15/15 tests passing, verified via
`./gradlew core:test --tests "com.csse3200.game.components.CombatStatsComponentTest"`.

**Sufficiency:** Covers every boundary condition relevant to non-combat health changes
used by Team 2's Chance Encounter system — armor/block bypass, positive/negative
amounts, death-state transitions, and repeated calls after death.

**Status:** Merged to main (PR #215), integrated and used by Team 2's Sprint 2
Non-Battle Encounter feature (PR #232).

**Notes on manual testing:** This component is pure logic with no UI or rendering
involved, so full coverage was achieved through JUnit unit tests without requiring
manual or video testing.


## Rewards Logic & Data

RewardService.claimReward(Entity, RewardOption) / RewardGenerator / GoldReward.calculateFinalGold(Entity, int)

What was tested:

- generateRewardOptions() always returns exactly one GOLD option and one ITEM option, never more or fewer
- Generated gold amount stays within the configured range (20–30), verified across 100 samples with a seeded Random for reproducibility
- claimReward() correctly writes gold into InventoryComponent when the selected option is GOLD
- claimReward() applies only the selected option — the unselected option has no side effect on player state
- Gold bonus multiplier (goldBonusMultiplier) is correctly applied to gold rewards via calculateFinalGold() — verified with and without a bonus present, and with multiple stacked bonuses
- LuckyCoinEffect correctly increases goldBonusMultiplier, and the bonus persists into subsequent gold claims within the same Player instance
- Full RunState → RewardService → InventoryComponent flow, mirroring the real BattleScreen logic, correctly transfers a pending reward to a live player entity and clears it after application
- The known cross-battle persistence limitation (bonuses reset when a new Player entity is created via PlayerFactory.createPlayer()) is reproduced and documented as an explicit test case, rather than left undocumented

**Test coverage**: 14 dedicated unit and integration tests across GoldRewardTest.java, LuckyCoinEffectTest.java, RewardGeneratorTest.java, RewardServiceTest.java, and RewardIntegrationTest.java, all passing. Full suite verified via `./gradlew build`.

**Sufficiency**: Covers every boundary condition relevant to the gold reward economy used by the Settlement UI (Celeste's RewardDisplay) — correct reward shape, bonus calculation and stacking, claim isolation between options, and the RunState bridging logic that carries a reward across the battle → map → battle screen transition.

**Status**: Merged to Feature-7 via PR #<191>, integrated with and used by Celeste's Settlement UI & Process Link (RewardDisplay, BattleScreen wiring).

**Notes on manual testing**: The core reward logic is pure and has no UI or rendering involved, so full coverage was achieved through JUnit unit and integration tests. The one aspect that cannot be captured by automated tests — whether a permanent item bonus actually survives into a real subsequent battle in-game — was investigated via code inspection instead (tracing PlayerFactory.createPlayer() through BattleScreen and ForestGameArea) rather than manual play testing, since the current architecture makes this observably impossible to verify either way; this is documented as a known limitation rather than claimed as tested.

## Settlement UI & Process Link:

RewardDisplay / RunState.pendingReward flow / EnergyCrystalEffect / MerchantsFavorEffect

**What was tested**:

RewardDisplay renders exactly 2 option buttons (1 GOLD + 1 ITEM) — regression-tested after fixing a merge artifact that had rendered 4 duplicate buttons

Clicking a reward button correctly stores the selection in RunState.pendingReward and does not apply it immediately (no live player entity exists at claim time)

The pending reward is correctly read and applied via RewardService.claimReward() once the next BattleScreen's player entity is constructed, then cleared from RunState

EnergyCrystalEffect.apply() correctly increases EnergyComponent.maxEnergy by +1, verified both at the unit level and end-to-end (HUD reflects the new max energy on the following battle)

EnergyComponent.setMaxEnergy() correctly fires the updateEnergy event with (currentEnergy, maxEnergy) — regression-tested after fixing a mismatched event name (updateMaxEnergy) that previously left the HUD unrefreshed

MerchantsFavorEffect.apply() correctly increases InventoryComponent.shopDiscount by +5% per application, capped at 50%, verified for single application, repeated stacking, and cap enforcement

Reward button clicks no longer bubble up and trigger EndBattleDisplay's global "click anywhere to return to menu" listener (event.stop() added), and claimOption() now explicitly fires RETURN_TO_MENU_EVENT so claiming a reward returns to the map in a single click

**Test coverage**: 6 dedicated unit tests across EnergyCrystalEffectTest.java and MerchantsFavorEffectTest.java, all passing. Full suite verified via ./gradlew test.

**Sufficiency**: Covers every boundary condition relevant to the item effects consumed by the Settlement UI — single application, stacking, cap enforcement, and the event-firing contract the HUD depends on for correct display. The RunState bridging behaviour and the four UI bugs (duplicate buttons, misclick-triggered exit, HUD not refreshing, extra click required to return to menu) were verified end-to-end in a live build rather than via unit test, since they involve Scene2D rendering and screen-transition timing that aren't practical to unit test.
Status: Merged to Feature7-Rewards-System (commit efb542f), PR opened against Card-upgrade-system-&-New-Status-effects-&-Reward-System.

**Notes on manual testing**: RewardDisplay is a UI component with no meaningful unit-test surface for its rendering/click behaviour (Scene2D actors), so verification was done through live builds: console logging (create() call count, options.size(), claimOption() payload) plus repeated in-game playthroughs confirming correct button count, correct claim-and-return behaviour, and correct HUD refresh on the following battle. One item (MERCHANTS_FAVOR's actual discount at purchase time) could not be manually verified in-game because the shop UI is not yet wired into the map — this is documented as a known limitation rather than claimed as tested.

## Status Effects

### Unit Testing

**Test file:**  
`source/core/src/test/com/csse3200/game/components/ArmorAndStatusEffectTest.java`

| Test | Description | Expected Result |
|---|---|---|
| `reduceArmorShouldNotDamageBlockOrHealth` | Tests SUNDER armour reduction. | Armour is reduced without changing block or health. |
| `reduceArmorShouldClampAndIgnoreNonPositiveAmounts` | Tests invalid and excessive armour reductions. | Non-positive values are ignored and armour cannot fall below zero. |
| `poisonShouldTickBeforeExpiryWithoutTickingOtherEffects` | Tests POISON damage, duration and expiry. | POISON deals damage and expires without reducing unrelated effect durations. |
| `poisonShouldUseSuppliedDamageHandlerAndSkipDeadEntities` | Tests the POISON damage handler and dead-entity guard. | The supplied handler receives the damage and dead entities are not processed. |
| `poisonShouldPreserveReplacementCreatedDuringDamageCallback` | Tests replacing POISON during damage processing. | The replacement POISON effect is preserved without losing duration. |
| `nonPositivePoisonShouldExpireWithoutApplyingDamage` | Tests POISON with a non-positive value. | No damage is applied and the effect expires normally. |
| `cleanseShouldRemoveSupportedDebuffsAndPreserveOtherState` | Tests CLEANSE against negative and positive effects. | POISON, VULNERABLE and FEEBLE are removed; other effects and combat values remain unchanged. |
| `cleanseShouldBeSafeWhenRepeated` | Tests repeated CLEANSE calls. | Repeated cleansing causes no error or unwanted state change. |
| `piercingDamageShouldBypassDefensesAndIgnoreModifiers` | Tests PIERCE against block, armour and status modifiers. | Health is reduced directly while block, armour and status effects remain unchanged. |
| `piercingDamageShouldApplyRepeatedlyAndClampHealth` | Tests repeated and lethal piercing damage. | Each hit is applied and health cannot fall below zero. |
| `nonPositivePiercingDamageShouldNotChangeCombatValues` | Tests zero and negative piercing damage. | Health, block and armour remain unchanged. |
| `piercingDamageShouldNotifyHealthAndDeathOnce` | Tests health updates and death events. | Health updates are emitted correctly and death is reported only once. |

### Integration Testing

**Test file:**  
`source/core/src/test/com/csse3200/game/components/combat/BattleControllerTest.java`

| Test | Description | Expected Result |
|---|---|---|
| `poisonShouldUseDefensesAndExpireAfterTwoEnemyTurns` | Tests POISON in the enemy-turn lifecycle. | Poison processes before the enemy acts, uses block and armour, and expires after two turns. |
| `poisonShouldSkipKilledEnemyAndContinueToNextEnemy` | Tests an enemy killed by POISON before acting. | The dead enemy does not act and the next living enemy continues its turn. |
| `poisonShouldWinWhenLastEnemyDiesBeforeActing` | Tests lethal POISON against the final enemy. | The enemy does not act, the battle enters VICTORY, and the battle-end event fires once. |

### Test Evidence

Commit: https://github.com/UQcsse3200/2026-studio-3/commit/efcef20

