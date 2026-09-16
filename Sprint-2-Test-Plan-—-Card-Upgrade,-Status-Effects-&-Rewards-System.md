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


