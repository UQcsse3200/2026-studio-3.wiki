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
```

You can also load JSON records and programmatic ones into the same factory: call
`ClickableFactory.loadRecordsFromJson(path)` to just get the parsed records (no widgets built
yet), stick your own records into the same list, then pass the combined list into one
`ClickableFactory`. That's how `BattleScreen` mixes its static JSON buttons (Exit, End Turn) with
the dynamically built hand of cards.

## Wiring it up to a screen

A factory doesn't do anything on its own. It's a `UIComponent`, so it needs to live on an `Entity`
that's actually registered, and it needs a `Stage` to add its buttons to. Here's roughly the
minimal version of what `BattleScreen.createUI()` does:

```java
Path uiJson = Path.of("sprites/BattleUi.json");

// Parse the JSON into records without building anything yet, so it can be merged with
// programmatic records (like the hand of cards) before the factory builds any widgets.
List<ClickableRecord> staticRecords = ClickableFactory.loadRecordsFromJson(uiJson);
List<ClickableRecord> allRecords = new ArrayList<>(buildHandRecords()); // your own records
allRecords.addAll(staticRecords);

ClickableFactory uiFactory = new ClickableFactory(allRecords);
DisplayingFactory displays = new DisplayingFactory(uiJson);

Stage stage = ServiceLocator.getRenderService().getStage();
Entity ui = new Entity()
    .addComponent(new InputDecorator(stage, 10)) // lets clicks reach the stage
    .addComponent(uiFactory)
    .addComponent(displays);

ServiceLocator.getEntityService().register(ui);
```

A few things that trip people up here:

- The factory only actually builds its widgets in `create()`, which runs once the entity gets
  registered (directly through `EntityService.register(...)`, or through a helper like
  `gameArea.displayUI(ui)`). Just calling `new ClickableFactory(records)` doesn't put anything on
  screen by itself, it's not "live" until the entity is registered.
- An entity can only hold one component of a given class. If you need a second, independent set of
  buttons (say, a popup with its own per-card toggle buttons) it needs its own `Entity` with its
  own `ClickableFactory`, not a second one bolted onto the same entity.
- The `"up"` and `"down"` events that `inout`/`drag`/`gated` variants listen for (see below) have
  to be fired on this same entity, since `entity.getEvents()` is per-entity. In `BattleScreen` it's
  `BattleActions` doing `entity.getEvents().trigger("up")` / `"down"` on phase changes.
- When your underlying data changes (a card gets played, one comes off cooldown) call
  `uiFactory.rebuildHand(newRecords)` (or `rebuildByTrigger(trigger, newRecords)` for some other
  group) instead of making a new factory. It tears down just the matching widgets and rebuilds
  them in place, so the rest of the UI is untouched.

## Variants

`variant` picks which `Clickable` subclass actually gets built. This is the bit that's easy to
get tripped up on, so here's each one with its own small example, roughly in order of "how much
it actually does".

### `"Clickable"` (default)

Plain button. Brightens a bit on hover, fires its trigger with its args on click. No animation, no
gating based on turns or anything. Use this for anything simple, like Exit.

```java
ClickableRecord.builder("exit")
    .text("Exit")
    .position(20, 100)
    .build();
// variant left unset -> defaults to "Clickable"
```

### `"inout"` (`InOutOnTrigger`)

Everything the default does, plus it slides up from off-screen when its entity fires an `"up"`
event, and slides back down off-screen on `"down"`. It also stops accepting clicks the instant
`"down"` fires, not just once the slide-out animation finishes, so a click mid-animation can't
sneak through. This is what the hand row uses for self-target cards, so the whole hand can hide
itself during the enemy's turn:

```java
ClickableRecord.builder("playCard")
    .variant("inout")
    .position(x, HAND_Y)
    .size(CARD_WIDTH, CARD_HEIGHT)
    .skin(cardSkin)
    .args(card.id, "player") // self-target card, target is always "player"
    .build();
```

Important bit: nothing slides anywhere unless something on that entity actually fires `"up"` /
`"down"` at some point (see the Wiring section above). If you never fire those events, an
`"inout"` widget just sits in its off-screen resting spot forever.

### `"drag"` (`DragNDrop`)

Everything `"inout"` does (slides in/out, gets disabled on `"down"`), plus you can pick it up and
drag it around. A normal click does nothing for a drag widget, since a click alone has no drop
target yet, the trigger only fires once you actually drop it on something with a matching
`DragAndDrop.Target` (see `EnemyDropTargetComponent` below). The id of whatever you dropped it on
gets appended as the last arg:

```java
ClickableRecord.builder("playCard")
    .variant("drag")
    .position(x, HAND_Y)
    .size(CARD_WIDTH, CARD_HEIGHT)
    .skin(cardSkin)
    .args(card.id) // enemy id isn't known yet, gets appended on drop
    .build();
```

So if you drag this onto an enemy with id `"5"`, the event actually fired is
`trigger("playCard", card.id, "5")`, not just `trigger("playCard", card.id)`.

### `"gated"` (`GatedClickable`)

No slide animation at all, it just stays put. All it does is disable itself on `"down"` and
re-enable on `"up"`. Use it for standing action buttons that must not be clickable mid enemy-turn,
like End Turn:

```java
ClickableRecord.builder("endturn")
    .text("End Turn")
    .variant("gated")
    .position(20, 250)
    .build();
```

### Which one do I want?

- Button that's always clickable, no timing concerns -> default `"Clickable"`.
- Button/card that should hide during part of the game (like the enemy's turn) but otherwise just
  sits there -> `"inout"`.
- Same as above but the player drags it onto something -> `"drag"`.
- Standing button that should grey out at certain times but never hides -> `"gated"`.

If none of those fit, register your own: `ClickableFactory.registerVariant("myVariant",
MyClickable::new)` (applies to every factory) or `uiFactory.registerInstanceVariant(...)` if you
only want it on one factory instance.

A couple more things worth knowing:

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
to the dragged card's trigger on drop:

```java
DragNDropService dragAndDrop = ServiceLocator.getDragAndDropService();
if (dragAndDrop != null && ServiceLocator.getCamera() != null) {
  enemy.addComponent(
      new EnemyDropTargetComponent(
          dragAndDrop.getDragAndDrop(),
          ServiceLocator.getCamera(),
          Integer.toString(enemy.getId())));
}
```

`EnemyFactory` only adds it when the drag-and-drop service and a camera actually exist, so it
quietly skips itself in headless tests rather than failing entity creation.
