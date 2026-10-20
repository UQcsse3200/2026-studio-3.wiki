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

## Vulnerable Reapplication and Enemy Status Visuals

Tests for Vulnerable reapplication rules and the sizing and alignment of Poison, Vulnerable and Feeble animations.

### Unit tests (`ArmorAndStatusEffectTest`)

| Test | Scenario | Expected |
|---|---|---|
| `vulnerableReapplicationExtendsShorterDuration` | Apply Vulnerable for 2 turns, then 5 turns | Remaining duration becomes 5 |
| `vulnerableReapplicationUsesRemainingDurationWithoutStacking` | Apply for 4 turns, tick to 3, then reapply shorter, equal and longer durations | Keeps the longer current remaining duration without adding durations; value stays 1 |
| `permanentVulnerableWinsInEitherApplicationOrder` | Apply permanent and finite Vulnerable in both orders | Remains permanent with value 1 |
| `mergedVulnerableExpiresWithOneNotificationPerApplicationAndRemoval` | Apply twice, then tick until expiry | Duration counts down 3 → 2 → 1 → removed; two application events and one removal event |

Affected integration tests also expect an applied Vulnerable value of 1. Damage, target and duration assertions were unchanged.

### Unit tests (`EnemyStatusEffectVisualComponentTest`)

| Test | Scenario | Expected |
|---|---|---|
| `realTallAndCrawlerAssetsUseCenteredSinglesAndUniformForegroundOrbits` | Apply single and combined statuses to tall and short enemy sprites at different positions and scales | Burst centres on the visible body; each effect stays within its size limits; existing orbit layout is preserved |
| `rectangularEffectKeepsItsAspectRatioInBothPhases` | Render a rectangular effect during application and persistent playback | Preserves aspect ratio and fits within 90% of target width and height |
| `realStatusSheetsKeepTheirVisibleCentreOnTheMovingTarget` | Render the real Poison, Vulnerable and Feeble sheets while moving the target | Visible effect artwork stays centred on the target despite transparent margins |
| `orbitUsesSharedFrameTimeAndRedistributesWithoutResetOnReplay` | Change active status combinations and replay application effects | Effects share orbit timing and redistribute without resetting the orbit |
| `clearedOrDeadStatusesStopDrawingEvenBeforeCoordinatorCleanup` | Remove a status or kill its target | The corresponding persistent effect stops drawing |

The tall and crawler asset test checks all seven non-empty combinations of the three statuses. The size limit applies to each effect, not the combined orbit footprint.

### Validation and design decisions

| Found | Change |
|---|---|
| A shorter Vulnerable application replaced a longer remaining duration | Reused Feeble's non-stacking merge rule: keep the longer remaining duration, fix value at 1 and prioritise permanent status |
| Existing integration tests expected Vulnerable value 2 | Updated those assertions to 1; Team 6 confirmed the fixed 1.5 damage multiplier was unaffected |
| Status visuals were too large compared with enemy artwork | Limited effect size using visible enemy bounds while preserving aspect ratio |
| Poison and application bursts appeared offset from the enemy | Accounted for transparent image margins and centred bursts on the visible body |
| Animation polish could disturb existing multi-status playback | Retained the orbit behaviour and checked it with regression tests |

In-game visual checks were used to review size and alignment. Automated tests verify the rules and rendering calculations; they do not replace visual inspection.

## Reward, Inventory, Victory and Defeat UI (Keyue Lu)

Tests for the player-facing Gold/item reward flow, the compact battle inventory, and the two normal end-of-battle screens. These tests focus on a useful boundary: viewing a reward must not grant it; a successful claim changes run state once; visual feedback and screen navigation happen afterwards. Card generation and Chance Event grants remain owned by their respective teams.

### Unit tests: reward generation and claiming

| Test | Scenario | Expected |
|---|---|---|
| `RewardGeneratorTest.generatedGoldShouldAlwaysBeWithinRange` | Generate Gold offers repeatedly | Base Gold stays within 20–30 |
| `RewardGeneratorTest.itemRewardPoolIncludesOnlyPostBattleItems` | Generate ordinary item rewards | Curse and event-only items do not appear |
| `PlayerRunStateTest.luckyCoinPreviewMatchesClaimedGold` | Preview and claim a Gold reward while owning a Shard of Fortune | Preview matches the actual bonus and final balance |
| `RewardDisplayTest.goldClaimConsumesOneLuckyCoinAndSavesBeforeFeedbackCompletes` | Claim Gold with two Shards, then advance the flight animation | Gold and one-copy consumption are settled; the checkpoint callback runs before navigation/feedback completes |
| `RewardDisplayTest.claimingCardUpdatesDeckAndRunsCheckpointBeforeNavigation` | Open Card candidates, choose one, and send repeated selection input | Exactly one card enters the deck; checkpoint precedes the single navigation event |
| `RewardDisplayTest.failedGoldClaimDoesNotSaveOrNavigateAndCanBeRetried` | First claim attempt throws, then the player retries | No claim/checkpoint/navigation on failure; the later successful attempt is accepted |
| `RewardDisplayTest.emptyCardPoolLeavesOnlyGoldAndItemPanelCards` | No selectable Card candidates exist | Only Gold and Item options are shown, with no empty Card choice |

### Unit tests: inventory, item effects and artwork

| Test | Scenario | Expected |
|---|---|---|
| `InventoryPopupComponentTest.curseRowShowsTypeCountAndStackedEffectWithoutUseAction` | Open inventory with stacked curse copies | CURSE, count and combined effect appear; no USE action |
| `InventoryPopupComponentTest.usingLastAegisImmediatelyRemovesItsRowAndGrantsArmour` | Use the last Aegis Fragment during a valid turn | Armour increases and its inventory row disappears |
| `InventoryPopupComponentTest.useButtonRechecksTurnStateWhenClickedAfterOpening` | Turn permission changes after the popup opens | The click cannot use an item outside the permitted player turn |
| `InventoryPopupComponentTest.crestFeedbackShowsZeroWhenCurseCancelsTheStrengthGain` | Use Blessed Crest under Brand of the Damned | The short feedback shows the actual +0 Strength, not a fixed +1 |
| `InventoryPopupComponentTest.healingItemIsDisabledAtFullHealthAndEnabledAfterDamage` | View Ambrosia at full Health, then after taking damage | USE is unavailable at full Health and available when healing can work |
| `PlayerRunStateTest.eternalVitalityImmediatelyRaisesMaxHealthHealsAndIsNotReappliedOnNewScreens` | Gain Eternal Vitality, then recreate the player | +20 max Health and immediate full heal occur once; screen recreation does not grant another +20 |
| `ItemLibraryDisplayTest.everyItemHasTransparentCutoutWhileLibraryKeepsFramedArtwork` | Check the assets used by inventory/rewards and the Item Library | Every item has a cutout; the Library retains its framed artwork |

### Unit tests: result-screen timing and interaction

| Test | Scenario | Expected |
|---|---|---|
| `VictoryAnimationControllerTest.titleLettersRevealFromLeftToRight` | Advance the Victory entrance in steps | VICTORY letters appear in order |
| `VictoryAnimationControllerTest.wingsOpenWhileVictoryLettersAreAppearing` | Advance title and crest actions together | Wings open during the title reveal rather than after it |
| `VictoryAnimationControllerTest.entranceBecomesInteractiveOnlyAfterPresentationCompletes` | Attempt input before and after entrance completion | Reward choices become active only when the entrance is ready |
| `RewardDisplayTest.victoryPanelKeepsItsLogicalSizeAcrossViewportWidths` | Rebuild the Victory UI at different viewport widths | Panel and reward cards retain their intended logical dimensions |
| `DefeatDisplayTest.intactWingHoldsThenBreaksWithDampedShiverAndFragments` | Advance the Defeat animation by time | Wing stays intact briefly, then breaks and settles with fragments/shiver |
| `DefeatDisplayTest.backgroundInputDoesNotReturnButButtonReturnsOnlyOnce` | Click the background and then the Return button repeatedly | Background does nothing; the button triggers one return |
| `EndBattleScreenTest.victoryCannotLeaveUntilRewardClaimedThenContinuesToMapOnce` | Try to leave Victory before claiming, then claim | No early exit; one continuation after claim |

### Validation and design decisions

| Found / risk | Change or check |
|---|---|
| Reward cards could be clicked twice or during entrance | Guard claims and keep input disabled until the entrance is ready; tests check single settlement and navigation |
| A visual flight could be mistaken for the reward transaction | Assert the run-state change and checkpoint occur before the flight finishes; the flight is feedback only |
| Long item text and varied window sizes could disturb the UI | Use fixed logical layout dimensions and compact descriptions; inventory, Library, Victory and Defeat resize tests check the resulting structure |
| Fixed USE feedback could say +1 Strength even when a curse cancels it | Derive feedback from the actual before/after value and test the +0 case |
| An item icon frame looked doubled in inventory/rewards | Use transparent item cutouts there while retaining framed artwork in the Item Library; asset tests check both variants |
| Any-key dismissal could accidentally leave Defeat | Require the visible Return button and guard repeated activation |

**Validation run:** On 21 October 2026, a focused `:core:test` run for `RewardDisplayTest`, `VictoryAnimationControllerTest`, `DefeatDisplayTest`, `InventoryPopupComponentTest`, `ItemLibraryDisplayTest`, `PlayerRunStateTest`, `RewardGeneratorTest`, `RewardServiceTest`, `ItemEffectApplierTest` and `EndBattleScreenTest` completed with `BUILD SUCCESSFUL`. This is a selected test run, not a claim that every test in the repository ran here. Automated tests verify state, layout values and event ordering; the final pixel-art appearance and animation feel also need in-game visual review.

Test source: `source/core/src/test/com/csse3200/game/` (`rewards/`, `maps/`, `components/battle/`, `components/library/`, `components/spritedisplay/displaying/` and `screens/`). Related implementation details: [Reward System](Reward-System), [Inventory and Item Persistence](Inventory-and-Item-Persistence), [Victory Screen and Reward Feedback](Victory-Screen-and-Reward-Feedback), and [Defeat Screen and Return Flow](Defeat-Screen-and-Return-Flow).
