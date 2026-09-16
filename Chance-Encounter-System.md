# Chance Encounter System

## Overview

The Chance Encounter System handles non-combat EVENT rooms. Each encounter presents several choices and resolves the selected choice into a health, currency, card, combined, or no-effect outcome.

Encounters are loaded from validated JSON configuration and selected using configured weights. The runtime integrates with persistent player state, the shared Card Library, and the shared `PlayerDeck`. Stable encounter and choice IDs allow display text to change without breaking configuration, resolution logic, or tests.

## Main Architecture and Components

| Component | Responsibility |
| --- | --- |
| `ChanceEncounterConfigLoader` | Loads JSON configuration and creates encounter domain objects. |
| `ChanceEncounterConfigValidator` | Validates encounter IDs, choices, outcomes, weights, and optional card rewards. |
| `ChanceEncounterFactory` | Provides the configured encounter pool. |
| `ChanceEncounterSelector` | Selects an encounter according to its configured weight. |
| `ChanceEncounter`, `ChanceChoice`, `ChanceOutcome` | Immutable domain model for encounters and outcomes. |
| `EncounterGameArea` | Creates the production adapters, selects an encounter, and launches its display. |
| `EncounterFlowController` | Coordinates Chance and Shop encounters and filters completion callbacks. |
| `ChanceEncounterSession` | Controls choice resolution, retry, cancellation, and completion. |
| `ChanceOutcomeApplier` | Applies health, currency, and card outcomes transactionally. |
| `ChanceEncounterDisplay` | Displays choices, results, and the Continue action. |
| `ComponentPlayerStateAdapter` | Connects outcomes to the player’s health and inventory components. |
| `CardServiceCatalogAdapter` | Validates card IDs through the shared `CardService`. |
| `PlayerDeckAdapter` | Adds rewards to the shared `PlayerDeck` and supports exact rollback. |
| `RunState`, `PlayerRunState` | Preserve player state and deck contents across game areas. |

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
    class ChanceEncounterDisplay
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
    EncounterGameArea --> ChanceEncounterDisplay
    EncounterGameArea --> EncounterFlowController
    EncounterGameArea --> PlayerRunState : shared state
    EncounterGameArea --> PlayerDeck : shared deck

    ChanceEncounterFactory --> ChanceEncounterConfigLoader
    ChanceEncounterConfigLoader --> ChanceEncounterConfigValidator
    ChanceEncounterConfigLoader --> CardCatalogGateway : semantic validation
    ChanceEncounterSelector --> ChanceEncounter

    ChanceEncounter "1" o-- "*" ChanceChoice
    ChanceChoice --> ChanceOutcome

    ChanceEncounterDisplay --> ChanceEncounterSession
    EncounterFlowController --> ChanceEncounterSession : creates
    EncounterFlowController --> ChanceOutcomeApplier
    ChanceEncounterSession --> ChanceEncounter
    ChanceEncounterSession --> ChanceOutcomeApplier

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
  "weight": 2,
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

`loadEncountersWithCatalog(CardCatalogGateway)` also verifies that every configured card reward exists. Production loading uses this catalog-aware path.

## Weighted Selection

`ChanceEncounterSelector` selects encounters in proportion to their configured positive weights.

It calculates the total pool weight, draws a value from that range using an injected `Random`, and finds the corresponding cumulative-weight interval. Injecting the random source allows deterministic boundary and seeded tests.

The current pool has a total weight of 17.

## Current Encounter Pool

| Encounter ID | Weight | Choice IDs and outcomes |
| --- | ---: | --- |
| `mysterious-shrine` | 3 | `make-offering`: −10 health and +25 gold; `leave`: no effect |
| `healing-spring` | 2 | `drink`: +15 health; `leave`: no effect |
| `forgotten-cache` | 3 | `take-coins`: +15 gold; `leave`: no effect |
| `wandering-healer` | 2 | `purchase-remedy`: +20 health and −10 gold; `accept-bandage`: add `bandage`; `decline`: no effect |
| `flooded-crossing` | 3 | `hire-ferryman`: −8 gold; `ford-river`: −8 health; `wait`: no effect |
| `abandoned-mine` | 2 | `search-tunnels`: −12 health and +30 gold; `leave`: no effect |
| `roadside-riddle` | 2 | `answer-riddle`: +12 gold; `walk-on`: no effect |

## Runtime Flow

`EncounterGameArea` loads the catalog-validated pool, selects one weighted encounter, and asks `EncounterFlowController` to start a session. The display submits the selected choice to that session.

A successful result locks the choice buttons and reveals Continue. The map completion callback is sent only after Continue is selected.

```mermaid
sequenceDiagram
    actor Player
    participant Area as EncounterGameArea
    participant Factory as ChanceEncounterFactory
    participant Catalog as CardCatalogGateway
    participant Selector as ChanceEncounterSelector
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
    Area->>Selector: selectEncounter()
    Selector-->>Area: weighted encounter
    Area->>Flow: startChance(nodeId, encounter)
    Flow-->>Area: session
    Area->>UI: display session

    Player->>UI: select choice
    UI->>Session: resolveChoice(choiceId)
    Session->>Applier: apply(outcome)

    opt Card reward
        Applier->>Catalog: validate card ID
        Applier->>Deck: addCard(cardId)
        Note over Deck: Addition remains pending
    end

    opt Currency change
        Applier->>State: setCurrency(target)
    end

    opt Health change
        Applier->>State: applyDirectHealthChange(delta)
        Note over State: Final irreversible gameplay mutation
    end

    alt Outcome applied
        opt Pending card reward
            Applier->>Deck: commitCardAddition()
        end
        Applier-->>Session: APPLIED
        Session-->>UI: successful resolution
        Player->>UI: Continue
        UI->>Session: complete()
        Session->>Flow: completion
        Flow->>Callback: onEncounterComplete(nodeId, true)
    else Health unchanged after failure
        Applier->>State: restore currency if required
        Applier->>Deck: roll back exact card if required
        Applier-->>Session: failure with state restored
    else Health changed before failure
        Note over Applier,State: Avoid unsafe rollback after a possible health or death event
        Applier-->>Session: ROLLBACK_FAILED
    end
```

## Outcome Application and Transaction Safety

`ChanceOutcomeApplier` snapshots the original health and currency before applying an outcome. It validates:

- exact currency arithmetic;
- sufficient currency for a cost;
- target health clamped between zero and maximum health;
- the configured card ID;
- whether the deck can accept the card.

The mutation order is:

1. Add a card reward as a pending deck transaction.
2. Apply and verify the currency change.
3. Apply direct health as the final irreversible gameplay mutation.
4. Commit the pending card transaction metadata after successful health application.

The final commit only clears rollback metadata; it does not perform another gameplay mutation.

Direct health uses `PlayerStateGateway.applyDirectHealthChange`. Its production implementation delegates to `CombatStatsComponent`, bypassing armor and block for direct damage while preserving health clamping and normal death-event behavior.

### Failure handling

| Failure | Result |
| --- | --- |
| Validation fails before mutation | Return the relevant failure without changing player state. |
| Card addition fails | Stop before currency or health changes. |
| Currency update fails | Restore the currency snapshot and roll back the exact pending card. |
| Health rejects or throws while health remains unchanged | Restore currency and roll back the exact pending card. |
| Health changed before an exception or verification failure | Treat the health operation as potentially irreversible, retain the preceding state changes, and return `ROLLBACK_FAILED`. |
| A rollback cannot restore the original state | Return `ROLLBACK_FAILED` rather than reporting a complete rollback. |

A fully rolled-back failure leaves the session unresolved and can be retried without accumulating the rewarded card. A partial failure reported as `ROLLBACK_FAILED` must not be assumed to be automatically safe to retry.

## Player, Card, and Deck Integration

### Persistent player state

`RunState` owns the shared `PlayerRunState` and `PlayerDeck`. `EncounterGameArea` restores the shared player state when the area is created and captures resulting health and currency when the area is disposed.

This allows Chance outcomes to persist across later rooms.

### Card catalog

`CardServiceCatalogAdapter` implements `CardCatalogGateway` using `CardService.getCard`. Production wiring supplies the shared Team 6 `CardLibrary`, which implements `CardService`.

This allows configuration loading and outcome application to reject unknown card reward IDs.

### Shared deck

When a shared `PlayerDeck` is supplied, `EncounterGameArea` wraps it with `PlayerDeckAdapter`. Successful card rewards are added to that deck and persist through `RunState`.

A fallback `InventoryDeckAdapter` remains available for construction paths without a shared deck.

### Duplicate cards and exact rollback

Duplicate card IDs are permitted by the current deck model.

`PlayerDeckAdapter` records the instance ID and insertion index of the newly added `CardInstance`. Rollback removes only that exact instance, leaving pre-existing cards with the same card ID unchanged.

Card rewards produce visible display text. For example, the configured `bandage` reward is shown as:

> You receive the Bandage card.

## Encounter Lifecycle and Completion

`EncounterFlowController` permits one active Chance or Shop encounter at a time.

For Chance encounters:

- invalid choices do not resolve the session;
- failed outcomes do not become successful resolutions;
- fully rolled-back failures may be retried;
- a successful choice can be resolved only once;
- the display disables further choices after success;
- Continue completes the encounter and forwards the integer node ID;
- the completion callback is sent once;
- the controller clears its active encounter before forwarding completion;
- cancellation before completion reports an unsuccessful completion once.

The current Chance display does not expose a dedicated cancel button, although cancellation is supported by the session API.

## Testing

Sprint 2 tests cover:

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

The focused Chance, deck, Shop, encounter-flow, and shared-state regression suite recorded **135/135 passing tests** before and after Team 2 integration. Verification used fresh JDK 21 compilation and standalone JUnit execution.

Gradle did not reach task execution in the Codex sandbox because of the known sandbox loopback initialization error. The environment limitation was recorded separately and was not represented as a successful Gradle run.

## Current Limitations and Deferred Work

- **Card Upgrade:** Chance-triggered card upgrading was deferred while the cross-team interaction boundary was still being finalised. Core card rewards do not depend on that deferred integration.
- **Partial health failure:** If health changed before an exception was observed, earlier card and currency changes are retained because reversing them could conflict with an irreversible health or death event.
- **Retry after partial failure:** Duplicate-safe retry is guaranteed for fully rolled-back failures, not for `ROLLBACK_FAILED` partial outcomes.
- **Catalog-less loading:** The loader overload without a card catalog cannot reject unknown but syntactically valid card IDs. Production uses catalog-aware loading.
- **Cancellation UI:** Cancellation exists in the session API but is not exposed as a dedicated Chance display control.
- **Card display names:** Reward text is derived from the stable card ID rather than richer Card Library display metadata.
- **Legacy deck fallback:** Persistent rewards use the shared `PlayerDeck`; `InventoryDeckAdapter` remains as a fallback when no shared deck is supplied.

## Related Issue and Pull Requests

- [Issue #148 — Chance Encounter Expansion & Final Player/Card Integration](https://github.com/UQcsse3200/2026-studio-3/issues/148)
- [PR #232 — Team 2 Sprint 2 integration into main](https://github.com/UQcsse3200/2026-studio-3/pull/232)
- [PR #215 — Direct player-health API integration](https://github.com/UQcsse3200/2026-studio-3/pull/215)
- [PR #216 — Shared player and run-state integration](https://github.com/UQcsse3200/2026-studio-3/pull/216)
- [PR #155 — Shared PlayerDeck and CardService integration](https://github.com/UQcsse3200/2026-studio-3/pull/155)
- [PR #77 — Card Library foundation](https://github.com/UQcsse3200/2026-studio-3/pull/77)

## AI Assistance Disclosure

AI tools, including Codex, assisted with implementation support, code review, verification troubleshooting, and preparation of the Sprint 2 documentation. Outputs were checked against repository source, tests, and Git history. Full AI-use details, prompts, incorporated outputs, and verification are disclosed in the Sprint 2 Achievement Form.