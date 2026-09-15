# Card Art Specification

This page defines the shared visual and asset standard for Team 6 card artwork in Sprint 2.

Owner: Team 6 Member 4  
Task: [#156 — Survival Cards and Art/Asset Integration](https://github.com/UQcsse3200/2026-studio-3/issues/156)

The purpose of this specification is to keep card artwork consistent across the expanded card library and to provide a common format for asset creation, integration and final verification.

## Image Standard

All official card artwork should follow the following format:

| Item | Standard |
| --- | --- |
| Resolution | **691 × 1056 px** (width × height) |
| File format | PNG |
| Orientation | Portrait |
| Art style | Pixel-art illustration |
| Card name in image | No |
| Energy cost in image | No |
| Description in image | No |
| Type / rarity in image | No |
| Effect / rules text in image | No |

The image should contain only the card illustration.

Card information such as the name, energy cost, description, type, rarity and effects should be handled by the game UI rather than being permanently baked into the artwork.

## Asset Location

Card artwork is stored under:

```text
source/core/assets/images/cards/
```

The filename should match the card ID.

Format:

```text
<card_id>.png
```

Examples:

```text
makeshift_shelter.png
rubble_barricade.png
emergency_salve.png
purify.png
```

The corresponding `texturePath` in `cards.json` should use:

```text
images/cards/<card_id>.png
```

For example:

```json
"texturePath": "images/cards/makeshift_shelter.png"
```

## Naming Convention

Card image filenames should:

- use the exact card ID
- use lowercase letters
- use underscores between words
- use the `.png` file extension

Correct examples:

```text
makeshift_shelter.png
poison_dagger.png
inner_focus.png
```

Avoid spaces, capital letters or alternative names that do not match the card ID.

## Visual Style

Sprint 2 card artwork should use a consistent pixel-art visual direction.

The general style should reflect the Astral Archives setting:

- ruined archive environments
- fantasy and arcane themes
- dark or atmospheric environments
- astral or magical lighting where appropriate
- readable central subjects
- consistent pixel density and level of detail
- vertical composition suitable for a card image

Different cards may use different colours and subjects, but the overall image style should remain consistent enough that the cards appear to belong to the same game.

## Composition

Artwork should remain readable when scaled down in the game interface.

Recommended composition rules:

- keep the main subject clearly visible
- place important visual information around the centre of the image
- avoid extremely small details that disappear when scaled down
- avoid important subjects being placed directly against the outer edges
- avoid unnecessary text, labels or UI elements
- avoid decorative card frames being permanently included in the artwork

The artwork should function as an illustration rather than a completed UI card face.

## Reference Artwork

The four Survival cards are the current reference set for this specification:

| Card ID | Asset |
| --- | --- |
| `makeshift_shelter` | `source/core/assets/images/cards/makeshift_shelter.png` |
| `rubble_barricade` | `source/core/assets/images/cards/rubble_barricade.png` |
| `emergency_salve` | `source/core/assets/images/cards/emergency_salve.png` |
| `purify` | `source/core/assets/images/cards/purify.png` |

These assets use:

- 691 × 1056 resolution
- PNG format
- pixel-art illustration
- no baked card information or UI text

See also: [Survival Cards](Survival-Cards)

## Existing Card Assets

Size and style are currently mixed. Only the Survival set already matches this specification.

| Set | Size | Notes |
| --- | --- | --- |
| Survival (4) | 691 × 1056 | Illustration-only pixel art. Use as the reference set. |
| Sprint 1 (6) | 691 × 1056 | Correct size, but currently use placeholder playing-card-style faces with baked card names. These should be replaced or updated later. |
| Ray's four (`starfall`, `rift_lance`, `astral_ward`, `resurrection`) | 1024 × 1536 | Full card faces with baked cost, name, type, rarity and rules text. These need to be converted to the shared 691 × 1056 illustration-only standard. Do not overwrite the existing artwork without coordinating with the card owner. |
| Remaining Sprint 2 cards | Varies / missing | Check each asset, then resize or regenerate where necessary to match this specification. |

The remaining Sprint 2 artwork should be checked and, where necessary, resized or regenerated to **691 × 1056** illustration-only PNGs.

## Shared Artwork Workflow

Each Team 6 member remains responsible for producing the artwork for their own cards.

Member 4 is responsible for:

- defining and maintaining the shared visual standard
- providing reference artwork
- checking image dimensions
- checking visual consistency
- checking file naming and asset paths
- identifying missing or incorrect card textures
- coordinating final asset verification
- checking the cards in the game interface

A small set of reference images and a shared style description can be used by other members when generating their own artwork to improve consistency across the card library.

## Final Card Library Asset Check

The final Team 6 library should contain 26 official cards:

- 6 Sprint 1 cards
- 20 Sprint 2 cards

The following checks should be completed before final submission:

- [ ] Every official card has a `texturePath`
- [ ] Every `texturePath` uses `images/cards/` plus the card ID and `.png`
- [ ] Every referenced PNG exists
- [ ] Every final image is **691 × 1056**
- [ ] Every final image uses PNG format
- [ ] Final card artwork follows the agreed pixel-art illustration direction
- [ ] No card name is baked into the artwork
- [ ] No energy cost is baked into the artwork
- [ ] No description or rules text is baked into the artwork
- [ ] No type or rarity information is baked into the artwork
- [ ] No missing textures appear in-game
- [ ] No important artwork is obviously cropped
- [ ] Images remain visually readable at in-game card size
- [ ] Card information is correctly presented through the game UI
- [ ] Final in-game screenshots are recorded as verification evidence

## Current Status

The shared card image resolution has been confirmed as **691 × 1056 px**.

The four Survival card assets already follow this resolution and the current pixel-art illustration format.

The six Sprint 1 card assets also use the required resolution.

Remaining work includes:

- reviewing the remaining Sprint 2 card assets
- improving consistency across the full card set
- completing the 26-card asset audit
- verifying card display in-game
- verifying the card-information UI
- collecting final screenshots for Sprint 2 evidence