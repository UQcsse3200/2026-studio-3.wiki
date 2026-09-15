# Card Upgrade System

Team 7 · Issue #159

## Overview

Card upgrades attach to an individual **copy** of a card, not to a card type. A deck holding three Strikes can have one of them upgraded while the other two stay at base values.

The feature splits into three layers, and only two of them exist:

| Layer | What it does | Owner | State |
|---|---|---|---|
| Representation | How an upgraded card is described and resolved — `CardConfig.upgrade`, `CardInstance.upgradeLevel`, `CardResolver`, `ResolvedCard` | Team 6 | On main (PR #186) |
| Interaction | Letting the player choose which copies to upgrade — this page | Team 7 / Jay | Built |
| Persistence | Recording the choice on the deck and applying it in combat | Unassigned | **Not built** — see Limitations |

This page covers the interaction layer. It never mutates the deck; it produces a selection and hands it to an interface.

---

## Class Diagram

```mermaid
classDiagram
    class CardUpgradeSelection {
        -List~String~ deck
        -CardService cardService
        -int maxSelections
        -List~UpgradeOption~ options
        -LinkedHashSet~Integer~ selected
        -Set~Integer~ selectableIndices
        +getCardUpgradeOption() List~UpgradeOption~
        +isSelected(int) boolean
        +canSelect(int) boolean
        +toggle(int) boolean
        +canConfirm() boolean
        +remainingSelectable() int
        +getSelectedDeckIndices() List~Integer~
        +reset() void
    }

    class UpgradeOption {
        <<record>>
        +int deckIndex
        +ResolvedCard current
        +ResolvedCard preview
    }

    class CardUpgradeDisplay {
        -CardUpgradeSelection selection
        -CardUpgradeCommitter committer
        -Map~Integer, Table~ tilesByDeckIndex
        -TextButton confirmButton
        -createTile(UpgradeOption) Table
        -refresh() void
    }

    class CardUpgradeCommitter {
        <<interface>>
        +commitUpgrades(List~Integer~) void
    }

    class LoggingCardUpgradeCommitter {
        +commitUpgrades(List~Integer~) void
    }

    class UIComponent
    class CardResolver
    class ResolvedCard
    class CardInstance
    class CardService

    CardUpgradeDisplay --|> UIComponent
    LoggingCardUpgradeCommitter ..|> CardUpgradeCommitter
    CardUpgradeSelection *-- UpgradeOption
    CardUpgradeDisplay --> CardUpgradeSelection
    CardUpgradeDisplay --> CardUpgradeCommitter
    CardUpgradeSelection --> CardResolver
    CardUpgradeDisplay --|> UIComponent
    LoggingCardUpgradeCommitter ..|> CardUpgradeCommitter
    CardUpgradeSelection *-- UpgradeOption
    CardUpgradeDisplay --> CardUpgradeSelection
    CardUpgradeDisplay --> CardUpgradeCommitter
    CardUpgradeSelection --> CardResolver
    CardUpgradeSelection --> CardService
    CardResolver --> ResolvedCard
    CardResolver --> CardInstance
    UpgradeOption --> ResolvedCard
```

The important relationship is that `CardUpgradeDisplay` depends on `CardUpgradeCommitter`, not on any deck class. The UI has no path to the deck at all.

---

## Quick Start

### Real game (from `EndBattleScreen`)

```java
CardService cardLibrary = new CardLibrary(CardConfigLoader.loadCards());
RunState runState = game.getRunState();

CardUpgradeSelection upgradeSelection = new CardUpgradeSelection(
    runState.getOrCreatePlayerDeck(cardLibrary).getCardIds(), cardLibrary, 2);

if (!upgradeSelection.getCardUpgradeOption().isEmpty()) {
  ui.addComponent(
      new CardUpgradeDisplay(upgradeSelection, new LoggingCardUpgradeCommitter()));
}
```

Build the card library locally — `ServiceLocator.getCardLibrary()` returns `null` on this screen because `BattleScreen.dispose()` calls `ServiceLocator.clear()`. The deck comes from `RunState`, not from the service locator.

### Tests / isolated usage — no libGDX needed

```java
CardService cards = new CardLibrary(CardConfigLoader.loadCards());
CardUpgradeSelection selection = new CardUpgradeSelection(
    List.of("strike", "strike", "strike", "defend"), cards, 2);

selection.toggle(0);
selection.toggle(2);
selection.getSelectedDeckIndices();   // [2, 0]
```

---

## Core API

### `CardUpgradeSelection`

Holds all selection rules. Plain Java, no libGDX dependency.

| Method | Description |
|---|---|
| `List<UpgradeOption> getCardUpgradeOption()` | Immutable snapshot, one entry per upgradable copy in the deck. Built once in the constructor |
| `boolean isSelected(int deckIndex)` | Whether this copy is currently chosen |
| `boolean canSelect(int deckIndex)` | Whether the tile is clickable — eligible **and** (already selected **or** room remaining) |
| `boolean toggle(int deckIndex)` | Flips the selection. Returns the state *after* the call. Throws `IllegalArgumentException` if the index is not an upgradable option |
| `boolean canConfirm()` | At least one copy selected |
| `int remainingSelectable()` | `maxSelections - selected.size()` |
| `List<Integer> getSelectedDeckIndices()` | Immutable, sorted **descending** |
| `void reset()` | Clears the selection |

Constructor: `CardUpgradeSelection(List<String> deck, CardService cardService, int maxSelections)`. Throws `IllegalArgumentException` on a null deck, null card service, or a cap below 1.

### `UpgradeOption`

```java
record UpgradeOption(int deckIndex, ResolvedCard current, ResolvedCard preview)
```

`current` and `preview` are the same card resolved at base and upgraded level, which is what lets the UI show "Deal 6 damage." → "Deal 12 damage." without knowing anything about card data.

### `CardUpgradeCommitter`

```java
void commitUpgrades(List<Integer> deckIndices)
```

The seam between choosing and applying. `LoggingCardUpgradeCommitter` is the current implementation — it logs and does nothing else.

---

## Eligibility

A card is upgradable when `config.upgrade != null`. That single predicate decides both what the UI displays and what may be selected — there is no separate "can display" and "can upgrade" check to drift apart.

`buildUpgradeOptions()` is the only place that evaluates it. Everything downstream just asks whether a deck index is in the options.

---

## Selection Rules

| Rule | Reason |
|---|---|
| Every copy is shown; duplicates are never collapsed | An "upgrade 2 cards" reward must allow picking two Strikes. Deduplicating makes a legal choice unrepresentable |
| Simultaneous multi-select, then Confirm | Matches the in-combat card selection pattern rather than sequential pick-one-then-another |
| One snapshot held for the whole interaction | Nothing re-renders between picks, so deck indices stay valid by construction |
| Toggle-off is always allowed, including at the cap | Otherwise the player cannot revise a choice once the cap is reached |
| At the cap, unselected tiles disable | Rather than silently swapping out an earlier pick |
| Confirming fewer than the cap is allowed | Needed anyway when the deck holds fewer eligible cards than the cap |
| The Confirm button carries the count — "Upgrade (2)" | Identical tiles make the selection ambiguous otherwise |
| The commit list is sorted descending, inside the model | So a caller applying changes by index cannot shift later entries |

---

## Deck Index vs Tile Position

**The display list holds only eligible cards, so tile position is not deck index.**

Today only `strike` has an `upgrade` block, and the starter deck opens with three Strikes, so tiles 0/1/2 happen to equal deck indices 0/1/2 and the bug stays invisible.

Add an upgrade block to `bandage` — deck index 8 — and it becomes **tile 3**. Sending tile 3 to the handler would upgrade whatever sits at deck index 3, which is a Defend.

Every display entry therefore carries `option.deckIndex()` explicitly, and `toggle` throws on an index that is not an upgradable option so the mistake surfaces immediately rather than silently upgrading the wrong card.

---

## Testing

`CardUpgradeSelectionTest` — 11 unit tests. The rules were deliberately kept free of libGDX so they test without a headless GDX harness; `UIComponent.skin` is a static field initialised from `Gdx.files` at class load, so anything extending `UIComponent` drags one in.


```
./gradlew :core:test --tests "*CardUpgradeSelectionTest*"
```

### Not unit testable

`CardUpgradeDisplay` contains only rendering and event wiring and is not unit tested. To verify manually: win a battle and click **Upgrade**. The overlay lists each upgradable copy showing base → upgraded values. Selecting two reaches the cap and dims the third; clicking a selected card deselects it and re-enables the third. Confirm is disabled at zero selections and shows the count. Confirming logs the chosen deck indices in descending order and closes the overlay.

---

## Current Limitations

| Item | Current state |
|---|---|
| Upgrades do not persist | `PlayerDeck` stores `List<String>`, so there is nowhere to record that one copy was upgraded. The commit step is behind `CardUpgradeCommitter` with a logging implementation |
| Upgrades would not affect combat even if stored | `CardEffectResolver.resolve(CardConfig, ...)` reads `card.effects` unconditionally and never consults `card.upgrade` |
| One upgradable card | Only `strike` has an `upgrade` block in `cards.json`, so the overlay shows three tiles from the starter deck |
| No distinct upgraded artwork | `CardUpgradeConfig` inherits artwork from the base card, so the preview must be text — the image cannot show the upgraded values |
| Not triggered by rewards or encounters | The overlay currently opens from a button on the victory screen. `RewardType.CARD_UPGRADE` is never generated and throws if claimed |

---

## Open Questions

**Should `RewardOption` carry an upgrade count?**
It currently has an unused `cardId` field, which is the wrong shape — the reward decides *how many* cards may be upgraded, the player decides *which*.


---

## Related Pages

- [[Card Data Model]]
- [[Player & Battle Deck]]
- [[Reward System]]
- [[Card Effect Resolution]]