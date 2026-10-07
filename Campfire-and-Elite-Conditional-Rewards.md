# Campfire and Elite Conditional Rewards

**Team 2 — Sprint 3**  
**Contributor:** Joel Zhan (@Joel9368)  
**Task:** [#270 — Campfire and Elite Conditional Event Integration](https://github.com/UQcsse3200/2026-studio-3/issues/270)  
**Feature:** [#265 — Special Events, Conditional Rewards and Campfire](https://github.com/UQcsse3200/2026-studio-3/issues/265)  
**Main integration:** [PR #361](https://github.com/UQcsse3200/2026-studio-3/pull/361), merged 4 October 2026  
**Last updated:** 7 October 2026

## Overview

My Sprint 3 contribution integrated the Campfire encounter and a hidden reward following an eligible Elite victory. The implementation connects to the existing Map, `RunState`, player state, card library, and persistent `PlayerDeck` for the current run.

## Integration Status

[PR #361](https://github.com/UQcsse3200/2026-studio-3/pull/361) merged the feature into `main` on 4 October 2026. It records the full Gradle suite and manual Campfire/Elite reward checks. The personal task and parent feature are closed.

Jun's later Campfire scene refinements are separate contributions: [#323](https://github.com/UQcsse3200/2026-studio-3/pull/323), [#410](https://github.com/UQcsse3200/2026-studio-3/pull/410), and [#414](https://github.com/UQcsse3200/2026-studio-3/pull/414). The latter adds a rune-altar Upgrade entrance that delegates to the existing card-upgrade flow. These later changes are on the tutorial integration branch; recorded checks for #361 do not establish final graphical acceptance of those newer scenes.

## Encounter Flow

```mermaid
flowchart TD
    M[Map] -->|CAMPFIRE node| C[CampfireScreen]
    C -->|Rest| H[Update player HP]
    C -->|Forge confirmed| U[Upgrade one card in PlayerDeck]
    H --> CM[Complete node and return to Map]
    U --> CM

    M -->|ELITE node| B[Battle]
    B -->|Eligible victory| P[Set pending Temple reward]
    B -->|Other result| N[Normal result route]
    P --> V[Victory screen]
    V --> EP[Elite Portal]
    EP --> T[Ancient Temple]
    T -->|Blessing of War| W[Add chosen card to PlayerDeck]
    T -->|Blessing of Eternity| E[Update run health or energy]
    W --> R[Clear pending reward and return to Map]
    E --> R
```

The pending reward flag matters because the Elite map node is completed at battle end, while the player claims the reward only after passing through the Victory and Portal screens. `RunState` carries that eligibility across the screen changes.

## Campfire Encounter

Map generation places one `CAMPFIRE` node on the high map layer, preferring to replace a combat node so other special rooms are preserved. The node has its own map icon and is routed from `MapScreen` to `CampfireScreen`.

The player has two actions:

- **Rest** restores 30% of maximum HP, rounded to an integer with a minimum requested heal of 1 HP, and capped at maximum HP. The result updates the player state for the current run. Continue completes the node and returns to the Map.
- **Forge / Upgrade** opens the shared card-upgrade interface for the current `PlayerDeck`. The player may upgrade one eligible card. The shared `PlayerDeckCardUpgradeCommitter` changes the selected card instance; Campfire does not implement a second set of upgrade rules. Confirming the upgrade completes the encounter. Closing the selection without confirming does not change the deck.

I implemented the Campfire map routing and Rest flow in [PR #285](https://github.com/UQcsse3200/2026-studio-3/pull/285), then connected Forge to the shared upgrade system in [PR #294](https://github.com/UQcsse3200/2026-studio-3/pull/294). Jun Xu later developed the scene-based Campfire presentation in [PR #323](https://github.com/UQcsse3200/2026-studio-3/pull/323).

## Elite Conditional Reward

`BattleActions` checks eligibility before completing the active battle node. The hidden Temple reward is available only if the player wins on an `ELITE` node with remaining HP **at least 80% of maximum HP**.

For an eligible victory, `RunState` records a pending Temple reward. After the Victory screen, `EndBattleScreen` opens the Elite Portal. Other battle results follow the normal route. The Portal leads to the Ancient Temple, where the player chooses one blessing:

| Blessing | Effect |
| --- | --- |
| **Blessing of War** | Choose a card from the Card Library and add it to the shared `PlayerDeck`. |
| **Blessing of Eternity — Eternal Vitality** | Increase maximum HP by 20 and fully restore HP. |
| **Blessing of Eternity — Eternal Focus** | Increase maximum energy by 1 and restore up to 20 HP. |

One of the two Eternity variants is offered during a Temple visit and remains fixed while the player chooses. Claiming a blessing clears the pending reward flag and returns to the Map.

I implemented the condition, Portal routing, Temple rewards, and run-state updates, then polished the reward presentation across [PR #282](https://github.com/UQcsse3200/2026-studio-3/pull/282), [PR #285](https://github.com/UQcsse3200/2026-studio-3/pull/285), and [PR #300](https://github.com/UQcsse3200/2026-studio-3/pull/300).

## Integration and Extension Points

| Component | Responsibility and extension point |
| --- | --- |
| `NodePoolGenerator`, `RoomType`, `MapNodeActor` | Define where Campfire appears and how its node is displayed. |
| `MapScreen`, `GdxGame` | Route the selected node or pending reward to the correct screen. |
| `CampfireScreen` | Handle Campfire actions. A new successful action must update the shared run state and complete the active node before returning to Map. |
| `BattleActions.isEligibleEliteVictory` | Keep the Elite condition check before `completeEncounter`, while the active node can still be identified. |
| `RunState` | Carry the pending Temple reward between screens and clear it after a blessing is claimed. |
| `AncientTempleScreen`, `TempleCardSelectionScreen` | Apply the selected blessing to the current run's player state or deck. |

## Verification and Test Foundation

- [`NodePoolGeneratorTest`](https://github.com/UQcsse3200/2026-studio-3/blob/4ea11776a9d6870cbaa09489405ef050f539abd1/source/core/src/test/com/csse3200/game/maps/NodePoolGeneratorTest.java) includes a regression test for exactly one Campfire on the intended high layer.
- [PR #285](https://github.com/UQcsse3200/2026-studio-3/pull/285) records formatting and automated-suite results, plus manual checks of Campfire entry and Rest, Portal and Temple navigation, and persistence of a Blessing of War card.
- Forge integration is recorded in [PR #294](https://github.com/UQcsse3200/2026-studio-3/pull/294).
- [PR #361](https://github.com/UQcsse3200/2026-studio-3/pull/361) records the final automated-suite run and manual Campfire entry, Rest, Forge confirmation/cancellation, eligible Elite Portal, Temple blessing choices, persistent rewards, and return to Map.
- [EncounterSeedSaveTest](https://github.com/UQcsse3200/2026-studio-3/blob/3f880bd8ea24cb75738d39700aaf9fc48b23f05d/source/core/src/test/com/csse3200/game/save/EncounterSeedSaveTest.java) covers persistence/restoration of pending encounter reward state, including the Temple flag. This does not establish correctness of every on-screen reward interaction.
- [PR #414](https://github.com/UQcsse3200/2026-studio-3/pull/414) records later Upgrade-entrance regression tests and group-suite checks by Jun. Final visual acceptance of the newer scene remains pending.
- The recorded automated results are distinct from graphical end-to-end acceptance. Checks were not re-run for this documentation update.

Useful focused automated follow-ups are the Elite HP boundary immediately below and at 80%, Forge cancellation versus confirmation, and clearing the pending flag after either blessing. This page does not claim those dedicated automated scenarios have passed. Manual Forge/reward-flow evidence is recorded separately in #361.

## Reflection

The first Campfire implementation provided Rest while Forge awaited integration with the shared card-upgrade system. Connecting Forge through the existing selection and deck committer avoided duplicating upgrade rules and made the change apply to the run's `PlayerDeck`.

The pending reward flag solved a similar integration problem in the Elite flow: the battle node must finish before the player moves through the Victory and Temple screens, but reward eligibility must remain available until the choice is resolved. Further validation should retain focused evidence for the HP threshold and reward-state cleanup, and repeat graphical regression after later scene integration.

## Implementation Evidence

| PR | Contribution |
| --- | --- |
| [#282](https://github.com/UQcsse3200/2026-studio-3/pull/282) | Joel: Elite eligibility, Portal routing, Temple rewards and persistent run-state changes. |
| [#285](https://github.com/UQcsse3200/2026-studio-3/pull/285) | Joel: Campfire Map/Rest integration and Elite reward presentation. |
| [#294](https://github.com/UQcsse3200/2026-studio-3/pull/294) | Joel: Forge integration with the shared persistent card-upgrade system. |
| [#300](https://github.com/UQcsse3200/2026-studio-3/pull/300) | Joel: Portal/Temple presentation, blessing controls and card-selection UI polish. |
| [#361](https://github.com/UQcsse3200/2026-studio-3/pull/361) | Final group feature integration into `main`, with recorded automated/manual verification. |
| [#323](https://github.com/UQcsse3200/2026-studio-3/pull/323), [#410](https://github.com/UQcsse3200/2026-studio-3/pull/410), [#414](https://github.com/UQcsse3200/2026-studio-3/pull/414) | Jun: scene-based Campfire presentation and later refinements, preserving integration ownership above. |

## Related Pages

- [Non-Battle Encounter Framework](Non-Battle-Encounter-Framework) — encounter lifecycle.
- [Map to Encounter Lifecycle](Map-to-Encounter-Lifecycle) — Map entry and completion.
- [Card Upgrade System](Card-Upgrade-System) — upgrade rules reused by Forge.
- [Player and Battle Deck](Player-and-Battle-Deck) — deck receiving upgrades and War cards.

## AI Assistance Disclosure

Chatgpt assisted with drafting and reviewing this Wiki page. Technical descriptions were checked against issue #270, the cited pull requests, and the relevant main/feature integration records. The 7 October documentation update also checked the later group source at `3f880bd8`; it does not claim a new full gameplay test run. Implementation ownership is attributed separately above.
