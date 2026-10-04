# Dynamic Card Faces and Post-Battle Card Rewards

This page describes reusable card faces, rarity frames, their screen integration and the
post-battle Card reward flow. It supplements the
[Card System documentation](https://github.com/UQcsse3200/2026-studio-3/wiki/Card-System),
which covers configuration, card identity, upgrades, deck lifecycle, combat and save/load.
Those foundational systems are not repeated here. Source code and configuration remain authoritative.

## Card faces and frame assets

Card faces combine a shared rarity frame, artwork and dynamic text. They display resolved
cost, name, description and upgrade state, rather than text baked into the artwork.
Type and target occupy separate placeholders. Rarity is communicated by the frame and is
also written explicitly in Library details.

### Frame gallery

The following are the actual **frame assets**, not screenshots of rendered cards.
Artwork and dynamic labels are inserted at runtime into their placeholders.

<table>
  <tr>
    <th>Common</th>
    <th>Uncommon</th>
    <th>Rare</th>
  </tr>
  <tr>
    <td><img width="180" alt="common_card_frame" src="https://github.com/user-attachments/assets/cec8da43-18bc-44ec-bf1f-e43fd4847d8d" /></td>
    <td><img width="180" alt="uncommon_card_frame" src="https://github.com/user-attachments/assets/91c2cb47-f315-4c05-b8e6-099f0ebaba67" /></td>
    <td><img width="180" alt="rare_card_frame" src="https://github.com/user-attachments/assets/eeb9e5cb-95e3-48cf-b607-2d51de972c47" /></td>
  </tr>
</table>

### Rendered Library examples

These Library card-face captures show the frames populated with artwork and dynamic
cost, name, type, description and target. The three rarities use the same rendering
pipeline, with their own frame assets and placeholder layouts.

<table>
  <tr>
    <th>Warding Sweep — Common</th>
    <th>Purify — Uncommon</th>
    <th>Doom Sigil — Rare</th>
  </tr>
  <tr>
    <td><img width="220" alt="common_example" src="https://github.com/user-attachments/assets/792882fe-4d42-4f23-9efc-6d75f10e9071" /></td>
    <td><img width="220" alt="uncommon_example" src="https://github.com/user-attachments/assets/17971e94-a8d8-46d4-a2b3-3a427db9c119" /></td>
    <td><img width="220" alt="rare_example" src="https://github.com/user-attachments/assets/d2201dc7-dd01-44f0-83b1-263cfec23865" /></td>
  </tr>
</table>

| Placeholder | Runtime content |
| --- | --- |
| Top-left orb | Energy cost, centred independently of the name. |
| Header nameplate | Resolved name, including an upgraded name when configured. |
| Artwork window | Card illustration, aspect ratio preserved with `Scaling.fit`. |
| Middle ribbon | Card type: Attack, Skill, Power, Status or Curse. |
| Parchment panel | Wrapped resolved description. |
| Bottom plate | Target: Self, One Enemy or All Enemies. |
| Upgrade marker | A separate `+` for an upgraded copy. |

### Rendering implementation

| Class | Responsibility |
| --- | --- |
| [CardWidget](source/core/src/main/com/csse3200/game/components/cards/CardWidget.java) | Public Scene2D face bound to one `ResolvedCard`; selects authored or generic rendering. |
| [CardWidgetAssets](source/core/src/main/com/csse3200/game/components/cards/CardWidgetAssets.java) | Supplies managed artwork/frame drawables and maps rarity to layout. |
| [CardFrameLayout](source/core/src/main/com/csse3200/game/components/cards/CardFrameLayout.java) | Defines each frame's placeholder bounds, maximum text scales and artwork layer order. |
| [FramedCardFace](source/core/src/main/com/csse3200/game/components/cards/FramedCardFace.java) | Positions artwork and labels inside the selected frame. |
| [CardTextFitter](source/core/src/main/com/csse3200/game/components/cards/CardTextFitter.java) | Fits each label to its bounds without permanently changing the shared font. |

The last three classes are package-private implementation details. Screens should construct
`CardWidget`, not their own frame-specific renderer.

`FramedCardFace` centres a uniformly scaled face using
`min(allocatedWidth / 225, allocatedHeight / 456)`.
Long descriptions cannot enlarge the frame. Reward choices allocate the same `225 × 456`
face bounds, regardless of rarity or description length.

Descriptions use **one wrapped label with one fitted font scale**. The final line therefore
has the same glyph size as the preceding lines. Cost, name, type and target are separately
centred and fitted. Shrinking prevents overflow, but readability still needs checking at
actual hand/tile sizes.

Current artwork windows are opaque black. Rendering artwork behind them would hide it.
`artworkAboveFrame` controls the draw order:

- Opaque window: frame → inset backdrop → artwork → labels.
- Transparent window: backdrop → artwork → frame → labels.

The inset artwork bounds protect borders and ornaments. Missing artwork hides only the
illustration; missing frame assets select a generic rarity-coloured face in `CardWidget`.
Some screen integrations retain a legacy fallback.

### Screen integration

| View | Presentation changes |
| --- | --- |
| [Card Library](source/core/src/main/com/csse3200/game/components/library/CardLibraryDisplay.java) | Fixed-size discovered-card faces; Common → Uncommon → Rare, then name; no displayed artwork paths. Locked entries remain hidden. |
| [Battle hand](source/core/src/main/com/csse3200/game/screens/BattleScreen.java) | Resolved faces embedded in existing click/drag actors, including independent drag previews. |
| [Victory rewards](source/core/src/main/com/csse3200/game/components/spritedisplay/displaying/RewardDisplay.java) | Equal-size base-preview faces inside selectable reward buttons. |
| [Shop](source/core/src/main/com/csse3200/game/components/shop/ShopDisplay.java) | Shared base-preview faces when the required managed assets are available. |
| [Upgrade selection](source/core/src/main/com/csse3200/game/components/cards/CardUpgradeDisplay.java) | Owned-card faces with upgraded preview text; eligible options refresh after confirmation. |
| [Deck editor](source/core/src/main/com/csse3200/game/components/battle/DeckEditorComponent.java) | Exact-copy faces while retaining selection, scrolling, badges and existing preview behaviour. |

The Library uses discovery-controlled entry data before creating a face. Sorting and
rendering do not unlock cards. `UncommonCardLibraryWidget` is a compatibility wrapper;
standard `CardWidget` supports all three frames.

`CardWidget` is presentation-only and touch-disabled. Outer buttons or `Clickable` actors
retain click, drag, targeting, selection tint and hover/tooltip responsibilities.
`Clickable.setVisualContent(...)` takes a supplier so a drag preview gets a fresh actor:
Scene2D actors cannot belong to two parents. Owned interactions retain their `instanceId`;
Library, Shop and reward faces use read-only previews.

### Embed a card face

Preload through the screen's resource service before constructing assets:

```java
String[] paths = CardWidgetAssets.collectTexturePaths(cardService.getAllCards());
resources.loadTextures(paths);
resources.loadAll();
CardWidgetAssets assets = CardWidgetAssets.fromManagedResources(skin, resources);

// Display an owned copy using its resolved values.
CardConfig config = cardService.getCard(instance.cardId()).orElseThrow();
ResolvedCard resolved = new CardResolver().resolve(config, instance);
clickable.setVisualContent(() -> new CardWidget(resolved, assets));
```

For a read-only offer:

```java
ResolvedCard preview =
    new CardResolver().resolveBasePreview(config, "offer-preview-" + config.id);
CardWidget face = new CardWidget(preview, assets);
outerButton.add(face).size(CardWidget.CARD_WIDTH, CardWidget.CARD_HEIGHT);
```

Keep the offer's `cardId` separately for acquisition; never persist or play the preview ID.
`setCard(resolved)` refreshes the face when values change, including a change in resolved
rarity. `getCard()` exposes the bound snapshot without inspecting labels.

`collectTexturePaths` includes distinct artwork paths and all three frames.
Managed textures use nearest-neighbour filtering. Widgets do not load or dispose textures;
the screen must unload its retained path list and clean up its actors/listeners.
Create assets after loading: an existing assets object does not automatically detect
frame textures loaded later.

### Replace or add a frame

1. Add the PNG under `images/cards/`, without baked-in gameplay text.
2. Update the appropriate `CardFrameLayout` bounds for artwork, cost, name, type,
   description, target and upgrade marker.
3. Register its path/layout in `CardWidgetAssets`; no new rarity-specific widget is needed.
4. Set `artworkAboveFrame` according to the PNG's alpha, not its apparent colour.
5. Extend layout tests and inspect the face in the Library, battle hand and rewards.

Bounds use logical bottom-left coordinates. For a placeholder measured from the top-left
of the current 2× PNG, convert with `x = pixelX / 2` and
`y = (912 - pixelTop - pixelHeight) / 2`.
Changing an existing frame requires geometry review as well as replacing its image.

## Post-battle Card rewards

After victory, the player chooses **one reward type: Gold, Item or Card**.
Gold and Item complete directly. Choosing Card commits that route and displays a fixed
offer of up to three distinct eligible cards. Selecting one adds exactly one fresh
base-level copy to the persistent deck. Opening the card selection itself adds nothing.

Defeat does not generate victory rewards. The optional owned-card upgrade interface is
separate from reward acquisition, not a fourth reward type; its confirmation is independent
of the Gold/Item/Card claim.

### Rendered post-battle card selection

<img width="900" alt="post_battle_reward_cards" src="https://github.com/user-attachments/assets/cec45622-7f36-4b58-8a3a-51bb1b471012" />

This capture shows the Card route after it has been opened: three distinct candidates
with matching face dimensions, despite different description lengths. Inner Focus,
Purify and Poison Dagger are all Uncommon in this example, so they share the blue frame.
Their type ribbons and target footers still differ. Selecting one candidate grants only
that card, not all three.

### APIs and eligibility

| API | Contract |
| --- | --- |
| `RewardType.CARD` | Extends the existing Gold/Item reward types. |
| `RewardOption.cards(selection)` | Immutable Card-only reward payload; rejects null. |
| `CardRewardSelection(List<String>)` | Immutable ordered list of 1–3 distinct, nonblank card definition IDs. |
| `CardRewardSelectionGenerator.generate()` | Samples without replacement; injectable randomness; returns empty when the pool is empty. |
| `RewardService.generateRewardOptions(multiplier)` | Generates Gold, Item and, when possible, Card. |
| `claimRunReward(run, option, selectedCardId)` | Validates the selected offer and eligibility, then adds a new base copy to the persistent deck. |

Implementations: [reward package](source/core/src/main/com/csse3200/game/rewards).

[CardAcquisitionPool](source/core/src/main/com/csse3200/game/cards/CardAcquisitionPool.java)
validates the shared
[cardAcquisitionPool.json](source/core/assets/configs/cardAcquisitionPool.json)
allow-list against the card catalogue. Unknown, duplicate and blank IDs are rejected.

The pool is **shared eligibility policy**, not a shared draw pile. Shop, applicable Events
and victory rewards use it independently. Acquisition does not remove a definition.
The current policy includes all 26 production definitions; sampling is uniform, without
rarity weighting, discovery requirements or exclusion of already-owned cards.
A one- or two-card pool produces a smaller offer; an empty pool omits Card but retains Gold/Item.
Policy changes require loading a new pool/service, not merely editing JSON during play.

### Reward lifecycle

```mermaid
sequenceDiagram
    participant UI as RewardDisplay
    participant Rewards as RewardService
    participant Discovery as CardDiscoveryService
    participant Deck as Persistent PlayerDeck
    participant Save as Map autosave
    UI->>Rewards: Generate options once
    Rewards-->>UI: Gold, Item and fixed Card offer
    Note over UI,Discovery: Hidden offers do not mark cards seen
    UI->>UI: Choose Card and remove other reward choices
    UI->>UI: Build base-preview faces
    UI->>Discovery: Record displayed candidates as seen
    UI->>Rewards: Claim fixed offer with selected cardId
    Rewards->>Rewards: Validate membership and eligibility
    Rewards->>Deck: Add one fresh base instance
    Rewards-->>UI: Claim succeeded
    UI->>UI: Emit rewardClaimed and return event
    UI->>Save: Return to Map and flush pending autosave
    Save->>Deck: Capture deck including the acquired copy
```

All displayed card candidates become discovered, including those not selected.
Generating hidden candidates does not reveal them; choosing Gold/Item does not reveal them.

`RewardDisplay` generates once and guards in-progress, repeated, successful and disposed
callbacks. Completion is emitted only after a successful claim. Exceptions keep the screen
open for retry. The pending Map autosave is flushed after returning, so the acquired copy
is included and remains available in the next battle.

**Boundary:** the service validates/applies claims but has no claimed-offer ledger.
Calling it twice directly can grant twice. Another UI must provide equivalent claim guards.
Pending card selection is not persisted across quitting mid-reward.
The existing entity-only `claimReward(entity, option)` path rejects Card rewards because
they require persistent `RunState`.

For another reward consumer, generate once, keep the fixed offer, discover only displayed
candidates, and guard completion around:

```java
rewardService.claimRunReward(runState, selectedOption, chosenCardId);
```

This creates a new owned copy; it must not insert the synthetic preview instance.

## Design decisions

| Decision | Reason and trade-off |
| --- | --- |
| One renderer with rarity-specific layouts | Replaces separate frame-specific rendering while allowing different placeholder geometry. Each PNG change still needs bounds review. |
| Fixed card bounds and whole-label fitting | Prevents long descriptions from enlarging cards and keeps all description lines equal in size. Small containers can still reduce readability. |
| Separate presentation and interaction | Reuses the same face in read-only and interactive views without duplicating input behaviour. Containers retain input/lifecycle management. |
| Layout-controlled artwork layering | Fixes artwork hidden by opaque frame windows. Incorrect inset bounds can cover ornaments. |
| Fixed immutable card offers | Prevents rerolling on UI refresh and validates the eventual choice against the original offer. It is not durable claim idempotency. |
| Shared acquisition eligibility | Keeps reward routes consistent without consuming a finite inventory. Weighted rarity generation would require additional policy. |

## Verification and visual results

The frame gallery shows the source PNGs; the Library examples and post-battle capture
show composed card faces with artwork and labels. These captures demonstrate presentation,
not claim guards, persistence or readability at battle-hand size. Further visual and
behavioural validation should cover:

- Common, Uncommon and Rare reward cards together, including long descriptions:
  equal bounds and correctly filled placeholders.
- Battle hand and drag preview: visible artwork, centred cost/name/type/target and no overlap.
- Library: discovered frames, rarity ordering, locked placeholders and no artwork paths.
- Victory: opening Card adds nothing, final selection adds one copy, repeated input cannot
  add another, and save/load preserves the acquired copy.

### Automated coverage

| Area | Tests |
| --- | --- |
| Face binding, bounds and uniform text | `CardWidgetTest`, `CommonCardWidgetTest`, `FramedCardFaceTest`. |
| Real assets and upgraded presentation | `RepresentativeStrikeCardWidgetIntegrationTest`. |
| Click/drag and cross-screen adoption | `CardWidgetClickableIntegrationTest`, `CommonCardViewIntegrationTest`. |
| Library visibility, ordering and path removal | `CardLibraryDisplayTest`, `CardLibraryScreenTest`. |
| Fixed offers, equal reward sizes, discovery and claim guards | `RewardDisplayTest` and the reward domain/service tests. |
| Acquisition policy and persistence | `CardAcquisitionPoolTest`, `PostBattleCardRewardPersistenceTest`, `AutosaveCoordinatorTest`. |
