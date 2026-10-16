# Victory Screen and Reward Feedback

Team 7 | Post-battle settlement UI

## Overview

After a battle victory, the player reviews the settlement screen and chooses an available reward. The screen presents the rewards in a themed panel, confirms the selected reward with a short travel animation, and then continues to the next part of the run.

![Victory panel entrance and reward choices](images/team7-victory-defeat/victory-animation.gif)

The animation is presentation-only: it does not change reward data or selection rules. Reward cards become interactive after their entrance animation finishes.

## Entrance and interaction

The panel fades in first. The `VICTORY` title appears from left to right, with each letter staggered slightly after the previous one. The decorative wings open alongside the title, followed by the subtitle and reward cards rising into place. Small particles and a brief sun emblem pulse complete the entrance.

The three reward cards enter in sequence. While the entrance is playing, card input is disabled; after the last card settles (about 1.4 seconds after the animation starts), the player can choose. Hovering a card raises it slightly and dims the other cards, keeping the choice clear.

![Victory screen with all rewards visible](images/team7-victory-defeat/victory-rewards.png)

## Claim feedback

Once a reward is selected, the reward is applied to the run and the autosave callback runs before the feedback animation. A visual delay does not postpone saving. The chosen reward then flies toward its matching battle HUD icon:

| Reward | Trail colour | Destination |
|---|---|---|
| Gold | Pale gold | Gold HUD icon |
| Item | Amber | Inventory HUD icon |
| Card | Pale blue | Card-deck HUD icon |

The flight lasts about 0.85 seconds and uses bright particles that become more dispersed behind the reward. A brief destination pulse follows. Navigation waits for the feedback to finish, then continues according to the run state: the map, an eligible elite portal, or the victory narration after the final encounter.

![Item reward flying to the inventory HUD icon](images/team7-victory-defeat/victory-reward-flight.gif)

## Implementation

- `EndBattleScreen` creates the settlement UI for a victory and owns the next-screen routing.
- `RewardDisplay` builds reward choices, applies the selected reward, invokes the autosave callback, and coordinates feedback.
- `VictoryAnimationController` controls the panel, title, wings, particles, card entrance, hover emphasis, and input-ready state.
- `RewardClaimFeedback` animates the reward and its trail to the matching HUD icon.

## Tests

- `VictoryAnimationControllerTest`: entrance state, reward-card input gating, hover emphasis, disposal.
- `RewardDisplayTest`: reward choice and claim flow, autosave callback, feedback and navigation sequencing.
- `EndBattleScreenTest`: post-battle route selection and reward-gated exit.

## Related pages

- [Reward System](Reward-System)
- [Defeat Screen and Return Flow](Defeat-Screen-and-Return-Flow)
- [Game Screens](Game-Screens)
