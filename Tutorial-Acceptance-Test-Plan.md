# Tutorial Acceptance Test Plan

**Team:** Team 2<br>
**Sprint:** 3<br>
**Feature:** [#339](https://github.com/UQcsse3200/2026-studio-3/issues/339)<br>
**Integration task:** [#365](https://github.com/UQcsse3200/2026-studio-3/issues/365)<br>
**Integration branch:** `Feature-2-Sprint3-TutorialTooltips`<br>
**Step-progression scenarios contributed by:** Zixuan Yang (`@yangzixuan840-gif`)<br>
**Last updated:** 6 October 2026

## Purpose and Scope

This shared page records acceptance scenarios and evidence for the tutorial feature. The initial scenarios below cover Zixuan's step progression, prompt integration, and lifecycle cleanup. Guoqing and Zixuan should execute them against the integrated battle; Jun should join the positioned-UI checks.

Other contributors should add their detailed entry, contextual Event help, and enemy-integration results here or link their own records. This page does not claim that the complete Team 2 feature has already passed manual acceptance.

For implementation details and ownership, see [Battle Tutorial Steps and Progression](Battle-Tutorial-Steps-and-Progression) and the [feature overview](New-Player-Battle-Tutorial-and-Contextual-Event-Help).

## Build and Environment

- Reference group commit for this initial plan: [`040b37f0`](https://github.com/UQcsse3200/2026-studio-3/commit/040b37f077252088ce9160310eece10f00129527), including PRs #399, #401, and #402.
- Use JDK 21 and record the actual operating system, resolution, branch, and commit for every graphical test run.
- The current scene uses ordinary `bone_crawler` and a temporary text view. Team 1's safe enemy is a later integration, not a prerequisite for testing today's step progression.
- The current text view does not prove that Jun's final highlights are correctly placed.
- Run the focused automated command from the implementation page before manual testing. A green test workflow is not a manual PASS.

## Manual Acceptance Scenarios

| ID | Actions | Expected result |
| --- | --- | --- |
| T1 | Select New Game, then Enter Tutorial. | The isolated battle opens without choosing a map node. The guide starts at `HAND` and uses the current scene's five-card hand. |
| T2 | Use Continue through the information steps. | Order is HAND, CARD_COST, ENERGY, HEALTH, BUFFS, CARD_DRAW, BATTLE_OUTCOME_RULES, then PLAY_A_CARD. Each step uses its mapped text. |
| T3 | At PLAY_A_CARD, attempt a card that fails validation, then play an affordable card successfully. | The rejected attempt does not advance. The successful play advances to END_TURN. Continue cannot bypass the action gate. |
| T4 | At END_TURN, perform the real End Turn action. | The guide advances to FREE_PLAY on `PLAYER_END`, not from a UI-only Next action. |
| T5 | During the information steps, play a card successfully and then end the turn; continue reading afterward. Separately repeat with End Turn before any successful play. | Completed actions in the correct order are remembered. End Turn before the successful play does not satisfy the later turn requirement. |
| T6 | Win the tutorial, including a test where combat ends before all information steps are visited. | The outcome is handled once. Hints/listeners clear before navigation. The scene starts a fresh normal run; early victory does not leave a stuck guide or a second transition. |
| T7 | Select Exit Tutorial while guidance is active; test repeated selection if possible. | Cancellation is reported once. The scene follows the fresh-run path. No old tutorial prompts appear on the map. |
| T8 | Open the ESC pause menu and leave for the main menu. Start another game afterward. | Screen disposal clears the guide silently. No queued tutorial callback unexpectedly opens a new run after leaving the scene. |
| T9 | Re-enter the tutorial after completing or exiting it. | Guidance starts at HAND again. Listeners, buttons, and outcomes are not duplicated. |
| T10 | With the current ordinary enemy, lose the battle if reachable. | The defensive loss path returns to the main menu once and clears guidance. This test does not establish the future no-player-death guarantee. |
| T11 | After Jun's view is integrated, resize the window and rebuild/change the hand. Check every requested highlight, including a status row with no active effect. | Highlight bounds follow live targets. Text remains readable; cards and End Turn remain usable. A missing target does not block progression. |
| T12 | Select Skip Tutorial, then play a normal battle. Also play a normal battle after completing the tutorial. | Skip creates no tutorial guide. Normal battles have no leftover prompts or tutorial action gates; normal battle rules and transitions remain active. |

For the fresh-run checks in T6/T7, record health, deck, gold, and pending rewards before and after the transition. Tutorial changes must not carry into the normal run. Joel and Guoqing own that reset path; this plan checks that the guidance handoff does not interfere with it.

## Manual Execution Record

**No manual execution is claimed by this update.** Replace NOT TESTED only after running the scenario and retaining evidence. Use PASS, FAIL, NOT TESTED, or BLOCKED; record the tested commit and any limitation rather than inferring a result from CI.

| IDs | Current status | Actual result | Evidence |
| --- | --- | --- | --- |
| T1-T5 | NOT TESTED | Integrated graphical step sequence and action gates have no execution record on this page yet. | Pending screenshots/logs and tested commit. |
| T6-T10 | NOT TESTED | Completion, exits, second entry, and loss fallback need a retained graphical execution record. | Pending screenshots/logs and tested commit. |
| T11 | NOT TESTED | Final positioned guidance UI is still pending integration in the reference build. | Jun's UI integration and screenshots required. |
| T12 | NOT TESTED | Normal-game graphical regression needs a retained execution record. | Pending screenshots/logs and tested commit. |

## Automated Evidence

These are existing verification records, separate from the manual statuses above. Tests were not re-run as part of this Wiki edit.

| Evidence | Recorded result | What it establishes |
| --- | --- | --- |
| [PR #399](https://github.com/UQcsse3200/2026-studio-3/pull/399) | 84 focused tests passed locally, plus formatting and diff checks. | Controller order, action gates, battle-event integration, cleanup, and related battle/game regressions. |
| [PR #401](https://github.com/UQcsse3200/2026-studio-3/pull/401) | 85 focused tests passed locally after review changes, plus formatting and diff checks. | The separate play-card instruction, CARD_DRAW mapping, and unchanged progression/cleanup behaviour. |
| [PR #402](https://github.com/UQcsse3200/2026-studio-3/pull/402) | Latest PR-head GitHub unit-test and formatting workflows passed. | Guoqing's automated scene-routing and integration checks; not a complete manual player journey. |

The 84/85 figures include the related BattleController, BattleActions, and GdxGame tests selected by the focused command. They are not tutorial-only test counts.

The production-event regression `BattleTutorialBattleIntegrationTest` checks rejected play versus successful play, real End Turn, actual battle victory, and preservation of other observers after cleanup. Component tests also cover a disposed screen cancelling an already queued transition.

## Remaining Team Sign-Off

- Record the full player journey on the latest integrated group commit, then repeat relevant regressions after syncing newer `main` changes.
- Add Jun's final view results before claiming positioned/highlight guidance is complete.
- Add Joel's entry/reset and Yihan's Dice/Fusion help results, with their own evidence.
- After Team 1's later integration, add tests for player safety, reachable victory, and ordinary enemies retaining normal behaviour. Do not mark those guarantees passed for the current ordinary enemy.
- Before final merge to `main`, retain the exact build, actual results, and evidence for outstanding acceptance criteria.
