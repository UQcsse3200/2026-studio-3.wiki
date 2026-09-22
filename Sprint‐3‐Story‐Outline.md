# Sprint 3 Story Outline

## The Fall of Pantheons

Authors: Ziqin Sun (Member 4) + Zhenyu He / Vincent (Member 1)  
Status: **Draft for committee review**

> Existing lore and new Sprint 3 proposals are separated below.
>
> Unselected options are **not canon**.
>
> Final per-card lore and cutscene text will not be published as canon until the committee confirms the key story decisions.

Related page:

- [Sprint 3 Lore Source Inventory](Sprint-3-Lore-Source-Inventory)

## 1. Confirmed Existing Lore

Unless the committee explicitly replaces a live asset:

- The game is called **The Fall of Pantheons**.
- The primary dungeon is presented as an archive / ruin.
- Existing UI includes **CARD ARCHIVE** and **ENEMY ARCHIVE**.
- The shared visual language uses brass, indigo, amber, astrolabes and ruined halls.
- The live enemy roster is:
  - Lesser Shade
  - Bone Crawler
  - Dark Acolyte
  - Tomb Guardian
  - Void Knight
  - Boss Knight
- The card library contains six Sprint 1 baseline cards and five Round 2 card schools.
- **Astral Archives**, **Eclipse Ritual**, and **Fallen Archivist** appear in existing design documentation, but are not all reflected directly in the current live configuration.

## 2. Proposed Core Story

**NEW — requires committee approval.**

The player descends through the Astral Archives after a failed Eclipse Ritual.

The pantheon no longer answers, but the archive still preserves its catalogue: wards, star-magic, poisoned inks, ruin-craft, and forbidden oaths.

The run leads deeper through that catalogue toward the archive core, where its final guardian still obeys an order that survived the collapse.

Team 6 preference is to keep gameplay IDs unchanged and use design-document identities only as story titles where approved.

## 3. Opening

### Draft Caption

> The Eclipse is over.  
> The pantheon does not answer.  
> Only the Astral Archives still hold their names —  
> on shelves, in wards, in things that should not walk.  
> You descend. Recover what still obeys. Do not become another entry.

This wording is intentionally neutral regarding the player's identity and the exact purpose of the Eclipse Ritual.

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

## 5. Final Boss Setup

Current implementation:

```text
boss_knight
Boss Knight
"The final guardian of the ruins"
```

### Proposed Interpretation

Treat the live Boss Knight as the **Fallen Archivist** in story terms while retaining `boss_knight` as the gameplay/config ID.

This would avoid unnecessary enemy-ID or sprite changes during Sprint 3.

This proposal is **not confirmed canon**.

### Pre-Boss Caption Draft

> The core door remembers its last order:  
> no intruder may pass.  
> Beyond it, the guardian who once kept the archive in order  
> still keeps that order with a sword.

If the committee confirms that Boss Knight is the Fallen Archivist, the final wording may identify the Archivist directly.

## 6. Victory

### Draft Caption

> The command breaks.  
> The shelves go quiet.  
> You leave with what the archive could still teach —  
> and with the knowledge that the archive  
> remembers longer than its keepers.

## 7. Defeat

### Draft Caption

> The core accepts another record.  
> Your name is copied down.  
> The guardian returns to its post.  
> The Eclipse remains unfinished.

## 8. Key Decisions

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

- strongest personal connection to the central event
- gives clear motivation for Victory and Defeat scenes

Open issue:

- may overlap too strongly with the final boss or make the story unnecessarily complex

### 8.2 Eclipse Ritual

Choose one.

#### Option A — Binding Ritual

The ritual was intended to keep the pantheon bound within the archive.

Its failure caused techniques, magical knowledge and corrupted effects to escape into the archive.

#### Option B — Restoration Ritual

The ritual attempted to call or restore the pantheon using the archive core.

It failed and contributed to the destruction of the archive.

#### Option C — Leave Unexplained

Sprint 3 only establishes that:

> The Eclipse failed.

The detailed purpose remains intentionally unknown.

### 8.3 Final Boss

Choose one.

#### Option A — Boss Knight = Fallen Archivist in Story

Keep:

```text
boss_knight
Boss Knight
```

as the gameplay/config identity.

Use **Fallen Archivist** as the story identity.

**Team 6 preference: Option A**

#### Option B — Rename the Live Boss

Rename the live enemy to Fallen Archivist.

This requires coordination outside Team 6 story scope.

#### Option C — Do Not Use Fallen Archivist

Keep Boss Knight as the only final-boss identity.

### 8.4 Enemy Mapping

#### Option A — Keep Live Enemy Names

Use existing names and only add compatible story context.

Examples:

- Dark Acolyte — corrupted archive devotee
- Tomb Guardian — archive sentinel / door-ward
- Void Knight — fallen archive knight
- Lesser Shade — proposed remnant of damaged archive records
- Bone Crawler — proposed scavenger of collapsed archive stacks

**Team 6 preference: Option A**

#### Option B — Replace Live Names

Use the older Enemy System Design roster.

This would require implementation work outside the current Team 6 story task.

## 9. Proposed Five School Origins

Committee decision: **approve / revise / reject**

### Guardian Arts

Combat drills and defensive techniques preserved by the archive's door-wards and tomb sentinels.

### Astral Magic

Star-catalogue rites built around orbital patterns, rifts and controlled celestial energy.

### Corrupted Alchemy

Inks, flasks and venoms derived from spoiled or corrupted archive materials.

### Ruin Survival

Improvised survival techniques using rubble, salves, damaged wards and remaining supplies.

### Forbidden Rituals

Oaths and dangerous rites that bind the user directly to the archive or its remaining power.

### Sprint 1 Baseline

The six starter cards represent basic combat and survival techniques known before the player discovers the deeper archive schools.

## 10. Committee Confirmation

Please return:

```text
1. Player = A / B / C

2. Why must the player reach the archive core?
   ______________________________

3. Eclipse Ritual = A / B / C

4. Final Boss = A / B / C

5. Enemy Mapping = A / B

6. Five School Origins = Approve / Revise

7. "Astral Archives" as official setting name = Yes / No

8. Chance Encounters = Leave unchanged / Reskin later

9. Tone = Approve / Revise
```

## 11. Work After Approval

After committee approval, Team 6 will proceed with:

- final five-school background descriptions
- 26 card background lore entries
- Card Discovery unlock text
- final Opening cutscene text
- final pre-boss cutscene text
- final Victory cutscene text
- final Defeat cutscene text
- cutscene background artwork

Until these decisions are confirmed, new per-card lore remains draft material only.