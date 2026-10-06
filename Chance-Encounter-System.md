## Overview

The Chance Encounter System handles non-combat EVENT rooms. Each encounter presents choices that can resolve to a health, currency, card, combined, or no-effect outcome; special encounters can advance through further choices or delegate to another flow.

Encounters are loaded from validated JSON configuration and selected using configured weights. The runtime integrates with persistent player state, the shared Card Library, and the shared `PlayerDeck`. Stable encounter and choice IDs allow display text to change without breaking configuration, resolution logic, or tests.

## Main Architecture and Components

| Component | Responsibility |
| --- | --- |
| `ChanceEncounterConfigLoader` | Loads JSON configuration and creates encounter domain objects. |
| `ChanceEncounterConfigValidator` | Validates encounter IDs, choices, outcomes, weights, and optional card rewards. |
| `ChanceEncounterFactory` | Provides the configured encounter pool. |
| `ChanceEncounterSelector` | Selects an encounter according to its configured weight. |
| `ChanceEncounter`, `ChanceChoice`, `ChanceOutcome` | Immutable domain model for encounters and outcomes. Runtime outcomes can contain ordered card rewards. |
| `ChanceEncounterBehaviourFactory` | Selects fixed ordinary, Wishing Fountain, Dice, or Card Fusion choice behaviour for the selected encounter ID. |
| `ChanceEncounterBehaviour`, `ChanceBehaviourResult` | Resolve a choice to an outcome, another choice stage, an invalid choice, or a delegated flow. |
| `EncounterGameArea` | Creates production adapters, selects an encounter, starts its session, and supplies the selected Card Fusion flow to the encounter display. |
| `EncounterFlowController` | Coordinates Chance and Shop encounters and filters completion callbacks. |
| `ChanceEncounterSession` | Controls choice resolution, staged choices, delegation, retry, cancellation, and completion. |
| `ChanceOutcomeApplier` | Applies ordinary health, currency, and card outcomes transactionally. |
| `CardFusionEncounterFlow` | Bridges a delegated Event session to the existing Card Fusion domain service and completes the Event after success or Leave. |
| `CardFusionService` | Owns Fusion validation, deck mutation, Rare reward selection, and the once-per-run rule; it is not reimplemented in the Event layer. |
| `ChanceEncounterDisplay` | Displays normal choices/results, refreshes staged Dice choices, and opens the Card Fusion selection view after delegation. |
| `CardFusionSelectionView` | Shows eligible Common card instances, manages player selection, calls the existing Fusion flow, displays result or failure feedback, and offers delegated Leave. |
| `ComponentPlayerStateAdapter` | Connects outcomes to the player’s health and inventory components. |
| `CardServiceCatalogAdapter` | Validates card IDs through the shared `CardService`. |
| `PlayerDeckAdapter` | Adds rewards to the shared `PlayerDeck` and supports exact rollback. |
| `RunState`, `PlayerRunState` | Preserve player state and deck contents across game areas; `RunState` also tracks the Fusion allowance. |

```mermaid
classDiagram
    class EncounterGameArea
    class ChanceEncounterFactory
    class ChanceEncounterConfigLoader
    class ChanceEncounterConfigValidator
    class ChanceEncounterSelector
    class ChanceEncounter
    class ChanceChoice
    class ChanceOutcome
    class ChanceEncounterBehaviourFactory
    class ChanceEncounterBehaviour {
        <<interface>>
    }
    class ChanceBehaviourResult
    class FixedChanceEncounterBehaviour
    class WishingFountainEncounterBehaviour
    class DiceEncounterBehaviour
    class CardFusionEncounterBehaviour
    class CardFusionEncounterFlow
    class CardFusionService
    class ChanceEncounterDisplay
    class CardFusionSelectionView
    class EncounterFlowController
    class ChanceEncounterSession
    class ChanceOutcomeApplier

    class PlayerStateGateway {
        <<interface>>
    }
    class CardCatalogGateway {
        <<interface>>
    }
    class DeckGateway {
        <<interface>>
    }

    class ComponentPlayerStateAdapter
    class CardServiceCatalogAdapter
    class PlayerDeckAdapter
    class CombatStatsComponent
    class InventoryComponent
    class CardService {
        <<interface>>
    }
    class CardLibrary
    class PlayerDeck
    class RunState
    class PlayerRunState

    EncounterGameArea --> ChanceEncounterFactory
    EncounterGameArea --> ChanceEncounterSelector
    EncounterGameArea --> ChanceEncounterBehaviourFactory
    EncounterGameArea --> ChanceEncounterDisplay : session and Fusion flow
    EncounterGameArea --> EncounterFlowController
    EncounterGameArea --> CardFusionEncounterFlow : Fusion only
    EncounterGameArea --> RunState : active run
    EncounterGameArea --> PlayerRunState : shared state
    EncounterGameArea --> PlayerDeck : shared deck

    ChanceEncounterFactory --> ChanceEncounterConfigLoader
    ChanceEncounterConfigLoader --> ChanceEncounterConfigValidator
    ChanceEncounterConfigLoader --> CardCatalogGateway : semantic validation
    ChanceEncounterSelector --> ChanceEncounter

    ChanceEncounter "1" o-- "*" ChanceChoice
    ChanceChoice --> ChanceOutcome
    ChanceEncounterBehaviourFactory --> ChanceEncounterBehaviour
    FixedChanceEncounterBehaviour ..|> ChanceEncounterBehaviour
    WishingFountainEncounterBehaviour ..|> ChanceEncounterBehaviour
    DiceEncounterBehaviour ..|> ChanceEncounterBehaviour
    CardFusionEncounterBehaviour ..|> ChanceEncounterBehaviour
    ChanceEncounterBehaviour --> ChanceBehaviourResult

    ChanceEncounterDisplay --> ChanceEncounterSession
    ChanceEncounterDisplay --> CardFusionSelectionView : opens after delegation
    CardFusionSelectionView --> CardFusionEncounterFlow : eligible cards, fuse, leave
    EncounterFlowController --> ChanceEncounterSession : creates
    EncounterFlowController --> ChanceOutcomeApplier
    ChanceEncounterSession --> ChanceEncounter
    ChanceEncounterSession --> ChanceEncounterBehaviour
    ChanceEncounterSession --> ChanceOutcomeApplier
    CardFusionEncounterFlow --> ChanceEncounterSession : completeDelegated
    CardFusionEncounterFlow --> CardFusionService : delegates Fusion
    CardFusionEncounterFlow --> RunState : active run
    CardFusionService --> RunState : deck and allowance

    ChanceOutcomeApplier --> PlayerStateGateway
    ChanceOutcomeApplier --> CardCatalogGateway
    ChanceOutcomeApplier --> DeckGateway

    ComponentPlayerStateAdapter ..|> PlayerStateGateway
    ComponentPlayerStateAdapter --> CombatStatsComponent
    ComponentPlayerStateAdapter --> InventoryComponent

    CardServiceCatalogAdapter ..|> CardCatalogGateway
    CardServiceCatalogAdapter --> CardService
    CardLibrary ..|> CardService

    PlayerDeckAdapter ..|> DeckGateway
    PlayerDeckAdapter --> PlayerDeck

    RunState o-- PlayerRunState
    RunState o-- PlayerDeck
```

## Encounter Configuration

The default encounter pool is defined in:

`source/core/assets/configs/chanceEncounters.json`

Each encounter contains:

- a stable encounter `id`;
- a player-facing `description`;
- a positive integer `weight`;
- one or more choices.

Each choice contains:

- a stable choice `id`;
- a player-facing `description`;
- an outcome with required `healthDelta` and `currencyDelta` values;
- an optional `cardRewardId`.

```json
{
  "id": "wandering-healer",
  "description": "...",
  "weight": 1,
  "choices": [
    {
      "id": "accept-bandage",
      "description": "...",
      "outcome": {
        "healthDelta": 0,
        "currencyDelta": 0,
        "cardRewardId": "bandage"
      }
    }
  ]
}
```

The zero-delta JSON outcomes for Wishing Fountain, Dice, and Card Fusion are catalogue placeholders. Their runtime behaviour, not those placeholder values, determines a wish result, a terminal Dice reward, or delegation to Fusion.

Configuration validation rejects:

- missing or malformed configuration;
- null encounters, choices, or outcomes;
- blank IDs or descriptions;
- duplicate encounter IDs;
- duplicate choice IDs within an encounter;
- empty choice lists;
- missing, zero, or negative weights;
- weights or outcome values that are not exact 32-bit integers;
- blank card reward IDs;
- a total encounter weight greater than `Integer.MAX_VALUE`.

`loadEncounters()` performs structural validation and validates the form of `cardRewardId`. Because it has no card catalog, it cannot reject an unknown but syntactically valid card ID.

`loadEncountersWithCatalog(CardCatalogGateway)` also verifies that every configured card reward exists. Production loading uses this catalog-aware path. Runtime-generated card rewards are validated through `ChanceOutcomeApplier` before addition to the deck.

## Weighted Selection

`ChanceEncounterSelector` selects encounters in proportion to their configured positive weights.

It calculates the total pool weight, draws a value from that range using an injected `Random`, and finds the corresponding cumulative-weight interval. Injecting the random source allows deterministic boundary and seeded tests.

The seven configured Events have a total weight of **10**. Wishing Fountain, Dice Game, and Card Fusion each have weight 2 and a **20%** initial selection chance; each of the four ordinary Events has weight 1 and a **10%** initial selection chance. Selection does not remove Card Fusion from the pool after its once-per-run allowance has been used; the Fusion service reports it unavailable if attempted again.

## Current Encounter Pool

| Encounter ID | Weight | Initial choice IDs and outcomes |
| --- | ---: | --- |
| `wishing-fountain` | 2 | `make-wish`: runtime Wishing Fountain outcome; `leave`: no effect |
| `dice-game` | 2 | `low` / `high`: begin a staged two-dice game; later stages offer `take` / `double-down` or `cash-out` / `continue` |
| `card-fusion` | 2 | `fuse`: delegate to the Fusion flow; `leave`: normal no-effect Event outcome before delegation |
| `mysterious-shrine` | 1 | `make-offering`: −10 health and +25 gold; `leave`: no effect |
| `wandering-healer` | 1 | `purchase-remedy`: +20 health and −10 gold; `accept-bandage`: add `bandage`; `decline`: no effect |
| `flooded-crossing` | 1 | `hire-ferryman`: −8 gold; `ford-river`: −8 health |
| `abandoned-mine` | 1 | `search-tunnels`: −12 health and +30 gold; `leave`: no effect |

### Wishing Fountain

`make-wish` rolls once from 0–99: 0–49 (50%) gives +20 health, 50–79 (30%) gives one uniformly selected eligible card, and 80–99 (20%) gives no effect. Eligible rewards are the distinct nonblank IDs of registered base-card definitions returned by `CardService.getAllCards()`, sorted before selection; there is no rarity restriction. `leave` gives no effect without rolling. The health and card results use the existing outcome applier and persistent deck integration.

### Dice Game

The player predicts `low` (total 2–6) or `high` (8–12) on two six-sided dice. A correct first-round prediction creates a 15-gold stake, an incorrect prediction ends with no reward, and a 7 opens `take` / `double-down`. Taking creates a 10-gold stake. Double-down can create a 30-gold stake or, after one final Lucky Seven tier, a 60-gold stake; incorrect predictions lose the stake. Every positive 10, 15, 30, or 60-gold path converges on `cash-out` / `continue`.

Cashing out awards the stake. Continuing risks it in round two, where successful paths preserve the stake and award one, two, or three cards according to the completed Lucky Seven tier; an incorrect prediction loses everything. The final tier treats another 7 as the jackpot and does not nest again. Dice rewards are applied only at terminal resolution. Dice card draws use the same registered-ID eligibility rule as Wishing Fountain and may produce duplicate card IDs.

### Card Fusion

Card Fusion is selected by the same weighted EVENT selector as every other encounter. Its initial `fuse` choice delegates the session; the initial `leave` choice instead resolves a normal no-effect outcome, after which Continue completes the Event. These two exits must not be conflated with `CardFusionEncounterFlow.leave()` after delegation.

The delegated flow uses the active shared `RunState` and its persistent `PlayerDeck`. `CardFusionEncounterFlow` exposes eligible owned Common `CardInstance`s and passes three selected, distinct instance IDs to `CardFusionService`. Different instances of the same card name are allowed. The Fusion service owns validation, removal of three Common instances, uniform random Rare reward selection, and the once-per-run allowance. The Event layer does not duplicate those rules.

Successful Fusion completes the delegated Event and returns through the normal encounter callback. Invalid selections, missing deck instances, or non-Common cards leave the deck and allowance unchanged and keep the delegated Event open for retry or Leave. If Fusion was already used or no Rare reward is available, Fusion cannot succeed but the player can still leave. `CardFusionEncounterFlow.leave()` completes the delegated Event without changing the deck or consuming the allowance.

### Contextual Help

Dice Game and Card Fusion provide an optional `?` Help button for reviewing their rules without interrupting the active encounter. Dice Help remains available throughout the staged Dice flow, while Card Fusion Help is available both before delegation and during card selection. Opening or closing Help does not resolve a choice, reset the current interaction, or mutate encounter state.

See the Tutorial / Contextual Help Wiki for the full tutorial guidance flow and player-facing help design.

## Runtime Flow

`EncounterGameArea` loads the catalog-validated pool, calls `ChanceEncounterSelector.select()`, creates the selected `ChanceEncounterBehaviour`, and asks `EncounterFlowController.startChance(nodeId, encounter, behaviour)` to start a session. Ordinary Events use `FixedChanceEncounterBehaviour`; Wishing Fountain and Dice use runtime behaviours; Card Fusion uses a behaviour that returns a delegated result for `fuse`.

For an ordinary or terminal runtime outcome, the display submits a choice to the session, which applies the outcome. A successful result locks the choice buttons and reveals Continue. The map completion callback is sent only after Continue is selected. Dice instead returns `AWAITING_CHOICE` at intermediate stages; the session exposes the current choices, prompt, stage feedback, and latest dice roll, and `ChanceEncounterDisplay` refreshes the choices.

```mermaid
sequenceDiagram
    actor Player
    participant Area as EncounterGameArea
    participant Factory as ChanceEncounterFactory
    participant Catalog as CardCatalogGateway
    participant Selector as ChanceEncounterSelector
    participant Behaviours as ChanceEncounterBehaviourFactory
    participant Flow as EncounterFlowController
    participant UI as ChanceEncounterDisplay
    participant Session as ChanceEncounterSession
    participant Applier as ChanceOutcomeApplier
    participant Deck as DeckGateway
    participant State as PlayerStateGateway
    participant Callback as EncounterCallback

    Area->>Factory: createInitialEncounters(catalog)
    Factory->>Catalog: validate configured card rewards
    Factory-->>Area: encounter pool
    Area->>Selector: select()
    Selector-->>Area: weighted encounter
    Area->>Behaviours: create(encounter, random, cardService)
    Behaviours-->>Area: selected behaviour
    Area->>Flow: startChance(nodeId, encounter, behaviour)
    Flow-->>Area: session
    Area->>UI: display session

    Player->>UI: select choice
    UI->>Session: resolveChoice(choiceId)
    alt Intermediate Dice stage
        Session-->>UI: AWAITING_CHOICE
        UI->>Session: getAvailableChoices(), getChoicePrompt(), getLastDiceRoll()
        UI-->>Player: show next stage
    else Normal terminal outcome
        Session->>Applier: apply(outcome)
        loop Validate every card reward, if any
            Applier->>Catalog: validate card ID
        end
        loop Add each validated card reward
            Applier->>Deck: addCard(cardId)
            Note over Deck: Additions remain pending
        end
        opt Currency change
            Applier->>State: setCurrency(target)
        end
        opt Health change
            Applier->>State: applyDirectHealthChange(delta)
            Note over State: Final irreversible gameplay mutation
        end
        alt Outcome applied
            Applier->>Deck: commit pending card additions, if any
            Applier-->>Session: APPLIED
            Session-->>UI: successful resolution
            Player->>UI: Continue
            UI->>Session: complete()
            Session->>Flow: completion
            Flow->>Callback: onEncounterComplete(nodeId, true)
        else Failure before health changed
            Applier->>State: restore currency if required
            Applier->>Deck: roll back exact added cards if required
            Applier-->>Session: failure with state restored
        else Health changed before failure
            Note over Applier,State: Do not assume an irreversible health event can be rolled back
            Applier-->>Session: ROLLBACK_FAILED
        end
    end
```

For Card Fusion, `EncounterGameArea` creates `CardFusionEncounterFlow` for the selected `card-fusion` session and passes that same flow to `ChanceEncounterDisplay`. The area also exposes it through `EncounterGameArea.getCardFusionEncounterFlow()` for the hosting screen. The introductory `fuse` choice makes the session report `DELEGATED`; the display then opens `CardFusionSelectionView`. That view calls `getEligibleCards()`, collects three distinct `CardInstance.instanceId()` values, and calls `fuse(selectedInstanceIds)` or `leave()` on the flow. It presents the returned success or failure feedback, while `CardFusionService` remains responsible for validating the selection, changing the persistent deck, and recording the once-per-run allowance. Successful Fusion or delegated Leave calls `ChanceEncounterSession.completeDelegated()` and returns through the normal encounter lifecycle. Initial `leave` remains a separate no-effect choice completed through Continue.

## Outcome Application and Transaction Safety

`ChanceOutcomeApplier` snapshots the original health and currency before applying an outcome. It validates:

- exact currency arithmetic;
- sufficient currency for a cost;
- target health clamped between zero and maximum health;
- every runtime card reward ID;
- whether the deck can accept each card.

The mutation order is:

1. Add each card reward as a pending deck transaction.
2. Apply and verify the currency change.
3. Apply direct health as the final irreversible gameplay mutation.
4. Commit the pending card transaction metadata after successful health application.

The final commit only clears rollback metadata; it does not perform another gameplay mutation. Multiple card rewards, including duplicate IDs from Dice, retain their order; rollback removes each exact new card in reverse order.

Direct health uses `PlayerStateGateway.applyDirectHealthChange`. Its production implementation delegates to `CombatStatsComponent`, bypassing armour and block for direct damage while preserving health clamping and normal death-event behavior.

### Failure handling

| Failure | Result |
| --- | --- |
| Validation fails before mutation | Return the relevant failure without changing player state. |
| A card addition fails | Stop before currency or health changes and roll back earlier pending additions. |
| Currency update fails | Restore the currency snapshot and roll back the exact pending cards. |
| Health rejects or throws while health remains unchanged | Restore currency and roll back the exact pending cards. |
| Health changed before an exception or verification failure | Treat the health operation as potentially irreversible, retain the preceding state changes, and return `ROLLBACK_FAILED`. |
| A rollback cannot restore the original state | Return `ROLLBACK_FAILED` rather than reporting a complete rollback. |

A fully rolled-back failure leaves the session unresolved and can be retried without accumulating rewarded cards. A partial failure reported as `ROLLBACK_FAILED` must not be assumed to be automatically safe to retry. Fusion failures are returned by the separate `CardFusionService`/`CardFusionEncounterFlow` path, not by applying a fake Chance outcome.

## Player, Card, and Deck Integration

### Persistent player state

`RunState` owns the shared `PlayerRunState` and `PlayerDeck`. `EncounterScreen` supplies the active `RunState`, shared player state, and persistent deck to `EncounterGameArea`. The area restores player state when created and captures resulting health and currency when disposed.

This allows Chance outcomes to persist across later rooms. Card Fusion uses the same active `RunState` to access that deck and its once-per-run Fusion flag.

### Card catalog

`CardServiceCatalogAdapter` implements `CardCatalogGateway` using `CardService.getCard`. Production wiring supplies the shared Team 6 `CardLibrary`, which implements `CardService`.

This allows configuration loading and outcome application to reject unknown card reward IDs. Wishing Fountain and Dice build their random reward pools from registered `CardService.getAllCards()` definitions; Fusion's Rare selection remains owned by `CardFusionService`.

### Shared deck

When a shared `PlayerDeck` is supplied, `EncounterGameArea` wraps it with `PlayerDeckAdapter`. Successful normal Event card rewards are added to that deck and persist through `RunState`. Fusion instead uses `CardFusionService` on the same run-scoped deck.

A fallback `InventoryDeckAdapter` remains available for construction paths without a shared deck. Production map encounters supply the shared deck and `RunState`.

### Duplicate cards and exact rollback

Duplicate card IDs are permitted by the current deck model.

`PlayerDeckAdapter` records the instance ID and insertion index of each newly added `CardInstance`. Rollback removes only those exact instances, leaving pre-existing cards with the same card ID unchanged. Fusion selects distinct card **instances**, not necessarily distinct card IDs.

For a single card reward, the Chance display produces text such as:

> You receive the Bandage card.

## Encounter Lifecycle and Completion

`EncounterFlowController` permits one active Chance or Shop encounter at a time.

For Chance encounters:

- invalid choices do not resolve the session;
- failed ordinary outcomes do not become successful resolutions;
- fully rolled-back failures may be retried;
- staged Dice choices keep the session open and apply no stake until a terminal outcome;
- a successful normal outcome can be resolved only once;
- the display disables further choices after successful normal resolution;
- Continue completes a normal outcome and forwards the integer node ID;
- `fuse` enters delegated state without completing the Event or applying a Chance outcome;
- successful Fusion or delegated `CardFusionEncounterFlow.leave()` completes the Event via `completeDelegated()`;
- the completion callback is sent once, and the controller clears its active encounter before forwarding completion;
- cancellation before completion reports an unsuccessful completion once.

Initial Card Fusion `leave` is **not** delegated Leave: it is a normal no-effect choice that needs the display's Continue action to complete. The current Chance display does not expose a dedicated cancel button, although cancellation is supported by the session API.

## Testing

### Historical Sprint 2 verification

Sprint 2 tests covered:

- valid and invalid configuration, numeric boundaries, duplicate IDs, and catalog-aware card validation;
- weighted selection boundaries, deterministic random behavior, and weight overflow;
- health, currency, combined, and no-effect outcomes;
- card rewards and shared deck persistence;
- exact duplicate-safe card rollback;
- health rejection before mutation and failure after health mutation;
- retry, single-resolution, cancellation, and completion behavior;
- shared `PlayerRunState` and `PlayerDeck` integration;
- production encounter wiring and exactly-once map progression;
- compatibility with existing Shop transactions.

At that Sprint 2 checkpoint, the focused Chance, deck, Shop, encounter-flow, and shared-state regression suite recorded **135/135 passing tests** before and after Team 2 integration. Verification used fresh JDK 21 compilation and standalone JUnit execution. This is retained as historical evidence and is not the current Sprint 3 catalogue test count.

### Sprint 3 verification

Sprint 3 tests additionally cover:

- the exact seven-entry catalogue, weights, choice IDs, and all-event deterministic selection (`ChanceEncounterConfigLoaderTest`, `ChanceEncounterFactoryTest`, `ChanceEncounterSelectorTest`);
- Wishing Fountain's 50/30/20 boundaries, +20 health, eligible-card selection, no effect, and Leave (`WishingFountainEncounterBehaviourTest`);
- Dice stage-specific choices, finite Lucky Seven tiers, 10/15/30/60-gold stakes, round-two one/two/three-card rewards, duplicate cards, losses, and terminal-only application (`DiceEncounterBehaviourTest`, `ChanceEncounterDisplayTest`);
- behaviour routing, delegated session completion, exact-once callbacks, and multi-card outcome rollback (`ChanceEncounterBehaviourFactoryTest`, `ChanceEncounterSessionTest`, `EncounterFlowControllerTest`, `ChanceOutcomeApplierTest`);
- Card Fusion's owned-instance/rarity rules in the Fusion domain, and the Event bridge's shared deck, retry, unavailable, initial Leave, and delegated Leave paths (`CardFusionServiceTest`, `CardFusionEncounterFlowTest`, `EncounterGameAreaTest`).
- player-facing Fusion selection by distinct instance ID, duplicate card names, the blocked fourth selection, success feedback and completion, stale-card retry, and already-used feedback followed by delegated Leave (`CardFusionSelectionViewTest`). Other failure reasons and initial Leave are covered by the backend tests above; the tests do not automate the complete real-map UI path.

Yihan reported **BUILD SUCCESSFUL** for focused Card Fusion/Event integration tests and full `:core:test` after the Event backend integration commit, before the later UI merge. Those are earlier manually run Gradle results; this documentation update does not claim a new Gradle run. Manual smoke testing confirmed the player-facing Card Fusion flow, Leave paths, and staged Dice interaction operated correctly in the development preview. This limited smoke test does not establish complete real-map or failure-mode coverage. An earlier Codex sandbox could not reach Gradle task execution because of a loopback initialization error; it was not represented as a successful sandbox run.

## Current Limitations and Deferred Work

- **Fusion availability in the pool:** Card Fusion retains its configured selection weight even after a run has used its one Fusion. The service reports `FUSION_ALREADY_USED` when another fusion is attempted; the selection view then disables Fuse and keeps Leave available.
- **Card Upgrade:** Chance-triggered card upgrading was deferred in Sprint 2 while the cross-team interaction boundary was still being finalised and remains outside the current encounter pool. Core card rewards and Fusion integration do not depend on it.
- **Partial health failure:** If health changed before an exception was observed, earlier card and currency changes are retained because reversing them could conflict with an irreversible health or death event.
- **Retry after partial failure:** Duplicate-safe retry is guaranteed for fully rolled-back failures, not for `ROLLBACK_FAILED` partial outcomes.
- **Catalog-less loading:** The loader overload without a card catalog cannot reject unknown but syntactically valid card IDs. Production uses catalog-aware loading.
- **Cancellation UI:** Cancellation exists in the session API but is not exposed as a dedicated Chance display control.
- **Card display names:** Reward text is derived from the stable card ID rather than richer Card Library display metadata. The current Chance display formats only the first card ID of a multi-card Dice outcome.
- **Legacy deck fallback:** Persistent rewards use the shared `PlayerDeck`; `InventoryDeckAdapter` remains as a fallback when no shared deck is supplied.

## Related Issue and Pull Requests

- [Issue #265 — Team 2 Sprint 3 Special Events, Conditional Rewards and Campfire](https://github.com/UQcsse3200/2026-studio-3/issues/265)
- [Issue #266 — Event System Refactor & Special Events](https://github.com/UQcsse3200/2026-studio-3/issues/266)
- [PR #318 — Event UI previews, Card Fusion selection, and Mine scene](https://github.com/UQcsse3200/2026-studio-3/pull/318)
- [Issue #148 — Chance Encounter Expansion & Final Player/Card Integration (Sprint 2)](https://github.com/UQcsse3200/2026-studio-3/issues/148)
- [PR #232 — Team 2 Sprint 2 integration into main](https://github.com/UQcsse3200/2026-studio-3/pull/232)
- [PR #215 — Direct player-health API integration](https://github.com/UQcsse3200/2026-studio-3/pull/215)
- [PR #216 — Shared player and run-state integration](https://github.com/UQcsse3200/2026-studio-3/pull/216)
- [PR #155 — Shared PlayerDeck and CardService integration](https://github.com/UQcsse3200/2026-studio-3/pull/155)
- [PR #77 — Card Library foundation](https://github.com/UQcsse3200/2026-studio-3/pull/77)

## AI Assistance Disclosure

AI tools, including Codex, were used for implementation support, code review, verification troubleshooting, and preparation of documentation for this system. AI-generated suggestions and outputs were reviewed against repository source, tests, and Git history before incorporation. Sprint 2 AI-use details were disclosed in the Sprint 2 Achievement Form, and full Sprint 3 AI-use details, including prompts, incorporated outputs, attribution, and verification, are recorded in the team’s Sprint 3 AI Declaration and Achievement Form.
