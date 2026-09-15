## Card Upgrade — Data & Structure (Qing Ding)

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