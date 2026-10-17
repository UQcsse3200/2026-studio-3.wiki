## Card Cool Down

Each card in the the player deck is now has a unique card ID attached to it via the `cardInstanceFactory`
```
  public void addCard(String cardId) {
    if (!canAddCard(cardId)) {
      throw new IllegalArgumentException("cardId must be registered");
    }
    cards.add(cardInstanceFactory.create(cardId));
  }

```
This allow the cards to have a "cool down" that disable the card when played for *x* amount of runs.

This disablement of card is done through the UI level; the status and tracking is stored in CardPlayService (specifically its internal CardCooldownTracker, backed by BattleDeck's discard pile). The UI never queries the tracker directly, it just checks whether a card's exact instance is currently in the discard pile, and renders that slot as dimmed and non-interactive if so.


New, instance-aware methods sit alongside them for code that actually needs to tell copies apart:

| Method | Purpose |
| --- | --- |
| `PlayerDeck.getCards()` | every owned card, as instances |
| `BattleDeck.getHandInstances()` / `getDiscardPileInstances()` / `getDrawPileInstances()` | per-pile snapshots, as instances |
| `BattleDeck.getAllInstances()` | every card in the battle deck, any pile |
| `BattleDeck.discardCardInstance(cardId)` | discards the first match **and returns which instance moved** |
| `BattleDeck.retrieveInstanceFromDiscard(instance)` | moves one *exact* instance back to hand, not "first match by ID" |
| `BattleDeck.setHandInstances(instances)` | replaces the hand with an exact set of instances (used by deck rearrange) |

All of these return/accept `com.csse3200.game.cards.runtime.CardInstance`.

## How the cooldown works

```mermaid
sequenceDiagram
    actor Player
    participant BC as BattleController
    participant CPS as CardPlayService
    participant CD as CardCooldown
    participant Tr as CardCooldownTracker
    participant Deck as BattleDeck
    participant UI as BattleScreen

    Note over Player,UI: Turn N: playing a card
    Player->>BC: play card (instanceId, target)
    BC->>CPS: playCard(request)
    CPS->>CPS: validate, spend energy, resolve effects
    CPS->>Deck: discardCardInstance(instanceId)
    CPS->>CD: roundsFor(card)
    CD-->>CPS: 1, 2 or 3 rounds
    CPS->>Tr: trackDiscard(instance, rounds)
    CPS-->>BC: CardPlayResult
    BC->>UI: "handChanged", card shown greyed out (disabled)

    Note over Player,UI: Enemy turn: cooldowns do not tick

    Note over Player,UI: Turn N+1: start of player round
    BC->>BC: enterPlayerStart(): refill energy, reset block, ...
    BC->>CPS: onPlayerRoundStart()
    CPS->>Tr: tickRoundAndRetrieve()
    loop each tracked card
        Tr->>Tr: roundsRemaining - 1
        opt roundsRemaining <= 0
            Tr->>Deck: retrieveInstanceFromDiscard(instance)
            Deck->>Deck: discard pile to hand
            Tr->>Tr: stop tracking it
        end
    end
    Tr-->>CPS: retrieved instances
    CPS-->>BC: retrieved instances
    opt any retrieved
        BC->>BC: narrate("A card cooled down and returned to your hand.")
        BC->>UI: "handChanged", card playable again
    end
```


```mermaid
graph LR
    A["Card played"] --> B["BattleDeck.discardCardInstance"]
    B --> C["Instance moves: hand → discard"]
    C --> D["CardCooldownTracker starts counting"]
    D --> E{"Round tick:<br/>roundsRemaining reaches 0?"}
    E -- no --> D
    E -- yes --> F["BattleDeck.retrieveInstanceFromDiscard"]
    F --> G["Instance moves: discard → hand"]
    G --> H["BattleScreen slot for that instance<br/>renders enabled again"]
```

## Deck rearrange interaction

The deck-rearrange popup (`DeckEditorComponent`) lets the player pick which 5 `CardInstance`s make
up their hand from their *entire* pool (draw pile + hand + discard pile combined). A card currently
on cooldown can be selected too, but since it can't physically be "in hand" while still cooling
down, `CardPlayService.rearrangeHand`:

- moves only the **not-currently-discarded** part of the selection into the real battle-deck hand
  (`BattleDeck.setHandInstances`), and
- leaves any selected-but-discarded instances exactly where they are, cooldown untouched.

The full selection (including the still-cooling-down picks) becomes the new `handRowOrder` in
`BattleScreen`, so a reserved cooldown card shows up dimmed in its slot and automatically
un-dims itself the moment `CardCooldownTracker` retrieves it. No special-casing needed, because
that's just the normal dimming check described above.
