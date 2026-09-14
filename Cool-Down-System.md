# Card identity (`CardInstance`) and the cooldown system

This documents two related changes on `task/maria/cardMechanics`:

1. Giving every physical card a unique identity (`CardInstance`), instead of tracking cards by
   their bare card ID string.
2. The per-card cooldown system built on top of that identity, and how it interacts with the
   deck-rearrange popup.

## The problem

Before this change, `PlayerDeck` and `BattleDeck` stored cards as plain `List<String>` of card
IDs (e.g. `"strike"`). That's enough to answer "how many strikes do I have", but not "which
specific strike is this". Two copies of the same card look completely interchangeable.

That became a real bug once cards could be individually disabled (played, on cooldown, etc.):
whichever code needed to know *which* copy of a duplicated card was disabled had to guess, by
replaying `List.remove(Object)`'s first-match semantics in parallel data structures. That guess
broke in exactly the case you'd expect: duplicate cards (the starter deck has three "strike"s and
three "defend"s), where disabling one copy would sometimes visually disable a different copy of
the same card instead.

## The fix: `CardInstance`

```java
public record CardInstance(String cardId, UUID instanceId) {
  public static CardInstance of(String cardId) {
    return new CardInstance(cardId, UUID.randomUUID());
  }
}
```

A `CardInstance` is generated **once**, the moment a card is added to a `PlayerDeck`. From then
on, that same instance (same `cardId` + `instanceId` pair) is carried through every pile it moves
through (draw pile, hand, discard pile) for the rest of that card's life in a battle. Two
"strike" cards share a `cardId` but never share an `instanceId`, so any code that holds a
`CardInstance` can always tell them apart, with no guessing.

```mermaid
graph TD
    subgraph PlayerDeck [PlayerDeck: owned outside battle]
        PD["List&lt;CardInstance&gt;<br/>e.g. 3x strike, 3x defend, ..."]
    end

    PD -->|"new BattleDeck(playerDeck)<br/>copies every CardInstance"| BD

    subgraph BattleDeck [BattleDeck: one battle's runtime state]
        DrawPile["Draw pile<br/>List&lt;CardInstance&gt;"]
        Hand["Hand<br/>List&lt;CardInstance&gt;"]
        Discard["Discard pile<br/>List&lt;CardInstance&gt;"]

        DrawPile -->|drawOne / drawCards| Hand
        Hand -->|discardCardInstance / playCard| Discard
        Discard -->|retrieveInstanceFromDiscard| Hand
        Discard -->|reshuffleDiscardIntoDrawPile| DrawPile
    end

    BD["BattleDeck"] -.-> DrawPile
    BD -.-> Hand
    BD -.-> Discard
```

### Keeping old code working

Every existing `String`-based method on `PlayerDeck` / `BattleDeck` (`addCard`, `removeCard`,
`getHand()`, `playCard(String)`, ...) still exists and behaves exactly as before: internally it
just operates on the first `CardInstance` matching that card ID, same as `List.remove(Object)`
always did. All pre-existing tests pass unmodified.

New, instance-aware methods sit alongside them for code that actually needs to tell copies apart:

| Method | Purpose |
| --- | --- |
| `PlayerDeck.getCards()` | every owned card, as instances |
| `BattleDeck.getHandInstances()` / `getDiscardPileInstances()` / `getDrawPileInstances()` | per-pile snapshots, as instances |
| `BattleDeck.getAllInstances()` | every card in the battle deck, any pile |
| `BattleDeck.discardCardInstance(cardId)` | discards the first match **and returns which instance moved** |
| `BattleDeck.retrieveInstanceFromDiscard(instance)` | moves one *exact* instance back to hand, not "first match by ID" |
| `BattleDeck.setHandInstances(instances)` | replaces the hand with an exact set of instances (used by deck rearrange) |

## How the cooldown works

When a card is played, it doesn't just sit disabled in the discard pile forever. After a number
of player rounds (1 to 3, derived from the card's total effect value via `CardCooldown.roundsFor`),
it automatically returns to hand. That countdown is tracked per `CardInstance`, via
`CardCooldownTracker` (owned by `CardPlayService`).

```mermaid
sequenceDiagram
    participant Player
    participant CardPlayService
    participant BattleDeck
    participant CardCooldownTracker

    Player->>CardPlayService: playCard("strike")
    CardPlayService->>BattleDeck: discardCardInstance("strike")
    BattleDeck-->>CardPlayService: the exact CardInstance that moved
    CardPlayService->>CardCooldownTracker: trackDiscard(instance, rounds)
    Note over CardCooldownTracker: entries: [instance → roundsRemaining]

    loop Every player round start
        CardPlayService->>CardCooldownTracker: tickRoundAndRetrieve()
        CardCooldownTracker->>CardCooldownTracker: roundsRemaining-- for every entry
        alt roundsRemaining <= 0
            CardCooldownTracker->>BattleDeck: retrieveInstanceFromDiscard(instance)
            BattleDeck-->>CardCooldownTracker: moved back to hand
            CardCooldownTracker-->>CardPlayService: cardId retrieved
        end
    end
```

Because tracking is keyed by the exact `CardInstance`, not the card ID, playing one "strike" only
starts a cooldown for *that* strike. A second "strike" still in hand, or a different "strike"
already on cooldown from an earlier play, is completely unaffected. `CardPlayService.isOnCooldown(instance)`
lets the UI ask "is this exact card currently cooling down" without touching the tracker's
internals.

### On-screen dimming

`BattleScreen` keeps a fixed row of slots (`handRowOrder`, one `CardInstance` per slot, captured
when the hand is dealt). Each frame it just checks: *is this slot's instance currently in the
discard pile?* If so, render it shaded and non-interactive; if not, render it normal. No slot
ever needs to guess which duplicate to dim, because it's holding the literal instance, not a name.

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
