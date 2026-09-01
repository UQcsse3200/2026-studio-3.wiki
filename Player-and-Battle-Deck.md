## Overview

This page describes Team 5's deck-side card systems. These systems manage where cards are before and during combat. They do not define card data, apply card effects, calculate damage, or handle drag-and-drop card targeting.

Team 6 owns the static card definitions such as `CardConfig`, card IDs, costs, targets, and effects. Team 5's deck systems store and move card IDs, then other systems can look up full card data through Team 6's card library when needed.

---

## Cross-Team Integration

The latest test branch now has `CardPlayService` as the main bridge between the deck state and the wider combat flow.

```mermaid
flowchart LR
    T6[Team 6 Card Library<br/>CardConfig / EffectConfig / CardService]
    T5Deck[Team 5 Decks<br/>PlayerDeck / BattleDeck]
    T3[Team 3 Battle Flow and UI<br/>turn phase, selected card, selected target,<br/>result dispatch]
    T5Play[Team 5 CardPlayService<br/>validate play request]
    T7Energy[Team 7 EnergyComponent<br/>canAfford / spendEnergy]
    T5Effects[Team 5 CardEffectResolutionService<br/>resolve card effects]
    Result[CardPlayResult<br/>resolved effects + DeckSnapshot]
    T1[Team 1 Enemy System<br/>consume enemyEffects]
    T7Stats[Team 7 Combat Stats<br/>consume playerEffects]

    T6 --> T5Deck
    T5Deck --> T5Play
    T3 --> T5Play
    T6 --> T5Play
    T7Energy --> T5Play
    T5Play --> T5Effects
    T5Effects --> Result
    Result --> T3
    T3 --> T1
    T3 --> T7Stats
```

Team 3 is expected to provide the combat timing, selected card, and selected target. Team 5 validates that request, spends energy through Team 7, resolves the card effects, updates the battle deck, and returns a structured `CardPlayResult` to Team 3. Team 3 / battle flow is then responsible for distributing `enemyEffects()` to Team 1 and `playerEffects()` to Team 7.

The intended communication flow is:

1. Team 3 confirms a card play attempt and sends the card ID / target information to Team 5.
2. Team 5 reads the card config from Team 6's card library.
3. Team 5 calls Team 7's energy function, such as `spendEnergy(card.cost)`, to check whether the card can actually be played.
4. If the player does not have enough energy, Team 5 returns a failed `CardPlayResult` to Team 3. No card effects are resolved, no effects are applied, and the card remains in hand.
5. If the player has enough energy, Team 5 resolves the card effects and packages them into a successful `CardPlayResult`.
6. Team 5 returns the `CardPlayResult` to Team 3 / battle flow.
7. Team 3 / battle flow then passes `enemyEffects()` to Team 1 and `playerEffects()` to Team 7.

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

### Card play service

`CardPlayService` is the higher-level entry point for playing a card from the current hand. It coordinates:

- Team 6 card lookup and card validation.
- Team 5 `BattleDeck` hand/discard state.
- Team 7 energy checks and energy spending.
- Team 5 card effect resolution.
- Immutable post-play `DeckSnapshot` data for Team 3/UI.

The expected request object is `CardPlayRequest`, which contains the played card ID and a `CardPlayTarget` such as `SELF`, `SINGLE_ENEMY`, or `ALL_ENEMIES`. A successful play returns `CardPlayResult.success(...)` with resolved effects and updated draw/hand/discard snapshots. A failed play returns a `CardPlayFailureReason` and does not spend energy or move the card.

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
| Damage/status application | Out of scope for deck logic; resolved effects are returned to Team 3, then Team 3 distributes them to the relevant gameplay systems |
| UI integration | Demo overlay exists, but it is not yet wired to live battle deck state |
| Full combat integration | `CardPlayService` exists on the test branch, but still needs to be wired into Team 3's real battle UI/input flow |

---

## Related Pages

- [Card Effect Resolution](Card-Effect-Resolution) - Team 5 effect resolver and resolved card effects
- [Card Library API](Card-Library-API) - Team 6 card lookup API
- [Initial Cards](Initial-Cards) - Team 6's initial Sprint 1 cards
