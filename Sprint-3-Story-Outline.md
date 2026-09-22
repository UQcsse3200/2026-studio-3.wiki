# Sprint 3 Story Outline

**The Fall of Pantheons**

**Authors:** Ziqin Sun (Member 4) + hezhenyu (Member 1)
**Status:** Draft for committee review

Existing lore and new Sprint 3 proposals are separated below.

Unselected options are not canon.

Final per-card lore and cutscene text will not be published as canon until the committee confirms the key story decisions.

Related page: [[Sprint 3 Lore Source Inventory]]

---

## 1. Confirmed Existing Lore

Unless the committee explicitly replaces a live asset:

- The game is called *The Fall of Pantheons*.
- The primary dungeon is presented as an archive / ruin.
- Existing UI includes CARD ARCHIVE and ENEMY ARCHIVE.
- The shared visual language uses brass, indigo, amber, astrolabes and ruined halls.
- The live enemy roster is:
  - Lesser Shade
  - Bone Crawler
  - Dark Acolyte
  - Tomb Guardian
  - Void Knight
  - Boss Knight
- The card library contains six Sprint 1 baseline cards and five Round 2 card schools.
- Astral Archives, Eclipse Ritual, and Fallen Archivist appear in existing design documentation, but are not all reflected directly in the current live configuration.

---

## 2. Proposed Core Story

**NEW — requires committee approval.**

The player descends through the Astral Archives after a failed Eclipse Ritual.

The pantheon no longer answers, but the archive still preserves its catalogue: wards, star-magic, poisoned inks, ruin-craft, and forbidden oaths.

The run leads deeper through that catalogue toward the archive core, where its final guardian still obeys an order that survived the collapse.

Team 6 preference is to keep gameplay IDs unchanged and use design-document identities only as story titles where approved.

An alternative time-loop version is proposed as Option D in 8.1 and 8.2.

---

## 3. Full Story (Narrative Form)

**NEW — requires committee approval.** This section is the narrative version of 8.1 Option D and 8.2 Option D. It applies only if both are chosen. It is written as prose for readability; the formal options and their trade-offs remain in section 8.

### The Fall

The pantheon fell. How they fell is deliberately left outside this sprint's scope; the story treats it as a fact the world has already absorbed.

The Astral Archives held everything the pantheon left behind: ward drills, star-catalogue rites, alchemical inks, salvage craft, binding oaths. All of it indexed, shelved, and kept.

The archive's head archivist did not accept the loss. At the archive core, they performed a rite meant to turn time back to before the fall. They called it the Eclipse.

It failed. Time did not rewind. It folded at the core, and the archive began to repeat. The wards, the records and the guardians kept running without anything left to serve — which is what the player now fights.

### The Player

The player is that archivist.

Each loop begins the same way: waking in the outer stacks with no memory, holding a catalogue written in handwriting they do not recognise as their own. They know only that they must go down, reach the core, and finish what was started there.

That belief — finish the ritual, bring the pantheon back — is the player's motivation for the whole run.

### The Descent

**Outer stacks.** Lesser Shade, Bone Crawler and Dark Acolyte. The archive is ruined but not dead; something still moves in it.

**Sealed rooms.** Tomb Guardian and Void Knight hold rooms deeper in, scattered along the way down rather than forming a separate wing.

Along the descent the player recovers the five archive traditions from shops and chance encounters — Guardian Arts, Astral Magic, Corrupted Alchemy, Ruin Survival, Forbidden Rituals. In story terms these are not new discoveries: they are techniques the archivist learned in earlier loops and lost with each reset, recovered from the archive's own records.

The six Sprint 1 cards are what the body still remembers after the memory is gone.

### The Core

At the core door stands the final guardian.

He is the same archivist, from a later loop. He reached the core, learned what the player has not yet learned — that completing the Eclipse is what broke time, and completing it again would only deepen the fold — and chose to stay.

He gave one last order, to himself: no one reaches the core again. Not even an earlier version of himself.

So the fight is not between a hero and a villain. It is one person trying to finish the rite and another who has already understood why it must never be finished, and cannot explain it to someone who will forget by the next loop.

### Endings

**Victory.** The guardian falls and the order passes to the player. They understand, finally, what he was waiting for, take up the sword and turn to face the door. Far above, someone wakes in the outer stacks.

**Defeat.** The core records another name, next to all the others. Every one of them is the player's. The archive turns back, and the player wakes in the outer stacks.

Both endings return to the opening. The loop is the story, and each run is one turn of it.

### Theme

The gods are gone. The archive remembers them, and it remembers you — every attempt, every failure, every name. Being remembered is not the same as being saved.

---

## 4. Archive Progression

Existing gameplay follows:

map nodes → battles / chance encounters / shop → boss

Proposed story framing:

### Outer Stacks

Primary enemies:

- Lesser Shade
- Bone Crawler
- Dark Acolyte

The player discovers that the archive is still active despite the collapse.

### Sealed Rooms

Elite encounters:

- Tomb Guardian
- Void Knight

Elite nodes are placed at random on nodes above the first layer (`NodePoolGenerator.java:44-76`), not in a fixed map stage. In story terms they are sealed rooms deeper in the archive, not a separate wing.

The five Round 2 card schools are recovered as archive traditions as the player finds them in shops and chance encounters. Card Discovery (section 10) makes this visible in CARD ARCHIVE.

### Core

Final encounter:

- Boss Knight

The final boss identity depends on the committee decision described below.

Chance encounters remain mechanically unchanged during Sprint 3 unless a separate story reskin is approved.

---

## 5. Final Boss Setup

Current implementation:

- `boss_knight`
- Boss Knight
- "The final guardian of the ruins"

### Proposed Interpretation

Treat the live Boss Knight as the Fallen Archivist in story terms while retaining `boss_knight` as the gameplay/config ID.

This would avoid unnecessary enemy-ID or sprite changes during Sprint 3.

This proposal is not confirmed canon.

### Pre-Boss Caption Draft

    The core door remembers its last order:
    no intruder may pass.
    Beyond it, the guardian who once kept the archive in order
    still keeps that order with a sword.

If the committee confirms that Boss Knight is the Fallen Archivist, the final wording may identify the Archivist directly.

---

## 6. Victory

### Draft Caption

    The command breaks.
    The shelves go quiet.
    You leave with what the archive could still teach —
    and with the knowledge that the archive
    remembers longer than its keepers.

---

## 7. Defeat

### Draft Caption

    The core accepts another record.
    Your name is copied down.
    The guardian returns to its post.
    The Eclipse remains unfinished.

---

## 8. Key Decisions

### 8.1 Player Identity

Choose one.

**Option A — Last Junior Archivist**

The player previously worked in the archive and survived the collapse.

Advantages:

- strongly connects the player to the CARD ARCHIVE concept
- easily explains recognising or recovering catalogue entries
- creates a direct connection to archive history

Open issue:

- requires a reason the player has combat ability

Team 6 preference: Option A

**Option B — Outside Relic Hunter**

The player enters after the collapse to recover surviving relics or knowledge.

Advantages:

- naturally treated as an intruder
- fits repeated roguelike runs
- does not require the player to have belonged to archive staff

Open issue:

- weaker explanation for knowledge of all five card schools

**Option C — Failed Ritualist**

The player participated in the Eclipse Ritual and survived.

Advantages:

- strongest personal connection to the central event
- gives clear motivation for Victory and Defeat scenes

Open issue:

- may overlap too strongly with the final boss or make the story unnecessarily complex

**Option D — The Archivist in the Loop**

The player is the head archivist who performed the Eclipse Ritual, waking in the outer stacks at the start of each loop with no memory.

Advantages:

- turns roguelike restarts into part of the story
- gives a clear reason to reach the core: the player believes they must complete the ritual
- makes the final boss personal without changing any enemy ID

Open issue:

- must be chosen together with 8.2 Option D

### 8.2 Eclipse Ritual

Choose one.

**Option A — Binding Ritual**

The ritual was intended to keep the pantheon bound within the archive.

Its failure caused techniques, magical knowledge and corrupted effects to escape into the archive.

**Option B — Restoration Ritual**

The ritual attempted to call or restore the pantheon using the archive core.

It failed and contributed to the destruction of the archive.

**Option C — Leave Unexplained**

Sprint 3 only establishes that:

> The Eclipse failed.

The detailed purpose remains intentionally unknown.

**Option D — Time Loop**

The pantheon fell. The Eclipse Ritual was an attempt to turn time back to before that fall. It failed and folded time at the archive core, trapping the archive in a repeating loop.

Rules kept deliberately simple: one loop, no parallel timelines, the past cannot be changed.

This option gives *The Fall of Pantheons* a direct meaning. It must be chosen together with 8.1 Option D.

### 8.3 Final Boss

Choose one.

**Option A — Boss Knight = Fallen Archivist in Story**

Keep:

- `boss_knight`
- Boss Knight

as the gameplay/config identity.

Use Fallen Archivist as the story identity.

If 8.1 and 8.2 Option D are chosen, the Fallen Archivist is the player's future self: an earlier loop reached the core, learned that completing the ritual is what broke time, and stayed to guard it. The order "no intruder may pass" is one the Archivist gave to themselves.

Team 6 preference: Option A

**Option B — Rename the Live Boss**

Rename the live enemy to Fallen Archivist.

This requires coordination outside Team 6 story scope.

**Option C — Do Not Use Fallen Archivist**

Keep Boss Knight as the only final-boss identity.

### 8.4 Enemy Mapping

**Option A — Keep Live Enemy Names**

Use existing names and only add compatible story context.

Examples:

- Dark Acolyte — corrupted archive devotee
- Tomb Guardian — archive sentinel / door-ward
- Void Knight — fallen archive knight
- Lesser Shade — proposed remnant of damaged archive records
- Bone Crawler — proposed scavenger of collapsed archive stacks

Team 6 preference: Option A

**Option B — Replace Live Names**

Use the older Enemy System Design roster.

This would require implementation work outside the current Team 6 story task.

### 8.5 Option D Caption Set

Used only if 8.1 and 8.2 Option D are both chosen. Otherwise the neutral captions in sections 3, 5, 6 and 7 apply.

**Opening**

    The pantheon fell.
    Someone in the archive tried to undo it. They called it the Eclipse.
    Time folded at the core, and the archive began to repeat.
    You wake in the outer stacks with a catalogue in your own handwriting.
    Descend. Something below is waiting for you. It always has been.

**Before Final Boss**

    The core door knows your step.
    Beyond it, the guardian raises its sword —
    older, scarred, and wearing your face.
    It gave the last order: no one reaches the core again.
    Not even you.

**Victory**

    The guardian falls, and the order passes to you.
    Now you know why it waited.
    Someone will come. Someone always does.
    You take up the sword and face the door.
    Far above, someone wakes in the outer stacks.

**Defeat**

    The core accepts another record.
    Your name is copied down, beside all the others.
    Every one of them is yours.
    The archive turns back.
    You wake in the outer stacks.

Gameplay fit:

- each run is one loop
- card and enemy discovery carried across runs represents the archive remembering earlier loops
- the five schools are techniques learned in earlier loops and recovered from the archive
- the six Sprint 1 cards are basic techniques the player still knows after losing their memory

---

## 9. Proposed Five School Origins

Committee decision: approve / revise / reject

**Guardian Arts**
Combat drills and defensive techniques preserved by the archive's door-wards and tomb sentinels.

**Astral Magic**
Star-catalogue rites built around orbital patterns, rifts and controlled celestial energy.

**Corrupted Alchemy**
Inks, flasks and venoms derived from spoiled or corrupted archive materials.

**Ruin Survival**
Improvised survival techniques using rubble, salves, damaged wards and remaining supplies.

**Forbidden Rituals**
Oaths and dangerous rites that bind the user directly to the archive or its remaining power.

**Sprint 1 Baseline**
The six starter cards represent basic combat and survival techniques known before the player discovers the deeper archive schools.

---

## 10. Card Discovery and Integration Notes

Author: hezhenyu

### Scope

Studio Sprint 3 sheet assigns Team 6: "Cards are only shown in the library when seen for the first time." Team 5 owns the parallel enemy feature. Discovery is a mechanic and does not depend on the lore decisions above.

### Current state (origin/main, last local fetch)

- CARD ARCHIVE lists every card from `CardConfigLoader.loadCards()` with no seen/unlocked filter (`CardLibraryDisplay.java:149-177`). Card Discovery is not implemented yet.
- ENEMY ARCHIVE already has discovery: `BestiaryService` tracks each enemy as LOCKED / ENCOUNTERED / DEFEATED (`BestiaryService.java:73-87, 200-233`), and locked entries display as UNDISCOVERED (`BestiaryDisplay.java:300-317`). Progress is written into save slots via `ProgressSaveData` and restored on load (`GameStateSnapshotProvider.java:117-125`, `SaveGameRestoreService.java:264-267`).
- Card acquisition routes:
  - Shop: up to three distinct cards from all registered cards, with no starter-deck restriction, so Round 2 cards are eligible (`ShopInventoryGenerator.java:42-97`).
  - Chance encounters: `cardRewardId` in `chanceEncounters.json`.
  - Battle rewards give gold and an item, not cards (`RewardService.java:19-24`, `RewardGenerator.java:37-46`).

### Proposed design (for confirmation)

- Mirror the Bestiary: a card discovery service with LOCKED / SEEN states, keyed by stable card IDs.
- "Seen" = a card appears in the starting deck, as a shop offer, or as a chance-encounter card reward.
- The six Sprint 1 cards start as SEEN.
- Locked cards use the same presentation as ENEMY ARCHIVE locked entries, plus an "N / 26 discovered" counter.
- Card discovery progress is saved alongside bestiary progress in `ProgressSaveData`.

### Lore text

- No per-card lore is added to `cards.json` until the committee approves it.
- If approved, lore becomes an optional card config field; `CardConfig`, `CardValidator` and tests are updated in the same change, and `cards.json` remains the single config file.

### Cross-team dependencies

- Save system owner: adding card progress to `ProgressSaveData` changes the save format; schema version handling must be agreed.
- Shop and chance-encounter owners: "seen" must be recorded when offers and rewards are generated.
- Team 5 (Debug Terminal): `giveitem` accepts `ItemType` only (`GiveItemCommand.java:10-42`). A givecard / unlock command would provide a demo entry point. A test entry point is not proof of production acquisition.
- Live combat: `CardEffectHandler` has no SUNDER or PIERCE case on main, so Unseal the Breach and Poison Blade can be bought but those effects are dropped in live combat. A fix exists on `fix/live-handler-sunder-pierce` and is not yet merged.

### Verification plan

- Unit tests: a card becomes SEEN the first time it is shown; the starter six start as SEEN; discovery survives save and load.
- Manual check: a new game shows 6 / 26; a shop offer unlocks that card in CARD ARCHIVE.

---

## 11. Committee Confirmation

Please return:

1. Player = A / B / C / D
2. Why must the player reach the archive core? ______________________________ (answered by Option D if chosen)
3. Eclipse Ritual = A / B / C / D (D must match Player = D)
4. What "Pantheons" refers to = ______________________________ (answered by Option D if chosen)
5. Final Boss = A / B / C
6. Enemy Mapping = A / B
7. Five School Origins = Approve / Revise
8. "Astral Archives" as official setting name = Yes / No
9. Chance Encounters = Leave unchanged / Reskin later
10. Tone = Approve / Revise
11. Card "seen" = Shown (deck / shop / encounter) / Acquired only

---

## 12. Work After Approval

After committee approval, Team 6 will proceed with:

- final five-school background descriptions
- 26 card background lore entries
- Card Discovery implementation and unlock text
- final Opening cutscene text
- final pre-boss cutscene text
- final Victory cutscene text
- final Defeat cutscene text
- cutscene background artwork

Until these decisions are confirmed, new per-card lore remains draft material only.
