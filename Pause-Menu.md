# Pause Menu

## Overview
The pause menu provides an in-game overlay that lets the player temporarily stop gameplay, resume the current run, open pause-related settings, or return to the main menu. It can be opened during gameplay by pressing Escape. When opened, it displays a full-screen overlay above the active game screen. While the menu is open, gameplay time is paused, and both gameplay and debug input is blocked so the player cannot accidentally interact with the battle or underlying UI.

The pause menu currently supports:
- Resume gameplay
- Open a minimal in-pause settings view
- Return to the main menu after confirmation
- Block gameplay input while paused

## Backend Structure
### `GamePauseService`
`GamePauseService` owns the paused state of the game.

Responsibilities:
- Tracks whether the game is currently paused.
- Pauses gameplay by setting `GameTime` time scale to `0f`.
- Resumes gameplay by setting `GameTime` time scale back to `1f`.
- Makes repeated pause and resume calls safe.

This service is registered through `ServiceLocator`, allowing pause-related components to access shared pause state.

### `PauseMenuActions`
`PauseMenuActions` listens for pause menu events and performs backend actions.

Handled events:
- `pause`: pauses gameplay through `GamePauseService`.
- `resume`: resumes gameplay through `GamePauseService`.
- `settings`: reserved for the in-pause settings view.
- `exitToMenu`: resumes gameplay state, then navigates back to the main menu.

The settings event intentionally does not switch to `SettingsScreen`, because changing screens would dispose the active gameplay screen. Instead, settings are shown inside the pause overlay.

## Input Handling
### `PauseMenuInput`
`PauseMenuInput` listens for keyboard input related to pausing.

Behaviour:
- Pressing Escape triggers the pause event.
- While paused, non-Escape keyboard input is consumed.
- The component uses a high input priority so pause handling runs before gameplay/debug shortcuts.

This prevents gameplay inputs, card/debug shortcuts, and other keyboard actions from leaking through while the pause menu is active.

## Display
The visual pause menu is handled by `PauseMenuDisplay`.

Current frontend behaviour:
- Shows a full-screen dimmed overlay.
- Displays the following buttons: Resume, Settings, and Return to Main Menu.
- Opens a minimal Settings subview inside the pause overlay.
- Shows a confirmation dialog before returning to the main menu.
- Consumes pointer input while visible so underlying gameplay UI cannot be clicked.

## Testing
The pause menu backend is covered by unit tests:
- `GamePauseServiceTest`
- `PauseMenuActionsTest`
- `PauseMenuInputTest`
- `PauseMenuDisplayTest`

Test coverage includes:
- Pause service state changes.
- Time scale changes on pause/resume.
- Pause menu event routing.
- Settings not disposing the gameplay screen.
- Input blocking while paused.
- Overlay blocking clicks to underlying actors.
- Pause menu visibility and confirmation behaviour.