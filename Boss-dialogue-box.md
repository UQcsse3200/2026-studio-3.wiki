# Boss Dialogue System

## 1. Overview

The Boss Dialogue System displays animated story dialogue during the final Boss encounter.

Dialogue appears at three points:

1. At the beginning of the Boss battle.
2. When the Boss enters `PHASE_TWO`.
3. When the Boss enters `ENRAGED`.

Each dialogue uses a 30-frame PNG sprite sheet generated from an authored GIF. While dialogue is visible, player card submission is blocked. The player may click the overlay to dismiss it, or wait for automatic dismissal after the configured duration. Each phase dialogue is displayed only once per battle.

---

## 2. Player-Facing Behaviour

| Boss state | Dialogue behaviour |
| --- | --- |
| Battle begins | Opening dialogue is displayed |
| Boss enters `PHASE_TWO` | Phase Two dialogue is displayed |
| Boss enters `ENRAGED` | Enraged dialogue is displayed |
| Dialogue is visible | Player card submission is blocked |
| Player clicks the dialogue | Dialogue closes immediately |
| Configured duration expires | Dialogue closes automatically |
| Dialogue for the phase was already shown | Dialogue is not shown again |
| Enemy does not use `BossAI` | Boss dialogue is not installed |

---

## 3. High-Level Architecture

```mermaid
flowchart LR
    CONFIG["bossDialogue.json"]
    SCREEN["BattleScreen"]
    RESOURCES["ResourceService"]
    ENTITY["Boss Entity"]
    BEHAVIOUR["EnemyBehaviourComponent"]
    AI["BossAI"]
    DIALOGUE["BossDialogueComponent"]
    CONTROLLER["BattleController"]
    STAGE["Scene2D Stage"]

    CONFIG --> SCREEN
    SCREEN --> RESOURCES
    SCREEN --> ENTITY
    ENTITY --> BEHAVIOUR
    BEHAVIOUR --> AI
    SCREEN --> DIALOGUE
    RESOURCES --> DIALOGUE
    AI --> DIALOGUE
    DIALOGUE --> CONTROLLER
    DIALOGUE --> STAGE
```

Responsibilities are separated as follows:

- `BossAI` owns the authoritative Boss phase.
- `BossDialogueConfig` loads and validates dialogue data.
- `BattleScreen` loads assets and connects the runtime objects.
- `BossDialogueComponent` controls presentation and animation.
- `BattleController` blocks card submission while dialogue is visible.
- `ResourceService` manages the sprite-sheet textures.
- Scene2D `Stage` displays the dialogue overlay.

---

## 4. UML Class Diagram

```mermaid
classDiagram
    class Component {
        +create()
        +update()
        +dispose()
    }

    class BossDialogueComponent {
        -stage
        -bossAI
        -config
        -battleController
        -bossBounds
        -overlay
        -dialogueImage
        -shownPhases
        -displayedPhase
        -animationTime
        -frameDuration
        -displayedFrameIndex
        +create()
        +update()
        +dispose()
        +dismiss()
        -showPhase()
        -advanceAnimation()
        -positionNearBoss()
    }

    class BossDialogueConfig {
        +opening
        +phaseTwo
        +enraged
        +load()
        +dialogueFor()
        +texturePaths()
        -validate()
    }

    class Dialogue {
        +text
        +image
        +frameCount
        +durationSeconds
    }

    class BossAI {
        +PHASE_CHANGED_EVENT
        -currentPhase
        +decide()
        +addPhaseChangeListener()
        +removePhaseChangeListener()
        +getCurrentPhase()
    }

    class BossPhase {
        PHASE_ONE
        PHASE_TWO
        ENRAGED
    }

    class BattleScreen {
        -bossDialogueConfig
        -installBossDialogue()
        -loadAssets()
        +dispose()
    }

    class BattleController {
        -cardPlayBlocked
        +setCardPlayBlocked()
        +isCardPlayBlocked()
        +submitCardPlayRequest()
    }

    class ResourceService {
        +loadTextures()
        +getAsset()
        +unloadAssets()
    }

    Component <|-- BossDialogueComponent
    BossDialogueComponent --> BossAI : listens to
    BossDialogueComponent --> BossDialogueConfig : reads
    BossDialogueComponent --> BattleController : blocks cards
    BossDialogueComponent --> ResourceService : gets textures
    BossDialogueConfig *-- Dialogue : contains
    BossDialogueConfig --> BossPhase : maps phase
    BossAI --> BossPhase : owns
    BattleScreen --> BossDialogueConfig : loads
    BattleScreen --> BossDialogueComponent : creates
```

---

## 5. Main Components

### 5.1 BossDialogueComponent

`BossDialogueComponent` is responsible for:

- registering a Boss phase-change listener;
- displaying the opening dialogue during component creation;
- selecting dialogue data for the active phase;
- splitting sprite sheets into animation frames;
- advancing the animation;
- positioning the dialogue near the Boss;
- blocking and restoring card submission;
- preventing duplicate phase dialogue;
- removing its listener during disposal.

The component does not calculate Boss phases independently. It reacts to events produced by `BossAI`.

### 5.2 BossDialogueConfig

`BossDialogueConfig` loads `configs/bossDialogue.json`, validates all three entries, maps each `BossPhase` to a dialogue, and returns the image paths required for preloading.

Each entry contains:

- `text`;
- `image`;
- `frameCount`;
- `durationSeconds`.

The `text` field preserves the transcript as metadata. The visible illustrated text is contained in the sprite-sheet artwork.

### 5.3 BossAI

`BossAI` owns the phase state machine. When the Boss advances to a later phase, it triggers the `bossPhaseChanged` event.

### 5.4 BattleScreen

`BattleScreen` loads the configuration and textures, finds an enemy whose active AI is `BossAI`, creates one dialogue component, supplies the Boss bounds, registers the component, and unloads the textures when the screen is disposed.

### 5.5 BattleController

`BattleController` contains the battle-level `cardPlayBlocked` flag. `submitCardPlayRequest()` rejects card requests while this flag is enabled.

---

## 6. Boss Phase State Machine

```mermaid
stateDiagram-v2
    [*] --> PHASE_ONE
    PHASE_ONE --> PHASE_TWO: Health is 65 percent or lower
    PHASE_ONE --> ENRAGED: Health is 30 percent or lower
    PHASE_TWO --> ENRAGED: Health is 30 percent or lower
```

Boss phases only move forward. Healing does not return the Boss to an earlier phase. If the Boss moves directly from `PHASE_ONE` to `ENRAGED`, the Phase Two dialogue is skipped.

---

## 7. Configuration

The production configuration is stored at:

```text
source/core/assets/configs/bossDialogue.json
```

```json
{
  "opening": {
    "text": "Existence could be beautiful, but for you, it is not.",
    "image": "images/enemies/dialogue/boss_dialogue_phase_one.png",
    "frameCount": 30,
    "durationSeconds": 5.14
  },
  "phaseTwo": {
    "text": "Then let me show you what purifing really costs.",
    "image": "images/enemies/dialogue/boss_dialogue_phase_two.png",
    "frameCount": 30,
    "durationSeconds": 3.02
  },
  "enraged": {
    "text": "Do you know why they sent you? Because they had no one left.",
    "image": "images/enemies/dialogue/boss_dialogue_enraged.png",
    "frameCount": 30,
    "durationSeconds": 4.82
  }
}
```

---

## 8. Configuration Validation

An entry is rejected when:

- the dialogue object is missing;
- `text` is null or blank;
- `image` is null or blank;
- `frameCount` is zero or negative;
- `durationSeconds` is zero or negative.

The loader also rejects a blank filename. After validation, text and image paths are trimmed.

```mermaid
flowchart TD
    FILE["bossDialogue.json"]
    LOAD["Load configuration"]
    VALIDATE{"Are all entries valid?"}
    READY["Return validated config"]
    ERROR["Throw configuration error"]

    FILE --> LOAD
    LOAD --> VALIDATE
    VALIDATE -->|Yes| READY
    VALIDATE -->|No| ERROR
```

---

## 9. Installation Sequence

```mermaid
sequenceDiagram
    participant Screen as BattleScreen
    participant Config as BossDialogueConfig
    participant Resources as ResourceService
    participant Area as BattleGameArea
    participant Behaviour as EnemyBehaviourComponent
    participant AI as BossAI
    participant Dialogue as BossDialogueComponent
    participant Entities as EntityService

    Screen->>Config: Load configuration
    Config-->>Screen: Return validated configuration
    Screen->>Resources: Load dialogue textures
    Screen->>Area: Get enemies
    Area-->>Screen: Return enemy entities
    Screen->>Behaviour: Get active AI
    Behaviour-->>Screen: Return BossAI
    Screen->>Dialogue: Create component
    Screen->>Entities: Register dialogue entity
    Entities->>Dialogue: Create
    Dialogue->>AI: Add phase listener
    Dialogue->>Dialogue: Show opening dialogue
```

Dialogue is only installed when an enemy is actively using `BossAI`. Ordinary encounters do not receive the component.

---

## 10. Phase Transition Sequence

```mermaid
sequenceDiagram
    participant Behaviour as EnemyBehaviourComponent
    participant AI as BossAI
    participant Dialogue as BossDialogueComponent
    participant Config as BossDialogueConfig
    participant Controller as BattleController
    participant Stage

    Behaviour->>AI: Decide using current Boss health
    AI->>AI: Update phase
    AI-->>Dialogue: Trigger bossPhaseChanged
    Dialogue->>Dialogue: Check whether phase was shown
    Dialogue->>Config: Get dialogue for phase
    Config-->>Dialogue: Return phase dialogue
    Dialogue->>Controller: Block card submission
    Dialogue->>Stage: Display animated overlay
```

---

## 11. Dialogue Display State

```mermaid
stateDiagram-v2
    [*] --> Hidden
    Hidden --> Visible: showPhase
    Visible --> Hidden: Player clicks
    Visible --> Hidden: Duration expires
    Visible --> Hidden: Component is disposed
```

While visible, card submission is blocked. When hidden, card submission is restored.

---

## 12. Duplicate Prevention

Previously displayed phases are stored in an `EnumSet`.

```mermaid
flowchart TD
    EVENT["Receive Boss phase"]
    NULL{"Is the phase null?"}
    SHOWN{"Was the phase already shown?"}
    RECORD["Record phase"]
    DISPLAY["Display dialogue"]
    IGNORE["Ignore event"]

    EVENT --> NULL
    NULL -->|Yes| IGNORE
    NULL -->|No| SHOWN
    SHOWN -->|Yes| IGNORE
    SHOWN -->|No| RECORD
    RECORD --> DISPLAY
```

---

## 13. Dialogue Assets

```text
source/core/assets/images/enemies/dialogue/
├── boss_dialogue_phase_one.png
├── boss_dialogue_phase_two.png
└── boss_dialogue_enraged.png
```

Each sprite sheet contains:

```text
30 frames
5 columns
6 rows
582 x 156 pixels per frame
2910 x 936 pixels in total
```

The original GIF files are not required at runtime.

---

## 14. Animation Processing

```mermaid
flowchart LR
    TEXTURE["2910 by 936 PNG"]
    SPLIT["Split into 582 by 156 regions"]
    FRAMES["30 ordered frames"]
    TIMER["Accumulate delta time"]
    INDEX["Calculate frame index"]
    CLAMP["Clamp to final frame"]
    DRAW["Update Image drawable"]

    TEXTURE --> SPLIT
    SPLIT --> FRAMES
    FRAMES --> TIMER
    TIMER --> INDEX
    INDEX --> CLAMP
    CLAMP --> DRAW
```

Frame timing is calculated as:

```text
frameDuration = durationSeconds / frameCount
```

The animation starts at frame zero, advances according to delta time, does not loop, and is clamped to the final frame.

If the sprite sheet does not provide the configured number of frames, the component throws an `IllegalStateException`.

---

## 15. Dialogue Overlay

```mermaid
flowchart TD
    STAGE["Scene2D Stage"]
    OVERLAY["Full-screen Group overlay"]
    IMAGE["Image displaying current frame"]
    DRAWABLE["Current frame Drawable"]

    STAGE --> OVERLAY
    OVERLAY --> IMAGE
    IMAGE --> DRAWABLE
```

The overlay covers the complete Stage, appears above the battle UI, receives click input, and prevents accidental interaction with UI behind it. The image uses `Scaling.fit` to preserve the artwork aspect ratio.

---

## 16. Boss-Relative Positioning

The dialogue is positioned using the current screen-space bounds of the Boss.

```mermaid
flowchart TD
    START["Calculate position above Boss"]
    FITS{"Does the dialogue fit above?"}
    ABOVE["Use upper position"]
    BELOW["Move below Boss"]
    CLAMP["Clamp to Stage margins"]
    DISPLAY["Display dialogue"]

    START --> FITS
    FITS -->|Yes| ABOVE
    FITS -->|No| BELOW
    ABOVE --> CLAMP
    BELOW --> CLAMP
    CLAMP --> DISPLAY
```

If Boss bounds are unavailable, the dialogue falls back to the centre of the Stage. Its position is recalculated while visible.

---

## 17. Card Submission Protection

When dialogue opens, the component enables `cardPlayBlocked`. When dialogue closes, it disables the flag.

```mermaid
flowchart TD
    REQUEST["Card-play request"]
    BLOCKED{"Is card play blocked?"}
    PHASE{"Is the battle state valid?"}
    REJECT["Reject request"]
    PROCESS["Process card"]

    REQUEST --> BLOCKED
    BLOCKED -->|Yes| REJECT
    BLOCKED -->|No| PHASE
    PHASE -->|No| REJECT
    PHASE -->|Yes| PROCESS
```

The full-screen overlay protects the UI input path, while `BattleController` protects the underlying battle logic.

---

## 18. Dialogue Dismissal

Dialogue can be dismissed by clicking the overlay, reaching the configured duration, or disposing the component.

```mermaid
sequenceDiagram
    participant Player
    participant Overlay
    participant Dialogue as BossDialogueComponent
    participant Controller as BattleController
    participant Stage

    Player->>Overlay: Click
    Overlay->>Dialogue: Dismiss
    Dialogue->>Dialogue: Clear pending actions
    Dialogue->>Stage: Remove overlay
    Dialogue->>Dialogue: Reset animation state
    Dialogue->>Controller: Restore card submission
```

`dismiss()` clears pending actions, removes the overlay, clears the displayed phase and animation frames, resets animation state, and restores card submission.

---

## 19. Component Disposal

```mermaid
sequenceDiagram
    participant Entities as EntityService
    participant Dialogue as BossDialogueComponent
    participant AI as BossAI
    participant Controller as BattleController
    participant Stage

    Entities->>Dialogue: Dispose
    Dialogue->>AI: Remove phase listener
    Dialogue->>Stage: Remove overlay
    Dialogue->>Controller: Restore card submission
```

Removing the listener prevents a disposed component from receiving later Boss phase events.

---

## 20. Asset Lifecycle

```mermaid
sequenceDiagram
    participant Screen as BattleScreen
    participant Config as BossDialogueConfig
    participant Resources as ResourceService
    participant Dialogue as BossDialogueComponent

    Screen->>Config: Load
    Config-->>Screen: Return validated configuration
    Screen->>Config: Request texture paths
    Config-->>Screen: Return three PNG paths
    Screen->>Resources: Load textures
    Screen->>Dialogue: Create component
    Dialogue->>Resources: Get phase texture
    Screen->>Resources: Unload textures on disposal
```

`ResourceService` owns the texture lifecycle. `BossDialogueComponent` uses the loaded textures but does not dispose them directly.

---

## 21. Complete Runtime Sequence

```mermaid
sequenceDiagram
    participant Screen as BattleScreen
    participant Resources as ResourceService
    participant Behaviour as EnemyBehaviourComponent
    participant AI as BossAI
    participant Dialogue as BossDialogueComponent
    participant Controller as BattleController
    participant Stage

    Screen->>Resources: Preload sprite sheets
    Screen->>Behaviour: Get active AI
    Behaviour-->>Screen: Return BossAI
    Screen->>Dialogue: Construct and register
    Dialogue->>AI: Add phase listener
    Dialogue->>Controller: Block cards
    Dialogue->>Stage: Show opening overlay

    loop While dialogue is visible
        Dialogue->>Dialogue: Advance animation
        Dialogue->>Dialogue: Update frame
        Dialogue->>Dialogue: Reposition near Boss
    end

    alt Player clicks
        Stage->>Dialogue: Dismiss
    else Duration expires
        Dialogue->>Dialogue: Dismiss
    end

    Dialogue->>Controller: Restore cards
    AI-->>Dialogue: Trigger later phase event
    Dialogue->>Controller: Block cards
    Dialogue->>Stage: Display phase dialogue
```

---

## 22. Test Coverage

### BossDialogueComponentTest

Tests verify:

- opening dialogue is shown during creation;
- card submission is blocked while visible;
- clicking dismisses the dialogue;
- card submission is restored after dismissal;
- Phase Two and Enraged dialogue are shown;
- each phase is displayed only once;
- automatic dismissal occurs;
- animation advances through sampled frames;
- the frame index is clamped to the final frame.

### BossDialogueConfigTest

Tests verify:

- production configuration loads;
- transcripts, paths, frame counts and durations are preserved;
- all three texture paths are returned;
- blank filenames are rejected;
- invalid entries are rejected;
- every sprite sheet exists;
- every sprite sheet has the expected dimensions.

### BossAITest

Tests verify the phase transitions and phase-change events used by the dialogue system.

### BattleControllerTest

Tests verify that card requests are rejected while blocking is enabled and accepted again after blocking is removed.

```mermaid
flowchart TD
    COMPONENT_TEST["BossDialogueComponentTest"]
    CONFIG_TEST["BossDialogueConfigTest"]
    AI_TEST["BossAITest"]
    CONTROLLER_TEST["BattleControllerTest"]
    COMPONENT["BossDialogueComponent"]
    CONFIG["BossDialogueConfig"]
    AI["BossAI phase events"]
    CONTROLLER["BattleController blocking"]
    ASSETS["Dialogue sprite sheets"]

    COMPONENT_TEST --> COMPONENT
    COMPONENT_TEST --> AI
    COMPONENT_TEST --> CONTROLLER
    CONFIG_TEST --> CONFIG
    CONFIG_TEST --> ASSETS
    AI_TEST --> AI
    CONTROLLER_TEST --> CONTROLLER
```

---

## 23. File Structure

```text
source/core/
├── assets/
│   ├── configs/
│   │   └── bossDialogue.json
│   ├── images/enemies/dialogue/
│   │   ├── boss_dialogue_phase_one.png
│   │   ├── boss_dialogue_phase_two.png
│   │   └── boss_dialogue_enraged.png
│   └── test/
│       └── boss_dialogue_invalid.json
└── src/
    ├── main/com/csse3200/game/
    │   ├── components/combat/BattleController.java
    │   ├── components/enemy/BossDialogueComponent.java
    │   ├── components/enemy/BossDialogueConfig.java
    │   ├── components/enemy/EnemyBehaviourComponent.java
    │   ├── components/enemy/EnemyAI/BossAI.java
    │   └── screens/BattleScreen.java
    └── test/com/csse3200/game/
        ├── components/combat/BattleControllerTest.java
        ├── components/enemy/BossDialogueComponentTest.java
        ├── components/enemy/BossDialogueConfigTest.java
        └── components/enemy/EnemyAI/BossAITest.java
```

---

## 24. Design Decisions

### Sprite sheets instead of runtime GIF decoding

Sprite sheets use the existing PNG asset pipeline, require no new Gradle dependency, can be preloaded, and provide deterministic frame selection for testing.

### Thirty sampled frames

The original ten-frame version appeared visibly stepped. Thirty sampled frames improve smoothness while retaining a manageable sprite-sheet size.

### Configuration-driven content

Transcripts, image paths, frame counts and durations are stored in JSON rather than hardcoded in the component.

### Event-driven phase changes

The dialogue listens to the authoritative phase state in `BossAI` instead of duplicating phase calculations.

### Battle-level card protection

Both the Scene2D overlay and `BattleController` protect card submission.

### Resource ownership

`BattleScreen` and `ResourceService` own texture loading and unloading. The dialogue component only uses managed textures.

---

## 25. Known Limitations

- The animation contains 30 sampled frames rather than every original GIF frame.
- Different dialogue durations produce different frame timings.
- Phase dialogue appears when `BossAI` next evaluates its phase.
- Moving directly to `ENRAGED` skips the Phase Two dialogue.
- All three dialogue textures are preloaded by `BattleScreen`.
- Dialogue blocks card submission but does not create a separate battle phase.
- Frame dimensions are fixed at `582 x 156`.
- Visible dialogue text is part of the artwork; configured text is transcript metadata.
- Only the first detected `BossAI` receives a dialogue component.

---

## 26. Replacing Dialogue Artwork

1. Create the new dialogue animation at `582 x 156`.
2. Extract 30 evenly distributed frames.
3. Include the first and final frame.
4. Arrange frames into a five-column and six-row grid.
5. Export the sheet at `2910 x 936`.
6. Replace the corresponding PNG.
7. Update the transcript or duration in `bossDialogue.json`.
8. Keep `frameCount` set to `30`.
9. Run the dialogue component and configuration tests.
10. Run the complete Gradle test suite.
11. Start the game and manually verify the Boss battle.

---

## 27. Summary

The Boss Dialogue System provides:

- animated opening dialogue;
- Phase Two dialogue;
- Enraged dialogue;
- 30-frame sprite-sheet animation;
- JSON-based configuration;
- Boss phase-event integration;
- Boss-relative positioning;
- click-to-dismiss behaviour;
- automatic dismissal;
- duplicate prevention;
- card-submission protection;
- safe listener disposal;
- managed texture loading and unloading;
- component, configuration, AI and controller tests.
