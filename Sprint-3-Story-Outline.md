# Sprint 3 Story Outline

**The Fall of Pantheons**

**Authors:** Ziqin Sun (Member 4) + hezhenyu (Member 1)
**Status:** Draft for committee review

This page proposes the Sprint 3 story. Existing implementation and new proposals are separated.

Nothing here is canon until the committee approves it, and nothing here requires an enemy ID, sprite or mechanic change.

Related page: [Sprint 3 Lore Source Inventory](Sprint-3-Lore-Source-Inventory)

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
- Astral Archives, Eclipse Ritual and Fallen Archivist appear in existing design documentation, but are not all reflected directly in the current live configuration.

---

## 2. The Story

**NEW — requires committee approval.**

### The Fall

The pantheon fell. How they fell is deliberately left outside this sprint's scope; the story treats it as a fact the world has already absorbed.

The Astral Archives held everything the pantheon left behind: ward drills, star-catalogue rites, alchemical inks, salvage craft, binding oaths. All of it indexed, shelved and kept.

The archive's head archivist did not accept the loss. At the archive core, they performed a rite meant to turn time back to before the fall. They called it the Eclipse.

It failed. Time did not rewind. It folded at the core, and the archive began to repeat. The wards, the records and the guardians kept running with nothing left to serve — which is what the player now fights.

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

So the fight is not between a hero and a villain. It is one person trying to finish the rite, and another who has already understood why it must never be finished and cannot explain it to someone who will forget by the next loop.

### Endings

**Victory.** The guardian falls and the order passes to the player. They understand, finally, what he was waiting for, take up the sword and turn to face the door. Far above, someone wakes in the outer stacks.

**Defeat.** The core records another name, next to all the others. Every one of them is the player's. The archive turns back, and the player wakes in the outer stacks.

Both endings return to the opening. The loop is the story, and each run is one turn of it.

### Theme

The gods are gone. The archive remembers them, and it remembers you — every attempt, every failure, every name. Being remembered is not the same as being saved.

---

## 3. How the Story Maps to the Game

| Gameplay | Story |
|---|---|
| Each run restarts from the beginning | One turn of the loop |
| Card and enemy discovery carried across runs | The archive remembers earlier loops |
| Six Sprint 1 cards available from the start | Basic technique the body still remembers |
| Five Round 2 schools found in shops and encounters | Traditions learned in earlier loops, recovered from the records |
| Elite nodes placed at random above the first layer | Sealed rooms scattered deeper in the archive, not a separate wing |
| `boss_knight`, "the final guardian of the ruins" | The archivist's own future self, guarding the door |

No enemy ID, sprite or mechanic changes are required. `boss_knight` and Boss Knight remain the gameplay identity; Fallen Archivist is a story title only.

---

## 4. Enemy Story Context

Live names are kept. Story context is added only where the current bestiary already supports it.

| Enemy | Story context | Basis |
|---|---|---|
| Dark Acolyte | Corrupted archive devotee | current bestiary |
| Tomb Guardian | Archive sentinel / door-ward | current bestiary |
| Void Knight | Fallen archive knight | current bestiary |
| Lesser Shade | Remnant of damaged archive records | proposed |
| Bone Crawler | Scavenger of collapsed archive stacks | proposed |
| Boss Knight | The archivist from a later loop; story title Fallen Archivist | proposed |

---

## 5. The Five Schools

**Guardian Arts** — Combat drills and defensive techniques preserved by the archive's door-wards and tomb sentinels.

**Astral Magic** — Star-catalogue rites built around orbital patterns, rifts and controlled celestial energy.

**Corrupted Alchemy** — Inks, flasks and venoms derived from spoiled or corrupted archive materials.

**Ruin Survival** — Improvised survival techniques using rubble, salves, damaged wards and remaining supplies.

**Forbidden Rituals** — Oaths and dangerous rites that bind the user directly to the archive or its remaining power.

**Sprint 1 baseline** — The six starter cards are basic combat and survival technique, known before the deeper archive schools are recovered.

---

## 6. Cutscene Captions

Drafts. Written short for 16-bit caption length.

### Opening

    The pantheon fell.
    Someone in the archive tried to undo it. They called it the Eclipse.
    Time folded at the core, and the archive began to repeat.
    You wake in the outer stacks with a catalogue in your own handwriting.
    Descend. Something below is waiting for you. It always has been.

### Before the Final Boss

    The core door knows your step.
    Beyond it, the guardian raises its sword —
    older, scarred, and wearing your face.
    It gave the last order: no one reaches the core again.
    Not even you.

### Victory

    The guardian falls, and the order passes to you.
    Now you know why it waited.
    Someone will come. Someone always does.
    You take up the sword and face the door.
    Far above, someone wakes in the outer stacks.

### Defeat

    The core accepts another record.
    Your name is copied down, beside all the others.
    Every one of them is yours.
    The archive turns back.
    You wake in the outer stacks.

---

## 7. Chance Encounters

Chance encounter text is currently generic adventure flavour (shrine, healing spring, flooded crossing) rather than archive-specific.

Proposal: leave it mechanically and textually unchanged for Sprint 3. A reskin can be considered later as a separate item.

---

## 8. Alternatives Considered

Kept for reference. These were the earlier drafts before the loop version.

<details>
<summary>Player identity</summary>

- **Last junior archivist** — worked in the archive, survived the collapse. Connects well to CARD ARCHIVE, but needs a reason the player can fight.
- **Outside relic hunter** — enters after the collapse. Naturally an intruder, but weak explanation for knowing all five schools.
- **Failed ritualist** — took part in the Eclipse and survived. Strong personal stake; the loop version is a development of this.

</details>

<details>
<summary>Eclipse Ritual</summary>

- **Binding ritual** — meant to keep the pantheon bound in the archive; its failure let knowledge and corruption escape.
- **Restoration ritual** — meant to call the pantheon back; it failed and contributed to the archive's destruction.
- **Unexplained** — establish only that the Eclipse failed.

</details>

<details>
<summary>Boss and enemy naming</summary>

- **Rename the live boss** to Fallen Archivist. Requires work outside Team 6 scope.
- **Drop Fallen Archivist** and keep Boss Knight as the only identity.
- **Replace the live enemy roster** with the older Enemy System Design names (Blade Disciple, Arcane Apprentice, Abyss Hound). Requires implementation work outside this task.

</details>

---

## 9. Card Discovery and Integration Notes

Author: hezhenyu

This section is about the Sprint 3 mechanic, not the story. It does not depend on any of the decisions above.

### Scope

The Sprint 3 feature sheet assigns Team 6: "Cards are only shown in the library when seen for the first time." Team 5 owns the parallel enemy feature.

### Current state (origin/main, last local fetch)

- CARD ARCHIVE lists every card from `CardConfigLoader.loadCards()` with no seen/unlocked filter (`CardLibraryDisplay.java:149-177`). Card Discovery is not implemented yet.
- ENEMY ARCHIVE already has discovery: `BestiaryService` tracks each enemy as LOCKED / ENCOUNTERED / DEFEATED (`BestiaryService.java:73-87, 200-233`), and locked entries display as UNDISCOVERED (`BestiaryDisplay.java:300-317`). Progress is written into save slots via `ProgressSaveData` and restored on load (`GameStateSnapshotProvider.java:117-125`, `SaveGameRestoreService.java:264-267`).
- Card acquisition routes:
  - Shop: up to three distinct cards from all registered cards, with no starter-deck restriction, so Round 2 cards are eligible (`ShopInventoryGenerator.java:42-97`).
  - Chance encounters: `cardRewardId` in `chanceEncounters.json`.
  - Battle rewards give gold and an item, not cards (`RewardService.java:19-24`, `RewardGenerator.java:37-46`).

### Proposed design

- Mirror the Bestiary: a card discovery service with LOCKED / SEEN states, keyed by stable card IDs.
- "Seen" = a card appears in the starting deck, as a shop offer, or as a chance-encounter card reward.
- The six Sprint 1 cards start as SEEN.
- Locked cards use the same presentation as ENEMY ARCHIVE locked entries, plus an "N / 26 discovered" counter.
- Card discovery progress is saved alongside bestiary progress in `ProgressSaveData`.

### Lore text

- No per-card lore is added to `cards.json` until the story is approved.
- If approved, lore becomes an optional card config field; `CardConfig`, `CardValidator` and tests are updated in the same change, and `cards.json` remains the single config file.

### Cross-team dependencies

- **Save system owner** — adding card progress to `ProgressSaveData` changes the save format; schema version handling must be agreed.
- **Shop and chance-encounter owners** — "seen" must be recorded when offers and rewards are generated.
- **Team 5 (Debug Terminal)** — `giveitem` accepts `ItemType` only (`GiveItemCommand.java:10-42`). A givecard / unlock command would give us a demo entry point. A test entry point is not proof of production acquisition.
- **Live combat** — `CardEffectHandler` has no SUNDER or PIERCE case on main, so Unseal the Breach and Poison Blade can be bought but those effects are dropped in live combat. A fix exists on `fix/live-handler-sunder-pierce` and is not yet merged.

### Verification plan

- Unit tests: a card becomes SEEN the first time it is shown; the starter six start as SEEN; discovery survives save and load.
- Manual check: a new game shows 6 / 26; a shop offer unlocks that card in CARD ARCHIVE.

---

## 10. Feedback Wanted

Please read sections 2 to 6 and tell us if anything doesn't work. Specifically:

1. **Does the story fit the game?** Anything that contradicts a system you own, or that you'd rather not build around.
2. **Is Boss Knight as the player's future self acceptable?** The config ID and sprite stay as they are; only the story framing changes.
3. **Are the captions the right tone and length?**
4. **Anything missing** that your team needs from the story before you can build against it.

Comment here, in the Team 6 channel, or at the next committee meeting. We'd rather change it now than after per-card lore is written.

---

## 11. Work After Approval

Once the story is approved, Team 6 will produce:

- 26 card background lore entries
- Card Discovery implementation and unlock text
- final Opening, pre-boss, Victory and Defeat cutscene text
- cutscene background artwork

Until then, per-card lore remains draft material.