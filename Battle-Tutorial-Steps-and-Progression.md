# Battle Tutorial Steps and Progression

**Team:** Team 2<br>
**Owner:** Zixuan Yang (`@yangzixuan840-gif`)<br>
**Sprint:** 3<br>
**Feature:** [#339 - New Player Battle Tutorial and Contextual Event Help](https://github.com/UQcsse3200/2026-studio-3/issues/339)<br>
**Related integration task:** [#365](https://github.com/UQcsse3200/2026-studio-3/issues/365)<br>
**Integration branch:** `Feature-2-Sprint3-TutorialTooltips`<br>
**Last updated:** 6 October 2026

## Overview

This module controls the order of the battle tutorial and connects each step to its prompt. Players first read short explanations about the hand, card costs, energy, health, status effects, drawing, and battle outcomes. They then practise playing a card and ending a turn before continuing the battle.

The practical steps advance from real battle events. Clicking Continue cannot replace a successful card play or an actual End Turn. The module observes combat; it does not change card costs, damage, drawing rules, enemy behaviour, or the player's deck.

Zixuan implemented the step controller, prompt mapping, battle-event binding, completion cleanup, integration contract, and focused tests. Yihan supplies the shared wording, Jun owns the positioned guidance UI, Guoqing owns the tutorial battle scene, and Joel owns the transition to a fresh normal run.

## Current Implementation Status

| Area | Status and evidence |
| --- | --- |
| Step sequence and action-based progression | Implemented and merged into the group branch in [PR #399](https://github.com/UQcsse3200/2026-studio-3/pull/399). |
| Shared wording and UI contract | Implemented; steps produce text and semantic highlight keys for a `BattleTutorialView`. |
| Review changes | [PR #401](https://github.com/UQcsse3200/2026-studio-3/pull/401) adds a separate play-card instruction and renames the drawing step to `CARD_DRAW`. |
| Connection to the tutorial battle | Guoqing's [PR #402](https://github.com/UQcsse3200/2026-studio-3/pull/402) registers the guidance component before combat starts. |
| Positioned prompts and highlights | Pending Jun's UI integration. The current scene uses the temporary `BattleTutorialTextView`. |
| Integrated visual acceptance | Pending. Automated checks do not establish that every prompt is correctly positioned or that the complete player journey has passed manual testing. |
| Final publication to `main` | These tutorial changes are on the group feature branch, not the checked `main` revision. |

This page was checked against group commit [`040b37f0`](https://github.com/UQcsse3200/2026-studio-3/commit/040b37f077252088ce9160310eece10f00129527) and `main` commit [`c71c9e6c`](https://github.com/UQcsse3200/2026-studio-3/commit/c71c9e6caaafd278688dde07a806ff02f1de2cbd).

The current battle uses the existing ordinary `bone_crawler` enemy. Team 2 is using this enemy to integrate the flow first; Team 1's tutorial-safe behaviour is a later integration. The current implementation does not guarantee that the player cannot die.

## Player Flow and Step Sequence

New Game offers Enter Tutorial or Skip Tutorial. Enter Tutorial starts the dedicated battle and displays `HAND`. Skip Tutorial does not create this guide and follows the normal fresh-run path.

| Step | What the player learns or does | Highlight request | How it advances |
| --- | --- | --- | --- |
| `HAND` | The opening five-card hand | `HAND` | Continue |
| `CARD_COST` | The energy cost shown on a card | `CARD_COST` | Continue |
| `ENERGY` | Available energy and spending it on cards | `ENERGY` | Continue |
| `HEALTH` | Player health and taking damage | `HEALTH` | Continue |
| `BUFFS` | Buffs and other status effects | `STATUS_EFFECTS` | Continue |
| `CARD_DRAW` | Drawing cards and the draw pile | `DRAW_PILE` | Continue |
| `BATTLE_OUTCOME_RULES` | Winning and losing a battle | `ENEMIES` | Continue |
| `PLAY_A_CARD` | Play an affordable card from the hand | `HAND` | A successful card-play event |
| `END_TURN` | End the player's turn | `END_TURN` | The real battle enters `PLAYER_END` after a successful card play |
| `FREE_PLAY` | Continue playing the battle | `NONE` | Battle ends, or the player selects Exit Tutorial |

`BATTLE_ENDED` and `CANCELLED` are terminal states. They use empty prompt text and no highlight; the component then clears the view and hands the result to the scene owner.

```mermaid
flowchart TD
    A[HAND] --> B[CARD_COST]
    B --> C[ENERGY]
    C --> D[HEALTH]
    D --> E[BUFFS]
    E --> F[CARD_DRAW]
    F --> G[BATTLE_OUTCOME_RULES]
    G --> H[PLAY_A_CARD]
    H -->|Successful card play| I[END_TURN]
    I -->|PLAYER_END after card play| J[FREE_PLAY]
    J -->|Real battle result| K[BATTLE_ENDED]
```

The first seven transitions use Continue. A real battle result can also end the guide during an earlier step, and Exit Tutorial can cancel it before `FREE_PLAY`.

## Progression Rules

- A rejected card play, including insufficient energy, does not satisfy `PLAY_A_CARD`.
- Continue advances information steps only. It does nothing in `PLAY_A_CARD`, `END_TURN`, or `FREE_PLAY`.
- A successful play during an earlier information step is remembered. When the guide reaches the action step, it does not ask the player to repeat an action already performed.
- End Turn counts only after at least one successful play. Ending a turn before playing a card does not satisfy the later End Turn requirement.
- An End Turn performed after a successful play during the information steps is also remembered.
- Starting the guide twice does not reset or duplicate it. Binding it to a second battle is rejected.
- The first terminal outcome is retained. Later result or exit notifications cannot report a second outcome.
- The guide does not pause combat or disable ordinary battle input. Early victory or defeat is reported rather than holding the player on a tutorial screen.

Early completion is supported defensively; it is not a guarantee that all teaching steps were visited. The final scene/enemy setup and joint playthrough must confirm that the intended sequence is reachable.

## Main Classes

Source files are under `source/core/src/main/com/csse3200/game/tutorial/` on the [group branch](https://github.com/UQcsse3200/2026-studio-3/tree/Feature-2-Sprint3-TutorialTooltips/source/core/src/main/com/csse3200/game/tutorial).

| Class | Responsibility |
| --- | --- |
| `BattleTutorialController` | Holds the current step, remembers successful actions, observes battle events, and reports `WON`, `LOST`, or `CANCELLED`. |
| `BattleTutorialPrompt` | Maps each step to its text, semantic highlight target, and `canContinue` flag. |
| `BattleTutorialComponent` | Connects the controller to a view and the entity lifecycle; defers completion and cleans up before notifying the scene. |
| `BattleTutorialView` | Shared interface for the guidance UI. |
| `BattleTutorialPromptContent` | Yihan's shared battle explanations and the reviewed action instruction. |
| `BattleTutorialTextView` | Guoqing's temporary text view used while the positioned UI is pending. |

`BattleController` also provides matching removal methods for card-play, phase-change, and battle-end listeners. Cleanup removes only this tutorial's listeners and leaves other battle observers attached.

## UI Interface for Jun

```java
public interface BattleTutorialView {
  void bindActions(Runnable continueAction, Runnable exitAction);
  void show(BattleTutorialPrompt prompt);
  void clear();
}
```

| Prompt field | Meaning for the UI |
| --- | --- |
| `step()` | Current tutorial step. Use the current `CARD_DRAW` name, not the old `DRAW_AND_TURNS`. |
| `text()` | Wording to display. The UI should use this value instead of maintaining a second copy. |
| `highlight()` | Semantic target to resolve against the live battle UI, not a fixed pixel rectangle. |
| `canContinue()` | Whether Continue is available for this step. Action steps must not be bypassed by a UI-only Next action. |

The view should update text and highlighting together. Recalculate target bounds when the window resizes or the hand is rebuilt. If a target is not visible, such as an inactive status-effect row, still display the explanation without blocking the tutorial. Prompts must not cover the cards or buttons the player needs to use.

`clear()` must be safe to call more than once. Remove the tutorial's actors, highlights, and UI handlers, but do not dispose the shared Stage, skins, or ordinary battle controls.

The temporary view currently displays text and Continue/Exit Tutorial controls; it does not implement the requested highlight rectangles. Jun and Guoqing should coordinate replacing that view in `BattleScreen` so the scene is not changed twice independently.

## Battle and Scene Integration

Guoqing's scene supplies the existing `BattleController`, a `BattleTutorialView`, and an outcome callback:

```java
BattleTutorialComponent guidance = new BattleTutorialComponent(
    battleController,
    tutorialView,
    this::onTutorialFinished);
ServiceLocator.getEntityService().register(
    new Entity().addComponent(guidance));
// Start combat only after guidance has been registered.
battleController.start();
```

Use the normal entity lifecycle. Do not also call `guidance.create()` manually. In `create()`, the component binds the controller's battle observers, binds the Continue/Exit actions, and shows the first prompt. The component does not start the battle itself.

The controller observes three production signals:

| Signal | Use |
| --- | --- |
| Successful card-play listener | Records a played card and advances the play-card gate. |
| Phase-change listener | Recognises `BattlePhase.PLAYER_END` for the End Turn gate. |
| Battle-end listener | Reports the real victory or defeat result. |

The UI should invoke the supplied Continue/Exit callbacks. It should not call successful-play hooks just because the player clicked or dragged a card.

## Completion and Cleanup

The component records an outcome during battle-event dispatch. Its next `update()` schedules the completion through `Gdx.app.postRunnable`. Before invoking the scene callback, it closes the controller and clears the view. Tests without a libGDX application use the synchronous fallback.

| Result or exit path | Responsibility and current behaviour |
| --- | --- |
| `WON` | The scene calls Joel's `game.startNewRun()`, which resets state, plays the opening narration, and enters a fresh map. |
| `CANCELLED` through Exit Tutorial | The scene uses the same fresh-run path. |
| `LOST` | The current scene returns to the main menu. This remains a fallback while the ordinary enemy is used. |
| ESC pause-menu exit to the main menu | Screen disposal silently clears the guide; it must not start a new run afterward. |

`close()`/`dispose()` are cleanup operations, not player cancellation. They must not report another outcome. If the screen is disposed while completion is queued, that queued navigation is cancelled. The guide never owns map-node completion, rewards, autosave, or run-state reset.

## Review Changes and Design Decisions

1. **Use real battle events:** this avoids teaching the player that a rejected play or a UI click counts as a completed action.
2. **Separate the controller from presentation:** Jun can replace the temporary view without rewriting progression or duplicating rule text.
3. **Remember early actions:** the player can interact while reading explanations without getting stuck when the corresponding action step is reached.
4. **Clean up before navigation:** deferred completion avoids changing screens during battle callbacks and prevents old hints/listeners from affecting a later run.
5. **Apply Yihan's review in PR #401:** `PLAY_A_CARD` now says "Now play an affordable card from your hand." The former `DRAW_AND_TURNS` step is renamed to `CARD_DRAW`, because End Turn already has its own practical step. The order, highlight keys, view methods, and outcome callback remain unchanged.

The module uses the game's existing drawing rules; it does not add an automatic five-card redraw every turn.

## Testing and Evidence

| Evidence | Recorded verification |
| --- | --- |
| [PR #399](https://github.com/UQcsse3200/2026-studio-3/pull/399) | 84 focused tests passed locally; Spotless and `git diff --check` passed. |
| [PR #401](https://github.com/UQcsse3200/2026-studio-3/pull/401) | 85 focused tests passed locally after the prompt/step review changes; Spotless and `git diff --check` passed. |
| [PR #402](https://github.com/UQcsse3200/2026-studio-3/pull/402) | Scene integration merged; the latest PR-head GitHub unit-test and formatting workflows passed. This is Guoqing's integration evidence, not Zixuan's own test count. |

The 84/85 counts describe the recorded focused command below, including related battle and game tests. They are not counts of tutorial-only tests or fresh executions during this Wiki update.

Run from `source` with the project's JDK 21 setup:

```powershell
.\gradlew.bat :core:test --tests "com.csse3200.game.tutorial.*" --tests "com.csse3200.game.components.combat.BattleControllerTest" --tests "com.csse3200.game.components.battle.BattleActionsTest" --tests "com.csse3200.game.GdxGameTest" spotlessCheck --offline --console plain --max-workers=2
```

The offline flag assumes dependencies are already cached. Test sources are available in the [tutorial test directory](https://github.com/UQcsse3200/2026-studio-3/tree/Feature-2-Sprint3-TutorialTooltips/source/core/src/test/com/csse3200/game/tutorial).

| Test class | Coverage |
| --- | --- |
| `BattleTutorialControllerTest` | Exact step order; unskippable action gates; early-action memory; turn-before-play ordering; repeated outcomes; cancellation; listener removal. |
| `BattleTutorialPromptTest` | Shared text mapping, highlight keys, Continue availability, and terminal prompts. |
| `BattleTutorialPromptContentTest` | Eight concept prompts and the separate affordable-card instruction. |
| `BattleTutorialComponentTest` | View wiring; deferred completion; cleanup before callback; disposal cancelling queued navigation; stale callbacks; duplicate creation. |
| `BattleTutorialBattleIntegrationTest` | Real `BattleController`/card-play integration: insufficient energy does not advance, valid play and End Turn do, and cleanup preserves other observers. |

Manual step-progression and cleanup scenarios are recorded in [Tutorial Acceptance Test Plan](Tutorial-Acceptance-Test-Plan). The full graphical sequence and final positioned UI are **NOT TESTED** in this documentation update.

## Remaining Integration Work

- Jun completes the positioned prompts/highlights and coordinates their scene replacement with Guoqing.
- Zixuan and Guoqing run the complete sequence against the integrated scene, including invalid plays, early actions, End Turn, victory, loss, Exit Tutorial, ESC exit, and a second tutorial visit.
- The group integrates newer `main` changes and checks that normal battles, state reset, and tutorial cleanup still work.
- Team 1's safe tutorial enemy is connected later. Do not mark the no-player-death criterion complete while only the ordinary enemy is active.
- Retain the tested commit, actual results, and screenshots before final feature sign-off and merge to `main`.

## Related Documentation and Pull Requests

- [Feature overview and ownership](New-Player-Battle-Tutorial-and-Contextual-Event-Help)
- [Tutorial acceptance scenarios and execution record](Tutorial-Acceptance-Test-Plan)
- [Repository integration contract](https://github.com/UQcsse3200/2026-studio-3/blob/040b37f077252088ce9160310eece10f00129527/docs/tutorial/battle-tutorial-integration.md)
- [PR #399 - Step controller and guidance interface](https://github.com/UQcsse3200/2026-studio-3/pull/399)
- [PR #401 - Reviewed play-card prompt and drawing-step name](https://github.com/UQcsse3200/2026-studio-3/pull/401)
- [PR #402 - Guoqing's tutorial scene integration](https://github.com/UQcsse3200/2026-studio-3/pull/402)
