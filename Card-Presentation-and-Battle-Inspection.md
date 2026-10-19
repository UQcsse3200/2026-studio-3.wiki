## Player interaction

Battle inspection enlarges the exact hand card without playing, discarding or upgrading it.
The hand remains underneath a translucent black backdrop with alpha `0.68`; background
clicks and gameplay input are blocked until inspection closes.

| Input or condition | Result |
| --- | --- |
| Point at a visible hand card, then press F | Inspect the topmost eligible card under the pointer. |
| Deliberately keyboard-focus a registered card, then press F | Inspect that card; later pointer movement takes precedence over the old focus. |
| F while inspecting | Close from anywhere; repeated key-down events do not toggle repeatedly. |
| Move the pointer away | Keep the current inspection pinned. To inspect another card, close and reopen. |
| Close button, Enter or Space while inspecting | Close the panel. |
| Escape or F1 | Close inspection and return the same key event to existing pause/console handlers. |
| Type f/F into a focused text field or open console | Enter text without opening inspection. |
| Drag in progress, blocking inventory/pause/tutorial overlay, or no eligible card | Do not open inspection. |
| Source disappears, hand rebuilds, screen hides or loses focus | Close/reset as appropriate; do not retain detached hand actors. |

The panel shows a fresh card face, name, cost, type, target, upgrade state and complete
authored description. Its details scroll vertically. This is **not** an effect glossary,
an automatic hover tooltip or a base/upgraded comparison panel. The current integration is
the battle hand only. It can use existing keyboard focus, but does not introduce a new hand
navigation system or display an F-key instruction label.

## Shared frame layout

`CardWidget` renders a `ResolvedCard` and owns no gameplay actions. Existing buttons,
`Clickable` and `DragNDrop` retain play, targeting, motion and selection behaviour.
The logical face is `225 × 456`; the three frame PNGs use `450 × 912` source pixels.

These are the current **frame assets**, not screenshots of populated cards:

<table>
  <tr><th>Common</th><th>Uncommon</th><th>Rare</th></tr>
  <tr>
    <td><img width="450" height="680" alt="image" src="https://github.com/user-attachments/assets/a97b6949-8e6c-4fe2-af1b-26d2829ecc0c" /></td>
    <td><img width="450" height="680" alt="image" src="https://github.com/user-attachments/assets/820693eb-85b6-4b2b-b2a5-14cb1ed98d88" /></td>
    <td><img width="450" height="680" alt="image" src="https://github.com/user-attachments/assets/25022315-2d67-4535-8f25-a0760313fbba" /></td>
  </tr>
</table>

| Placeholder | Content and positioning |
| --- | --- |
| Top-left orb | Resolved cost, centred independently from the title. |
| Nameplate | Resolved name, fitted inside its own bounds. |
| Illustration | Aspect-ratio-preserving `Scaling.fit` artwork. |
| Middle ribbon | Card type, such as Attack or Skill. |
| Parchment | One wrapped description label with one scale across all lines. |
| Bottom plate | Target: Self, One Enemy or All Enemies. |
| Upgrade marker | `+` for upgraded snapshots. |

Rarity is communicated by the frame and remains explicit in Library metadata. The layout
uses bottom-left logical coordinates:

| Slot `(x, y, width, height)` | Common and Rare | Uncommon |
| --- | --- | --- |
| Artwork | `(16, 251, 193, 145)` | Same |
| Description | `(23, 36, 179, 188)` | `(23, 39, 179, 182)` |
| Type | `(75, 227, 75, 17)` | `(75, 230.5, 75, 17)` |
| Target | `(80, 15, 65, 16)` | `(80, 17, 65, 16)` |

The previous artwork slot was `193 × 222`: landscape illustrations were letterboxed in a
portrait opening. Reducing its height to `145` releases 77 logical units for rules without
redrawing the illustrations. The orb, nameplate and upgrade-marker positions are unchanged.

`FramedCardFace` scales the entire face by
`min(allocatedWidth / 225, allocatedHeight / 456)` and centres it. Text cannot enlarge the
frame. Current PNG windows are opaque: `artworkAboveFrame = true` places inset artwork
above the frame's black window but inside its safe bounds. Putting it behind the PNG makes
the illustration appear black. An unavailable frame uses `CardWidget`'s generic fallback;
an unavailable illustration hides only the artwork actor.

`CardTextFitter` measures the whole wrapped label and, if needed, performs 12 binary-search
steps for a fitting scale. It restores shared font scale in `finally`. The last description
line therefore uses the same scale as the others. **There is no minimum readable scale**:
long text may still become too small in a compact hand. Inspection exposes the complete
description in a separate scrollable region, rather than claiming compact text always fits
readably.

### Keyword and upgrade colours

`CardKeywordHighlighter.highlight(String)` matches the whole words Block, Armour, Strength,
Vulnerable, Poison and Feeble, case-insensitively, preserving their original spelling. It
emits brown `#8B4513` Scene2D markup and escapes literal `[` characters. Partial words do
not match, and the plain source description is not changed.

`CardWidgetAssets` supplies independent description-font data/caches while reusing externally
owned texture regions. Upgraded names/costs use light green `#80ED99`; upgraded parchment rules
use dark green `#195C32`. Keywords stay brown inside both base and upgraded descriptions.
Styles reset when a face is rebound to a base snapshot, without tinting neighbouring widgets.

## Inspection architecture and API

```mermaid
classDiagram
    class CardInspectionController {
        +registerSource(Actor actor, Supplier card) void
        +clearSources() void
        +isOpen() boolean
        +close() void
        +reset() void
    }
    class CardInspectionPanel {
        ~setCard(ResolvedCard card) void
    }
    class CardWidget {
        +setCard(ResolvedCard card) void
        +getCard() ResolvedCard
    }
    class CardWidgetAssets
    class ResolvedCard
    CardInspectionController *-- CardInspectionPanel : creates lazily
    CardInspectionController --> ResolvedCard : resolves current source
    CardInspectionPanel *-- CardWidget : independent face actor
    CardWidget --> ResolvedCard : binds snapshot
    CardWidget --> CardWidgetAssets : shared visual resources
```

This diagram shows selected contracts. The panel is package-private; other screens use the
public controller. It is an `InputComponent` with priority `120`, registered through the
existing entity/InputService lifecycle ahead of the battle Stage decorator at priority `10`.

| API | Contract |
| --- | --- |
| `CardInspectionController(stage, skin, assets, blocked, dragging)` | All arguments are required. Reuse the screen's Stage, loaded assets and real input-blocking/drag state. Construction alone does not register input. |
| `registerSource(actor, supplier)` | Register the outer interactive actor. The supplier resolves the currently allowed exact copy; return null if it no longer exists. Do not capture a permanently stale snapshot. |
| `clearSources()` | Close and unregister all sources before replacing the hand's actors. |
| `close()` | Remove the open panel and restore previous keyboard/scroll focus only if still attached. |
| `reset()` | Close and clear held-key/pointer-preference state on screen/application focus loss. |
| `dispose()` | Reset, clear sources and unregister through the input component lifecycle. Does not dispose the shared skin or textures. |

Pointer targeting walks from the Stage hit actor to a registered ancestor. Keyboard targeting
does the same from keyboard focus. Eligible sources must belong to this Stage, be visible
through their ancestors and have `Touchable.enabled`.

### Adopting inspection in another screen

The following fragment assumes an existing Stage, resource owner, UI entity and battle deck:

```java
CardInspectionController inspection =
    new CardInspectionController(stage, skin, assets, isBlocked, isDragging);
// Add before the entity is created; its normal lifecycle registers input and calls update().
uiEntity.addComponent(inspection);

inspection.registerSource(outerCardActor, () ->
    battleDeck.getHand().stream()
        .filter(copy -> copy.instanceId().equals(instanceId))
        .findFirst()
        .flatMap(copy -> cardService.getCard(copy.cardId())
            .map(config -> resolver.resolve(config, copy)))
        .orElse(null));
```

`isBlocked` and `isDragging` are non-null `BooleanSupplier` values. Do not register a second
Stage decorator if the screen already has one. The production battle adapter supplies
inventory, console, pause and tutorial guards and resolves from the current hand by
`instanceId`. A definition ID cannot distinguish two owned Strike copies.

Before rebuilding sources call `clearSources()`, install fresh actors and register them again.
Call `reset()` from screen pause/hide hooks and dispose the owning entity on exit. Other
views need their own discovery/claim/filter guards before adoption; merely constructing a
controller does not implement those policies.

The panel creates a separate `CardWidget`; it never reparents the live hand face. It uses a
side-by-side face/details layout when available width is at least 600 logical units, otherwise
a vertical layout. Resize recomputes bounds while restoring panel focus. Unchanged snapshots
reuse the panel and retain scroll position; changed displayed values rebind it and reset rules
scroll. The controller compares displayed presentation fields, not calculated combat outcomes.

## Extension and troubleshooting

- Replace frames through `CardFrameLayout` and the rarity registry in `CardWidgetAssets`, not
  another screen-specific widget. For a 2× PNG measured from the top left, use
  `x = pixelX / 2` and `y = (912 - pixelTop - pixelHeight) / 2`.
- Preload `CardWidgetAssets.collectTexturePaths(configs)` before creating managed assets.
  An existing assets object does not automatically detect frames loaded afterwards.
- If F does nothing, check blocking/drag state, text focus, actor visibility/touchability and
  the current source supplier. A valid definition alone is not enough: the owned copy must
  still be in the hand.
- If inspection shows an old copy, resolve from the current deck in the supplier and clear
  registrations before hand rebuilds. Do not fall back to the first matching `cardId`.
- If typing triggers inspection or clicks reach the hand, review input priorities and guard
  wiring rather than adding play listeners to `CardWidget`.

The explicit F toggle avoids competing automatic hover panels. Modal input deliberately
requires dismissal before another drag; Escape pass-through preserves existing pause
ownership. Bounded layout prevents overflow but does not replace visual readability testing.
