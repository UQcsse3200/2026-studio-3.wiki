# Game Loop
## Overview

The battle system is the foundation for the turn-based combat within the game. Fundamentally, it uses a finite-state machine (FSM) to keep track of the current phase and ensure only permitted actions are taken.

(The battle system is still being developed.)

```mermaid
stateDiagram-v2
    direction LR

    [*] --> SETUP

    SETUP --> REVEAL_INTENTS: SETUP_COMPLETE
    REVEAL_INTENTS --> PLAYER_START: INTENTS_REVEALED

    PLAYER_START --> PLAYER_TURN: PLAYER_TURN_STARTED
    PLAYER_START --> VICTORY: ENEMIES_DEFEATED
    PLAYER_START --> DEFEAT: PLAYER_DEFEATED

    PLAYER_TURN --> PLAYER_ATTACK: PLAYER_ATTACK_SELECTED
    PLAYER_TURN --> PLAYER_DEFEND: PLAYER_DEFEND_SELECTED
    PLAYER_TURN --> PLAYER_OTHER: PLAYER_OTHER_SELECTED
    PLAYER_TURN --> PLAYER_END: PLAYER_END_REQUESTED

    PLAYER_ATTACK --> PLAYER_RESOLVED: PLAYER_ACTION_RESOLVED
    PLAYER_DEFEND --> PLAYER_RESOLVED: PLAYER_ACTION_RESOLVED
    PLAYER_OTHER --> PLAYER_RESOLVED: PLAYER_ACTION_RESOLVED

    PLAYER_RESOLVED --> PLAYER_TURN: PLAYER_CONTINUES
    PLAYER_RESOLVED --> VICTORY: ENEMIES_DEFEATED
    PLAYER_RESOLVED --> DEFEAT: PLAYER_DEFEATED

    PLAYER_END --> ENEMY_TURN: PLAYER_TURN_ENDED
    PLAYER_END --> VICTORY: ENEMIES_DEFEATED
    PLAYER_END --> DEFEAT: PLAYER_DEFEATED

    ENEMY_TURN --> ENEMY_ATTACK: ENEMY_ATTACK_SELECTED
    ENEMY_TURN --> ENEMY_DEFEND: ENEMY_DEFEND_SELECTED
    ENEMY_TURN --> ENEMY_OTHER: ENEMY_OTHER_SELECTED

    ENEMY_ATTACK --> ENEMY_RESOLVED: ENEMY_ACTION_RESOLVED
    ENEMY_DEFEND --> ENEMY_RESOLVED: ENEMY_ACTION_RESOLVED
    ENEMY_OTHER --> ENEMY_RESOLVED: ENEMY_ACTION_RESOLVED

    ENEMY_RESOLVED --> ENEMY_TURN: MORE_ENEMIES
    ENEMY_RESOLVED --> REVEAL_INTENTS: ENEMY_PHASE_COMPLETE
    ENEMY_RESOLVED --> VICTORY: ENEMIES_DEFEATED
    ENEMY_RESOLVED --> DEFEAT: PLAYER_DEFEATED

    VICTORY --> [*]
    DEFEAT --> [*]
```
At the start of each round, the enemies reveal what they plan to do. The player can then react with the possible actions of attacking, defending, or something completely different. After the player has finished. Each of the living enemies performs their action. The system then checks the victory and defeat conditions, after the resolution of all their actions.

## Main Components

- **`BattleController`** – Controls the battle loop, processes events, manages enemy turns, and checks for victory or defeat.
- **`BattleTransitions`** – Defines all permitted transitions between battle phases.
- **`BattlePhase` and `BattleEvent`** – Define the possible battle states and the events that move the battle between them.
- **`BattleActions`** – Connects player input from the battle UI to the controller.
- **`BattleDisplay` and `BattleArea`** – Provide the current battle interface and controls.

## Victory & Defeat Conditions

The battle ends when either:

- all enemies are defeated, resulting in victory; or
- the player reaches zero health, resulting in defeat.

## Public Methods & Usages
BattleController class signature - requires a `List<Entity> enemies` and `Entity player` as arguments:
```
public BattleController(Entity player, List<Entity> enemies) throws IllegalArgumentException
```
```
   /**
   * Starts the battle encounter
   * @throws IllegalStateException if the battle has already begun 
   */
  public void start() throws IllegalStateException
```
```
   /**
   * Player intends to attack the enemy on their turn
   */
  public void selectAttack()
```
```
  /**
   * Player intends to defend themselves on their turn
   */
  public void selectDefend() 
```
```
  /**
   * Player intends to do other actions on their turn
   */
  public void selectOther()
```
```
  /**
   * Player decides to end their turn
   */
  public void endPlayerTurn()
```
```
  /**
   * Resets the current battle to a completely new battle that has no previous player and
   * enemy turns
   */
  public void resetBattle()
```
```
  /**
   * Retrieves the current phase of the battle (e.g. player turn, enemy turn, player attack, etc.)
   * @return the current phase of the BattleController instance
   */
  public BattlePhase getCurrentPhase()
```
`selectDefend()`, `selectAttack()`, and `selectOther` dictates the Player's intention on their turn. `start()` begins the finite state machine, and `resetBattle()` brings it back to the start, erasing all previous actions. `getCurrentPhase()` provides the current stage at which the battle is at.

An example usage would be:
```
BattleController controller = new BattleController()

controller.start();

if (/* player chooses attack */) {
    controller.selectAttack();
}
```

## Tests
`BattleControllerTest` covers:
* Rejecting a null player
* Rejecting empty enemy lists
* Rejecting null enemy lists
* Rejecting null enemies
* Starting in the SETUP phase with no current enemy
* Applying valid transitions
* Reporting handled events
* Completing player action cycle
* Processing multiple enemies
* Completing two battle rounds
* Skipping dead enemies
* Rolling living enemy intents
* Entering victory when all enemies are dead
* Entering defeat when player is dead
* Entering defeat when the player is dead
* Rejecting starting a battle twice 
* Queueing listener events
* Rejecting events after a victory
* Rejecting events after a defeat
* Rejecting null events
* Rejecting invalid transitions

`BattleTransitionsTest` currently covers:
* Allowing diagram transitions
* Rejecting transitions not in the diagram

All these tests currently pass.



