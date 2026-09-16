**Team 5** | Save/Load System Test Plan — automated coverage plus a walked-through manual scenario checklist with evidence | Related: [Save/Load System](https://github.com/UQcsse3200/2026-studio-3/wiki/Save-Load-System)

---

## Testing policy

Same rule as the rest of Team 5's work: tests ship with the code in the same PR, and whoever
implements a piece of Save/Load is responsible for its tests — not left for someone else to
backfill later.

Note: there is no repo-wide enforced JaCoCo coverage gate in `build.gradle` (no
`jacocoTestCoverageVerification` rule exists) — coverage numbers here are reported, not enforced.

---

## Automated test coverage

The full list, and what each one actually proves, lives on the
[Save/Load System](https://github.com/UQcsse3200/2026-studio-3/wiki/Save-Load-System#testing)
page's Testing section — not duplicated here to avoid the two pages drifting out of sync. Summary:

- `GameStateSnapshotProvider` — capture correctness (player, map, connections-as-IDs).
- `saveCloseRelaunchAndRestoreRecoversTheWholeRun()` — full round-trip using real
  `SaveGameService`/`SaveGameRestoreService`, fresh objects simulating an actual relaunch.
- `shouldIgnoreLegacyCompletedEncounterIds()` — backward compatibility with pre-schema-cleanup
  save files, verified at the actual file-parsing layer.
- `SaveGameRestoreService` — every `RestoreError` case.
- `SaveErrorMessages` — every `SaveError` maps to a real message.
- `PlayerRunStateTest` — durable player state apply/capture.
- `saveRestorePreservesGeneratedMapTopologyAndNodeStates()` — round-trip against a real
  `MapGenerationController`-produced map, not just a small hand-built fixture.

Run locally from `source/`:

---

## Manual test scenarios

Automated tests prove the logic is correct in isolation. These scenarios prove the whole thing
actually works end to end, in the real running game, against the real UI — the kind of thing unit
tests can't catch (a crash on click, a screen that doesn't visually match, a button that's silently
broken). Each one below was actually run during Save/Load's menu integration; screenshots from
those sessions are the evidence.

### Current manual evidence video

[Save/Load manual test evidence video](https://drive.google.com/file/d/18RHCUdzFuBrOT-9KvWnFb7_NKjIMsxOs/view?usp=sharing)

This recorded walkthrough shows the current Save/Load behaviour in the running game and provides
manual evidence for the current UI flow, including opening the Load Game screen, checking that the
Save/Load panel uses the current menu theme, and exercising the Save/Load interaction through the
game UI.

### Scenario 1 — Save and reload preserves state

1. Start a new run, enter a node, save to a slot.
2. Return to the main menu, load that slot.
3. Confirm the game resumes at the same map position, with the same deck/health/gold.

**Evidence:** confirmed working — save round trip verified live during the menu integration test
session (screenshots: Save/Load panel showing "Game saved." then "Save loaded successfully.
Ready to resume from the Map.").

### Scenario 2 — Load Game from the main menu doesn't crash

1. From the main menu, click **Load Game**.
2. Confirm the Save/Load screen opens without error.

**Evidence:** this was a real, reproducible crash before the fix (`GdxRuntimeException: Asset not
loaded`, background texture never registered) — screenshot of the crash stack trace, and a
follow-up screenshot of the working screen after the fix, both on file from that session.

### Scenario 3 — Save/Load screen visually matches the rest of the menu

1. Open Load Game from the main menu.
2. Confirm background, labels, and buttons match the "Fall of the Pantheon" theme rather than the
   default engine skin.

**Evidence:** before/after screenshots on file — default flat-earth skin (yellow background,
stock green pill buttons) vs. the themed version (matching background, `MenuTheme`-colored
rounded-pill buttons).

### Scenario 4 — Repeated save/load/delete doesn't leak memory

1. Open Load Game.
2. Save, load, and delete repeatedly across all three slots.
3. Confirm no growing GPU memory usage from repeated UI refreshes.

**Evidence:** caught in review before merge — the panel was regenerating ~40 new textures per
refresh before the fix. Verified after the fix that the same three pill drawables are reused
across every refresh instead of rebuilt.

### Scenario 5 — Abandoning a battle mid-fight doesn't strand the map

1. Enter a combat node, play at least one card.
2. Exit via the pause menu (Escape → Return to Main Menu → confirm).
3. Return to the map and confirm the node reverted to its pre-battle state, and other nodes are
   still selectable — not permanently stuck.

**Evidence:** confirmed working live, including the specific edge case (abandoning on the very
first move, before any prior position exists) that was caught and fixed in review before merge.
Screenshot on file of the map after abandoning, showing normal node selection still working.

### Scenario 6 — Missing or corrupted save file fails safely

1. Open the Save/Load screen from the main menu.
2. Attempt to load a save slot that has no save file, or replace a slot file with invalid JSON
   before loading.
3. Confirm the game does not crash.
4. Confirm the Save/Load panel reports a readable load failure message.
5. Confirm the current run state is not partially overwritten.

**Expected result:** the load operation fails safely. The player remains in the current state, the
Save/Load UI stays usable, and the failure is reported through the Save/Load error handling path
rather than crashing the game.

**Evidence:** covered by automated Save/Load failure-path tests, including malformed JSON,
missing-slot, and readable-error-message coverage. A local focused Save/Load and Bestiary test run,
plus a full Gradle build, passed on 16/09.

### Scenario 7 — Bestiary progress survives Save/Load

1. Start a run and encounter or defeat an enemy that updates Bestiary progress.
2. Open the Bestiary from the Library and confirm the enemy entry has advanced from locked to
   encountered or defeated.
3. Save the game.
4. Return to the main menu or restart the run flow, then load the saved slot.
5. Open the Bestiary again.
6. Confirm the same enemy entry still shows the saved progress state.

**Expected result:** Bestiary progress is persisted through the shared Save/Load file. Encountered
and defeated states remain available after loading, while unrelated locked entries remain locked.

**Evidence:** covered by automated snapshot, repository round-trip, restore, and end-to-end
Save/Load tests for Bestiary progress. A local focused Save/Load and Bestiary test run, plus a full
Gradle build, passed on 16/09.

---

## What's still missing

- Additional targeted screenshots can still be added beside individual scenarios, but a current
  Save/Load manual evidence video is now linked above.
- Direct screenshot or video evidence can still be added for the corrupted/missing save-file
  scenario after reproducing it in the running game.
- Direct screenshot or video evidence can still be added for the Bestiary + Save/Load interaction
  scenario after reproducing it in the running game.
