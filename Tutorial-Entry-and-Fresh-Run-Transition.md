# Tutorial Entry and Fresh Run Transition

## 24 October personal gameplay evidence

**24 October final acceptance:** [Sprint 4 Tutorial Acceptance 24 October 2026](Sprint-4-Tutorial-Acceptance-24-October-2026) records main `6c7a8d37`, 15 captures, 2,711 tests/336 suites and the tester-reported combined player journey. The Status prompt/Poison-hover overlap is retained as a known UI limitation; resizing was not tested.

Skip retained opening narration; tutorial entry played it before battle. Continue and voluntary Exit reset directly to Map without replaying it, as reported by Joel. Visible post-transition HUD is 100/100 HP and 50 Gold; exact deck/item counts were not captured.

![Fresh Map after Continue; introduction is visible and HUD has reset to 100/100 HP and 50 Gold. Absence of repeated narration is tester-reported.](https://raw.githubusercontent.com/wiki/UQcsse3200/2026-studio-3/images/joel-sprint4/2026-10-24/S4-10-victory-to-fresh-map.png)

*Fresh Map after Continue; introduction is visible and HUD has reset to 100/100 HP and 50 Gold. Absence of repeated narration is tester-reported.*

![Fresh Map after voluntary Exit Tutorial; HUD shows 100/100 HP and 50 Gold.](https://raw.githubusercontent.com/wiki/UQcsse3200/2026-studio-3/images/joel-sprint4/2026-10-24/S4-11-tutorial-exit-map.png)

*Fresh Map after voluntary Exit Tutorial; HUD shows 100/100 HP and 50 Gold.*

## Sprint 4 current routing

**Owner:** Joel Zhan, Team 2. **Reviewed:** 21 October 2026 against main `80a33a33`. New work is [#448](https://github.com/UQcsse3200/2026-studio-3/issues/448) under [#439](https://github.com/UQcsse3200/2026-studio-3/issues/439), delivered through [#531](https://github.com/UQcsse3200/2026-studio-3/pull/531).

| Entry or outcome | Current route |
| --- | --- |
| Enter Tutorial | `startTutorialBattle()` -> opening narration -> isolated teaching battle. |
| Real tutorial victory | Complete enemy release -> [Tutorial Victory Screen](Tutorial-Victory-Screen) -> Continue once -> `startRunAfterTutorial()` -> reset -> fresh Map. |
| Voluntary Exit Tutorial | `startRunAfterTutorial()` -> reset -> Map; no victory screen. |
| Skip Tutorial | `startNewRun()` -> reset -> opening narration -> fresh Map. |

Both fresh-run methods reuse `resetRunState()`, which disposes the outgoing screen before clearing the old run. This prevents final screen state capture from restoring tutorial values into the new player/deck. Tutorial rewards and active Map progress do not carry into the normal run. The fresh Map displays its [Map Introduction](Map-Introduction).

### Integration and the reason for the route change

[Main sync #500](https://github.com/UQcsse3200/2026-studio-3/pull/500) retained Team 2's work while adapting tutorial initialisation to `setupTutorialGuidance`; its recorded checks include Core tests, formatting, Desktop classes and in-game tooltip/tutorial checks. [#501](https://github.com/UQcsse3200/2026-studio-3/pull/501) added [live Poison teaching](Tutorial-Status-Teaching). The current scene uses Team 1's Votive Attendant and `TutorialEnemyAI`, as documented in [their integration page](Tutorial-Enemy-Integration-Debug-Commands-and-Forms).

[#460](https://github.com/UQcsse3200/2026-studio-3/pull/460) originally reused the ordinary new-run route after victory. When integration placed narration before the tutorial, that call replayed the opening story. [4af84db9](https://github.com/UQcsse3200/2026-studio-3/commit/4af84db9b21c7e4d2f17cd4c61616ad6c6fcdda0) changed Continue to the direct-to-Map reset path. Regression evidence verifies no second narration, clean state and repeated-input protection. This shows why a shared method must still be checked in the complete entry-to-completion journey after cross-team routing changes.

See [Tutorial Acceptance Test Plan](Tutorial-Acceptance-Test-Plan) for build-specific Sprint 4 records. Joel owns the entry/reset and these extensions; teammates retain their original controller, view, content and enemy-system contributions. Codex assisted with this evidence-based documentation update.

## Historical Sprint 3 reference

The material below is retained as the original Sprint 3 implementation and build-specific evidence. Its pending-work statements and navigation descriptions apply to those historical builds. The Sprint 4 section above supersedes them for current behaviour; the old test results have not been relabelled as new executions.

## Overview

**Contributor:** Joel Zhan (@Joel9368)  
**Team:** Team 2  
**Sprint:** 3  
**Task:** [#364 — New Game Tutorial Entry, Fresh Run Transition and Help UI Polish](https://github.com/UQcsse3200/2026-studio-3/issues/364)  
**Feature:** [#339 — New Player Battle Tutorial and Contextual Event Help](https://github.com/UQcsse3200/2026-studio-3/issues/339)  
**Integration branch:** `Feature-2-Sprint3-TutorialTooltips`  
**Last updated:** 9 October 2026

My contribution provides the New Game tutorial choice, the shared transition into a fresh normal run, and pixel-art polish for the tutorial-choice dialog and Dice/Card Fusion Help controls. The entry/reset work was integrated through [PR #377](https://github.com/UQcsse3200/2026-studio-3/pull/377) and [PR #398](https://github.com/UQcsse3200/2026-studio-3/pull/398). The visual polish was merged from `tutorial-help-ui` in [PR #412](https://github.com/UQcsse3200/2026-studio-3/pull/412).

The tutorial/tooltips group branch was merged into `main` on 7 October 2026 through [PR #418](https://github.com/UQcsse3200/2026-studio-3/pull/418), with merge commit [`3c6f656c`](https://github.com/UQcsse3200/2026-studio-3/commit/3c6f656c0d040e9807cd08bfc88932f4dd2fa6e5). Earlier verification records below refer to their original PRs/builds. Joel's entry and fresh-run acceptance checks were completed on 9 October 2026 against the frozen submission commit. Results, screenshots and the selected reset-test output are linked under Final Integrated Acceptance. Team 1 safety acceptance remains separate.

## Ownership and Integration

| Contributor | Responsibility |
| --- | --- |
| Joel | New Game choice, shared fresh-run reset/transition, tutorial-choice styling, and Dice/Fusion Help visual polish. |
| Guoqing | Dedicated tutorial battle, isolated battle state, outcome handling, and safe-enemy integration under [#365](https://github.com/UQcsse3200/2026-studio-3/issues/365). |
| Yihan | Reusable contextual Help behaviour, Event rule text, and shared tutorial wording under [#392](https://github.com/UQcsse3200/2026-studio-3/issues/392). |
| Jun | In-battle guidance presentation and later scene UI changes. |
| Zixuan | Tutorial step progression and battle-event integration. |
| Team 1 | Tutorial-specific safe enemy behaviour. |

The live teaching scope follows the [7 October revision in #339](https://github.com/UQcsse3200/2026-studio-3/issues/339). Dedicated Buff/status, drawing/draw-pile and full win/loss lessons are deferred to the next Sprint. The current ordinary Bone Crawler does not establish the planned no-player-death guarantee.

## Player Flow

```mermaid
flowchart TD
    M[Main Menu] --> N[New Game choice]
    N -->|Skip Tutorial| R[Shared fresh-run reset]
    N -->|Enter Tutorial| B[Isolated tutorial battle]
    B -->|Victory or voluntary Exit Tutorial| R
    B -->|Loss or ESC exit| M
    R --> O[Opening narration]
    O --> P[Fresh Map]
```

New Game shows Enter Tutorial and Skip Tutorial before a normal run starts. Enter launches the teaching battle without selecting a Map node. Skip uses the existing normal-run path. Tutorial victory and voluntary Exit Tutorial call the same fresh-run method.

In the frozen build, Health is followed by End Turn guidance. Dismissing the End Turn explanation allows free play without ending the actual turn or starting a normal run. The battle may continue until victory, loss, or a supported exit.

## Entry and Fresh-Run Implementation

| Component | Interface or behaviour |
| --- | --- |
| [MainMenuDisplay](https://github.com/UQcsse3200/2026-studio-3/blob/3f880bd8ea24cb75738d39700aaf9fc48b23f05d/source/core/src/main/com/csse3200/game/components/mainmenu/MainMenuDisplay.java) | Builds the choice dialog and emits separate normal-start and `ENTER_TUTORIAL_EVENT` events. |
| [MainMenuActions](https://github.com/UQcsse3200/2026-studio-3/blob/3f880bd8ea24cb75738d39700aaf9fc48b23f05d/source/core/src/main/com/csse3200/game/components/mainmenu/MainMenuActions.java) | Routes Skip to `game.startNewRun()` and Enter to `game.startTutorialBattle()`. |
| [GdxGame](https://github.com/UQcsse3200/2026-studio-3/blob/3f880bd8ea24cb75738d39700aaf9fc48b23f05d/source/core/src/main/com/csse3200/game/GdxGame.java) | Provides the shared fresh-run method and the dedicated tutorial screen entry. |
| [BattleScreen](https://github.com/UQcsse3200/2026-studio-3/blob/3f880bd8ea24cb75738d39700aaf9fc48b23f05d/source/core/src/main/com/csse3200/game/screens/BattleScreen.java) | Guoqing's outcome route calls the shared fresh-run method for victory or voluntary exit; loss returns to the main menu. |

`startNewRun()` disposes the outgoing screen before resetting state. This order matters because a battle screen captures its final player values when disposed: disposing after reset could write old tutorial values into the new run.

The method clears the screen reference, calls `RunState.endRun()`, and plays the opening narration with Map as its destination. The reset discards the previous player/deck state, active Map state, pending rewards, pending Temple reward and per-run Fusion allowance. The normal Map path then creates the standard starting state.

The [GdxGame reset regression](https://github.com/UQcsse3200/2026-studio-3/blob/3f880bd8ea24cb75738d39700aaf9fc48b23f05d/source/core/src/test/com/csse3200/game/GdxGameTest.java) modifies the old player, deck, items and pending rewards, and simulates another state capture during screen disposal. It verifies that disposal happens before reset, the opening story appears before Map, and the new player/deck use the normal defaults.

## Tutorial Choice and Contextual Help UI Polish

The original placeholder controls were replaced with matching pixel-art assets:

| Asset | Use |
| --- | --- |
| `images/context_help_icon.png` | Shared question-mark control for Dice and both Fusion Help entry points. |
| `images/context_help_rules_frame.png` | Dice and Fusion rules-dialog frame. |
| `images/tutorial_choice_frame.png` | New Game tutorial-choice frame. |
| Existing `images/ancient_temple_choice_button.png` | Close, Enter Tutorial and Skip Tutorial button backgrounds. |

The rules dialog uses a separate title/body layout and a styled Close button. The same Help styling is used in the Dice Event, Fusion introduction, and Fusion card-selection view.

[PixelButtonStyles](https://github.com/UQcsse3200/2026-studio-3/blob/3f880bd8ea24cb75738d39700aaf9fc48b23f05d/source/core/src/main/com/csse3200/game/ui/PixelButtonStyles.java) supplies shared feedback with nearest-neighbour texture filtering. Hover brightens and enlarges the artwork; pressing darkens it, slightly shrinks it and shifts it down. These changes affect drawing while preserving the control's layout and click area.

[ContextualHelpDialog](https://github.com/UQcsse3200/2026-studio-3/blob/3f880bd8ea24cb75738d39700aaf9fc48b23f05d/source/core/src/main/com/csse3200/game/components/chance/ContextualHelpDialog.java) centralises the rules frame, Close styling and Help-button creation. [ChanceEncounterDisplay](https://github.com/UQcsse3200/2026-studio-3/blob/3f880bd8ea24cb75738d39700aaf9fc48b23f05d/source/core/src/main/com/csse3200/game/components/chance/ChanceEncounterDisplay.java) and [CardFusionSelectionView](https://github.com/UQcsse3200/2026-studio-3/blob/3f880bd8ea24cb75738d39700aaf9fc48b23f05d/source/core/src/main/com/csse3200/game/components/chance/CardFusionSelectionView.java) reuse it.

This visual work preserves Yihan's Help behaviour and rule text. Opening or closing Help must preserve the active Dice interaction and Fusion selections, deck, allowance and delegated session. Ordinary Chance Events do not gain this contextual Help control.

## Recorded Verification

The table below summarises historical PR verification records. The separate 9 October 2026 acceptance run, including one re-executed reset regression, is documented under Final Integrated Acceptance.

| Evidence | Recorded result | Coverage and limit |
| --- | --- | --- |
| [PR #377](https://github.com/UQcsse3200/2026-studio-3/pull/377) | Automated suite and manual menu/Skip checks passed. | Choice events, menu routing, disposal-before-reset, initial state and deck. Tutorial battle launch was not connected at that earlier stage. |
| [PR #398](https://github.com/UQcsse3200/2026-studio-3/pull/398) | Automated tests, formatting and manual checks passed. | Opening narration -> Map, repeated fresh runs, story skip, and normal card/reward/Event Help regression. |
| [PR #402](https://github.com/UQcsse3200/2026-studio-3/pull/402) | Tutorial routing and battle integration checks recorded by Guoqing. | Dedicated tutorial entry, isolated state and outcome wiring; final Team 1 safety is separate. |
| [PR #412](https://github.com/UQcsse3200/2026-studio-3/pull/412), authored commit [`2d7f9b5`](https://github.com/UQcsse3200/2026-studio-3/commit/2d7f9b519fc743a9228ca4b4fb6e77d33625e84c) | 24 existing Help-related tests passed; formatting/diff and manual UI checks passed. | Dice Help, Fusion introduction/selection Help, closing and state preservation, tutorial-choice styling, hover and pressed feedback. |
| [PR #414](https://github.com/UQcsse3200/2026-studio-3/pull/414), Jun's later integration | The PR reports 1,778 core tests, desktop compilation and formatting checks passed. | Later group scene integration retains #412; its final graphical acceptance remains required. |
| [PR #418](https://github.com/UQcsse3200/2026-studio-3/pull/418) | Merged into main on 7 October 2026. The PR reports 2,034 passing core tests, desktop compilation, Spotless and whitespace checks on source commit `e23f1c2f`. | Group integration evidence; final manual entry, completion, exit and fresh-run acceptance is recorded separately. |

The 24-test figure in #412 consists of ChanceEncounterDisplayTest, CardFusionContextualHelpTest and CardFusionSelectionViewTest. It is contextual Help regression evidence, not a complete tutorial acceptance count.

### Manual UI Record for #412

**Environment:** Windows, Git Bash, Java 21; Gradle cache at `C:/gradle-cache`.  
**Recorded date:** 7 October 2026.

| Scenario | Recorded result |
| --- | --- |
| New Game tutorial-choice UI and buttons | PASS |
| Dice Help opening and closing | PASS |
| Fusion introduction Help opening and closing | PASS |
| Fusion selection Help closing with selections retained | PASS |
| Hover and pressed feedback on the styled controls | PASS |

### Re-running Relevant Checks

Run project checks from Git Bash with the established Java and cache paths:

```bash
cd /e/UQ/CSSE3200/2026-studio-3/source

export JAVA_HOME="/e/Java"
export PATH="$JAVA_HOME/bin:$PATH"

./gradlew -g C:/gradle-cache :core:test --tests 'com.csse3200.game.components.mainmenu.MainMenuDisplayTest' --tests 'com.csse3200.game.components.mainmenu.MainMenuActionsTest' --tests 'com.csse3200.game.GdxGameTest'
./gradlew -g C:/gradle-cache :core:test --tests 'com.csse3200.game.components.chance.ChanceEncounterDisplayTest' --tests 'com.csse3200.game.components.chance.CardFusionContextualHelpTest' --tests 'com.csse3200.game.components.chance.CardFusionSelectionViewTest'

./gradlew -g C:/gradle-cache format
./gradlew -g C:/gradle-cache formatCheck
git diff --check
```

When recording another run, retain its actual commit, results and test count; newer group changes can change the count.

## Final Integrated Acceptance

**Executed by:** Joel Zhan (@Joel9368)
**Execution date:** 9 October 2026 (AEST)
**Environment:** Windows, Git Bash, Java 21.0.4
**Tested commit:** `ff81a12a587472d2a90df0ae922e2d698975cfb6`

The Sprint 3 code cutoff was 8 October 2026 at 15:00 AEST.
These checks were executed after the cutoff against the frozen
main-branch submission commit, including PR #424.

[Full execution record, screenshots, automated command and terminal output](https://github.com/UQcsse3200/2026-studio-3/issues/364#issuecomment-6073217147)

| ID | Check | Observed result | Status |
| --- | --- | --- | --- |
| J1 | Skip Tutorial → opening narration → Map | Map opened at 100 HP/50 gold; an available node could be entered. No tutorial UI remained. | PASS |
| J2 | Tutorial victory → opening narration → fresh Map | Normal combat victory progressed to Map. HP/gold changed from 95/50 before victory to 100/50. No normal reward screen, stale guidance or duplicate transition appeared. | PASS |
| J3 | Voluntary Exit Tutorial → opening narration → fresh Map | Map opened at 100 HP/50 gold. Tutorial guidance and Exit button were removed; no duplicate transition appeared. | PASS |
| J4 | Re-entry and normal-battle regression | Teaching restarted at the first step without duplicate UI. Normal-battle card dragging, energy changes and turn switching worked; continued play was reported without anomalies. | PASS |
| J5 | Post-transition deck and item comparison | Skip and tutorial-exit paths produced matching 11-card starter decks and empty item inventories. No extra reward screen appeared. | PASS for the tested post-transition state |
| A1 | Existing fresh-run reset regression | One selected test was re-executed and passed; BUILD SUCCESSFUL in 34 seconds. | PASS |

A1 checks disposal before reset, default player state, starter-deck
restoration, empty new-run inventory, and clearing of pending rewards,
the Temple reward flag and the Fusion allowance. Its evidence is the
command and terminal output retained in the linked execution record.

### Validation Limits

- These results cover the tested entry, victory, voluntary-exit,
  re-entry and fresh-run paths. They do not establish complete
  acceptance of every tutorial requirement.
- Access to an existing normal run's items during the tutorial,
  rapid exit/victory callback races, ESC interruption and window
  resizing were not tested in this session.
- One successful playthrough does not establish the planned
  no-player-death or guaranteed-completion behaviour. These remain
  separate acceptance requirements under
  [#365](https://github.com/UQcsse3200/2026-studio-3/issues/365).
- Deferred Buff/status, drawing and full win/loss lessons are outside
  this execution record.

## Reflection and Extension Points

Using one fresh-run method keeps Skip and tutorial completion aligned with the game's normal start path. Disposing before reset prevents outgoing screens from restoring old state. Integrating Team 6's opening story through that same method retained the story flow without adding a second run-initialisation path.

Centralising the Help frame and button feedback keeps the supported views visually consistent. Future presentation changes should reuse these shared styles and preserve the existing Help callbacks and state ownership.

## Related Documentation

- [Tutorial feature overview](https://github.com/UQcsse3200/2026-studio-3/wiki/New-Player-Battle-Tutorial-and-Contextual-Event-Help).
- [Tutorial Battle Setup and Enemy Integration](https://github.com/UQcsse3200/2026-studio-3/wiki/Tutorial-Battle-Setup-and-Enemy-Integration).
- [Contextual Event Help and Tutorial Content](https://github.com/UQcsse3200/2026-studio-3/wiki/Contextual-Event-Help-and-Tutorial-Content).
- [Battle Tutorial Steps and Progression](https://github.com/UQcsse3200/2026-studio-3/wiki/Battle-Tutorial-Steps-and-Progression).
- [Tutorial Acceptance Test Plan](https://github.com/UQcsse3200/2026-studio-3/wiki/Tutorial-Acceptance-Test-Plan).
- [Repository integration contract](https://github.com/UQcsse3200/2026-studio-3/blob/3f880bd8ea24cb75738d39700aaf9fc48b23f05d/docs/tutorial/battle-tutorial-integration.md).

## AI Assistance Disclosure

ChatGPT/Codex assisted with drafting and reviewing this documentation. Descriptions were checked against the linked issues, PR evidence, and source. Individual implementation ownership and the limits of recorded verification are identified above.
