# Defeat Screen and Return Flow

Team 7 | Post-battle defeat UI

## Overview

The defeat screen presents the loss in the same mythic visual language as the victory screen. It shows the `DEFEAT` title, a short narrative line, and one explicit **Return to Menu** button.

<img src="https://github.com/UQcsse3200/2026-studio-3/wiki/images/team7-victory-defeat/defeat-screen.png" alt="Defeat screen as it first appears" width="600">

## Why an explicit exit and a delayed break?

The earlier defeat screen used “click anywhere or press any key” to leave. That made the result easy to skip accidentally and gave the player no clear next action. The new screen keeps the loss visible, then provides one deliberate **Return to Menu** target. The broken wing contrasts with Victory's opening wings without changing battle or run rules. Its brief pause gives the player time to recognise the screen before the break; the button remains usable without waiting for the animation.

## Broken-wing animation

The screen appears with its wing ornament intact. After a brief pause, the frame gives a short mechanical jolt, the wing breaks away, and small fragments fall and fade. The break is delayed so the player first sees the defeat screen clearly; the motion and sound then underline the transition without preventing a return to the menu.

<img src="https://github.com/UQcsse3200/2026-studio-3/wiki/images/team7-victory-defeat/defeat-wing-break.png" alt="Defeat screen after the wing breaks" width="600">

The GIF below shows the intact-to-broken transition from the game capture.

<img src="https://github.com/UQcsse3200/2026-studio-3/wiki/images/team7-victory-defeat/defeat-animation.gif" alt="Defeat wing-break animation" width="600">

### Timing in the implementation

| Approximate time from screen creation | What the player sees | Where it is controlled |
|---:|---|---|
| Immediately | Full defeat composition with wing still intact; the return target already exists. | `DefeatDisplay.create()` adds the background, artwork and hit area. |
| 0.85 s | Small sideways jolt begins. | The first delayed `Actions.sequence()` on the composition. |
| ~1.11 s | Intact overlay disappears, break sound plays and tiny fragments start falling. | `intactArtwork.setVisible(false)`, `AudioService.playSound()`, `addFallingFragments()`. |
| After break | The frame shakes briefly and settles while fragments fade. | More `moveBy()` actions with decreasing movement. |

The ornament is built as an intact overlay on top of the broken artwork. Hiding that overlay produces the visible break; the fragments and shake sell the impact. The motion is scheduled on Scene2D actors, so no reward or run-state logic is embedded in the animation.

## Returning to the menu

The player activates **Return to Menu** by clicking it or pressing Enter or Space. A brief button response plays before the return event is sent. The action is guarded so repeated input cannot trigger multiple transitions.

When a run is active, defeat ends that run and shows the defeat narration before opening the main menu. If there is no active run, the game opens the main menu directly.

### Input and route flow

`DefeatDisplay.queueReturn()` accepts a click or Enter/Space, briefly flashes the button for 0.16 seconds, then `requestReturn()` emits `EndBattleDisplay.RETURN_TO_MENU_EVENT`. `returnQueued` and `returnRequested` stop repeated inputs from making duplicate transitions. `EndBattleScreen.returnToMenu()` then checks the run: an active lost run is ended and defeat narration precedes the main menu; without an active run, it goes directly to the main menu.

The old generic end-battle display is hidden and its click-anywhere handler is disabled, so there is only **one** owner of the exit action. This is why clicking the background or an unrelated key no longer exits.

## Layout and implementation

The artwork uses a 1672 × 941 reference composition multiplied by `800 / 941` for the game's logical height. The background fills the screen. The title, button, frame and wing layers stay aligned inside the centred composition; the invisible hit area is placed from the same reference coordinates as the drawn button. Nearest-neighbour texture filtering preserves the pixel-art edges. This fixes **logical proportions and hit alignment**, not identical physical pixels on every monitor.

- `EndBattleScreen` creates `DefeatDisplay` and handles the return event and run-state routing.
- `DefeatDisplay` draws the themed screen, schedules the wing break and fragments, and handles click and keyboard input.
- The former generic end-battle click-to-return display is hidden on this screen so that the explicit button owns navigation.

## Demonstration and explanation

1. Lose a battle and pause briefly on the first frame: the wing is intact and the menu button is visible. Explain that the delayed break makes the loss readable rather than instantaneous.
2. Let the wing break and shake finish. Point out that only the visual layer changes; battle outcome and run data were already decided before this screen.
3. Click **Return to Menu** (or press Enter/Space) once. Explain the short button response and the one-time guard. If the run is active, show the defeat narration, then the main menu.
4. If asked about layout, point to the reference dimensions and the shared coordinates used by the picture and clickable actor.

## Tests

- `DefeatDisplayTest`: screen setup, delayed wing break, return input, duplicate-input protection, disposal.
- `EndBattleScreenTest`: defeat return routing for active and inactive runs.

## Code map

- [DefeatDisplay.java](https://github.com/UQcsse3200/2026-studio-3/blob/main/source/core/src/main/com/csse3200/game/components/spritedisplay/displaying/DefeatDisplay.java#L39): `create()` builds layers and schedules the break; `queueReturn()` and `requestReturn()` own input.
- [EndBattleScreen.java](https://github.com/UQcsse3200/2026-studio-3/blob/main/source/core/src/main/com/csse3200/game/screens/EndBattleScreen.java#L90): `createUI()` selects the defeat component; `returnToMenu()` handles run termination and narration.
- [DefeatDisplayTest.java](https://github.com/UQcsse3200/2026-studio-3/blob/main/source/core/src/test/com/csse3200/game/components/spritedisplay/displaying/DefeatDisplayTest.java), [EndBattleScreenTest.java](https://github.com/UQcsse3200/2026-studio-3/blob/main/source/core/src/test/com/csse3200/game/screens/EndBattleScreenTest.java): interaction and route checks.

## Related pages

- [Victory Screen and Reward Feedback](Victory-Screen-and-Reward-Feedback)
- [Reward System](Reward-System)
- [Game Screens](Game-Screens)
