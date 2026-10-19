# Status Icons and Tooltips Test Plan (Sprint 4)

**Scope:** [Issue #434 — Enemy status icons and player status row placement](https://github.com/UQcsse3200/2026-studio-3/issues/434) and [Issue #484 — Strength from cards replaces instead of stacking](https://github.com/UQcsse3200/2026-studio-3/issues/484)

**Feature page:** [Status Icons and Tooltips](Status-Icons-and-Tooltips)

**Integration:** [Team 1 Sprint 4 PR #489](https://github.com/UQcsse3200/2026-studio-3/pull/489)

## Purpose

Every combatant shows its active statuses as a row of icons under its health bar, with a number beside each icon and a hover panel explaining the status. The row is built by `StatusIconDisplay` from the statuses in `CombatStatsComponent`, using the text and icons in `StatusInfo`, and the hover panel is `StatusTooltip`. The old "Debuff:" row in `PlayerStatsDisplay` was removed. Separately, `CombatStatsComponent.applyStatusEffect` now adds Strength to the existing value instead of replacing it.

This page records the tests added for these changes and maps them to the acceptance criteria of issues #434 and #484.

## Automated test coverage

The work added three new test classes and changed two existing ones, **50 JUnit tests** in total.

| Test class | Tests |
| --- | ---: |
| [StatusInfoTest](https://github.com/UQcsse3200/2026-studio-3/blob/main/source/core/src/test/com/csse3200/game/components/status/StatusInfoTest.java) (new) | 11 |
| [StatusTooltipTest](https://github.com/UQcsse3200/2026-studio-3/blob/main/source/core/src/test/com/csse3200/game/components/status/StatusTooltipTest.java) (new) | 15 |
| [StatusIconDisplayTest](https://github.com/UQcsse3200/2026-studio-3/blob/main/source/core/src/test/com/csse3200/game/components/status/StatusIconDisplayTest.java) (new) | 16 |
| [PlayerStatsDisplayTest](https://github.com/UQcsse3200/2026-studio-3/blob/main/source/core/src/test/com/csse3200/game/components/player/PlayerStatsDisplayTest.java) (rewritten) | 5 |
| [ArmorAndStatusEffectTest](https://github.com/UQcsse3200/2026-studio-3/blob/main/source/core/src/test/com/csse3200/game/components/ArmorAndStatusEffectTest.java) (added to) | 3 |

**StatusInfoTest** checks the status data:
- every status is found by its stored key, ignoring case and the `TAUNT:<id>` suffix; unknown keys return nothing
- `%d` is filled only where the text mentions an amount
- finite and permanent durations are worded correctly
- every status has a title, rules text and PNG icon, and each icon path is listed once
- Poison groups are listed soonest first, permanent last, with "1 stack" and "1 turn" in the singular

**StatusTooltipTest** checks the hover panel:
- it appears centred above the icon on mouse enter and hides on exit
- it ignores touch input and moves between the icon's own children
- its text refreshes while open, and it closes when the status ends or the icon is removed or hidden
- it follows the icon, moves below when there is no room above, and stays inside the stage
- it never blocks clicks on anything underneath

**StatusIconDisplayTest** checks the icon row:
- it is hidden with no statuses and ignores statuses it has no entry for
- icons follow display order, not the order statuses were applied
- the number shows stacks for Poison, turns for timed statuses, points for Strength and nothing for other permanent statuses, and updates when a status ticks down
- the row empties when the last status is removed, and icons with unloaded textures are skipped
- hovering shows the right title, text and duration, including each Poison group
- the row is centred just below (or above) its anchor and is removed on dispose

**PlayerStatsDisplayTest** was rewritten after the old status row was removed: it checks health, armour and safe disposal, and that applying a status adds nothing to `PlayerStatsDisplay`. The nine tests for the old row were removed with it.

**ArmorAndStatusEffectTest** gained three Strength tests: reapplying Strength adds to the existing value, a permanent Strength stays permanent in either order, and reapplying keeps the longer duration and fires `statusEffectApplied` each time.

`EncounterGameAreaAssetsTest` also lost its check for the old debuff icon, since that icon is no longer used.

## Acceptance-criteria traceability

### Issue #434: status icons and tooltips

| # | Required behaviour | Automated evidence | Result or gap |
| ---: | --- | --- | --- |
| 1 | Every active status on an enemy has an icon, and its count matches the remaining turns. | `shouldShowStatusesAppliedBeforeCreate()`, `shouldShowStacksForValueStatusesAndTurnsForTheRest()`, `shouldUpdateTheCountWhenAStatusTicksDown()`; `shouldFindEveryStatusByItsStoredKey()` and `shouldGiveEveryStatusATitleDescriptionAndPngIcon()` cover all seven statuses. | Covered. Poison deliberately shows total stacks instead of turns (see below). |
| 2 | When a status is removed, its icon disappears in the same frame. | `shouldHideOnceTheLastStatusIsRemoved()` removes the status and checks the row on the next `update()`. | Covered. |
| 3 | Hovering any icon shows its description, which hides again when the cursor leaves. | `shouldExplainTheStatusWhenItsIconIsHovered()`, `shouldFillTheStatusValueIntoTheTooltipDescription()`, `shouldShowTheStatusTextCentredAboveTheIcon()`, `shouldHideWhenThePointerLeavesTheIcon()`. | Covered. |
| 4 | The player's statuses are shown next to the player and no longer in the old status row. | `shouldLeaveStatusEffectsToTheStatusIconDisplay()` checks `PlayerStatsDisplay` no longer shows statuses; `shouldCentreTheRowJustBelowTheAnchor()` checks the row's placement. | Covered. **Scope change:** the icons sit under the player's health bar, matching the enemies, rather than above the player as first written in the issue. |
| 5 | The tutorial highlights still point at the correct health and armour displays. | `shouldShowCurrentHealthOnCreate()` and `shouldOnlyShowTheArmourIconWhileThePlayerHasArmour()` exercise the actors the tutorial getters return; the getters themselves were not changed. | Covered for the health and armour actors. The tutorial highlight itself is Team 2's and is covered by their own tests. |

### Issue #484: Strength stacking

| # | Required behaviour | Automated evidence | Result or gap |
| ---: | --- | --- | --- |
| 1 | Two Strength gains in a row add up. | `strengthReapplicationAddsToTheExistingValue()` (2 + 3 = 5). | Covered. |
| 2 | Strength from Warrior's Crest and from cards adds together. | `strengthReapplicationAddsToTheExistingValue()` covers the shared rule in `applyStatusEffect`; Team 7's existing `Team7PlayerStateAdapterTest.shouldStackCardStrengthOnExistingItemStrength()` covers card Strength on top of item Strength through the adapter. | Covered; **no test plays a card through `CardEffectHandler` after using Warrior's Crest.** |
| 3 | With a curse, each Strength gain is reduced first and then added. | The reduction happens in `CardEffectHandler` before `applyStatusEffect` is called; Team 7's existing `CardEffectHandlerTest.cursedCardEffectsUseTheReducedStrengthAndBlockValues()` checks the reduced value. | Covered by existing tests; no new test combines a curse with two Strength gains. |
| 4 | The Strength icon and tooltip match the actual value. | `shouldShowStacksForValueStatusesAndTurnsForTheRest()` checks the Strength number; the tooltip title reads the live value. | Covered. |
| 5 | Everything else that reads Strength behaves the same. | Only the stored value changed; the full suite, including the enemy intent and damage tests, passes. | Covered by regression. |

### Poison display

| Required behaviour | Automated evidence | Result |
| --- | --- | --- |
| The icon number is the total Poison stacks. | `shouldShowTotalPoisonStacksAndListEachGroupOnHover()`, `shouldOrderIconsByDisplayOrderNotApplicationOrder()` | Covered. |
| The tooltip lists each Poison group, soonest first, permanent last. | `shouldShowTotalPoisonStacksAndListEachGroupOnHover()`, `shouldListPoisonGroupsSoonestFirstWithPermanentStacksLast()`, `shouldUseTheSingularForOneStackAndOneTurn()` | Covered. |

## How to run the tests

Use **JDK 21** and run commands from the repository's `source` directory. On Windows PowerShell:

```powershell
cd source
.\gradlew.bat :core:test --tests "com.csse3200.game.components.status.*" --tests "com.csse3200.game.components.player.PlayerStatsDisplayTest" --tests "com.csse3200.game.components.ArmourAndStatusEffectTest"
.\gradlew.bat test
.\gradlew.bat :core:jacocoTestReport
```

Note that the class in `ArmorAndStatusEffectTest.java` is named `ArmourAndStatusEffectTest`, and `--tests` matches the class name.

On macOS/Linux, use `./gradlew` in place of `.\gradlew.bat`. The JaCoCo HTML report is at `source/core/build/reports/jacoco/test/html/index.html` when viewed from the repository root. The Team 1 test policy targets at least **90% instruction** and **80% branch** coverage.

## Recorded results and limits

The local run after merging `main` into Feature-1 recorded **2,297 tests passing with no failures**. The JaCoCo report from that run gives the `components.status` package **99.1% instruction** and **84.0% branch** coverage:

| Class | Instruction | Branch |
| --- | ---: | ---: |
| `StatusInfo` | 100.0% | 100.0% |
| `StatusTooltip` | 99.5% | 85.0% |
| `StatusIconDisplay` | 99.3% | 84.8% |

For [PR #489](https://github.com/UQcsse3200/2026-studio-3/pull/489), the [unit-test CI job](https://github.com/UQcsse3200/2026-studio-3/actions/runs/39171321581), [Java-format CI job](https://github.com/UQcsse3200/2026-studio-3/actions/runs/39171321596) and [SonarCloud check](https://github.com/UQcsse3200/2026-studio-3/actions/runs/39171321575) completed successfully, with no new SonarCloud issues.

The tests use a real Scene2D stage with a mocked batch, so they check layout, input and text, but not how the icons look. Readability of the outlined count on different battle backgrounds and the size of the icons were checked by eye in game during development. A test that plays a Strength card through `CardEffectHandler` after Warrior's Crest, and one that applies two Strength gains under Brand of the Damned, would be useful regression additions.
