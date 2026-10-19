## Overview

This page documents the Team 1 implementation for Issue #437. The feature makes combat feedback
easier to read in two ways:

1. Damage that actually removes health is displayed as a short-lived floating number above the
   affected entity.
2. An enemy's displayed attack intent uses the same status-effect calculation as the attack that
   is eventually applied to the player.

The implementation deliberately separates combat state from presentation. Combat components publish
typed events, while a render component consumes those events without changing health, block, armour,
or status effects.

## User-visible behaviour

| Situation | Expected result |
| --- | --- |
| Normal damage removes health | A white number showing the actual health lost rises and fades. |
| Piercing damage removes health | An orange number rises and fades; block and armour are bypassed. |
| Poison damage removes health | A green number rises and fades; block and armour are bypassed. |
| Block and/or armour absorb all damage | No floating number is shown. |
| Incoming damage exceeds remaining health | The number is capped to the entity's remaining health. |
| Enemy gains Strength or Feeble after rolling an attack intent | The shown intent value refreshes without rolling a new intent. |
| Player gains or loses Vulnerable after an enemy rolls an attack intent | The shown intent value refreshes without rolling a new intent. |
| Enemy intent is Defence or another non-attack intent | Its original value is shown. |

Floating numbers last for `0.8` seconds, move upward during that time, and fade from fully opaque to
transparent. Multiple simultaneous values are offset into a small stack so that they remain readable.

## Design

### Damage-event and rendering flow

```mermaid
sequenceDiagram
    participant Source as Card / Enemy / Poison tick
    participant Stats as CombatStatsComponent
    participant Event as Entity event bus
    participant Display as FloatingDamageDisplay
    participant Renderer as SpriteBatch

    Source->>Stats: takeDamage / takePiercingDamage / takePoisonDamage
    Stats->>Stats: Apply mitigation and calculate actual health lost
    alt healthLost > 0
        Stats->>Event: trigger damageTaken(DamageTakenEvent)
        Event->>Display: onDamageTaken(event)
        Display->>Display: queue number with amount and DamageType
        loop each frame for 0.8 seconds
            Display->>Display: rise, fade, remove expired values
            Display->>Renderer: draw coloured number
        end
    else no health lost
        Stats-->>Display: no event; no floating number
    end
```

### Class diagram

```mermaid
classDiagram
    class CombatStatsComponent {
        +takeDamage(damage)
        +takePiercingDamage(damage)
        +takePoisonDamage(damage)
        -triggerDamageTaken(healthLost, type)
    }

    class DamageTakenEvent {
        +int amount
        +DamageType type
    }

    class DamageType {
        <<enumeration>>
        NORMAL
        PIERCE
        POISON
    }

    class FloatingDamageDisplay {
        +create()
        +update()
        +dispose()
        -onDamageTaken(event)
        -colorFor(type)
    }

    class EnemyBehaviourComponent {
        +rollIntent()
        +executeIntent(target)
        +getResolvedIntentValue() int
        -resolveAttackDamage(targetStats) int
    }

    class EnemyIntentDisplay {
        -resolvedAttackDamage() int
        +labelTextFor(intent, resolvedDamage) String
    }

    class CardEffectResolutionContext {
        +resolveDamage(baseDamage) int
    }

    class EnemyFactory
    class PlayerFactory

    CombatStatsComponent --> DamageTakenEvent : publishes damageTaken
    DamageTakenEvent --> DamageType
    FloatingDamageDisplay ..> DamageTakenEvent : listens to
    FloatingDamageDisplay ..> DamageType : colours by
    EnemyBehaviourComponent --> CardEffectResolutionContext : resolves attack
    EnemyIntentDisplay --> EnemyBehaviourComponent : reads resolved value
    EnemyFactory --> FloatingDamageDisplay : attaches when rendering
    PlayerFactory --> FloatingDamageDisplay : attaches when rendering
```

### Accurate intent calculation

`EnemyBehaviourComponent` is the single source of truth for enemy attack damage. For an attack
intent, it obtains the current Strength and Feeble values from the enemy and the current Vulnerable
value from the target. It passes them to `CardEffectResolutionContext.resolveDamage()`. The attack
execution path and `EnemyIntentDisplay` both use this resolved value, preventing the displayed intent
from drifting away from real damage.

## Test Plan

### Scope

The test plan covers combat-event correctness, display lifecycle behaviour, intent-value correctness,
and factory wiring. It does not attempt pixel-perfect visual comparison; that is covered by manual
play testing.

### Automated tests

| ID | Level | Scenario | Expected outcome | Existing coverage |
| --- | --- | --- | --- | --- |
| TD-01 | Unit | Normal damage after block and armour | Event amount equals actual health lost and uses `NORMAL`. | `CombatDamageEventTest` |
| TD-02 | Unit | Piercing damage | Event bypasses block/armour and uses `PIERCE`. | `CombatDamageEventTest` |
| TD-03 | Unit | Poison tick | Event bypasses block/armour and uses `POISON`. | `CombatDamageEventTest` |
| TD-04 | Unit | Fully mitigated or zero damage | No `damageTaken` event and no number is queued. | `CombatDamageEventTest`, `FloatingDamageDisplayTest` |
| TD-05 | Unit | Damage higher than remaining health | Event amount is capped at remaining health. | `CombatDamageEventTest` |
| TD-06 | Unit | Floating-number lifecycle | Number is queued, rises, fades, then expires at 0.8 seconds. | `FloatingDamageDisplayTest` |
| TD-07 | Unit | Damage colour mapping | Normal, Pierce, and Poison map to white, orange, and green respectively. | `FloatingDamageDisplayTest` |
| TI-01 | Unit | Enemy attack with no status effects | Displayed resolved value equals raw attack intent. | `EnemyBehaviourComponentTest` |
| TI-02 | Unit | Strength and Feeble change after intent roll | Display updates using current attacker statuses. | `EnemyBehaviourComponentTest` |
| TI-03 | Unit | Player Vulnerable changes after intent roll | Display updates using the current target status. | `EnemyBehaviourComponentTest` |
| TI-04 | Unit | Non-attack intents | Defence and other intent types keep their raw values. | `EnemyBehaviourComponentTest`, `EnemyIntentDisplayTest` |
| TF-01 | Integration | Enemy factory in rendering context | Enemy receives `FloatingDamageDisplay`. | `EnemyFactoryTest` |
| TF-02 | Integration | Player factory in rendering context | Player receives `FloatingDamageDisplay`. | `PlayerFactoryTest` |

### Manual play-test checklist

Perform these checks in a battle with at least one player and enemy entity:

- [ ] Play a normal damage card and confirm a white value appears above the damaged enemy.
- [ ] Apply enough block/armour to absorb an incoming hit and confirm no value appears.
- [ ] Apply piercing damage and confirm an orange value appears despite block and armour.
- [ ] Apply poison, end the relevant turn, and confirm a green value appears on tick damage.
- [ ] Hit a low-health target with excessive damage and confirm the shown value is no greater than
      the target's health before impact.
- [ ] Roll an enemy attack intent, apply Strength to that enemy, and confirm the shown value changes
      before the enemy takes its turn.
- [ ] Roll an enemy attack intent, apply Feeble to that enemy, and confirm the shown value decreases.
- [ ] Roll an enemy attack intent, apply/remove Vulnerable on the player, and confirm the shown value
      updates immediately.
- [ ] Trigger several damage events quickly and confirm values remain legible, rise, and disappear.

### Execution procedure

Run commands from the `source` directory. The local machine's default `java` command may point to
Java 8, while Spotless requires Java 17 or later. Use the installed Java 17 runtime for formatting:

```powershell
$env:JAVA_HOME = "C:\Program Files\Java\jdk-17"
$env:Path = "C:\Program Files\Java\jdk-17\bin;" + $env:Path
.\gradlew.bat spotlessApply
.\gradlew.bat spotlessJavaCheck
.\gradlew.bat core:compileJava
.\gradlew.bat test
```

### Entry and exit criteria

**Entry criteria**

- The branch compiles with the project Gradle wrapper.
- Rendering services are available for factory display-attachment tests.

**Exit criteria**

- `spotlessJavaCheck`, `core:compileJava`, and `test` complete successfully.
- All automated cases in the table pass.
- Every manual checklist item is checked during a battle play-through.
- The GitHub Actions Java Format and Game Unit Tests checks are green.

## Risks and mitigations

| Risk | Mitigation |
| --- | --- |
| UI displays raw incoming damage rather than health lost | `DamageTakenEvent` is emitted only after mitigation and contains the actual health loss. |
| Display and damage calculation diverge | Both attack execution and intent display use `resolveAttackDamage()`. |
| Event listener remains after an entity is removed | `FloatingDamageDisplay.dispose()` unregisters its listener and disposes its font. |
| Repeated damage values overlap | The display offsets simultaneous values into horizontal and vertical slots. |
| Local formatting fails under Java 8 | Run Spotless with Java 17 as shown above. |
