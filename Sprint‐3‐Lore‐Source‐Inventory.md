# Sprint 3 Lore Source Inventory

Authors: Ziqin Sun (Member 4) + Zhenyu He / Vincent (Member 1)  
Status: **Draft for committee review — do not treat as locked story canon**  
Last checked: 22 Sep 2026 against `origin/main` and the GitHub Wiki

> This page separates existing implementation, design-only material, and new Sprint 3 story proposals.
>
> New material must not be treated as final story canon until approved by the committee.

## How to Read This Page

- **EXISTING** — already present in game configuration, UI, or published Wiki documentation. These should not be contradicted without committee approval.
- **DESIGN-ONLY** — documented in design material but not currently used by the live build. These may be adopted, renamed, mapped, or removed.
- **NEW** — created for the Sprint 3 story. These require committee approval before being used as final card lore or cutscene content.

## A. Existing

### A1. Game Title and UI Labels

- Game title: **The Fall of Pantheons**
  - Source: `ForestGameArea.java`
- Card library heading: **CARD ARCHIVE**
  - Source: `CardLibraryDisplay`
- Bestiary heading: **ENEMY ARCHIVE**
  - Source: `BestiaryDisplay`
- Current battle/map backgrounds are generic forest, dungeon, and mud environments
  - Source: `backgrounds.json`

### A2. Existing Archive References

The current card content and Team 6 documentation already frame the setting around an archive or ruined archive environment.

Examples include:

- `"Bind your fate to the archive."`
  - Card: `sealed_pact`
  - Source: `cards.json`
- Survival cards use ruined archive debris as their visual and thematic setting
  - Source: Survival Cards Wiki
- Guardian cards draw on archive guardian combat techniques
  - Source: Guardian Cards Wiki
- Corruption cards are framed as **Corrupted Alchemy**
  - Source: Corruption Cards and PIERCE Effect Wiki
- Forbidden cards use ritual, oath, and ruin-mark language
  - Source: `cards.json` and Forbidden Cards Wiki
- Shared visual direction:
  - aged brass
  - deep indigo
  - warm amber
  - astrolabe / orbital-ring motifs
  - dark archive halls
  - Source: Card Art Specification Wiki

### A3. Five Round 2 Card Schools Plus the Sprint 1 Baseline

The five named schools refer to the 20 Round 2 cards.

The six Sprint 1 cards are the baseline set and are **not** currently treated as a sixth story school.

| Set | Cards |
| --- | --- |
| Sprint 1 baseline | `strike`, `defend`, `poison_dagger`, `expose`, `inner_focus`, `bandage` |
| Guardian Arts | `warding_sweep`, `sentinels_rebuke`, `wardens_judgement`, `unseal_the_breach` |
| Astral Magic | `starfall`, `rift_lance`, `astral_ward`, `resurrection` |
| Corrupted Alchemy | `poison_flask`, `poison_blade`, `poison_cloud`, `poison_mark` |
| Ruin Survival | `makeshift_shelter`, `rubble_barricade`, `emergency_salve`, `purify` |
| Forbidden Rituals | `sealed_pact`, `blood_price`, `doom_sigil`, `iron_oath` |

Sources include:

- Initial Cards Wiki
- Guardian Cards Wiki
- Corruption Cards and PIERCE Effect Wiki
- Survival Cards Wiki
- Forbidden Cards Wiki
- Round 2 Master Card List
- `cards.json`

Current `cards.json` descriptions are primarily gameplay rules text rather than story blurbs.

Card Discovery lore text does not currently exist.

### A4. Live Enemy Roster

Sources:

- `enemies.json`
- `bestiary.json`
- Enemy Bestiary Wiki

| ID | Name | Tier | Current Description |
| --- | --- | --- | --- |
| `lesser_shade` | Lesser Shade | NORMAL | Unstable shade; attack or defend at random |
| `bone_crawler` | Bone Crawler | NORMAL | Patient scavenger; mostly defends, then strikes |
| `dark_acolyte` | Dark Acolyte | NORMAL | Corrupted devotee; stored armour empowers attack |
| `tomb_guardian` | Tomb Guardian | ELITE | Armoured sentinel; retaliates when shield breaks |
| `void_knight` | Void Knight | ELITE | Fallen warrior; much more dangerous below half HP |
| `boss_knight` | Boss Knight | BOSS | The final guardian of the ruins |

These names and roles are the current live implementation baseline.

The story should preserve them unless the committee approves a rename or story remapping.

### A5. Chance Encounters

Source: `chanceEncounters.json`

Current examples include:

- Shrine
- Healing spring
- Forgotten cache
- Wandering healer
- Flooded crossing
- Abandoned mine
- Roadside riddle

These are mechanically implemented but currently use generic adventure flavour rather than archive-specific story content.

For Sprint 3, they can remain unchanged unless a later story reskin is approved.

## B. Design-Only Material

Source: Enemy System Design Document Wiki

The following terms already appear in design documentation but are not currently the live enemy configuration:

- **Astral Archives**
- **Eclipse Ritual**
- **Fallen Archivist**

The Fallen Archivist concept describes the former deepest guardian of the Astral Archives, who mastered both knightly combat and archive-core magic before becoming fused with the core after the failed ritual.

An older four-enemy proposal also included:

- Blade Disciple
- Arcane Apprentice
- Abyss Hound
- Fallen Archivist

These names are **not** currently used in `enemies.json`.

The live six-enemy roster is different.

`Eclipse Decree` was also previously designed as a Forbidden card but removed before the final Round 2 card set.

Therefore, the word **Eclipse** appears in previous design history but is not currently a shipped mechanic.

## C. Current Story Gaps

The current game and Wiki do not yet define:

- the player's identity
- why the player enters the archive
- why the player must reach the core
- what the Eclipse Ritual was
- who performed the ritual
- why the ritual failed
- what "Pantheons" in the title refers to
- whether Boss Knight and Fallen Archivist are the same being
- per-card background stories
- Card Discovery unlock text
- Opening cutscene text
- pre-boss cutscene text
- Victory cutscene text
- Defeat cutscene text
- why the five Round 2 card schools can all appear in the same run

## D. Conflicts to Resolve

These conflicts should be resolved explicitly rather than hidden:

1. The live boss is named **Boss Knight**, while the design document uses **Fallen Archivist**.
2. The live normal enemies are Lesser Shade, Bone Crawler and Dark Acolyte, while the design document contains Blade Disciple and Arcane Apprentice.
3. The game title is **The Fall of Pantheons**, while most Team 6 flavour currently focuses on a single ruined archive.
4. Chance encounters currently resemble a generic journey, while the combat and card flavour increasingly suggest a single archive crawl.

## E. Decisions Required from Committee

The following decisions are needed before final card lore, Card Discovery text, and cutscene scripts are written.

### 1. Player Identity

Who is the player?

Possible directions include:

- archivist
- outsider / relic hunter
- survivor
- guardian
- ritual participant
- another role

The committee should also confirm why the player enters the Astral Archives.

### 2. Archive Objective

Why must the player reach the archive core?

Possible directions include:

- stop the failed ritual
- recover knowledge
- destroy the core
- rescue someone
- another objective

### 3. Eclipse Ritual

Confirm whether the failed Eclipse Ritual becomes part of the final story.

If yes, define:

- its original purpose
- who performed it
- why it failed

### 4. Final Boss Identity

Choose one direction:

- Keep Boss Knight and do not use Fallen Archivist.
- Reinterpret Boss Knight as the Fallen Archivist.
- Keep `boss_knight` as the gameplay/config ID while using Fallen Archivist as a story title.

### 5. Enemy Identity Mapping

Choose whether to:

- preserve all current live enemy identities
- adopt selected identities from the Enemy System Design Document
- map design identities onto current live IDs without changing mechanics

### 6. Meaning of "The Fall of Pantheons"

Define what **Pantheons** refers to and whether it connects to:

- the Astral Archives
- the Eclipse Ritual
- the archive core

### 7. Five Card Schools

Confirm whether the following five Round 2 schools are part of the official world lore:

- Guardian Arts
- Astral Magic
- Corrupted Alchemy
- Ruin Survival
- Forbidden Rituals

Also confirm whether the player discovers or learns these traditions while progressing through the archive.

### 8. Chance Encounters

Choose whether to:

- leave current encounter flavour unchanged for Sprint 3, or
- later reskin encounter text to match the archive setting

## Next Step

Once these decisions are approved, Team 6 can safely write:

- the five school background descriptions
- 26 card lore entries
- Card Discovery unlock text
- the four final cutscene scripts

without creating conflicting story canon.

Related page:

- [Sprint 3 Story Outline](Sprint-3-Story-Outline)