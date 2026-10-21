


# Chance and Shop Encounter UI

## Sprint 4 final presentation upgrades — Jun Xu

**Current integration:** [PR #531](https://github.com/UQcsse3200/2026-studio-3/pull/531) merged into `main` at `da7bf888`. This section supersedes the historical layouts, demo entry points and per-purchase result flows below. Related work: [task #440](https://github.com/UQcsse3200/2026-studio-3/issues/440), [feature #439](https://github.com/UQcsse3200/2026-studio-3/issues/439), [PR #529](https://github.com/UQcsse3200/2026-studio-3/pull/529) and [priority Sonar fixes #534](https://github.com/UQcsse3200/2026-studio-3/pull/534).

### Contribution boundary

Building on Guoqing Sun's original read-only acquisition result overlay, Jun Xu refined the visual presentation and extended the Shop/Event acquisition experience. Zixuan's transaction, refresh and shared acquisition contracts remain responsible for Shop operations; Yihan's encounter integration remains responsible for Event settlement. The result UI displays settled outcomes and does not grant rewards again. Shared card, item and heart artwork retains its original authorship.

### Merchant scene and uninterrupted shopping

- The merchant interaction marker uses a larger, thicker, symmetric diamond and chevron, separated from the merchant's head.
- Buying a card updates gold, stock and affordability without opening a result modal after every purchase.
- On **Leave**, a visit with no purchases returns through the existing encounter completion path. A visit with purchases first opens **SHOP RESULTS**, using the Event result layout and controls.
- **Continue** completes the visit once; viewing or dismissing a preview neither charges gold nor adds cards again.
- Base card prices are Common **8–12**, Uncommon **15–20**, and Rare **25–30** gold. Existing discount rules remain separate. Refresh costs are **free, 2, 4, 8, 16**, then continue doubling.

### Acquisition layout and card inspection

- The ornate result panel uses fitted descriptions to keep long item effects inside their tiles. Continue is wider and positioned higher for clearer separation from the frame.
- Multiple acquired cards share one card-reward cover in the result summary. Clicking it opens a read-only inspection view showing the acquired copies, rather than another reward-selection screen.
- Inspection shows up to **three cards per page**, with left/right navigation when needed and a **Back** button. Cards are not selectable rewards.
- A dark backdrop separates previews from the underlying Shop offers, controls and scene; the backdrop remains present when changing pages. The result Continue control is not available while inspection is open.
- Gold and acquired card/item feedback travel from the result presentation toward the corresponding left-side HUD icons. The healer's signed gold expenditure also receives this feedback; it is not a second transaction.

### Event presentation consistency

- HP result tiles reuse the Map heart icon instead of the backpack icon.
- Healing labels show the configured reward, such as **HP +20**, not only the effective difference. Actual health is still capped at the player's current maximum: **97/100 +20 becomes 100/100**, while an increased maximum is respected. No extra full-health message replaces the reward label.
- Shrine item outcomes include Brand of the Damned and Blood-Oath Sigil presentation and acquisition feedback without moving their gameplay effects into the UI.
- Wishing Fountain feedback animation is retained, with the animated cross aligned to the scene cross.
- Event choice labels omit numeric prefixes and are centred horizontally and vertically within each button's visible face. The first Flooded Crossing option is wider to keep its label on one line.
- Shrine actions use three compact, equal-width buttons in one row, with Leave centred below.
- Leave outcomes omit the **OUTCOME** heading. Text uses a soft black shade, strongest in the centre and fading toward both ends, sized around the message rather than a hard rectangular panel. The Mine frame is removed; brighter Healer/Fountain scenes use a subtler shade. Outcome text sizing is consistent.

### Fusion and normal Map integration

The fusion selector lists actual owned Common card copies, not a fixed set of eight cards. It shows up to eight copies per page, supports paging and preserves selections across pages. Eligible copies must match the deck; the existing fusion service remains authoritative for consuming cards and granting the result.

Demo Shop and Demo Event entry points were removed. Shop/Event presentation is reached through normal Map nodes, preserving the active run's gold, deck and encounter progression. Demo screenshots from earlier sections are historical, not the current entry path.

### Current gameplay screenshots

The following screenshots were supplied by Jun Xu on 21 October 2026. They illustrate the presentation states described above; they are separate captures, not a continuous transaction trace. Static screenshots do not establish animation timing, pagination behaviour or one-time settlement on their own.

![Merchant entry scene and interaction marker](images/jun-sprint4/merchant-entry.png)

*Figure S4-1. The Wayside Merchant entry scene uses a prominent diamond-and-chevron interaction marker above the merchant, with visible clearance from the hood. The scene retains its contextual text and Leave control.*

![Shop remains open after a successful purchase](images/jun-sprint4/shop-after-purchase.png)

*Figure S4-2. The Shop remains available after a purchase: Strike is marked Sold, the gold counter shows 22, and the remaining offers, Refresh (4 GOLD) and Leave controls stay visible. Purchase feedback is shown without an acquisition modal interrupting the shopping screen.*

![Shop results with a single card inspection entry](images/jun-sprint4/shop-results.png)

*Figure S4-3. SHOP RESULTS reuses the ornate acquisition layout and presents a single CARD REWARD entry with a “click to check” prompt. This capture illustrates the summary entry and layout; the acquired-card count and inspection pages are not visible here.*

![Event results displaying gold and a card reward together](images/jun-sprint4/event-gold-card-results.png)

*Figure S4-4. EVENT RESULTS displays Gold +10 alongside a card-reward inspection entry. Both result types share the same tile styling, with a wider Continue control beneath them. The settled outcome mentions the Expose card behind the overlay.*

### Verification evidence

At integration commit `4436c3df`, the full project suite reported **2,705 passing tests**, with no failures, errors or skipped tests; Desktop compilation and formatting checks also passed. This is the project-wide total, not a count of tests authored by Jun. Focused coverage includes acquisition display, Shop display/refresh integration, Event presentation, fusion selection, result shading and healing-result mapping. PR #531 subsequently merged into main. Priority Sonar fixes were delivered through #534; this does not claim that every Sonar finding was eliminated.

See [Shop Encounter System](Shop-Encounter-System), [Chance Encounter System](Chance-Encounter-System) and [Encounter Acceptance Test Plan](Encounter-Acceptance-Test-Plan) for the underlying contracts and acceptance scope.

## Historical implementation notes and screenshots

The sections below retain their original authorship and checkpoint evidence. Their screenshots, draft-PR status and interaction descriptions are historical where they differ from the current Sprint 4 section above.

**Team 2 - Non-Battle Encounters**<br>
Related tasks: [#25 - Encounter UI and Player Interaction](https://github.com/UQcsse3200/2026-studio-3/issues/25) · [#170 - Sprint 2 Chance and Shop UI/UX Improvements](https://github.com/UQcsse3200/2026-studio-3/issues/170)

## Overview

The Chance and Shop Encounter UI presents Team 2's non-battle encounters as full-screen Scene2D overlays. The UI is responsible for displaying encounter information and collecting player input; encounter rules, player updates, purchases, and map progression remain in the underlying systems.

The interface provides two playable flows:

- **Chance Encounter:** display an event, allow one choice, show the returned outcome, and return to the map.
- **Shop Encounter:** display the player's gold and available card offers, handle purchase feedback, and return to the map.

The visual style uses a dark panel, warm gold highlights, large readable controls, and clear selected/available/unaffordable/sold states. The layout was enlarged after playtesting so that encounter information remains the main visual focus.

In Sprint 2, the temporary forest demo was removed. `EVENT` and `SHOP` map nodes now open their respective full-screen encounter displays independently, and completion updates the active `RunState` encounter before restoring the same generated map. The Shop also uses six Team 6 card artworks through the shared card service; battle card presentation is unchanged.

## Player Flow

```mermaid
flowchart LR
    M[Map / RunState] -->|EVENT node| C[ChanceEncounterDisplay]
    M -->|SHOP node| S[ShopDisplay]
    C --> CH[Player chooses a response]
    CH --> R[ChanceEncounterSession resolves outcome]
    R --> O[UI displays outcome]
    O --> CE[Complete active encounter]
    S --> P[Purchase or leave]
    P --> SE[Complete active encounter]
    CE --> M
    SE --> M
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
- Team 6 card artwork resolved through the shared `CardService`, with a fallback when art is unavailable;
- a purchase button for each offer;
- available, unaffordable, sold, and unavailable states;
- purchase success/failure feedback;
- a **Leave Shop** button.

The UI asks `ShopEncounter` to process a purchase. Transaction validation is handled by `ShopService` and the integration gateways. The display refreshes gold, stock, status text, and button state from the returned result.

Sprint 2 added six Shop-specific card textures (`bandage`, `defend`, `expose`, `inner_focus`, `poison_dagger`, and `strike`). `ShopDisplay` resolves the configured card texture through `CardService`, maps it to `images/shop/cards/`, scales it to fit the larger card area, and keeps an explicit unavailable placeholder for missing data or assets.

### Shop item states

| State | Meaning | UI behaviour |
| --- | --- | --- |
| `AVAILABLE` | Card exists, stock remains, and the player can afford it | Purchase enabled |
| `UNAFFORDABLE` | The player does not have enough gold | Purchase disabled with feedback |
| `SOLD` | The offer has no remaining stock | Sold state displayed |
| `UNAVAILABLE` | The item or external transaction cannot be completed | Purchase disabled |

### Shop UI Screenshots

<img width="1282" height="832" alt="Sprint 2 Shop Encounter with available card offers" src="https://github.com/user-attachments/assets/ee2ecabe-bf20-433e-adf5-86f02901d172" />

*Figure 3. The initial Shop view displays the player's gold and three card offers with names, descriptions, prices, stock, availability, and purchase controls.*

<img width="1079" height="788" alt="Sprint 2 Shop Encounter after purchases and state updates" src="https://github.com/user-attachments/assets/2e903362-43d1-465c-be45-0c1edf7a7ac5" />

*Figure 4. The Shop refreshes after purchase attempts, showing updated gold, sold offers, an unaffordable offer, disabled controls, and transaction feedback.*

## UI Implementation

Both displays extend `UIComponent` and use libGDX Scene2D `Table`, `Label`, and `TextButton` actors. The root table fills the stage, centres the encounter panel, blocks input to the world behind it, and uses a short fade animation when opening or closing.

`EncounterGameArea` now creates only the logical player state and the full-screen encounter UI. It selects Chance or Shop from the active map node, forwards completion through `EncounterFlowController`, records the result in `RunState`, and switches back to the Map screen. This keeps navigation outside the display classes and prevents the old Chance-to-Shop demo chain from reappearing.

The implementation separates visual responsibilities from game rules:

| Component | Responsibility |
| --- | --- |
| `ChanceEncounterDisplay` | Chance layout, choice input, and outcome presentation |
| `ShopDisplay` | Shop layout, offer states, purchase input, and feedback |
| `EncounterGameArea` | Route the active `EVENT` or `SHOP` map node and return to the same map |
| `ChanceEncounterSession` | Apply a Chance result safely and complete once |
| `ShopEncounter` / `ShopService` | Validate purchases and maintain stock |
| `EncounterFlowController` | Prevent overlapping encounters and forward completion |

## Cross-Team Integration

Team 2 uses small gateway interfaces so the UI and encounter rules do not directly depend on another team's concrete classes.

| Team | Boundary used by Team 2 | Sprint 2 status |
| --- | --- | --- |
| Team 4 - Map | `RunState`, `MapScreen`, and the encounter completion callback | `EVENT` and `SHOP` nodes are routed independently; completion updates the active node and restores the same map |
| Team 5 - Deck | `DeckGateway` / `InventoryDeckAdapter` | Shop rewards continue through the deck boundary without moving deck logic into the UI |
| Team 6 - Cards | Shared `CardService` / `CardLibrary` | Shop artwork is resolved from card definitions and rendered with six supplied Shop card assets |
| Team 7 - Player/Economy | `PlayerStateGateway` / `ComponentPlayerStateAdapter` | The UI reads player gold and renders returned health/currency results while the underlying services perform changes |
| Team 3 - Game Flow/UI | Screen ownership and navigation | The encounter screen owns the full-screen overlay and returns control to the Map after completion or leaving |

## Running the Sprint 2 UI Flow

From the repository's `source` directory:

```bash
./gradlew desktop:run
```

1. Start the game from the main menu.
2. Start or continue a run and enter an `EVENT` or `SHOP` node from the generated map.
3. For an `EVENT`, select a response, confirm that the returned outcome is displayed, and press **Continue**.
4. For a `SHOP`, inspect the card artwork, prices, stock and affordability states; purchase an available card or trigger failure feedback.
5. Press **Leave Shop** when finished.
6. Confirm that the encounter completes once and the same map is restored with its progress preserved.

The main-menu debug shortcut remains available. If no map node is active, it opens a standalone Shop preview rather than constructing the removed forest demo.

## Testing and Validation

Automated coverage includes:

- Chance title and outcome formatting;
- valid, invalid, and duplicate Chance resolution;
- Shop available, unaffordable, sold, and unavailable states;
- successful purchases and failed transaction rollback;
- one active encounter at a time;
- stale and duplicate completion callbacks;
- independent `EVENT`-to-Chance and `SHOP`-to-Shop routing;
- Shop artwork path resolution through the shared card service;
- encounter completion and return to the existing map.

Verification commands:

```bash
./gradlew spotlessCheck test
```

The Sprint 1 sizing update in [PR #109](https://github.com/UQcsse3200/2026-studio-3/pull/109) passed all local tests and all four GitHub checks before being merged into `Feature-2`. The Sprint 2 integration in [PR #205](https://github.com/UQcsse3200/2026-studio-3/pull/205) passed 784 tests and manual checks of Chance, Shop, map return and the unchanged battle card UI before being merged into `Feature-2-Sprint2`.

## Current Limitations and Reflection

- Shop artwork now uses six Team 6 assets. The unavailable placeholder is retained only for missing card definitions or unloaded textures.
- The forest demo and hard-coded Chance-to-Shop chain were removed; `EVENT` and `SHOP` map nodes now enter and return independently.
- Temporary adapters are used because cross-team APIs changed during Sprint 1. This kept Chance and Shop rules testable while limiting later integration changes to adapter classes.
- The UI was initially implemented at a smaller size, then enlarged after visual review to improve readability and make non-battle encounters the focus of the screen.
- Shop artwork is intentionally isolated from the battle card UI, which was manually re-checked after the integration.
- The no-active-node debug path remains a standalone Shop preview and does not represent normal map progression.

## Extending the UI

- Add a new Chance event through `ChanceEncounterFactory`; the display reads its choices dynamically.
- Add or update shop offers in `core/assets/configs/shopItems.json`.
- Add new Shop artwork under `core/assets/images/shop/cards/` and expose its texture path through the shared card definition.
- Keep new PlayerDeck, CardService, Player and Map integrations behind the existing boundaries rather than rewriting the display classes.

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
- [Issue #170 - Sprint 2 Chance and Shop UI/UX Improvements](https://github.com/UQcsse3200/2026-studio-3/issues/170)
- [PR #205 - Sprint 2 polished Shop and encounter UI integration](https://github.com/UQcsse3200/2026-studio-3/pull/205)

## Sprint 4: Confirmed Results and Event Preview (integration PR #471)

**Status (15 October 2026):** The implementation is on the upstream [task branch and draft PR #471](https://github.com/UQcsse3200/2026-studio-3/pull/471), based on Yihan's Event branch. It is not yet evidence of an integrated main playthrough. Owner: Guoqing Sun; related [Team 2 feature #439](https://github.com/UQcsse3200/2026-studio-3/issues/439), [Event items #442](https://github.com/UQcsse3200/2026-studio-3/issues/442) and [Team 7 item definitions #447](https://github.com/UQcsse3200/2026-studio-3/issues/447).

### Player flow and UI boundary

- From the main menu, **Demo Event** opens a picker containing the configured Events and **Random Event**. Cancel returns to the menu. Selecting a named Event opens an isolated preview and returns to the menu on completion. This shortcut helps inspect screens but does not test a Map-to-Event journey.
- After a Chance choice is successfully applied, the existing Outcome remains visible under a scrollable **Results** panel. The panel can show confirmed cards, items, health, gold and other positive or negative entries together. Card preview artwork is used when managed assets exist; the result name and description remain readable without it. Quantities and explicit effect duration are separate.
- **Continue** closes the result and completes the encounter once. **Close** dismisses the panel and exposes the original Outcome/Continue control, without reapplying any change. Four-choice Shrine and Mine scenes use two rows at the virtual 1280 × 800 layout; existing two-choice scenes keep their layouts.
- A successful Shop purchase displays the receipt's confirmed acquisition; a rejected purchase displays no result. Dismissing the panel resumes the Shop and cannot charge or grant again.

The display implements Zixuan's AcquisitionView interface; AcquisitionPresentation guards against repeated or stale callbacks. ChanceAcquisitionResults uses committed before/after values, reward IDs and the selected choice's player-facing description. The UI never changes health, gold, inventory, deck or map progression itself. Yihan's Event branch supplies item rewards; Team 7 owns the final item definitions and effects.

| Step | Owner | Result |
| --- | --- | --- |
| Player chooses or purchases | Chance or Shop service | Validates and applies once |
| Service returns committed resolution or receipt | AcquisitionPresentation | Rejects duplicate or stale result |
| Presenter shows read-only entries | AcquisitionResultDisplay | Continue completes; Close resumes outcome |

### Evidence and pending acceptance

- [PR #471](https://github.com/UQcsse3200/2026-studio-3/pull/471) contains the implementation and focused tests for the picker, mixed results, Chance/Shop result lifecycle, four-choice layout and one-time Curse choice dispatch. GitHub Actions **Java Format** and **Game Unit Tests** both passed on commit 82d3410.
- Manual visual and end-to-end acceptance remains **pending**: inspect each configured Event at normal and narrow window sizes; complete a successful Shop purchase and a failed purchase; check Close/Continue and one-time reward behaviour; then enter Event and Shop from Map and return to the same run after the branches and Team 7 definitions are integrated. Record actual results and screenshots when performed.
- For integration notes and reproducible checks, see [the Sprint 4 guide in this PR](https://github.com/UQcsse3200/2026-studio-3/blob/task/439-guoqing-event-results-integration/docs/sprint4-event-preview-and-acquisition-display.md).

## Sprint 4 historical integration checkpoint: confirmed result display (PR #499)

The earlier [draft PR #471](https://github.com/UQcsse3200/2026-studio-3/pull/471) recorded an Event preview and result-screen checkpoint on Yihan's branch. The current [upstream PR #499](https://github.com/UQcsse3200/2026-studio-3/pull/499) starts from and targets `Feature-2-Sprint4`, which already has the Demo Event picker and committed-result mapper. PR #499 limits the remaining UI changes to presentation and its tests; the old draft's two-row Shrine layout is superseded by four full-width rows to keep the long choices distinct.

After the Event service commits a successful choice, `ChanceEncounterDisplay` presents the immutable result through the shared `ChanceAcquisitionSession`. The overlay shows actual signed Gold and HP changes, card and Item quantities, and effect descriptions; card preview artwork is used when available. **Continue** follows existing encounter completion; **Close** restores the settled Outcome page. A successful Shop receipt opens the same read-only display, and dismissal cannot repeat a purchase. Empty or failed Event results retain the existing Outcome/Continue path.

**Automated evidence:** On PR #499 commit `e7a16e2`, GitHub Actions Java Format and Game Unit Tests both passed. Focused tests cover result display, four-choice geometry, Shrine/Mine Curse dispatch, and single Shop purchase. [Implementation notes and the manual checklist](https://github.com/UQcsse3200/2026-studio-3/blob/task/439-guoqing-sp4-results/docs/encounter-acquisition-results.md) are in the proposed branch. In-game visual checks at the game viewport, Shop purchase/failed purchase, Event Close/Continue, and Map return still require a real build and recorded screenshots. This is a pending PR, so the Wiki does not claim the UI has been merged or manually accepted.
