Team 7 | Health/Death: stable, Armor/Status Effects: in progress | Issues: #<fill in>

## Overview
This page describes how other teams interact with the player's combat stats. The
component is `CombatStatsComponent` — health, max health, death, armor, and status
effects all live here for both the player and enemies. Method signatures below are
stable; you may call your code against them.

Unlike the enemy system, there's no separate stats class for the player — the player
entity gets a `CombatStatsComponent` attached directly by `PlayerFactory`, the same
class NPCs use.

## Quick Start
In the real game, the player is created through `PlayerFactory.createPlayer()`, which
requires engine services to be running — don't call it from a unit
test. For tests or isolated logic, construct the component directly:

Real game (inside a GameArea)

`Entity player = PlayerFactory.createPlayer();`

`CombatStatsComponent stats = player.getComponent(CombatStatsComponent.class);`

Tests / isolated usage — no factory needed

`Entity entity = new Entity();`

`CombatStatsComponent stats = new CombatStatsComponent(/* health */ 100, /* baseAttack */ 10, /* maxHealth */ 100);`

`entity.addComponent(stats);`

`stats.takeDamage(15);`      // health drops, armor/status effects apply first

`stats.heal(5);`              // heal cannot exceed max health

`boolean dead = stats.isDead();` // check whether the player is dead or not. Return true if player is dead.


## Health & Death
| Method | Description |
|---|---|
| `CombatStatsComponent(int health, int baseAttack)` | Max health defaults to starting health (used by NPCs) |
| `CombatStatsComponent(int health, int baseAttack, int maxHealth)` | Independent max health (used by the player) |
| `int getHealth()` | Current health |
| `int getMaxHealth()` | Max health |
| `void setHealth(int health)` | Sets health directly, floored at 0, capped at max — prefer `takeDamage`/`heal` unless you have a reason to bypass them |
| `void heal(int health)` | Adds health, ignores non-positive amounts, capped at max |
| `void takeDamage(int damage)` | Full pipeline: status-effect modifiers → armor absorption → health. Fires the death event exactly once |
| `boolean isDead()` | True when health is 0 |
| `void setMaxHealth(int)` / `void addMaxHealth(int)` | Floored at a minimum of 1 |

### Usage

`CombatStatsComponent stats = entity.getComponent(CombatStatsComponent.class);`

`stats.takeDamage(8);`   // a card deals 8 damage — routes through armor/status first

`if (stats.isDead()) {
  // handle death
}`


## Armor
| Method | Description |
|---|---|
| `int getArmor()` | Current armor |
| `void setArmor(int armor)` | Clamped to a minimum of 0 |
| `void addArmor(int amount)` | Adds armor, non-positive amounts ignored |
| `void clearArmor()` | Sets armor to 0 |

### Usage

`stats.addArmor(5);`   // a defend card resolves
// 20 health, 5 armor, takes 8 damage -> armor absorbs 5, remaining 3 reduces health


## Status Effects
| Method | Description |
|---|---|
| `void applyStatusEffect(StatusEffect effect)` | Applies an effect; overwrites an existing effect with the same id (not stacked) |
| `StatusEffect getStatusEffect(String effectId)` | Returns the active effect, or null |
| `boolean hasStatusEffect(String effectId)` | Whether an effect is active |
| `void removeStatusEffect(String effectId)` | Removes an effect explicitly |
| `void updateStatusEffects()` | Ticks all active effects down by one, removing expired ones. Must be called exactly once per turn — not yet wired to a turn manager |

## Events
Entities broadcast state changes through the event system. Listen rather than poll.

| Event | Payload | Fired when |
|---|---|---|
| `updateHealth` | `int` current health | Every health write |
| `updateMaxHealth` | `int` max health | Every max-health write |
| `entityIsDead` | none | Health reaches 0 — fires exactly once |
| `updateArmor` | `int` current armor | Every armor write |
| `statusEffectApplied` | `String` effect id | Effect applied |
| `statusEffectRemoved` | `String` effect id | Effect removed or expired |

### Usage

`entity.getEvents().addListener("updateHealth", (Integer h) -> updateHealthBar(h));`

`entity.getEvents().addListener("entityIsDead", this::onDeath);`


## Current Limitations
| Item | Current state |
|---|---|
| Status-effect damage formula | Placeholder — only one hard-coded "vulnerable" (+50% damage) effect exists. Not final, pending Team 5/6 sign-off |
| `updateStatusEffects()` | Not called by anything yet — needs a turn manager that doesn't exist |
| NPC max health | Always equals starting health — no independent config field for NPCs yet |
| `hit(CombatStatsComponent)` | Legacy collision-damage entry point (used by `TouchAttackComponent` on Ghost King). Routes through `takeDamage` correctly, but the whole collision-attack mechanic is a candidate for removal now that combat is card-driven |

## Open Questions

### Does addMaxHealth also heal?
Currently no — `addMaxHealth` only raises the ceiling, it doesn't add current health. Card effects that want both call `addMaxHealth` and `heal` separately. Confirm with the cards owner if a single combined effect is expected.

### Who owns status effects on enemies?
They live on the shared `CombatStatsComponent` base class, so `EnemyStatsComponent` inherits them automatically — functionally shared already. Needs Qi Ding to confirm this is the intended design.

## Where to Get It
Currently on: `feature-7`
Contact: <[Jay](https://github.com/Jeyllyrez)> (Team 7)

## Related Pages
- Enemy System — Interface Contract
- Event System
- Components