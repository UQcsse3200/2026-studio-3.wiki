# Battle Tutorial Guidance UI

**Owner:** [Jun Xu (@Josh-xxx)](https://github.com/Josh-xxx)  
**Team:** Team 2, Studio 3 — Sprint 3  
**Task:** [#369](https://github.com/UQcsse3200/2026-studio-3/issues/369)  
**Reference implementation:** [PR #410](https://github.com/UQcsse3200/2026-studio-3/pull/410), commit [6799025e](https://github.com/UQcsse3200/2026-studio-3/commit/6799025e6c2ed8bbc997293d79e82370245a1a54).

## Version and purpose

This page documents the preserved PR #410 tutorial presentation using screenshots supplied by Jun from the old-version demonstration. It is a historical implementation record, not a claim that these screenshots show the current main build. No game code was changed to prepare this page.

The tutorial places short instructions beside the relevant battle controls instead of using a large central tutorial panel. Gold outlines and arrows identify the current target, while a darkened background focuses attention. Players use the existing battle cards and controls; the tutorial does not implement a separate combat system.

## Screenshot walkthrough

### 1. Welcome and hand

The opening explanation introduces the current hand. A single gold outline surrounds the cards, with an arrow pointing down from the prompt. The welcome and hand explanations are combined. The opening prompt displays “Tap anywhere to continue”. Exit Tutorial stays available at the top right.

![Welcome and hand guidance](https://raw.githubusercontent.com/wiki/UQcsse3200/2026-studio-3/images/tutorial-pr410/01-hand.png)

### 2. Card Inventory

The inventory button is highlighted and the instruction is positioned beside it. The existing button remains the inventory entry; this presentation does not replace the inventory system.

![Card Inventory guidance](https://raw.githubusercontent.com/wiki/UQcsse3200/2026-studio-3/images/tutorial-pr410/02-inventory.png)

### 3. Energy

The old battle UI displays “Energy: 3 / 3” beneath player health. The tutorial locates this label, highlights it and places the explanation to its right. This screenshot is important version-specific evidence: the target exists and is correctly aligned in this old UI.

![Old energy label and aligned guidance](https://raw.githubusercontent.com/wiki/UQcsse3200/2026-studio-3/images/tutorial-pr410/03-energy.png)

### 4. Card cost

The outline follows the cost label on the designated demonstration card rather than surrounding the entire card. The arrow connects the explanation to the number the player should inspect.

![Card energy cost guidance](https://raw.githubusercontent.com/wiki/UQcsse3200/2026-studio-3/images/tutorial-pr410/04-cost.png)

### 5. Play the highlighted Strike

An existing Strike is positioned in the middle of the opening hand for the demonstration. The card and enemy are highlighted, and a dotted path indicates the intended drag direction. Progress requires the successful play of that exact demonstration card and the resolved combat response; merely dragging or returning the card does not satisfy the action step.

![Strike drag guidance](https://raw.githubusercontent.com/wiki/UQcsse3200/2026-studio-3/images/tutorial-pr410/05-strike.png)

### 6. Enemy health and armour

After the attack resolves, the prompt points to the enemy's actual health and armour values. The screenshot shows the resulting enemy state; the tutorial explains existing combat results rather than calculating its own damage.

![Enemy health and armour guidance](https://raw.githubusercontent.com/wiki/UQcsse3200/2026-studio-3/images/tutorial-pr410/06-enemy-stats.png)

### 7. End Turn

The End Turn control is highlighted with a nearby instruction. This is an optional explanation: tapping through does not end the turn. If the player uses the real button, the tutorial waits for the turn response to settle before explaining player health.

![End Turn guidance](https://raw.githubusercontent.com/wiki/UQcsse3200/2026-studio-3/images/tutorial-pr410/08-end-turn.png)

### 8. Player health

The health label is highlighted, with a short warning explaining the effect of enemy attacks. After this explanation is dismissed, the guidance overlay clears and free play continues, while Exit Tutorial remains available.

![Player health guidance](https://raw.githubusercontent.com/wiki/UQcsse3200/2026-studio-3/images/tutorial-pr410/07-health.png)

The implementation also includes a used-card/cooldown explanation between enemy statistics and End Turn. No screenshot of that lesson was supplied in this set. These eight images show selected stages, not exhaustive evidence of every exit, outcome or window size.

## Implementation and ownership

- `BattleTutorialGuidanceView`: positioned prompts, gold outlines/arrows, target bounds, dimming, input handling and Exit presentation.
- `BattleTutorialView`: shared `bindActions`, `show` and `clear` presentation interface.
- `BattleTutorialComponent`: connects the controller and view to the teaching battle.
- `BattleTutorialController`: step progression and real action gates, owned by Zixuan.
- `BattleTutorialPromptContent`: shared rule wording, contributed by Yihan.
- `BattleScreen`: supplies live actors, the demonstration Strike identity and tutorial battle integration.

Targets are resolved from live Stage actors. Card bounds account for movement, rotation and parent scaling. The hand uses one combined outline. A dim layer focuses attention and real target actors are redrawn above it. Prompts and Exit are rendered above the hand so card hover/drag cannot hide them. Placement tries alternative directions and clamps to the viewport; the drag prompt uses a stable upper anchor.

`clear()` removes tutorial overlays and input listeners without disposing the shared Stage. Normal battle rules, card costs and cooldowns remain owned by the existing combat system.

Implementation details: [Battle tutorial integration contract at the reference commit](https://github.com/UQcsse3200/2026-studio-3/blob/6799025e6c2ed8bbc997293d79e82370245a1a54/docs/tutorial/battle-tutorial-integration.md).

## Collaboration

Jun participated in Team 2 discussions and decisions about how the tutorial UI should be designed and presented, then integrated the presentation with the existing progression and battle interfaces. This division kept UI work separate from step control, tutorial battle setup and shared rule text.

Separately, Jun discussed the Campfire Upgrade interface with Team 7 and integrated the workbench entrance with their existing Card Upgrade screen. Card selection, validation and persistent upgrade rules remained in Team 7's system. That collaboration is related UI work, not part of the tutorial screenshots above.

## Verification

The preserved PR #410 checkout was compiled and tested on 7 October 2026 using JDK 21:

```text
gradlew.bat :desktop:classes :core:test --tests "com.csse3200.game.tutorial.*" --offline --console plain --max-workers=2
```

Result: **BUILD SUCCESSFUL; 32 tutorial tests passed.** Coverage includes step progression, action gates, component lifecycle, cleanup, prompt mapping and guidance placement calculations. The screenshots supplied by Jun provide visual evidence of the displayed stages. Jun also reported completing manual tutorial checks; this page does not invent per-scenario logs or claim that all shared acceptance-plan scenarios were recorded.

The initial tutorial uses an ordinary enemy. These results do not establish a tutorial-only no-player-death guarantee. Dedicated buff/status, drawing and full outcome lessons are outside the current reference route; see the shared [feature overview](New-Player-Battle-Tutorial-and-Contextual-Event-Help).

## Compatibility with later battle UI

The old view identifies energy using the `Energy:` label. Team 3's [PR #394](https://github.com/UQcsse3200/2026-studio-3/pull/394), including commit [06fb36d1](https://github.com/UQcsse3200/2026-studio-3/commit/06fb36d1be42d589d5bf6a74d21b767104d04396), introduced a separate energy component displaying only numeric values. This update reached main after PR #410 reached the Team 2 branch.

When the newer battle UI was integrated, the unchanged tutorial could no longer locate the energy target and used its central fallback position. The tutorial source was not overwritten; its target lookup needed adapting. The old energy screenshot above must therefore not be presented as evidence that energy positioning works on current main. A targeted adaptation should use an explicit component/actor reference rather than matching display text.

## Related pages

- [Tutorial feature overview](New-Player-Battle-Tutorial-and-Contextual-Event-Help)
- [Tutorial steps and progression](Battle-Tutorial-Steps-and-Progression)
- [Tutorial battle setup](Tutorial-Battle-Setup-and-Enemy-Integration)
- [Tutorial acceptance test plan](Tutorial-Acceptance-Test-Plan)

AI assisted the implementation and preparation of this documentation. The screenshots are supplied game captures, not newly generated artwork.
