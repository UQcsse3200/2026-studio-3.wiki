This page is a guide on how to use `com/csse3200/game/components/spritedisplay` package!

## Quick Start - Clickable

There are two ways to configure a button with the `ClickableFactory`: write it in a JSON file, or
build it in code with `ClickableRecord.builder(...)`. Use JSON for buttons that never change
(Exit, End Turn, that kind of thing). Use the builder when the buttons depend on live game state,
like a hand of cards that changes every turn.

### JSON file

In `source/core/assets/sprites` you can write a json file that holds a `"Clickable"` array. Each
entry becomes one button.

**JSON file**
```json
{
  "Clickable": [
    {
      "text": "Exit",
      "x": 20,
      "y": 100,
      "trigger": "exit"
    },
    {
      "text": "End Turn",
      "x": 20,
      "y": 250,
      "trigger": "endturn",
      "variant": "gated"
    }
  ]
}
```

Fields you can set on an entry:

- `text` (string) - label shown on the button. Leave it out and you get an image-only button.
- `x`, `y` (required) - position in pixels, measured from the top left of the screen.
- `trigger` (required) - the event name fired on the entity when the button is clicked.
- `size` (`[width, height]`, optional) - if you skip it the button just sizes itself to its skin.
- `styleName` (optional) - the style name to pull from the skin.
- `skinFile` / `skinAtlas` (optional) - point these at a custom skin JSON/atlas if you don't want
  the default `flat-earth-ui` skin. Skins get cached per file so you can reuse the same skin across
  a bunch of buttons without reloading it.
- `variant` (optional, defaults to `"Clickable"`) - which behaviour the button gets. See the
  Variants section below.
- `args` (array, optional) - extra values passed along with the trigger event, in order. Numbers,
  strings and booleans all work.
- `label` (optional) - a human readable label used for UI feedback (like "Strike played!").
  Defaults to whatever `trigger` is if you don't set it.

Then load it wherever you're setting up the screen:

```java
Path battleUiJson = Path.of("sprites/BattleUi.json");
ClickableFactory uiFactory = new ClickableFactory(battleUiJson);
entity.addComponent(uiFactory);
```

### Building records in code

If your buttons come from game state (like the player's hand of cards), build
`ClickableRecord`s with the builder instead and hand the list straight to the factory:

```java
ClickableRecord record = ClickableRecord.builder("playCard")
    .label(card.name)
    .variant(selfTarget ? "inout" : "drag")
    .position(x, HAND_Y)
    .size(CARD_WIDTH, CARD_HEIGHT)
    .skin(cardSkin)
    .args(card.id)
    .disabled(isOnCooldown)
    .build();

ClickableFactory uiFactory = new ClickableFactory(recordList);
```

You can also load JSON records and programmatic ones into the same factory: call
`ClickableFactory.loadRecordsFromJson(path)` to just get the parsed records (no widgets built
yet), stick your own records into the same list, then pass the combined list into one
`ClickableFactory`. That's how `BattleScreen` mixes its static JSON buttons (Exit, End Turn) with
the dynamically built hand of cards.

## Variants

`variant` picks which `Clickable` subclass actually gets built. There are four registered out of
the box:

- `"Clickable"` (default) - plain button, brightens on hover, fires its trigger on click.
- `"inout"` (`InOutOnTrigger`) - slides up from off-screen when the entity fires an `"up"` event and
  slides back down on `"down"`. Good for stuff like the hand row that should hide during the
  enemy's turn.
- `"drag"` (`DragNDrop`) - everything `"inout"` does, plus it's draggable. It fires its trigger with
  the drop target's id appended as the last arg once you drop it on something (see
  `EnemyDropTargetComponent` below). A plain click doesn't fire anything for a drag card, since a
  click has no target yet.
- `"gated"` (`GatedClickable`) - no slide animation, just gets disabled on `"down"` and re-enabled
  on `"up"`. Use this for standing buttons (End Turn) that shouldn't be clickable mid enemy turn.

If you need something custom, register your own with
`ClickableFactory.registerVariant("myVariant", MyClickable::new)` (applies to every factory) or
`uiFactory.registerInstanceVariant(...)` if you only want it on one factory instance.

A couple of things worth knowing:

- Setting `"disabled": true` on a record shades the widget and blocks clicks/drags entirely,
  separate from the `"up"`/`"down"` gating above. This is for stuff that's permanently inert right
  now, like a card sitting in the discard pile.
- `ClickableFactory.rebuildHand(records)` (or the more general `rebuildByTrigger(trigger, records)`)
  tears down every widget with a matching trigger and rebuilds fresh ones. That's how the hand row
  updates itself after a card gets played, without touching the rest of the UI.

## Displaying

Same idea as `Clickable`, but for text labels instead of buttons, handled by `DisplayingFactory`.
Add a `"Displaying"` array to your JSON file:

```json
{
  "Displaying": [
    {
      "text": "",
      "x": 0,
      "y": 90,
      "scale": 1.3,
      "colour": "DBBEA1",
      "trigger": "battleLog",
      "variant": "battleLog"
    }
  ]
}
```

Whatever trigger you set gets listened for on the entity, and by default the label just sets its
text to whatever payload comes through. Registered variants right now are `"battleLog"`
(`BattleLogDisplay`) and `"endBattle"` (`EndBattleDisplay`), same static/instance registration
pattern as `Clickable` if you want to add your own.

## Drag targets

If you want something draggable (a `"drag"` clickable) to actually be droppable on an entity, that
entity needs an `EnemyDropTargetComponent` (in `spritedisplay/reactive`). It hooks into the same
`DragAndDrop` service, tracks the entity's on-screen position every frame, and hands its id back
to the dragged card's trigger on drop. `EnemyFactory` only adds it when the drag-and-drop service
and a camera actually exist, so it quietly skips itself in headless tests.
