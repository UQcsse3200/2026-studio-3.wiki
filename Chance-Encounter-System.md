## Overview

The Chance Encounter System handles random non-battle events that present the player with a set of choices and apply an outcome based on the selected option.

The system provides the core logic for defining Chance encounters, resolving player choices, applying health and currency changes, and reporting successful encounter completion through Team 2's shared non-battle encounter framework.

Sprint 1 Chance encounters support:

- health changes
- currency changes
- combined health and currency changes
- no-effect outcomes

## Main Classes

- `ChanceOutcome`: Stores the signed health and currency changes produced by a Chance choice.
- `ChanceChoice`: Stores a stable choice ID, player-facing description, and associated `ChanceOutcome`.
- `ChanceEncounter`: Stores the encounter ID, description, and ordered list of available choices, and resolves choices by ID.
- `ChanceEncounterFactory`: Creates the initial Sprint 1 Chance encounters.
- `ChanceResolution`: Represents the result of applying a Chance outcome, including success or failure status and player-state information.
- `ChanceOutcomeApplier`: Validates and applies health and currency changes to the player, with rollback if an update fails.
- `ChanceEncounterSession`: Manages the lifecycle of one Chance encounter, including choice resolution, cancellation, and completion.
- `ChanceEncounterDisplay`: Displays the encounter and available choices, shows the result of a selected choice, and provides the Continue action.

## Chance Encounter Data

Sprint 1 Chance encounter definitions are currently created in:

`source/core/src/main/com/csse3200/game/chance/ChanceEncounterFactory.java`

The current encounters are:

### Mysterious Shrine

**ID:** `mysterious-shrine`

> An ancient shrine hums with an unsettling energy.

Choices:

- `make-offering` — lose 10 health and gain 25 currency
- `leave` — no effect

### Healing Spring

**ID:** `healing-spring`

> A clear spring glows softly beside the path.

Choices:

- `drink` — gain 15 health
- `leave` — no effect

### Forgotten Cache

**ID:** `forgotten-cache`

> You discover an abandoned cache hidden beneath loose stones.

Choices:

- `take-coins` — gain 15 currency
- `leave` — no effect

For Sprint 1, Chance encounter data is defined in Java rather than an external JSON/config file.

The current Forest demo uses the `mysterious-shrine` encounter.

## Chance Encounter Flow

The basic Chance encounter flow is:

```mermaid
flowchart TD
    A[Chance Encounter Starts] --> B[Display Encounter Description and Choices]
    B --> C[Player Selects a Choice]
    C --> D[Resolve Choice by ID]
    D --> E[Validate Outcome]
    E --> F[Apply Health and Currency Changes]
    F --> G{Application Successful?}
    G -->|Yes| H[Store Successful Resolution]
    H --> I[Disable Choices and Show Result]
    I --> J[Player Presses Continue]
    J --> K[EncounterCallback Reports Success]
    G -->|No| L[Attempt Rollback]
    L --> M[Return Failure Result]
```

The main runtime flow is:

1. `EncounterFlowController` starts a Chance encounter for a map node.
2. A `ChanceEncounterSession` is created for that encounter.
3. `ChanceEncounterDisplay` displays the encounter description and available choices.
4. The player selects a choice.
5. `ChanceEncounter` resolves the choice ID to a `ChanceOutcome`.
6. `ChanceOutcomeApplier` validates and applies the outcome.
7. If the outcome is successfully applied, the UI disables further choices and displays the result.
8. The player presses Continue.
9. `ChanceEncounterSession.complete()` reports successful completion through `EncounterCallback`.
10. The map system handles progression after receiving the completion callback.

## Outcome Application

Chance outcomes use signed health and currency changes.

Examples include:

- positive health delta → restore health
- negative health delta → lose health
- positive currency delta → gain currency
- negative currency delta → spend currency
- both deltas equal to zero → no effect

`ChanceOutcomeApplier` applies health first, followed by currency.

The system also validates the requested outcome before completing the encounter.

Current validation includes:

- rejecting unknown or invalid choices
- rejecting a `null` outcome
- preventing currency from becoming negative
- detecting positive integer overflow
- clamping health below zero to zero
- checking that player-state updates were actually applied

Maximum-health behaviour is controlled by the underlying player component rather than by the Chance system itself.

## Transaction Safety

Chance outcomes may modify more than one part of the player's state.

To reduce the risk of partially applied outcomes, the system records the original health and currency values before applying changes.

If an update fails:

1. the system attempts to restore the original health value;
2. the system attempts to restore the original currency value;
3. the result records whether rollback succeeded.

Possible failure results include:

- invalid choice
- invalid outcome
- insufficient currency
- arithmetic overflow
- player update failure
- rollback failure

A successful rollback prevents a failed Chance outcome from leaving the player in a partially modified state.

A known Sprint 1 limitation is that an unrecoverable rollback failure does not currently invalidate the encounter session. Additional terminal-session handling is planned as integration hardening.

## Encounter Integration

Chance encounters use Team 2's shared non-battle encounter framework.

The main integration path is:

```text
Map / EncounterFlowController
        ↓
ChanceEncounterSession
        ↓
ChanceEncounter
        ↓
ChanceOutcomeApplier
        ↓
PlayerStateGateway
        ↓
Player Components
```

After a successful resolution and Continue action, the session reports completion using:

```java
callback.onEncounterComplete(nodeId, true);
```

The map system is responsible for applying the resulting map progression.

Chance also supports session cancellation through:

```java
callback.onEncounterComplete(nodeId, false);
```

However, the current Sprint 1 Chance UI does not expose a dedicated cancel/leave control.

For the shared map lifecycle and callback architecture, see:

[Non-Battle Encounter Framework](Non-Battle-Encounter-Framework)

## Player State Integration

Chance encounters currently use `PlayerStateGateway` as an abstraction over player health and currency.

`ComponentPlayerStateAdapter` maps this interface to the existing player components:

- health → `CombatStatsComponent`
- currency → `InventoryComponent`

This keeps Chance-specific logic independent from the concrete player component implementation.

Chance encounters do not directly modify cards or decks.

## Sprint 1 Integration Notes

The current Sprint 1 implementation includes several temporary integration boundaries:

- Chance encounter definitions are created in Java instead of external configuration.
- The Forest demo currently selects only the first Chance encounter.
- String map node IDs are currently used, including `forest-chance`.
- Player state is accessed through `PlayerStateGateway` and `ComponentPlayerStateAdapter`.
- Active encounter identity currently relies on map node ID and encounter type rather than a separate session ID.
- Chance has no direct dependency on Team 5's deck system or Team 6's card library.

These boundaries allow the Chance system to function independently while later cross-team APIs are finalised.

## Testing

Unit tests currently cover:

- positive and negative health outcomes
- positive and negative currency outcomes
- combined health and currency outcomes
- no-effect outcomes
- Chance choice IDs and descriptions
- valid, unknown, and null choice resolution
- deterministic initial encounter definitions
- read-only encounter choice lists
- Chance result text
- insufficient currency
- health clamping
- arithmetic overflow
- player update failure
- successful rollback after failed updates
- distinct rollback-failure results
- successful Chance session resolution
- invalid choices leaving the session open
- successful resolution required before completion
- one completion callback per successful session
- Chance cancellation
- one-active-encounter enforcement
- different-node stale and duplicate callback protection
- PlayerState adapter health and currency updates

Relevant test classes include:

- `ChanceOutcomeTest`
- `ChanceChoiceTest`
- `ChanceEncounterTest`
- `ChanceEncounterFactoryTest`
- `ChanceEncounterDisplayTest`
- `ChanceOutcomeApplierTest`
- `ChanceEncounterSessionTest`
- `EncounterFlowControllerTest`
- `ComponentPlayerStateAdapterTest`

Current known test gaps include:

- retry behaviour after `ROLLBACK_FAILED`
- stale callbacks from an older session using the same map node ID
- interactive Chance cancel/leave behaviour
- full Scene2D click/fade/callback lifecycle testing
- Forest demo execution of `healing-spring` and `forgotten-cache`

## Known Limitations / Future Work

Current Sprint 1 limitations include:

- only `mysterious-shrine` is exercised by the current Forest demo;
- Chance definitions are not externally configurable;
- the UI has no dedicated cancel/leave control;
- an unrecoverable rollback failure does not yet invalidate the session;
- stale callback detection does not distinguish two different sessions using the same node ID;
- current map integration assumes String node IDs;
- repeated Chance UI entry/entity lifecycle has not yet been fully validated.

These items are intended for future integration and robustness work rather than changing the core Sprint 1 Chance behaviour.

## Related Pull Requests

- [PR #45 — Chance core](https://github.com/UQcsse3200/2026-studio-3/pull/45)
- [PR #50 — Chance and Shop UI](https://github.com/UQcsse3200/2026-studio-3/pull/50)
- [PR #69 — Encounter integration](https://github.com/UQcsse3200/2026-studio-3/pull/69)
- [PR #33 — Related non-battle encounter framework](https://github.com/UQcsse3200/2026-studio-3/pull/33)

---

*AI assistance disclosure: ChatGPT and Codex were used to assist with implementation review, documentation drafting, and formatting. Technical details were manually verified against the current repository implementation and related pull requests. Full prompts and verification details are recorded in the Sprint 1 Achievement Form.*
