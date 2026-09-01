## Overview

The Non-Battle Encounter Framework provides a shared structure for integrating encounters with the map system. It defines the common data used to identify map nodes and room types, tracks node progression states, and provides a callback mechanism for encounters to report their completion.

The framework is designed to support Team 2's non-battle encounter systems, including **Chance Encounters (`EVENT`)** and **Shop Encounters (`SHOP`)**, while also providing a common map-side structure that can be used by other encounter types.

The main goal of this framework is to keep encounter-specific behaviour separate from map progression. An encounter determines its own outcome, while the map system remains responsible for updating node states and unlocking connected nodes.

---

## Encounter Lifecycle

The intended encounter lifecycle is:

```mermaid
flowchart TD
    A[Player selects a MapNode] --> B[Read nodeId and RoomType]
    B --> C[Launch the appropriate encounter]
    C --> D[Player completes the encounter]
    D --> E[Encounter reports nodeId and success]
    E --> F[EncounterCallback]
    F --> G[MapGraph updates node state]
    G --> H[Connected nodes become available]
```

At the integration boundary, the map provides the selected node's identifier and room type. Once an encounter finishes, the encounter reports its result through the shared callback interface.

This separates the two responsibilities:

- **Encounter systems** determine what happens inside an encounter.
- **MapGraph** determines how successful encounter completion affects map progression.

---

## Map and Encounter Integration

Each map node is represented by a `MapNode`.

A node contains:

- a unique `nodeId`;
- a `RoomType`;
- a current `NodeState`;
- a list of connected map nodes.

The framework currently defines the following room types:

```java
public enum RoomType {
    COMBAT,
    SHOP,
    EVENT,
    BOSS
}
```

For Team 2's non-battle encounters:

| Room Type | Encounter |
| --- | --- |
| `SHOP` | Shop Encounter |
| `EVENT` | Chance Encounter |

`COMBAT` and `BOSS` are available to other encounter systems and are not implemented by the Team 2 non-battle encounter framework.

The expected map-to-encounter information is therefore:

```text
MapNode
 ├── nodeId
 └── RoomType
       ↓
 Appropriate Encounter
```

The encounter does not need to directly manipulate the internal state of `MapGraph`. Instead, completion is reported through the shared callback mechanism.

---

## Encounter Completion

Encounter completion is represented by two values:

```text
nodeId
success
```

- `nodeId` identifies the map node whose encounter has finished.
- `success` indicates whether the encounter was completed successfully.

A successful encounter completion causes the corresponding map node to become `COMPLETED`.

The currently connected nodes are then made `AVAILABLE`, allowing map progression to continue.

The completion flow is:

```mermaid
sequenceDiagram
    participant E as Encounter
    participant C as EncounterCallback
    participant M as MapGraph
    participant N as MapNode

    E->>C: onEncounterComplete(nodeId, success)
    C->>M: completeNode(nodeId, success)

    alt success == true
        M->>N: setState(COMPLETED)
        M->>N: unlock connected nodes
    else success == false
        M-->>N: no successful progression update
    end
```

If an invalid or unknown `nodeId` is supplied, `MapGraph` safely returns without modifying the graph.

---

## Core Interfaces

### EncounterCallback

`EncounterCallback` defines the common completion contract between encounters and the map system.

```java
public interface EncounterCallback {
    void onEncounterComplete(String nodeId, boolean success);
}
```

### Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `nodeId` | `String` | Unique identifier of the map node whose encounter has finished |
| `success` | `boolean` | Whether the encounter completed successfully |

This interface prevents encounter implementations from needing direct knowledge of the internal map progression logic.

An encounter only needs to report:

```java
callback.onEncounterComplete(nodeId, success);
```

The callback receiver is responsible for deciding how that result affects the map.

---

## MapGraph

`MapGraph` stores the map nodes and implements `EncounterCallback`.

```java
public class MapGraph implements EncounterCallback
```

Its main responsibilities are:

- storing map nodes;
- retrieving nodes by ID;
- connecting nodes;
- handling encounter completion;
- updating node progression.

### Important Methods

#### `addNode(MapNode node)`

Adds a `MapNode` to the graph.

```java
public void addNode(MapNode node)
```

#### `getNode(String nodeId)`

Returns the node associated with the supplied node ID.

```java
public MapNode getNode(String nodeId)
```

#### `connectNodes(String firstId, String secondId)`

Creates a connection between two existing nodes.

```java
public void connectNodes(String firstId, String secondId)
```

The current implementation creates the connection in both directions.

#### `completeNode(String nodeId, boolean success)`

Processes the result of a completed encounter.

```java
public void completeNode(String nodeId, boolean success)
```

When `success` is `true`:

1. the completed node is changed to `COMPLETED`;
2. its connected nodes are changed to `AVAILABLE`.

#### `onEncounterComplete(String nodeId, boolean success)`

Implementation of the shared `EncounterCallback`.

```java
@Override
public void onEncounterComplete(String nodeId, boolean success) {
    completeNode(nodeId, success);
}
```

This provides the main integration point through which encounter systems report completion.

---

## MapNode

`MapNode` represents an individual location on the generated map.

Each node stores:

```text
MapNode
 ├── String nodeId
 ├── RoomType roomType
 ├── NodeState state
 └── List<MapNode> connections
```

A newly created node starts in the `LOCKED` state.

The node's ID and room type are fixed after construction, while its progression state may change as the player progresses through the map.

---

## Node States

The framework currently defines four node progression states:

```java
public enum NodeState {
    LOCKED,
    AVAILABLE,
    CURRENT,
    COMPLETED
}
```

| State | Meaning |
| --- | --- |
| `LOCKED` | The node cannot currently be selected |
| `AVAILABLE` | The node is available for the player to enter |
| `CURRENT` | The node represents the player's current position |
| `COMPLETED` | The encounter associated with this node has been successfully completed |

These states provide a shared representation of map progression for integration between the map and encounter systems.

---

## Responsibility Boundaries

The framework is intentionally limited to shared encounter and map integration responsibilities.

| Responsibility | Owner |
| --- | --- |
| Map structure and map progression | Map System |
| Node ID and room type | Map System / shared framework |
| Common encounter completion contract | Non-Battle Encounter Framework |
| Chance Encounter behaviour and outcomes | Chance Encounter System |
| Shop items, prices and purchase logic | Shop Encounter System |
| Encounter UI and player interaction | Encounter UI System |
| Card definitions and card data | Card Library System |
| Player deck modification | Deck System |
| Player statistics such as health and money | Player System |

For example, the framework does **not** determine which card a player receives from a Chance Encounter or which item can be purchased in a Shop.

Those systems determine the result and interact with the appropriate external system. The common framework is responsible only for the shared encounter lifecycle and map completion contract.

---

## Extending the Framework

New encounter implementations should use the existing shared integration contract rather than modifying map progression directly.

A new encounter should:

1. receive or retain the relevant map node ID;
2. implement its own encounter-specific behaviour;
3. determine whether the encounter has completed successfully;
4. report the result through `EncounterCallback`;
5. allow the map system to handle progression after completion.

Conceptually:

```text
New Encounter
     │
     │ encounter-specific behaviour
     ↓
Outcome determined
     │
     ↓
onEncounterComplete(nodeId, success)
     │
     ↓
MapGraph
     │
     ↓
Map progression
```

This structure keeps encounter implementations independent from the internal implementation of `MapGraph`.

---

## Design Rationale

The framework uses a callback-based integration model to reduce coupling between the map and encounter systems.

Without the callback, an encounter could directly modify map nodes:

```text
Encounter → MapGraph internals
```

This would make individual encounter implementations dependent on the internal map implementation.

Instead, the framework uses:

```text
Encounter
    ↓
EncounterCallback
    ↓
MapGraph
```

The encounter therefore only needs to understand the completion contract.

This makes it easier for different encounter systems, such as Shop and Chance Encounters, to share the same lifecycle without duplicating map progression logic.

---

## Testing

The framework should be tested around its shared map and encounter contract.

Important behaviours include:

- nodes can be added to and retrieved from `MapGraph`;
- valid nodes can be connected;
- newly created `MapNode` objects begin in the `LOCKED` state;
- successful encounter completion marks the relevant node as `COMPLETED`;
- successful completion makes connected nodes `AVAILABLE`;
- unsuccessful completion does not perform successful map progression;
- an unknown node ID does not cause the graph to crash;
- `onEncounterComplete` correctly delegates encounter results to the map completion logic.

Project-wide Gradle tests should also be run after integration changes to ensure that the shared framework does not break other systems.

---

## Related Systems

The Non-Battle Encounter Framework is intended to integrate with several systems across the project:

- **Map System** — supplies map nodes and handles progression.
- **Chance Encounter System** — implements random non-battle events and outcomes.
- **Shop Encounter System** — implements shop inventory and purchasing.
- **Encounter UI System** — presents encounters and player choices.
- **Player System** — provides player statistics required by encounter outcomes.
- **Card Library / Deck Systems** — provide card data and deck modification when encounters reward or remove cards.

The framework acts as the shared boundary between these systems rather than implementing their internal behaviour.