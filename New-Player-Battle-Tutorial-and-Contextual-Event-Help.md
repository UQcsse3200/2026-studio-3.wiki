# New Player Battle Tutorial and Contextual Event Help

## 24 October closeout evidence

**24 October final acceptance:** [Sprint 4 Tutorial Acceptance 24 October 2026](Sprint-4-Tutorial-Acceptance-24-October-2026) records main `6c7a8d37`, 15 captures, 2,711 tests/336 suites and the tester-reported combined player journey. The Status prompt/Poison-hover overlap is retained as a known UI limitation; resizing was not tested.

## Sprint 4 delivered updates

**Reviewed:** 21 October 2026 against main `80a33a33`. The original feature is [#339](https://github.com/UQcsse3200/2026-studio-3/issues/339); the current additions are [#448](https://github.com/UQcsse3200/2026-studio-3/issues/448) under Team 2 [#439](https://github.com/UQcsse3200/2026-studio-3/issues/439). They entered main through [#531](https://github.com/UQcsse3200/2026-studio-3/pull/531).

| Page | Owner and delivered scope |
| --- | --- |
| [Map Introduction](Map-Introduction) | Joel: lightweight goal/route explanation, fresh-run display, collapse/reopen and shared Inventory styling; #450/#493. |
| [Tutorial Status Teaching](Tutorial-Status-Teaching) | Joel: real Poison card action, animation/effect readiness and live status-row guidance; #501. |
| [Tutorial Victory Screen](Tutorial-Victory-Screen) | Joel: actual-win/release flow, completion screen and once-only Continue to a clean Map; #460/4af84db9. |
| [Card Keyword Tooltips](Card-Keyword-Tooltips) | Joel: six supported keyword explanations beside battle hand cards, coordinated with Ray/Team 6 inspection; #449/#432. |
| [Entry and Fresh Run Transition](Tutorial-Entry-and-Fresh-Run-Transition) | Joel: current entry/reset routes, main-sync compatibility and the repeated-narration correction. |

The current active route includes Item Inventory and dedicated Poison/Status teaching. The Sprint 3 statement that Status is deferred no longer describes this route. This delivery does not imply dedicated drawing or full win/loss-rule lessons. Team 1's Votive Attendant and tutorial AI are connected; see [Team 1 integration](Tutorial-Enemy-Integration-Debug-Commands-and-Forms). Safety claims must retain the scope of its actual tests.

Enter Tutorial plays opening narration before the battle. Real victory waits for release and opens the completion page; Continue resets and opens Map without another narration. Voluntary Exit also resets directly to Map. Skip still resets and plays narration before Map. Full details are in the linked entry/victory pages.

### Sprint 4 integration and code quality

- Joel's [#500](https://github.com/UQcsse3200/2026-studio-3/pull/500) synced main while retaining team features and resolving tutorial-initialisation compatibility. [#531](https://github.com/UQcsse3200/2026-studio-3/pull/531) is the team delivery PR; its Shop/Event work and later conflict repairs retain their respective authors' ownership.
- Additional [#543](https://github.com/UQcsse3200/2026-studio-3/pull/543) was peer-reviewed and **merged into main** on 21 October as `6c7a8d37`. It addresses code associated with 79 audited Sonar candidates across Team 2 encounters/tutorials: drawing arithmetic, maintainability cleanup and test restructuring. This is not a verified count of resolved platform issues.
- Six findings are deliberately retained: three callback/lifecycle guards pending focused analysis, two eight-parameter drawing helpers and one LibGDX button inheritance finding. No rules/statuses were suppressed. Reasons are recorded in `docs/team2-sonar-cleanup.md` on that PR.
- #543 records 2,711 tests across 336 suites, zero failures/errors/skips, Desktop classes, formatting and diff checks, and a Main Menu startup smoke check. These are whole-project/branch results, not Joel's personal test count or full manual gameplay acceptance. Its Sonar quality gate passed while reporting seven new issues.

### Changes from plan and reflection

Status was deliberately deferred in Sprint 3 and is now connected to real gameplay, rather than inferred from prepared text. Team 3 feedback prompted reuse of Inventory styling instead of a separate Map skin. Moving narration before the tutorial required the later direct-to-Map correction. These changes preserve the intended lightweight onboarding while adapting to shared systems. Rejected-action tests, complete-route regression and side-by-side visual checks are needed in addition to isolated component tests. Code-quality review also added scoped cleanup while deferring changes whose lifecycle risk or refactoring cost needs separate verification.

The original team ownership and historical evidence remain below. Current execution records are in [Tutorial Acceptance Test Plan](Tutorial-Acceptance-Test-Plan). Codex assisted with drafting and source/evidence checking; no new gameplay test execution is claimed for this Wiki edit.

## Historical Sprint 3 reference

The material below is retained as the original Sprint 3 implementation and build-specific evidence. Its pending-work statements and navigation descriptions apply to those historical builds. The Sprint 4 section above supersedes them for current behaviour; the old test results have not been relabelled as new executions.

## Overview

**Team:** Team 2  
**Sprint:** Sprint 3  
**Feature issue:** [#339 — New Player Battle Tutorial and Contextual Event Help](https://github.com/UQcsse3200/2026-studio-3/issues/339)  
**Integration branch:** `Feature-2-Sprint3-TutorialTooltips`

This feature introduces an optional tutorial battle for new players and contextual help for selected non-battle encounters. This page provides the overall scope, player flow, documentation ownership, and integration responsibilities. Each contributor maintains the implementation details and test evidence in their own linked page.

## Scope Update - 7 October 2026

The original plan included dedicated Buff/status, drawing/draw-pile and full battle win/loss-rule teaching. The team has decided to add these lessons in the **next Sprint**. Prepared shared text and legacy step definitions do not mean those lessons are delivered in the current player-facing route. Existing combat mechanics remain unchanged.

The current route covers the hand, Card Inventory, energy, cost, the highlighted Strike, resolved damage/enemy stats, used-card cooldown, optional End Turn and health, followed by free play. Jun's positioned guidance is now integrated (#410, #412); #414 adds later scene polish. The [steps page](Battle-Tutorial-Steps-and-Progression) and [acceptance plan](Tutorial-Acceptance-Test-Plan) describe this active reference route.

The checked group build is [3f880bd8](https://github.com/UQcsse3200/2026-studio-3/commit/3f880bd8ea24cb75738d39700aaf9fc48b23f05d). Final latest-build manual acceptance, independent review and publication of this tutorial feature to main remain pending. Team 1's safe-enemy behaviour is separate later integration under #365; the current ordinary enemy does not establish the no-player-death guarantee.

## Intended Player Flow

### New Game and Tutorial Choice

1. The player selects **New Game** from the main menu.
2. A dialog offers **Enter Tutorial** and **Skip Tutorial**.
3. **Skip Tutorial** starts a fresh normal run, including the opening narration and map.
4. **Enter Tutorial** opens a dedicated tutorial battle without requiring the player to select a map node.
5. Winning the tutorial or selecting **Exit Tutorial** transitions into a fresh normal run through opening narration and then the Map. ESC exit returns to the main menu; loss against the current ordinary enemy also returns to the main menu. Early victory can end teaching before every explanation is visited.

The tutorial battle should remain separate from normal map progression, battle rewards, and run state.

### Battle Tutorial

The current tutorial explains the hand, Card Inventory, costs, energy, resolved attacks, used-card availability, optional End Turn and health. Dedicated status-effect, drawing and full outcome lessons are deferred as described above.

The play-card step responds to a successful play of the highlighted demonstration Strike. End Turn may be performed or skipped in this version. The guidance interface displays the current instruction and highlights relevant battle elements.

### Contextual Event Help

Optional help is provided for the **Dice Event** and **Card Fusion Event**. Players can open and close the help without changing the encounter outcome or interrupting its normal interaction.

## Documentation and Ownership

| Documentation page | Owner | Main responsibility |
| --- | --- | --- |
| [Tutorial Entry and Fresh Run Transition](Tutorial-Entry-and-Fresh-Run-Transition) | Joel | New Game choice dialog, entry events, Skip Tutorial, and fresh-run transition |
| [Tutorial Battle Setup and Enemy Integration](Tutorial-Battle-Setup-and-Enemy-Integration) | Guoqing | Dedicated tutorial battle, enemy setup, battle outcomes, and Team 1 integration |
| [Battle Tutorial Guidance UI](Battle-Tutorial-Guidance-UI) | Jun | Instruction display, highlights, Continue and Exit controls, and UI integration |
| [Battle Tutorial Steps and Progression](Battle-Tutorial-Steps-and-Progression) | Zixuan | Tutorial step sequence, gameplay event handling, and progression conditions |
| [Contextual Event Help and Tutorial Content](Contextual-Event-Help-and-Tutorial-Content) | Yihan | Tutorial wording and optional help for Dice and Card Fusion encounters |
| [Tutorial Acceptance Test Plan](Tutorial-Acceptance-Test-Plan) | Team 2 | Integrated manual test scenarios, actual results, screenshots, and regression checks |

The owners listed above follow the current task allocation. Update this table if responsibilities change.

## Cross-Team Integration

### Team 2

Team 2 implements the tutorial entry, battle setup, instruction flow, guidance UI, contextual help, and transitions back into a normal run.

The initial integrated tutorial uses an existing ordinary enemy so that the complete player flow can be developed and tested.

### Team 1

After the Team 2 flow is ready for integration, Team 1 adds the agreed tutorial enemy behaviour to prevent player death and ensure the tutorial can be completed.

Tutorial-specific enemy behaviour should not change the behaviour of enemies in normal battles.

Record the final enemy configuration and activation method in [Tutorial Battle Setup and Enemy Integration](Tutorial-Battle-Setup-and-Enemy-Integration).

## Integration Documentation

Each implementation page should describe:

- Relevant classes, methods, and events.
- Interfaces used by other contributors.
- Dependencies and integration assumptions.
- Current implementation status and remaining work.
- Related issues and pull requests.

Update the documentation when an interface changes so that other contributors can integrate against the current implementation.

## Testing and Evidence

Maintain shared manual test scenarios and execution records in [Tutorial Acceptance Test Plan](Tutorial-Acceptance-Test-Plan).

Each execution record should include:

- The tested branch and commit.
- The test date and environment.
- The steps performed.
- Expected and actual behaviour.
- Screenshots or relevant logs.
- A status of **PASS**, **FAIL**, **NOT TESTED**, or **BLOCKED**.

Only mark a scenario as **PASS** after it has actually been tested. Successful compilation or CI alone does not confirm that the gameplay flow works correctly.

## Related Work

- [Feature #339 — New Player Battle Tutorial and Contextual Event Help](https://github.com/UQcsse3200/2026-studio-3/issues/339)
- [Task #364 — New Game Tutorial Choice and Fresh Run Transition](https://github.com/UQcsse3200/2026-studio-3/issues/364)
- [Cross-team issue #365 — Tutorial Battle Setup and Safe Enemy Integration](https://github.com/UQcsse3200/2026-studio-3/issues/365)
- [PR #377 — Tutorial choice and fresh-run transition](https://github.com/UQcsse3200/2026-studio-3/pull/377)
- [PR #402 — Tutorial battle integration](https://github.com/UQcsse3200/2026-studio-3/pull/402)
