# Chance and Shop Encounter UI

**Team 2 - Non-Battle Encounters**<br>
Related task: [#25 - Encounter UI and Player Interaction](https://github.com/UQcsse3200/2026-studio-3/issues/25)

## Overview

The Chance and Shop Encounter UI presents Team 2's non-battle encounters as full-screen Scene2D overlays. The UI is responsible for displaying encounter information and collecting player input; encounter rules, player updates, purchases, and map progression remain in the underlying systems.

The Sprint 1 implementation provides two playable flows:

- **Chance Encounter:** display an event, allow one choice, show the returned outcome, and continue.
- **Shop Encounter:** display the player's gold and available card offers, handle purchase feedback, and leave the shop.

The visual style uses a dark panel, warm gold highlights, large readable controls, and clear selected/available/unaffordable/sold states. The layout was enlarged after playtesting so that encounter information remains the main visual focus.

## Player Flow

```mermaid
flowchart LR
    M[Map / Game Flow] --> C[ChanceEncounterDisplay]
    C --> CH[Player chooses a response]
    CH --> R[ChanceEncounterSession resolves outcome]
    R --> O[UI displays outcome]
    O --> S[ShopDisplay]
    S --> P[Purchase or leave]
    P --> F[Encounter completion callback]
    F --> M
```

The UI does not directly change health, gold, deck contents, stock, or map nodes. It sends the player's action to the encounter layer and renders the returned result.

## Chance Encounter UI

`ChanceEncounterDisplay` shows:

- the encounter title and description;
- all choices in their configured order;
- a highlighted selected choice;
- the resolved outcome, including health and gold changes;
- a **Continue** button after a valid choice resolves.

After a choice is selected, the remaining choice buttons are disabled. The display then delegates to `ChanceEncounterSession`, which validates and applies the result through the Player boundary. Completion is emitted once when the player presses **Continue**.

### Chance data used by the UI

| Class | UI use |
| --- | --- |
| `ChanceEncounter` | Encounter ID, description, and available choices |
| `ChanceChoice` | Choice ID and player-facing text |
| `ChanceOutcome` | Health and currency result shown to the player |
| `ChanceEncounterSession` | Resolution and completion lifecycle |

### Chance UI Screenshots

![Chance Encounter before a choice is selected](images/team2-chance-before-choice.png)

*Figure 1. The initial Chance Encounter presents the event description and two available responses before the player makes a choice.*

![Chance Encounter after a choice is resolved](images/team2-chance-outcome.png)

*Figure 2. After a response is selected, the chosen option is highlighted, other choices are disabled, and the returned health and gold outcome is displayed.*

## Shop Encounter UI

`ShopDisplay` shows:

- the player's current gold;
- card name, description, price, and remaining stock;
- a card-art area ready for Team 6 assets;
- a purchase button for each offer;
- available, unaffordable, sold, and unavailable states;
- purchase success/failure feedback;
- a **Leave Shop** button.

The UI asks `ShopEncounter` to process a purchase. Transaction validation is handled by `ShopService` and the integration gateways. The display refreshes gold, stock, status text, and button state from the returned result.

### Shop item states

| State | Meaning | UI behaviour |
| --- | --- | --- |
| `AVAILABLE` | Card exists, stock remains, and the player can afford it | Purchase enabled |
| `UNAFFORDABLE` | The player does not have enough gold | Purchase disabled with feedback |
| `SOLD` | The offer has no remaining stock | Sold state displayed |
| `UNAVAILABLE` | The item or external transaction cannot be completed | Purchase disabled |

### Shop UI Screenshots

![Shop Encounter with available card offers](images/team2-shop-available.png)

*Figure 3. The initial Shop view displays the player's gold and three card offers with names, descriptions, prices, stock, availability, and purchase controls.*

![Shop Encounter after purchases and state updates](images/team2-shop-purchase-states.png)

*Figure 4. The Shop refreshes after purchase attempts, showing updated gold, sold offers, an unaffordable offer, disabled controls, and transaction feedback.*

## UI Implementation

Both displays extend `UIComponent` and use libGDX Scene2D `Table`, `Label`, and `TextButton` actors. The root table fills the stage, centres the encounter panel, blocks input to the world behind it, and uses a short fade animation when opening or closing.

The implementation separates visual responsibilities from game rules:

| Component | Responsibility |
| --- | --- |
| `ChanceEncounterDisplay` | Chance layout, choice input, and outcome presentation |
| `ShopDisplay` | Shop layout, offer states, purchase input, and feedback |
| `ChanceEncounterSession` | Apply a Chance result safely and complete once |
| `ShopEncounter` / `ShopService` | Validate purchases and maintain stock |
| `EncounterFlowController` | Prevent overlapping encounters and forward completion |

## Cross-Team Integration

Team 2 uses small gateway interfaces so the UI and encounter rules do not directly depend on another team's concrete classes.

| Team | Boundary used by Team 2 | Sprint 1 status |
| --- | --- | --- |
| Team 4 - Map | `EncounterCallback` / `MapCompletionAdapter` | Final node-ID type and replacement Map API are being confirmed after the MapGraph revert in `main` |
| Team 5 - Deck | `DeckGateway` / `FunctionalDeckAdapter` | Adapter prepared for `PlayerDeck`; final merged wiring remains |
| Team 6 - Cards | `CardCatalogGateway` / `FunctionalCardCatalogAdapter` | Prepared for `CardService#getCard(String)`; real card art and final service wiring remain |
| Team 7 - Player/Economy | `PlayerStateGateway` / `ComponentPlayerStateAdapter` | Health and gold integration covered by tests; final `InventoryComponent` merge must preserve both APIs |
| Team 3 - Game Flow/UI | Encounter overlay ownership and leave behaviour | Final screen/overlay ownership and Shop leave semantics remain to be confirmed |

## Running the Sprint 1 Demo

From the repository's `source` directory:

```bash
./gradlew desktop:run
```

1. Start the game from the main menu.
2. The Forest demo opens the Chance Encounter.
3. Select a response and confirm that the outcome is displayed.
4. Press **Continue** to open the Shop.
5. Purchase an available card or inspect an unaffordable/sold state.
6. Press **Leave Shop** to complete the demo flow.

The Forest area is currently a demonstration entry point rather than the final Map navigation implementation.

## Testing and Validation

Automated coverage includes:

- Chance title and outcome formatting;
- valid, invalid, and duplicate Chance resolution;
- Shop available, unaffordable, sold, and unavailable states;
- successful purchases and failed transaction rollback;
- one active encounter at a time;
- stale and duplicate completion callbacks;
- the Chance-to-Shop round trip.

Verification commands:

```bash
./gradlew spotlessCheck test
```

The UI update in [PR #109](https://github.com/UQcsse3200/2026-studio-3/pull/109) passed all local tests and all four GitHub checks before being merged into `Feature-2`.

## Current Limitations and Reflection

- Card artwork is still a placeholder until Team 6's final visual assets are available.
- The Sprint 1 demo uses `ForestGameArea` to launch the encounter flow; final Map entry/return depends on the Team 4 contract.
- Temporary adapters are used because cross-team APIs changed during Sprint 1. This kept Chance and Shop rules testable while limiting later integration changes to adapter classes.
- The UI was initially implemented at a smaller size, then enlarged after visual review to improve readability and make non-battle encounters the focus of the screen.
- Final manual Map, PlayerDeck, and CardService acceptance tests must be repeated after the feature reaches `main`.

## Extending the UI

- Add a new Chance event through `ChanceEncounterFactory`; the display reads its choices dynamically.
- Add or update shop offers in `core/assets/configs/shopItems.json`.
- Replace the Shop artwork placeholder with card data/assets supplied by Team 6.
- Connect final PlayerDeck, CardService, and Map implementations by replacing the corresponding adapters rather than rewriting the display classes.

## Related Documentation

- [Non-Battle Encounter Framework](Non-Battle-Encounter-Framework)
- [Shop Encounter System](Shop-Encounter-System)
- [Map Graph System](Map-Graph-System)
- [Player and Battle Deck](Player-and-Battle-Deck)
- [Card Library API](Card-Library-API)
- [Economy System](Economy-System)
- [PR #50 - Initial Chance and Shop UI](https://github.com/UQcsse3200/2026-studio-3/pull/50)
- [PR #69 - Encounter integration](https://github.com/UQcsse3200/2026-studio-3/pull/69)
- [PR #109 - UI sizing update](https://github.com/UQcsse3200/2026-studio-3/pull/109)
