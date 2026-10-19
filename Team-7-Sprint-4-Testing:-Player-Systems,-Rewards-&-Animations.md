## Armour-Absorbed Hit Feedback

Tests for the Armour icon shown when a hit is fully absorbed by Armour, for both player → enemy and enemy → player attacks.

### Unit tests (`BattleAnimationCoordinatorTest`)

Battle listeners are notified before damage is applied, so each test follows the real
order: trigger the attack event → apply damage → `coordinator.update()` (next frame)
→ check which visuals were spawned.

| Test | Scenario | Expected |
|---|---|---|
| `fullyAbsorbedHitShouldShowArmourIconOnTopOfHitBurst` | Enemy: 5 Armour, takes 3 | Hit burst, then Armour icon |
| `hitThatPartlyBreaksThroughArmourShouldOnlyShowHitBurst` | Enemy: 2 Armour, takes 5 | Hit burst only |
| `hitOnUndefendedTargetShouldOnlyShowHitBurst` | Enemy: no Armour, takes 5 | Hit burst only |
| `enemyAttackFullyAbsorbedByPlayerArmourShouldShowArmourIconOnPlayer` | Player: 5 Armour, hit for 3 | Armour icon on player |
| `enemyAttackStoppedByBlockAloneShouldNotShowArmourIcon` | Player: 5 Block + 5 Armour, hit for 3 | No icon (Block absorbed it, Armour unused) |
| `enemyAttackThatBreaksThroughPlayerArmourShouldNotShowArmourIcon` | Player: 2 Armour, hit for 5 | No icon |
| `twoAbsorbedAttacksInTheSameFrameShouldShowOneArmourIcon` | Player: 10 Armour, two hits of 3 in the same frame | Only one icon (no stacking) |

`createCoordinatorWithEnemy` and `createCoordinatorWithDefendedPlayer` set up a target
with given health and Armour, and can be reused for future animation tests.

### Validation and design decisions

| Found | Change |
|---|---|
| A hit fully absorbed by Armour looked the same as one that dealt damage | Added the Armour icon for fully absorbed hits |
| First design delayed the hit burst by one frame; 6 tests in `EnemyStatusVisualIntegrationTest` failed because visual order changed | Kept the hit burst immediate and only added the icon on top |
| Icon covered the enemy sprite | Moved above the head and reduced its size |
| Icon on the player was too small and hard to see | Separate player style: larger, shown longer, placed higher |
| Tried a sky-blue icon, but it would clash with changing battle backgrounds | Kept the grey-white icon |
| Two enemies attacking in quick succession made icons overlap | Reuse the icon already showing instead of stacking |
