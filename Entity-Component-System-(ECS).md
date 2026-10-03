# Introduction
Almost everything that exists in the game is an **entity**, from the player and NPCs to the map terrain and UI. An entity doesn't do much on it's own, but acts as a container to add **components** to. This is a common pattern in game development called an **Entity Component System (ECS)**. Each component is responsible for one piece of functionality. We can make an entity do something interesting with the right combination of components. 

## Example: Tree Entity
For example, to create a tree:

```java
public static Entity createTree() {
    Entity tree = new Entity()
        .addComponent(new TextureRenderComponent("images/tree.png"))
        .addComponent(new PhysicsComponent())
        .addComponent(new ColliderComponent());
    return tree;
}
```
1. We start with a new entity
2. We add a `TextureRenderComponent` which draws the tree texture on screen
3. We add a `PhysicsComponent` which lets the tree use game physics 
4. We add a `ColliderComponent` which adds a rectangular collider around the tree, so other physics entities can't walk through it.

The tree would look like this in the game (green border indicates physics collider):

<img src="https://github.com/UQdeco2800/game-engine/blob/main/assets/wiki/tree.PNG" width="200" />

## Example: Player Entity
A simple player entity might look like:
```java
public static Entity createPlayer() {
  return new Entity()
    .addComponent(new TextureRenderComponent("images/player.png"))
    .addComponent(new PlayerMovementComponent())
    .addComponent(new InventoryComponent())
    .addComponent(new CombatComponent());
}
```
We can reuse the same texture render component that we used for the tree, but also add player-specific components to control movement, give the player an inventory, and give them combat capabilities (e.g. health and attack damage).

## Example: Status Effect Visualisation

The combat system uses ECS components to store, update and display status-effect information.

Enemy intents are represented by `EnemyIntent` objects. An intent contains:

- its general type, such as attack, defend or debuff;
- the specific effect it applies;
- the effect value;
- the number of turns the effect lasts.

### Enemy Intent Display

`EnemyIntentDisplay` is a render component attached to an enemy entity. It listens for the enemy's `intentChanged` event and draws the selected intent above that enemy.

Debuff intents use effect-specific icons where available:

| Effect | Icon |
| --- | --- |
| Silence | `images/enemies/intents/silence.png` |
| Damage on card play | `images/enemies/intents/damage_on_card_play.png` |
| Taunt | `images/enemies/intents/taunt.png` |
| Unknown or unspecified debuff | `images/enemies/intents/debuff.png` |

Icon paths are selected through:

```java
IntentIcons.pathFor(IntentType type, IntentEffectType effectType)
Only debuff intents are split by effect type. Attack, defend, buff and unknown intents continue to use their normal type-based icons. If the effect type is null, the generic debuff icon is used.
All icon paths must also be included in IntentIcons.all(), because EnemyFactory.loadAssets() uses this list to preload the textures.
When an intent has a positive duration, EnemyIntentDisplay draws the remaining number of turns next to its icon. Intents with a duration of zero or less do not display a duration number.
For example, a Silence icon followed by 2 means that the enemy intends to apply Silence for two turns.
Player Status Data
Active status effects are stored by the player's CombatStatsComponent.
Presentation code can obtain a read-only snapshot of the active effects through the battle controller:
Map<String, Integer> statuses =
    battleController.getPlayerStatusEffectDurations();
The map contains each status-effect type and its remaining duration. For example:
SILENCE -> 2
DAMAGE_ON_CARD_PLAY -> 1
The returned map is immutable and detached from the component's internal collection. UI code can read it but cannot use it to modify the player's combat state.
If the player has no active statuses, or does not have a CombatStatsComponent, an empty map is returned instead of null.
Status Duration and Card Play
Silence and damage-on-card-play durations are reduced at the end of the player's turn.
A rejected card-play attempt does not reduce the status duration. When a player attempts to play a card while silenced:
- the request is rejected;
- energy is not spent;
- the card remains in the hand;
- card effects are not resolved;
- damage-on-card-play is not triggered;
- a battle-log message explains why the card was rejected.
Card-play integration uses the card's instanceId, allowing individual copies of the same card definition to be tracked correctly.

# Read Next
* [How to use entities](./Entities)
* [How to use components](./Components)

# Behind the Scenes
## Why use ECS over inheritance?
Inheritance has some strong limitations, both in game development and general software development. Inheritance only allows for change along one axis. This [explanation of the bridge pattern](https://refactoring.guru/design-patterns/bridge) has a great explanation of how this leads to problems. For an example that relates to game development, consider this inheritance tree for enemies:

<br>
<img src="https://github.com/UQdeco2800/game-engine/blob/main/assets/wiki/inheritance bad.png" width="400" />
<br>

If the scope of the project changes, and we now want to add a `FlyingRangedEnemy`, we are in trouble. The flying code exists in an entirely different part of the inheritance tree! In this case, **composition** (e.g. the bridge pattern) can be used to extract the flight code into a separate class, which both `FlyingRangedEnemy` and `FlyingMeleeEnemy` can use. 

ECS can be considered as simply the bridge pattern taken one step further, where entity behaviour is defined completely by composition. The core entity class only contains functionality that is required for every entity in the game, and is never extended from. In general, it is recommended to keep inheritance trees wide rather than deep, and use composition where possible. 

# Further Reading
* [Article explaining ECS](https://medium.com/ingeniouslysimple/entities-components-and-systems-89c31464240d)
* _Game Engine Architecture_, 3rd Edition, Chapter 16.2
* [Famous talk on Data-Oriented Programming](https://www.youtube.com/watch?v=rX0ItVEVjHc): One step beyond ECS, we can throw away the idea of representing data as objects. Data-Oriented programming can create very performant code and is gaining traction in game development.
* [Unity Engine's Data-Oriented Implementation](https://unity.com/dots)