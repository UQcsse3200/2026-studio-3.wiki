# Sprint 3 Lore Source Inventory

Authors: Ziqin Sun (Member 4) + hezhenyu (Member 1)  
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

The story preserves them; no rename or mechanical change is proposed.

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

For Sprint 3, they remain unchanged unless a later story reskin is approved.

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

These are the gaps the Sprint 3 story was written to fill. Section E shows how each one is answered.

The game and Wiki did not previously define:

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

These conflicts are stated explicitly rather than hidden:

1. The live boss is named **Boss Knight**, while the design document uses **Fallen Archivist**.
2. The live normal enemies are Lesser Shade, Bone Crawler and Dark Acolyte, while the design document contains Blade Disciple and Arcane Apprentice.
3. The game title is **The Fall of Pantheons**, while most Team 6 flavour currently focuses on a single ruined archive.
4. Chance encounters currently resemble a generic journey, while the combat and card flavour increasingly suggest a single archive crawl.

## E. How These Gaps Are Now Addressed

The gaps in section C are answered by the proposed story on the [Sprint 3 Story Outline](Sprint-3-Story-Outline) page.

| Gap | Proposed answer (Story Outline §2) |
| --- | --- |
| Player identity | The head archivist who performed the Eclipse Ritual, waking with no memory each loop |
| Why the player enters / must reach the core | They believe they must finish the ritual and bring the pantheon back |
| What the Eclipse Ritual was | An attempt to turn time back to before the pantheon fell |
| Who performed it, and why it failed | The head archivist; instead of rewinding, time folded at the core and the archive began to repeat |
| What "Pantheons" refers to | The fallen pantheon whose knowledge the archive holds |
| Boss Knight vs Fallen Archivist | The same being: the player's own future self. `boss_knight` stays as the config ID; Fallen Archivist is a story title only |
| Why five schools appear in one run | They are techniques learned in earlier loops and recovered from the archive's records |
| Cutscene text | Draft captions in Story Outline §6 |
| Per-card lore and Card Discovery text | Not yet written; held until the story is approved |

Conflicts in section D are handled as follows:

1. **Boss naming** — story title only, no ID or sprite change.
2. **Enemy naming** — live names kept; the design-document roster is not adopted.
3. **Title vs archive flavour** — the title refers to the fall the archive was built to remember, and the Eclipse was an attempt to undo it.
4. **Chance encounters** — left unchanged for Sprint 3; a reskin can be considered later.

## Feedback

Comments on the story itself belong on the [Sprint 3 Story Outline](Sprint-3-Story-Outline) page.

If anything on this page is wrong or out of date — a source, a card ID, an enemy description — please tell Team 6 so the inventory stays accurate.

Related page:

- [Sprint 3 Story Outline](Sprint-3-Story-Outline)