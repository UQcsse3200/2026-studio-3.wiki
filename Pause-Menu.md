# Pause Menu

## Overview
The pause menu provides an in-game overlay that lets the player temporarily stop gameplay, resume the current run, open pause-related settings, or return to the main menu. It can be opened during gameplay by pressing Escape. When opened, it displays a full-screen overlay above the active game screen. While the menu is open, gameplay time is paused, and both gameplay and debug input is blocked so the player cannot accidentally interact with the battle or underlying UI.

The pause menu currently supports:
- Resume gameplay
- Open a minimal in-pause settings view
- Return to the main menu after confirmation
- Block gameplay input while paused

# Frontend / UI

The pause menu UI is built from two scene2d components that live on a gameplay screen's UI entity and talk to the backend **only through events** (they never call the pause service directly):

| Component | Type | Responsibility |
| --- | --- | --- |
| `PauseMenuDisplay` | `UIComponent` (scene2d) | Renders the dimmed overlay, the buttons, the in-pause settings subview and the confirm dialog; blocks pointer input to the game behind it. |
| `PauseMenuInput` | `InputComponent` | Escape opens the menu; swallows other input while paused. |
| `PauseMenuActions` | `Component` | Turns the events below into pause/resume + navigation. |

## Event contract (the FE ↔ BE seam)

All four event names are `public static final` constants on `PauseMenuDisplay`, so the frontend and backend reference the exact same strings.

| Constant | String | Direction (from the display's view) | Meaning |
| --- | --- | --- | --- |
| `PAUSE_EVENT` | `"pause"` | **fired by** `PauseMenuInput`, **received by** `PauseMenuDisplay` | Open the overlay (idempotent). |
| `RESUME_EVENT` | `"resume"` | **fired by** the Resume button, **received by** `PauseMenuDisplay` | Close the overlay / resume. |
| `SETTINGS_EVENT` | `"settings"` | **fired by** the Settings button | Open the in-pause settings subview. |
| `EXIT_TO_MENU_EVENT` | `"exitToMenu"` | **fired by** Confirm in the dialog | Leave the run for the main menu. |

`PAUSE_EVENT` / `RESUME_EVENT` are the pair that drives visibility; `pause` opens, `resume` closes. Pressing Escape again while paused does nothing (open is idempotent).

## Event flow

All three components share one entity `EventHandler`. The frontend (Input, Display) never calls the backend directly — it only fires/receives events, and the backend (Actions, service) reacts to them.

```mermaid
flowchart TD
    Player([Player])

    subgraph FE["Frontend"]
        Input["PauseMenuInput"]
        Display["PauseMenuDisplay"]
    end

    subgraph BE["Backend"]
        Actions["PauseMenuActions"]
        Pause["GamePauseService"]
    end

    Bus{{"Entity events (shared EventHandler)"}}
    Game(["GdxGame"])
    Time(["GameTime"])

    Player -->|"Esc"| Input
    Player -->|"Resume / Settings / Return then Confirm"| Display

    Input -->|"pause"| Bus
    Display -->|"resume / settings / exitToMenu"| Bus

    Bus -->|"pause: open / resume: close"| Display
    Bus -->|"pause / resume / settings / exitToMenu"| Actions

    Actions -->|"pause() / resume()"| Pause
    Actions -->|"exitToMenu: setScreen(MAIN_MENU)"| Game
    Pause -->|"timeScale 0 or 1"| Time
```

A pause-then-resume interaction over time:

```mermaid
sequenceDiagram
    actor Player
    participant Input as PauseMenuInput
    participant Bus as Entity events
    participant Display as PauseMenuDisplay
    participant Actions as PauseMenuActions
    participant Pause as GamePauseService

    Player->>Input: press Esc
    Input->>Bus: fire "pause"
    Bus->>Display: pause -> show overlay (toFront)
    Bus->>Actions: pause -> GamePauseService.pause() (timeScale 0)

    Player->>Display: click Resume
    Display->>Bus: fire "resume"
    Bus->>Display: resume -> hide overlay
    Bus->>Actions: resume -> GamePauseService.resume() (timeScale 1)
```

## `PauseMenuDisplay` — the overlay

- Extends `UIComponent`; adds a root `Table` (`setFillParent(true)`) to the stage at UI layer 2 (`Z_INDEX = 2f`).
- **Dimmed background:** a generated 1×1 black texture at 70% opacity (`BACKGROUND_OPACITY`) stretched across the root table, no image asset.
- **Two swappable content panels** inside the root table (swapped in place with `clearChildren()` + `add(...)`, so the game screen is never left or disposed):
  - **Pause buttons:** Resume, Settings, Return to Main Menu (stacked vertically, 15px vertical gap).
  - **Settings subview:** a "Settings" title label (skin `"title"` style) + a Back button. Opened by the Settings button, closed by Back.
- **Confirm dialog:** Return to Main Menu opens a scene2d `Dialog` ("Leave this run? Progress may be lost") with Confirm / Cancel. **Only Confirm** fires `exitToMenu`; Cancel just dismisses.
- **Input blocking:** the root table is `Touchable.enabled` with an `InputListener` that consumes `touchDown` and `scrolled` while the overlay is visible, so clicks/scroll don't fall through to the gameplay UI behind it. Combined with `toFront()` on show, the overlay sits above everything and only its own buttons are interactive.
- **Visibility model:** starts hidden. `PAUSE_EVENT` → `showMenu()` (reset to the pause buttons, `setVisible(true)`, `toFront()`). `RESUME_EVENT` → `hideMenu()` (dismiss the dialog, reset to the pause buttons, `setVisible(false)`).

## `PauseMenuInput` — the Escape key

- Extends `InputComponent` with priority **100** — above the gameplay and debug input handlers, so their shortcuts can't leak through while the menu is up.
- `keyDown(ESCAPE)` → fires `PAUSE_EVENT` and returns `true` (consumed).
- While paused, `keyDown` / `keyTyped` / `keyUp` all return `true` (checked via `GamePauseService.isPaused()`), swallowing gameplay input behind the overlay.

## Wiring the pause menu into a screen

Add the three components to the screen's UI entity in `createUI()`:

    Entity ui = new Entity()
        .addComponent(new InputDecorator(stage, 10))
        // ...existing screen UI...
        .addComponent(new PauseMenuDisplay())
        .addComponent(new PauseMenuInput())
        .addComponent(new PauseMenuActions(game));

The screen must also register the pause service so the input/actions can pause and resume (see the Backend section):

    ServiceLocator.registerPauseService(new GamePauseService(gameTime));

Currently wired into: **`BattleScreen`** and **`MainGameScreen`**.

## Visual / layout summary

- Overlay: full screen, black at 70% opacity.
- Buttons: shared `flat-earth` skin `TextButton`s, stacked and centered, 15px gap.
- Settings subview: `"title"`-style label + Back button.
- Confirm dialog: default skin `Dialog`, centered, Confirm + Cancel (10px pad).
- Styling uses the shared skin only — no custom PNG yet. A themed panel / caution styling for the confirm dialog is a possible enhancement.

## Frontend tests

- **`PauseMenuDisplayTest`** (headless, `GameExtension` + a real `Stage` backed by a mocked `SpriteBatch`; buttons "clicked" via `actor.fire(new ChangeListener.ChangeEvent())`): starts hidden; `pause` opens and is idempotent; `resume` hides; Resume/Settings buttons fire their events; Settings opens the subview and Back returns; Return shows the dialog and only fires `exitToMenu` after Confirm; Cancel dismisses without exiting.
- **`PauseMenuInputTest`**: Escape fires `pause` and is consumed; other keys ignored when not paused; other keys consumed while paused; priority is above gameplay/debug input.

## Extending the UI

- **Add a button:** create a `TextButton`, add a `ChangeListener` that triggers a new event constant, add it in `buildMenuTable()`, and add a matching listener in `PauseMenuActions`.
- **Real settings controls:** go in `buildSettingsTable()` (currently just a title + Back).
- **Restyle:** swap the skin styles or the background texture; keep the input-blocking listener and the `toFront()` call on show.

## Backend Structure
## UML Diagram
<img width="702" height="494" alt="Pause Menu UML" src="https://github.com/user-attachments/assets/a0aed435-a7b2-4193-b474-8e9b69db9b1e" />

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