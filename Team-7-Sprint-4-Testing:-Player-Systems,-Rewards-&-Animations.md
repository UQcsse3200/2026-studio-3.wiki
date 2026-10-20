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


## Curse Items and Energy Cap

Tests for the four curse items (Ashen Ember, Brand of the Damned, Shattered Aegis, Blood-Oath Sigil), the shared `CursePenalties` helpers, and the max energy cap of 5.

Curse effects are not stored as permanent stat changes. Each battle rebuilds them from the inventory, so most tests create a fresh player entity, apply the curse effect, and then check how later gains or turn starts are changed.

### Unit tests (`CurseItemEffectsTest`)

| Test | Scenario | Expected |
|---|---|---|
| `ashenEmberReducesMaxEnergyButNeverBelowOne` | Max energy 3, apply Ashen Ember once, then twice more | 2, then stays at 1 |
| `itemEffectApplierDispatchesAshenEmber` | Apply `ASHEN_EMBER` through `ItemEffectApplier` | Max energy 3 → 2 |
| `brandOfTheDamnedReducesEachStrengthGainToAMinimumOfZero` | 1 Brand; card grants +2 Strength, then Blessed Crest grants +1 | Strength 1, then still 1 (Crest fully cancelled) |
| `shatteredAegisReducesEachBlockGainToAMinimumOfZero` | 1 Shattered Aegis; gain 5 Block, then 1 Block | Block 4, then still 4 |
| `curseCopiesStackTheirPenalties` | 2 Blood-Oath Sigils and 2 Shattered Aegis | Blood-Oath penalty 2; Block gain of 2 → 0, gain of 5 → 3 |
| `penaltiesDoNothingWhenTheCurseIsNotOwned` | No curses | Penalty 0; Strength gain of 5 stays 5 |
| `curseEffectsRequireCombatStats` | Player with no `CombatStatsComponent` | Each battle curse throws `IllegalArgumentException` |

### Unit tests in other classes

| Test | Scenario | Expected |
|---|---|---|
| `BattleControllerTest.bloodOathSigilDrainsHealthAtPlayerTurnStart` | Player: 20 Health, 1 Blood-Oath Sigil; battle starts | Health 18 |
| `BattleControllerTest.bloodOathSigilNeverDrainsBelowOneHealth` | Player: 3 Health, 2 Sigils (4 damage); battle starts | Health 1, player alive |
| `BattleControllerTest.playerStartDoesNotDrainHealthWithoutBloodOathSigil` | Player: 20 Health, no Sigil | Health stays 20 |
| `CardEffectHandlerTest.fullyCancelledStrengthGainKeepsExistingStrength` | 1 Brand; Inner Focus (+2), then Astral Ward (+1) | Strength 1 after both (second gain is a no-op) |
| `EnergyComponentTest.shouldSetGetMaxEnergy` | Set max energy to 4, 20, -5 | 4, capped at 5, raised to 1 |
| `EnergyComponentTest.constructorClampsMaxEnergyToTheCap` | Create with 6, and with 0 | Max and current energy 5; max energy 1 |
| `PlayerRunStateTest.energyItemsGiveTheSameMaxEnergyInEitherAcquisitionOrder` | Base energy 5; Ember of the Divine + Ashen Ember in both orders | Max energy 5 in both cases |
| `RewardGeneratorTest.itemRewardPoolIncludesOnlyPostBattleItems` | Generate 200 item rewards | No curse item ever appears |
| `ItemFormattingTest.curseItemsShowChanceEventsAsSource` | Every curse item | Source is "Chance Events" |

### Validation and design decisions

| Found | Change |
|---|---|
| Brand of the Damned as "-1 Strength at battle start" did nothing, because every battle starts at 0 Strength and we did not want negative Strength | Changed it to reduce every Strength gain by 1, the same mechanism as Shattered Aegis |
| Curse penalties are stored as hidden status effects, which Cleanse or the status row might affect | Checked that Cleanse only removes Poison, Vulnerable and Feeble, and the status row only shows known debuffs; penalties are neither cleansed nor shown |
| Blood-Oath Sigil could kill the player at the start of their turn with no chance to react | Health never drops below 1 from the Sigil |
| Block is reset at the start of each turn, so blockable Sigil damage would behave inconsistently | The Sigil uses piercing damage, bypassing Block and Armour |
| Max energy was saved to `RunState` after each win with item effects already applied, so Ashen Ember and Ember of the Divine applied again every battle | Max energy is no longer saved after battle; item effects are re-derived from the inventory |
| Code review: a fully cancelled Strength gain reset existing Strength, because `applyStatusEffect` replaces the status | A gain reduced to 0 is now skipped; added a regression test |
| Code review: the `EnergyComponent` constructor did not apply the cap, so a base energy above 5 bypassed it | Constructor clamps to 1–5; 10 existing tests used 10 energy and were updated to stay within the cap |
| `CardPlayServiceIntegrationTest` played six cards in one turn, which no longer fits in 5 energy | Each card is played on a fresh turn, and the test still checks the total energy spent (7) |
| Code review: Ember of the Divine and Ashen Ember gave different max energy depending on which was obtained first | Their net change is applied once after all other items; the first attempt applied it once per owned item and failed 2 tests, so it was moved out of the loop |
| Adding curse items broke the reward pool test, which expected every item type to appear as a battle reward | The test now excludes curse items and also checks they never appear |
| The Strength regression test was lost while resolving a merge conflict in `CardEffectHandlerTest` | Restored on the group branch |
