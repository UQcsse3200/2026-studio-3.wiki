# Tutorial Acceptance Test Plan

**Team:** Team 2<br>
**Sprint:** 3<br>
**Feature:** [#339](https://github.com/UQcsse3200/2026-studio-3/issues/339)<br>
**Integration task:** [#365](https://github.com/UQcsse3200/2026-studio-3/issues/365)<br>
**Integration branch:** `Feature-2-Sprint3-TutorialTooltips`<br>
**Step-progression scenarios contributed by:** Zixuan Yang (`@yangzixuan840-gif`)<br>
**Last updated:** 7 October 2026

## Purpose and Scope

This shared page records acceptance scenarios and evidence for the tutorial feature. The initial scenarios below cover Zixuan's step progression, prompt integration, and lifecycle cleanup. Guoqing and Zixuan should execute them against the integrated battle; Jun should join the positioned-UI checks.

Other contributors should add their detailed entry, contextual Event help, and enemy-integration results here or link their own records. This page does not claim that the complete Team 2 feature has already passed manual acceptance.

For implementation details and ownership, see [Battle Tutorial Steps and Progression](Battle-Tutorial-Steps-and-Progression) and the [feature overview](New-Player-Battle-Tutorial-and-Contextual-Event-Help).

## Build and Environment

- Reference group commit for this revision: [3f880bd8](https://github.com/UQcsse3200/2026-studio-3/commit/3f880bd8ea24cb75738d39700aaf9fc48b23f05d), including the reference guidance and latest #414 UI integration. Record a newer exact commit if testing after further integration.
- Use JDK 21 and record the actual operating system, resolution, branch, and commit for every graphical test run.
- The current scene uses ordinary `bone_crawler` and Jun's positioned BattleTutorialGuidanceView. Team 1's safe enemy is a later integration, not a prerequisite for testing today's step progression.
- The positioned view is connected, but its latest-build alignment and interaction still require retained manual evidence.
- Run the focused automated command from the implementation page before manual testing. A green test workflow is not a manual PASS.

## Current Scope and Deferred Teaching

The team will add dedicated Buff/status, drawing/draw-pile and full win/loss-rule lessons in the **next Sprint**. These are not required lessons on the current reference route and are not claimed as delivered. Existing combat mechanics remain unchanged. Prepared legacy text/steps do not establish graphical integration. Team 1's safe-enemy behaviour is separate later work; the current ordinary enemy has no no-player-death guarantee.

## Manual Acceptance Scenarios

| ID | Actions | Expected result |
| --- | --- | --- |
| T1 | New Game -> Enter Tutorial. | Isolated battle without a map node; HAND shows the current five-card hand and positioned guidance. |
| T2 | Continue through opening information. | HAND -> CARD_INVENTORY -> ENERGY -> CARD_COST -> PLAY_A_CARD. Shared/reference wording and highlights match the active route. Deferred lessons are not falsely expected here. |
| T3 | Attempt invalid drops/rejected plays and another card, then successfully play the highlighted Strike. | Only the exact valid demonstration copy satisfies PLAY_A_CARD. CARD_ANIMATION waits for resolved HP loss, settled visuals and PLAYER_TURN before ENEMY_STATS. |
| T4 | Continue ENEMY_STATS -> USED_CARD -> END_TURN. Test Continue and real End Turn separately. | Continue skips END_TURN to HEALTH. Real PLAYER_END enters ENEMY_ANIMATION, then settled return to PLAYER_TURN shows HEALTH. HEALTH -> FREE_PLAY removes teaching overlays while retaining Exit. |
| T5 | Act during earlier explanations, then reach PLAY_A_CARD. | The reference gate is not bypassed by legacy early-action memory. Check the highlighted copy remains usable and the route does not become stuck. If combat ends early, use T6 rather than assuming all lessons were visited. |
| T6 | Win, including victory before every explanation is visited. | Scene starts one fresh normal run through opening narration -> Map; guide/state clean up. Early victory is a terminal result, not proof of complete teaching. |
| T7 | Exit Tutorial while guidance is active and during FREE_PLAY; repeat input if possible. | One fresh-run transition; no duplicated story, stale guide, tutorial rewards or tutorial state on the normal Map. |
| T8 | ESC -> main menu. Also test screen disposal after a victory callback is queued, with a controlled integration test where necessary. | No old callback starts a new run after leaving. Component cleanup and the scene's separate callback must both be verified. Scene callback guarding is an outstanding code-review risk, not a reproduced manual failure here. |
| T9 | Enter the tutorial again after completing/exiting it. | Starts at HAND with one set of listeners, controls and outcomes. |
| T10 | Lose against the ordinary enemy if reachable. | Main menu fallback once and guide cleanup. This does not establish the later safe-enemy guarantee. |
| T11 | Resize the integrated view, change the hand, hover/drag cards and check current highlights. | Current lesson targets remain aligned/readable and controls usable. Buff/draw-pile target acceptance belongs to the next-Sprint expansion. |
| T12 | Skip Tutorial and play a normal battle; repeat after tutorial completion. | Fresh-run opening narration -> Map. Normal battle has no tutorial prompts/action gates and retains normal rules/transitions. |

For the fresh-run checks in T6/T7, record health, deck, gold, and pending rewards before and after the transition. Tutorial changes must not carry into the normal run. Joel and Guoqing own that reset path; this plan checks that the guidance handoff does not interfere with it.

## Manual Execution Record

**No manual execution is claimed by this update.** Replace NOT TESTED only after running the scenario and retaining evidence. Use PASS, FAIL, NOT TESTED, or BLOCKED; record the tested commit and any limitation rather than inferring a result from CI.

| IDs | Current status | Actual result | Evidence |
| --- | --- | --- | --- |
| T1-T5 | NOT TESTED | Integrated graphical step sequence and action gates have no execution record on this page yet. | Pending screenshots/logs and tested commit. |
| T6-T10 | NOT TESTED | Completion, exits, second entry, and loss fallback need a retained graphical execution record. | Pending screenshots/logs and tested commit. |
| T11 | NOT TESTED | Positioned guidance is integrated; latest-build graphical acceptance has no retained execution record here. | Jun's visual checks, screenshots and tested commit required. |
| T12 | NOT TESTED | Normal-game graphical regression needs a retained execution record. | Pending screenshots/logs and tested commit. |

## Automated Evidence

These are existing verification records, separate from the manual statuses above. Tests were not re-run as part of this Wiki edit.

| Evidence | Recorded result | What it establishes |
| --- | --- | --- |
| [PR #399](https://github.com/UQcsse3200/2026-studio-3/pull/399) | 84 focused tests passed locally, plus formatting and diff checks. | Controller order, action gates, battle-event integration, cleanup, and related battle/game regressions. |
| [PR #401](https://github.com/UQcsse3200/2026-studio-3/pull/401) | 85 focused tests passed locally after review changes, plus formatting and diff checks. | The separate play-card instruction, CARD_DRAW mapping, and unchanged progression/cleanup behaviour. |
| [PR #402](https://github.com/UQcsse3200/2026-studio-3/pull/402) | Latest PR-head GitHub unit-test and formatting workflows passed. | Guoqing's automated scene-routing and integration checks; not a complete manual player journey. |

The 84/85 figures include the related BattleController, BattleActions, and GdxGame tests selected by the focused command. They are not tutorial-only test counts.

The production-event regression BattleTutorialBattleIntegrationTest covers the original/default route and real battle events. Later reference-route tests must be distinguished from that legacy coverage. Component disposal tests cancel that component's queued completion; they do not automatically test BattleScreen's separate victory runnable. #410, #412 and #414 have passing PR-head unit-test and formatting workflows, but this does not change the manual statuses above.

## Remaining Team Sign-Off

- Record the full player journey on the latest integrated group commit, then repeat relevant regressions after syncing newer `main` changes.
- Add Jun's final view results before claiming positioned/highlight guidance is complete.
- Add Joel's entry/reset and Yihan's Dice/Fusion help results, with their own evidence.
- After Team 1's later integration, add tests for player safety, reachable victory, and ordinary enemies retaining normal behaviour. Do not mark those guarantees passed for the current ordinary enemy.
- Before final merge to `main`, retain the exact build, actual results, and evidence for outstanding acceptance criteria.


## Next-Sprint Expansion

Add dedicated Buff/status, drawing/draw-pile and full win/loss teaching with their real prompt/highlight/step wiring and execution records. Do not mark these future lessons PASS from prepared text alone. Preserve current NOT TESTED statuses until actual tests are performed.
