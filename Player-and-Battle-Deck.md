## Overview

This page describes Team 5's deck-side card systems. These systems manage where cards are before and during combat. They do not define card data, apply card effects, calculate damage, or handle drag-and-drop card targeting.

Team 6 owns the static card definitions such as `CardConfig`, card IDs, costs, targets, and effects. Team 5's deck systems store and move card IDs, then other systems can look up full card data through Team 6's card library when needed.

---

## Player Deck

`PlayerDeck` stores the player's owned cards outside a single combat encounter.

### What it does

- Stores card IDs in deck order.
- Allows cards to be added to the player's deck.
- Allows cards to be removed by card ID or deck position.
- Supports checking whether a card exists in the deck.
- Supports counting duplicate copies of the same card.
- Provides an immutable snapshot of the current card IDs.
- Can create an independent copy of the deck.
- Keeps persistent player-owned cards separate from combat-only state.

### Starter deck

`PlayerDeckFactory` creates the starter player deck using Team 6's initial card IDs:

| Card ID | Purpose |
|---|---|
| `strike` | Basic attack |
| `defend` | Basic defence |
| `poison_dagger` | Attack plus poison |
| `expose` | Enemy vulnerable effect |
| `inner_focus` | Strength buff |
| `bandage` | Healing card |

The current starter deck contains multiple copies of `strike` and `defend`, plus one copy of each of the other initial cards.

### Important boundary

The Player Deck only stores card ownership and deck order. It does not shuffle cards, draw cards, discard cards, spend energy, resolve effects, or apply damage. Combat systems should copy the Player Deck into a Battle Deck when combat begins.

---

## Battle Deck

`BattleDeck` stores temporary card state for one combat encounter.

### What it does

- Creates combat deck state from a `PlayerDeck`.
- Maintains a draw pile.
- Maintains the player's current hand.
- Maintains a discard pile.
- Shuffles the draw pile.
- Draws one card from the draw pile into the hand.
- Draws multiple cards in order.
- Moves a played card from the hand into the discard pile.
- Discards a selected card from the hand.
- Discards the whole hand.
- Reshuffles the discard pile into the draw pile when the draw pile is empty.
- Provides immutable snapshots of the draw pile, hand, and discard pile.
- Provides size helpers for each pile.

### Combat flow

The intended flow is:

```mermaid
flowchart TD
    A[PlayerDeck: owned card IDs] --> B[Create BattleDeck at battle start]
    B --> C[Copy cards into draw pile]
    C --> D[Shuffle draw pile]
    D --> E[Draw cards]
    E --> F[Hand]
    F --> G{Card played?}
    G -- Yes --> H[Validate card, target and energy]
    H --> I[Resolve card effects]
    I --> J[Move played card to discard pile]
    G -- No, turn ends --> K[Discard hand]
    K --> L[Discard pile]
    J --> L
    L --> M{Draw pile empty?}
    M -- Yes --> N[Reshuffle discard pile into draw pile]
    N --> C
    M -- No --> E
```

`BattleDeck.playCard(cardId)` only moves the card from hand to discard pile. Card validation, target selection, energy spending, and effect resolution should happen before or around this call in the wider combat flow.

---

## Demo UI

A temporary card display UI exists for demonstration. It adds a `Cards` button under the top-right `Exit` button. Pressing it opens a full-screen card library overlay with six demo cards.

![Team 5 demo card library overlay](images/team5-card-library-demo.jpg)

This UI is only a visual prototype for showing card-hand/card-library behaviour. It currently uses demo card data and is not yet connected to the real `PlayerDeck`, `BattleDeck`, or Team 6 `CardService`.

The demo exists because Team 6's final card data and card assets have not been merged into `main` yet. For Sprint 1, this gives Team 5 a runnable interface preview without blocking on the full card pipeline. In the next stage, once the real cards are available through Team 6's card library, this UI should be updated to load real card data, display the real card art/values, and better match the final in-combat card presentation.

---

## Current Limitations

| Item | Current state |
|---|---|
| Real card data lookup | Decks store IDs only; full card data should be retrieved through Team 6's Card Library |
| Drag-and-drop | Out of scope for Team 5 deck logic; expected to integrate with Team 3 |
| Effect resolution | Handled by Team 5's Card Effect Resolution system, not by `PlayerDeck` or `BattleDeck` |
| Damage/status application | Out of scope for deck logic; resolved effects are handed to the relevant gameplay systems |
| UI integration | Demo overlay exists, but it is not yet wired to live battle deck state |

---

## Related Pages

- [Card Effect Resolution](Card-Effect-Resolution) - Team 5 effect resolver and resolved card effects
- [Card Library API](Card-Library-API) - Team 6 card lookup API
- [Initial Cards](Initial-Cards) - Team 6's initial Sprint 1 cards
