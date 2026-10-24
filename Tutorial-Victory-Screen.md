# Tutorial Victory Screen

## 24 October personal gameplay evidence

**24 October final acceptance:** [Sprint 4 Tutorial Acceptance 24 October 2026](Sprint-4-Tutorial-Acceptance-24-October-2026) records main `6c7a8d37`, 15 captures, 2,711 tests/336 suites and the tester-reported combined player journey. The Status prompt/Poison-hover overlap is retained as a known UI limitation; resizing was not tested.

Real victory, release-before-completion and Continue to a fresh Map were checked. Joel reported no second narration or ordinary battle reward screen. Screenshots do not independently prove timing or narration absence.

![Current Votive Attendant at 0 HP during the release animation, before the completion page.](https://raw.githubusercontent.com/wiki/UQcsse3200/2026-studio-3/images/joel-sprint4/2026-10-24/S4-08-enemy-release.png)

*Current Votive Attendant at 0 HP during the release animation, before the completion page.*

![Tutorial Complete screen and Continue button.](https://raw.githubusercontent.com/wiki/UQcsse3200/2026-studio-3/images/joel-sprint4/2026-10-24/S4-09-tutorial-victory.png)

*Tutorial Complete screen and Continue button.*

![Fresh Map after Continue; introduction is visible and HUD has reset to 100/100 HP and 50 Gold. Absence of repeated narration is tester-reported.](https://raw.githubusercontent.com/wiki/UQcsse3200/2026-studio-3/images/joel-sprint4/2026-10-24/S4-10-victory-to-fresh-map.png)

*Fresh Map after Continue; introduction is visible and HUD has reset to 100/100 HP and 50 Gold. Absence of repeated narration is tester-reported.*

**Owner:** Joel Zhan (@Joel9368), Team 2<br>
**Sprint:** 4<br>
**Task:** [#448](https://github.com/UQcsse3200/2026-studio-3/issues/448), under [#439](https://github.com/UQcsse3200/2026-studio-3/issues/439)<br>
**Implementation:** [#460](https://github.com/UQcsse3200/2026-studio-3/pull/460); final narration correction [4af84db9](https://github.com/UQcsse3200/2026-studio-3/commit/4af84db9b21c7e4d2f17cd4c61616ad6c6fcdda0); main delivery [#531](https://github.com/UQcsse3200/2026-studio-3/pull/531).<br>
**Reviewed:** 21 October 2026 against main `80a33a33`.

## Current player flow

```mermaid
flowchart LR
    A[Enter Tutorial] --> B[Opening narration]
    B --> C[Guided battle]
    C -->|Real victory| D[Complete enemy release animations]
    D --> E[Tutorial completion screen]
    E -->|Continue once| F[Dispose and reset run]
    F --> G[Fresh Map with introduction]
```

Completing the prompts alone does not count as victory. `BattleActions` waits for all available enemy release animations before opening `TutorialVictoryScreen`. The completion page generates no normal reward and does not complete or autosave a normal Map encounter.

Continue requests one transition, disables repeated input and navigates after UI update/render dispatch. It calls `GdxGame.startRunAfterTutorial()`: dispose the outgoing screen, reset the run, then open Map directly. Opening narration already played before the teaching battle, so it is not repeated.

Voluntary Exit Tutorial also resets and opens Map through `startRunAfterTutorial()`, but bypasses the victory/release screen. Skip Tutorial remains `startNewRun()`, which resets, plays opening narration and opens Map. Normal battle victory retains its existing release, reward and encounter/autosave behaviour.

## Main components

| Component | Responsibility |
| --- | --- |
| `components/battle/BattleActions.java` | Detects the actual tutorial outcome and waits for release animations before result navigation. |
| `screens/TutorialVictoryScreen.java` | Renders completion, resizes the panel, processes Continue once outside input dispatch and cleans up assets. |
| `GdxGame.startRunAfterTutorial()` | Uses the shared reset operation and enters Map without another narration screen. |
| `GdxGame.startNewRun()` | Retains reset plus narration for ordinary new-run/Skip entry. |

Sources are in the [reviewed main build](https://github.com/UQcsse3200/2026-studio-3/tree/80a33a33a3d9b1f9f47c6bbc7830002fce26c4ef/source/core/src/main/com/csse3200/game). The page reuses existing dungeon/victory artwork and the supplied Continue frame; composition and button integration are Joel's work, while reused artwork retains its original ownership. Caption scaling follows the frame on hover/press without changing the click area.

## Verification and visual evidence

- #460 records 268 focused/regression checks covering battle outcomes/animations, tutorial guidance, screen lifecycle, fresh-run state, narration, menu, audio and save restoration. Formatting, Desktop compilation and diff checks passed. Layout and button states were checked at 1280 x 800 and 1600 x 900.
- That 14 October desktop record used the earlier post-victory narration route. It establishes the completion/release presentation, not the final narration order.
- `4af84db9` updated the Continue regression to require a fresh Map, no constructed narration screen, cleared player/reward state and once-only input. #531 records the regression failing against the old behaviour and passing after the correction, with 2,618 Core tests at that snapshot. This is a project total, not a personal test count.
- The [final #531 review](https://github.com/UQcsse3200/2026-studio-3/pull/531#pullrequestreview-5586366668) reports a playthrough and passing suite before merge. This is reviewer-reported evidence, not a new personal manual execution for this Wiki update.

The following retained images show the component's 14 October presentation. The release capture predates Team 1's later Votive Attendant integration; it is not a screenshot of the current tutorial enemy.

![Historical release-animation check before the completion page](https://raw.githubusercontent.com/wiki/UQcsse3200/2026-studio-3/images/joel-sprint4/tutorial-release-historical.png)

![Tutorial completion screen with its supplied Continue frame](https://raw.githubusercontent.com/wiki/UQcsse3200/2026-studio-3/images/joel-sprint4/tutorial-victory.png)

![Continue hover feedback](https://raw.githubusercontent.com/wiki/UQcsse3200/2026-studio-3/images/joel-sprint4/tutorial-victory-hover.png)

## Changes from plan and reflection

#460 originally reused `startNewRun()` after victory. Later integration moved opening narration before the tutorial, so reusing that route replayed the same story after Continue. `4af84db9` changed Continue to `startRunAfterTutorial()`, retaining disposal-before-reset while entering Map directly. The regression checks both the absent second narration and clean new-run state. This change was necessary because a valid component transition became wrong in the combined player journey. Future integration checks should follow entry through completion and interruption, not stop at an isolated victory screen.

## Related documentation

- [Tutorial Entry and Fresh Run Transition](Tutorial-Entry-and-Fresh-Run-Transition)
- [Tutorial Status Teaching](Tutorial-Status-Teaching)
- [Map Introduction](Map-Introduction)
- [Tutorial Acceptance Test Plan](Tutorial-Acceptance-Test-Plan)

Codex assisted with drafting and checking this documentation against source and PR records. Historical screenshots and test results retain their original build scope.
