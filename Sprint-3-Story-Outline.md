# Sprint 3 Story Outline

## The Fall of Pantheons

Authors: Ziqin Sun (Member 4) + Zhenyu He / Vincent (Member 1)  
Status: **Draft for committee review**

> Existing implementation, design-only material, and new Sprint 3 proposals are separated below.
>
> Unselected options are **not canon**.
>
> Final per-card lore, Card Discovery text, and cutscene text will not be published as canon until the committee confirms the key story decisions.

Related page:

- [Sprint 3 Lore Source Inventory](Sprint-3-Lore-Source-Inventory)

---

## 1. Confirmed Existing Lore

Unless the committee explicitly replaces a live asset:

- The game is called **The Fall of Pantheons**.
- The primary dungeon is presented as an archive / ruin.
- Existing UI includes **CARD ARCHIVE** and **ENEMY ARCHIVE**.
- The shared visual language uses brass, indigo, amber, astrolabes, and ruined halls.
- The live enemy roster is:
  - Lesser Shade
  - Bone Crawler
  - Dark Acolyte
  - Tomb Guardian
  - Void Knight
  - Boss Knight
- The card library contains six Sprint 1 baseline cards and five Round 2 card schools.
- **Astral Archives**, **Eclipse Ritual**, and **Fallen Archivist** appear in existing design documentation, but are not all reflected directly in the current live configuration.
- The meaning of **Pantheons** in the game title is not currently defined by the live game or published card lore.

---

## 2. Proposed Core Story

**NEW — requires committee approval.**

The player descends through the proposed **Astral Archives** after a failed **Eclipse Ritual**.

The archive still preserves a catalogue of old techniques and knowledge: wards, star-magic, poisoned inks, ruin-craft, and forbidden oaths.

The run leads deeper through that catalogue toward the archive core, where its final guardian still obeys an order that survived the collapse.

The exact meaning of **Pantheons**, the purpose of the Eclipse Ritual, and the identity of the player remain committee decisions.

Team 6 preference is to keep gameplay IDs unchanged and use design-document identities only as story titles where approved.

---

## 3. Opening

### Draft Caption

> The Eclipse failed.  
> The old names do not answer.  
> Only the Astral Archives still hold their traces —  
> on shelves, in wards, in things that should not walk.  
> You descend. Recover what still obeys. Do not become another entry.

This wording is intentionally neutral regarding:

- the player's identity
- the exact purpose of the Eclipse Ritual
- the meaning of "Pantheons"
- the final boss identity

---

## 4. Archive Progression

Existing gameplay follows:

`map nodes → battles / chance encounters / shop → boss`

Proposed story framing:

### Outer Stacks

Primary enemies:

- Lesser Shade
- Bone Crawler
- Dark Acolyte

The player discovers that the archive is still active despite the collapse.

### Sealed Wings

Primary enemies:

- Tomb Guardian
- Void Knight

The five Round 2 card schools begin to appear as recovered archive traditions once card acquisition and Card Discovery are integrated.

### Core

Final encounter:

- Boss Knight

The final boss identity depends on the committee decision described below.

Chance encounters remain mechanically unchanged during Sprint 3 unless a separate story reskin is approved.

---

## 5. Final Boss Setup

Current implementation:

```text
boss_knight
Boss Knight
"The final guardian of the ruins"
```

### Proposed Interpretation

Treat the live Boss Knight as the **Fallen Archivist** in story terms while retaining `boss_knight` as the gameplay/config ID.

This avoids unnecessary enemy-ID or sprite changes during Sprint 3.

This proposal is **not confirmed canon**.

### Pre-Boss Caption Draft

> The core door remembers its last order:  
> no intruder may pass.  
> Beyond it, the guardian who once kept the archive in order  
> still keeps that order with a sword.

If the committee confirms that Boss Knight is the Fallen Archivist, the final wording may identify the Archivist directly.

---

## 6. Victory

### Draft Caption

> The command breaks.  
> The shelves go quiet.  
> You leave with what the archive could still teach —  
> and with the knowledge that the archive  
> remembers longer than its keepers.

This version does not depend on a specific explanation of the Eclipse Ritual or the meaning of "Pantheons".

---

## 7. Defeat

### Draft Caption

> The core accepts another record.  
> Your name is copied down.  
> The guardian returns to its post.  
> The archive remains unchanged.

This replaces the earlier line `"The Eclipse remains unfinished"` so that the Defeat caption does not contradict the Opening or assume a specific interpretation of the Eclipse Ritual.

---

## 8. Key Decisions and Proposed Lore

The following decisions must be confirmed before the final story, card lore, and Card Discovery text are treated as canon.

### 8.1 Player Identity

Choose one.

#### Option A — Last Junior Archivist

The player previously worked in the archive and survived the collapse.

Advantages:

- strongly connects the player to the CARD ARCHIVE concept
- easily explains recognising or recovering catalogue entries
- creates a direct connection to archive history

Open issue:

- requires a reason the player has combat ability

**Team 6 preference: Option A**

#### Option B — Outside Relic Hunter

The player enters after the collapse to recover surviving relics or knowledge.

Advantages:

- naturally treated as an intruder
- fits repeated roguelike runs
- does not require the player to have belonged to archive staff

Open issue:

- weaker explanation for knowledge of all five card schools

#### Option C — Failed Ritualist

The player participated in the Eclipse Ritual and survived.

Advantages:

- gives the player a strong personal connection to the central event
- provides clear motivation for Victory and Defeat scenes

Open issue:

- may overlap too strongly with the final boss or make the story unnecessarily complex

---

### 8.2 Archive Objective

Why must the player reach the archive core?

Possible directions include:

- stop or contain the consequences of the failed ritual
- recover important knowledge
- destroy or disable the archive core
- rescue someone
- investigate what remains in the core
- another committee-approved objective

This decision should be compatible with the selected player identity.

---

### 8.3 Eclipse Ritual

Choose one.

#### Option A — Binding Ritual

The ritual was intended to bind or contain whatever power the archive was built to preserve.

Its failure caused techniques, magical knowledge, and corrupted effects to spread through the archive.

#### Option B — Restoration Ritual

The ritual attempted to call back or restore what had been lost through the archive core.

It failed and contributed to the collapse of the archive.

If the Fallen Archivist concept is also approved, the ritual may explain the Archivist becoming bound to the core.

#### Option C — Leave Unexplained

Sprint 3 only establishes that:

> The Eclipse failed.

Its exact purpose remains intentionally unknown.

This is the lowest-risk option if the committee wants short atmospheric captions rather than detailed lore.

---

### 8.4 Final Boss

Choose one.

#### Option A — Boss Knight = Fallen Archivist in Story

Keep:

```text
boss_knight
Boss Knight
```

as the gameplay/config identity.

Use **Fallen Archivist** as the story identity or title.

No enemy-ID change is required.

**Team 6 preference: Option A**

#### Option B — Rename the Live Boss

Rename the live enemy to Fallen Archivist.

This requires coordination outside the current Team 6 story scope.

#### Option C — Do Not Use Fallen Archivist

Keep Boss Knight as the only final-boss identity.

The Fallen Archivist remains unused design material.

---

### 8.5 Enemy Mapping

Choose one.

#### Option A — Keep Live Enemy Names

Use the existing enemy IDs and names and only add compatible story context.

Current / proposed interpretations:

- **Dark Acolyte** — corrupted archive devotee  
  Supported by the current bestiary.
- **Tomb Guardian** — archive sentinel or door-ward  
  Consistent with the current sentinel role.
- **Void Knight** — fallen archive knight  
  Consistent with the current "fallen warrior" description.
- **Lesser Shade** — proposed remnant associated with damaged archive records  
  New story proposal.
- **Bone Crawler** — proposed scavenger inhabiting collapsed archive stacks  
  New story proposal.

**Team 6 preference: Option A**

#### Option B — Replace Live Names

Use identities from the older Enemy System Design Document.

This would require implementation work outside the current Team 6 story task.

---

### 8.6 Meaning of "The Fall of Pantheons"

The current game title is existing, but the story does not yet define what **Pantheons** means.

The committee should decide whether it refers to:

- literal gods or divine beings
- a historical group or order represented by the archive
- multiple traditions, powers, or entities catalogued by the archive
- a symbolic title that does not require direct explanation during Sprint 3
- another approved interpretation

Until this is confirmed, final story text should not assume that "Pantheons" directly means gods.

---

### 8.7 Five Card Schools

The five Round 2 school names already exist.

The proposed world-lore origins are described in Section 9.

The committee should:

- approve the proposed origins
- request revisions
- reject the proposal and provide another direction

The six Sprint 1 cards remain the baseline set and are not treated as a sixth story school.

---

### 8.8 Chance Encounters

Current chance encounters are mechanically implemented but use generic adventure flavour.

Choose one direction:

#### Option A — Leave Unchanged for Sprint 3

Do not connect the current Shrine, Healing Spring, Forgotten Cache, Wandering Healer, Flooded Crossing, Abandoned Mine, or Roadside Riddle directly to the main archive story.

#### Option B — Reskin Later

Keep their mechanics but later rewrite their flavour text to better match the archive setting.

This is not required before the core story outline can be approved.

---

## 9. Proposed Five School Origins

**NEW — committee decision: approve / revise / reject**

### Guardian Arts

Combat drills and defensive techniques preserved by the archive's door-wards and tomb sentinels.

### Astral Magic

Star-catalogue rites built around orbital patterns, rifts, and controlled celestial energy.

### Corrupted Alchemy

Inks, flasks, venoms, and compounds derived from spoiled or corrupted archive materials.

### Ruin Survival

Improvised survival techniques using rubble, salves, damaged wards, and supplies recovered from the ruined archive.

### Forbidden Rituals

Oaths and dangerous rites that bind the user to the archive or to powers preserved within it.

### Sprint 1 Baseline

The six Sprint 1 cards represent basic combat and survival techniques known before the deeper archive schools are discovered.

They are not treated as a sixth school.

---

## 10. Card Discovery / Story Integration Notes

Card Discovery implementation is owned by **Member 1**.

Member 4 does **not** implement the discovery service itself.

Member 4 provides:

- approved background lore
- Card Discovery unlock text
- consistent terminology across the 26-card library
- final cutscene text
- cutscene background visual material
- final display/readability verification where required

Per-card lore and Card Discovery text will only be finalised after the committee confirms the story decisions in this outline.

The six Sprint 1 baseline cards and the five Round 2 schools should use the same approved story framework so that Card Discovery text remains consistent across the full 26-card library.

Ray is following **Plan A** and owns:

- runtime card-face information rendering
- cutscene rendering / UI implementation

Member 4 provides the approved text and visual background assets for those interfaces.

Final display verification will take place after the Sprint 3 acquisition routes allow the new cards to appear through normal gameplay.

### Work After Approval

After the committee confirms the story direction, Team 6 can proceed with:

- final five-school background descriptions
- 26 card background lore entries
- Card Discovery unlock text
- final Opening cutscene text
- final pre-boss cutscene text
- final Victory cutscene text
- final Defeat cutscene text
- cutscene background artwork
- final in-game story and card-display verification

Until approval is recorded, new per-card lore remains draft material only.

---

## 11. Committee Confirmation

Please return the following decisions.

```text
1. Player Identity
   A / B / C

2. Archive Objective
   Why must the player reach the archive core?
   _______________________________________________

3. Eclipse Ritual
   A / B / C

4. Final Boss
   A / B / C

5. Enemy Mapping
   A / B

6. Meaning of "The Fall of Pantheons"
   _______________________________________________

7. Five School Origins
   Approve / Revise / Reject

8. Chance Encounters
   Leave unchanged for Sprint 3 / Reskin later
```

Until these decisions are confirmed, Team 6 will not treat the proposed story, per-card lore, or Card Discovery text as final canon.