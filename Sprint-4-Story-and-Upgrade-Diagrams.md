# Sprint 4: Story and Upgrade Diagrams

Team 6 design diagrams for the Sprint 4 work: the new-game narration flow, the Library Story section, and card upgrade resolution. See also [[Card System Diagrams|Card-System-Diagrams]] for the Sprint 2 card data model and SUNDER/DAMAGE resolution.

Diagrams describe the code on `feature/sprint4-cards-game` (Sprint 4, issue #431). Class and method names match the source; line numbers are deliberately omitted because they change between commits.

## 1. New-game flow: opening narration before the tutorial

The opening narration is the first thing a new player sees, whether or not they play the tutorial. After the tutorial the run goes straight to the map, so the opening is never shown twice.

```mermaid
flowchart TD
    A([Main menu: New Game]) --> B{Play tutorial?}
    B -- Yes --> C["MainMenuActions.startTutorialBattle()"]
    B -- No --> D["MainMenuActions.startNewRun()"]
    C --> E["GdxGame: show 'opening' narration"]
    D --> F["GdxGame: show 'opening' narration"]
    E --> G[Tutorial battle]
    F --> M([Map])
    G --> H{Battle outcome}
    H -- Victory / voluntary exit --> I["GdxGame.startRunAfterTutorial()"]
    I --> M
    H -- "Defeat (tutorial team, #365)" --> X([Main menu])
```

**Notes**
- `startRunAfterTutorial()` resets the persistent run and opens the map directly; it does not replay the opening narration.
- The tutorial runs in a disposable `RunState`, so tutorial changes never leak into the real run.
- Returning to the main menu on tutorial defeat was introduced by the tutorial feature (#365) and is kept as designed.
- Narration text lives in `configs/narration.json` under the `opening` key.

## 2. Library Story section: class diagram

The Story section lets players read the setting and plot from the Library. All story text is data: adding an entry only requires editing `configs/storyEntries.json`.

```mermaid
classDiagram
    class UIComponent
    class ScreenAdapter
    class GdxGame {
        +setScreen(ScreenType type)
    }
    class LibraryMenuDisplay {
        -GdxGame game
        +LibraryMenuDisplay(GdxGame game)
        +create()
    }
    class StoryLibraryScreen {
        -Renderer renderer
        +StoryLibraryScreen(GdxGame game)
        +render(float delta)
        +resize(int width, int height)
        +dispose()
    }
    class StoryLibraryDisplay {
        -GdxGame game
        -List~StoryEntry~ entries
        -List~TextButton~ entryButtons
        -int selectedIndex
        +StoryLibraryDisplay(GdxGame game)
        +StoryLibraryDisplay(GdxGame game, List~StoryEntry~ entries)
        +create()
        ~selectEntry(int index)
        ~handleKey(int keycode) boolean
        ~getSelectedIndex() int
        ~getDisplayedTitle() String
        ~getDisplayedBody() String
    }
    class StoryEntryLoader {
        <<final>>
        +String DEFAULT_FILE$
        +loadDefault()$ List~StoryEntry~
        +load(String filename)$ List~StoryEntry~
    }
    class StoryEntry {
        <<record>>
        +String id
        +String title
        +List~String~ paragraphs
        +bodyText() String
    }

    UIComponent <|-- LibraryMenuDisplay
    UIComponent <|-- StoryLibraryDisplay
    ScreenAdapter <|-- StoryLibraryScreen
    LibraryMenuDisplay ..> GdxGame : setScreen(STORY_LIBRARY)
    GdxGame ..> StoryLibraryScreen : creates
    StoryLibraryScreen ..> StoryLibraryDisplay : creates
    StoryLibraryDisplay ..> StoryEntryLoader : loadDefault()
    StoryEntryLoader ..> StoryEntry : creates
    StoryLibraryDisplay o-- "*" StoryEntry : entries
```

### Adding a story entry

Edit `source/core/assets/configs/storyEntries.json`:

```json
{
  "entries": [
    {
      "id": "unique_snake_case_id",
      "title": "Title shown in the list",
      "paragraphs": ["First paragraph.", "Second paragraph."]
    }
  ]
}
```

- `id` must be unique and non-blank; `title` and every paragraph must be non-blank strings. Invalid entries are rejected by `StoryEntryLoader` / `StoryEntry`.
- Paragraphs are joined with a blank line by `StoryEntry.bodyText()`.
- Entries appear in the list in file order. Current entries: `the_pantheon`, `the_corruption`, `the_lesser_angel`, `release_not_ruin`, `the_five_schools`.
- Tests: `StoryEntryLoaderTest`, `StoryLibraryDisplayTest`.

## 3. Opening a story entry: sequence diagram

```mermaid
sequenceDiagram
    actor P as Player
    participant LMD as LibraryMenuDisplay
    participant G as GdxGame
    participant S as StoryLibraryScreen
    participant D as StoryLibraryDisplay
    participant L as StoryEntryLoader
    participant E as StoryEntry

    P->>LMD: click Story
    LMD->>G: setScreen(STORY_LIBRARY)
    G->>G: newScreen(STORY_LIBRARY)
    G->>S: new StoryLibraryScreen(game)
    S->>S: loadAssets(), createUI(game)
    S->>D: new StoryLibraryDisplay(game)
    D->>L: loadDefault()
    L->>L: load(DEFAULT_FILE), parseEntry() per entry
    L-->>D: list of StoryEntry
    S->>D: create() via EntityService.register
    D->>D: addActors(): detail panel + entry list
    D->>D: selectEntry(0)
    D->>E: title(), bodyText()
    P->>D: click an entry
    D->>D: showEntry(index)
    D->>E: title(), bodyText()
    D-->>P: title and body shown, scroll reset to top
```

## 4. Card upgrade resolution: class diagram

A card's upgrade is stored on its `CardConfig`. A `CardInstance` only records which card it is and its upgrade level; `CardResolver` combines the two into the `ResolvedCard` that the UI and combat use. Upgraded cards share the base card's artwork, which is why card images must not contain cost or rules text.

```mermaid
classDiagram
    class CardConfig {
        +String id
        +int cost
        +EffectConfig[] effects
        +CardUpgradeConfig upgrade
    }
    class CardUpgradeConfig
    class EffectConfig {
        +EffectType type
        +int value
        +int duration
    }
    class CardInstance {
        <<record>>
        +String instanceId
        +String cardId
        +int upgradeLevel
        +int BASE_LEVEL$
        +int UPGRADED_LEVEL$
        +isUpgraded() boolean
        +upgrade() CardInstance
    }
    class CardResolver {
        <<final>>
        +resolveBasePreview(CardConfig config, String presentationId) ResolvedCard
        +resolve(CardConfig config, CardInstance instance) ResolvedCard
    }
    class ResolvedCard {
        <<record>>
        +String instanceId
        +String cardId
        +String name
        +String description
        +int cost
        +CardType type
        +Rarity rarity
        +TargetType target
        +List~EffectConfig~ effects
        +String texturePath
        +boolean upgraded
    }

    CardConfig "1" *-- "*" EffectConfig : effects
    CardConfig "1" o-- "0..1" CardUpgradeConfig : upgrade
    CardInstance ..> CardConfig : cardId refers to id
    CardResolver ..> CardConfig : reads
    CardResolver ..> CardInstance : reads isUpgraded()
    CardResolver ..> ResolvedCard : creates
    ResolvedCard "1" *-- "*" EffectConfig : effects
```

### Upgrade standard

Every official card defines an upgrade, and every upgrade must follow these rules (enforced by `CardUpgradeStandardTest`):

| Rule | Check |
|---|---|
| Name | upgraded name = base name + `+` |
| Rarity | unchanged |
| Cost | not higher than the base cost |
| Description | must differ from the base description |
| Effects | same number of effects, same types, same order |
| Values and durations | never decrease |
| Improvement | at least one cost, value or duration improves |

To add an upgrade to a new card: add the `upgrade` block to its entry in `configs/cards.json`, then run `CardUpgradeStandardTest`. If the card is intentionally released without an upgrade, add its id to `PENDING_UPGRADES` in that test so the gap is visible.
