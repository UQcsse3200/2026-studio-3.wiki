# Combat Animation Foundation

## 1. Overview

When a card is played, a short visual plays on the target based on the resolved effect type. The system is split into two layers:

- **Rendering components** — reusable "how to draw" logic. Not tied to any specific effect; any teammate's effect can use any of these.
- **Registration files** — each teammate's own file, where they decide which rendering component to use for which effect type, and with what parameters (colour, size, duration, etc.).

This split means rendering logic is shared and rarely changes, while each person's own design choices live in their own file with no risk of conflicts.

## 2. Core files

**`EffectVisualStyle.java`**

A plain data record describing how one visual looks: icon path (or null for a generated glow), colour, duration, start/end scale, and upward drift. Used by the Icon Scale & Fade rendering component below.

**`EffectVisualRegistry.java`**

A lookup table mapping `EffectType` to its visual style. Each teammate registers their own effect types into this shared registry from their own file. Unregistered types fall back to a default glow instead of crashing.

**`BattleAnimationCoordinator.java`**

Listens to the battle system's existing card-effect events. When a card resolves, it looks up each effect's style from the registry, spawns the right visual on the right target (single enemy, all enemies, or the player), staggers multiple effects in time so they don't overlap, and cleans up finished visuals automatically. Already wired into `BattleScreen`; nothing else needs to touch it.

## 3. Rendering styles — one file per style

Each style is its own independent component file. If your effect fits one of these, reuse it (just register your own parameters — colour, size, duration — in your own registration file). **Before building a new rendering style, check this table first and post in the group chat** — don't build a new one without checking, so we don't end up with two components doing the same thing.

| Style | File | Good for |
|---|---|---|
| Icon Scale & Fade | `EffectVisualComponent.java` | A single icon that grows and fades — most status/buff effects (shield for Block, heart for Heal, etc.) |
| Burst / Particles | `EffectBurstComponent.java` | Several small particles fly outward and fade — used for Damage (round dots) and Sunder (jagged spinning shards with a downward drop). Shape and gravity are per-effect parameters, not hardcoded — see the owning registration file for how to configure a new combination. |
| Path / Slash | `EffectProjectileComponent.java` | A slim shape travels from an offset point, through the target, to another offset point, fading as it goes — used for Pierce. Direction, reach and travel speed are constructor parameters, tuned per-effect in the registration file rather than in this component. |

More styles will be added to this table as they're built — if what you need isn't here yet, that's expected; just check with the group before starting one.

## 4. How to register your own effect

```java
public final class YourEffectVisuals {
  public static void registerAll(EffectVisualRegistry registry) {
    registry.register(
        EffectType.YOUR_TYPE,
        new EffectVisualStyle("icon/path.png", Color.YOUR_COLOUR, duration, startScale, endScale, rise));
  }
}
```

Then in `BattleScreen`, add one line calling your `registerAll(effectVisualRegistry)` next to the existing registration calls — nothing else to change.

## 5. Offensive effect visuals (Damage, Pierce, Sunder)

| Effect | Style | Look | Demo |
|---|---|---|---|
| **Damage** | Burst / Particles (`EffectBurstComponent`, `ParticleShape.DOT`) | Round orange-red dots scatter outward and fade |https://github.com/user-attachments/assets/786a0bad-f518-4b41-82dd-eb7cddf9b5ad|
| **Pierce** | Path / Slash (`EffectProjectileComponent`) | A slim white blade slashes through the target, fading as it travels |https://github.com/user-attachments/assets/dfb22738-7afb-4567-9ab0-7ed336862161|
| **Sunder** | Burst / Particles (`EffectBurstComponent`, `ParticleShape.SHARD`, gravity on) | Grey jagged shards spin, fly out, then fall like broken armour |https://github.com/user-attachments/assets/63055585-bf5d-4f69-b895-204820d33ef3|

## 6. Player effect visuals (Block, Fortify, Heal, Strength, Energy Gain, Cleanse)

| Effect | Style | Look | Demo |
|---|---|---|---|
| **Block** | Icon (`EffectVisualComponent`) | A shield icon grows over the player, drifts slightly upward and fades | <img width="700" alt="Block effect" src="https://github.com/user-attachments/assets/b0f25ca9-3c8b-46ef-a2e2-e1c926d04b9d" /> |
| **Fortify** | Icon (`EffectVisualComponent`) | A fortify icon swells larger than Block's, with only a slight upward drift, then fades | <img width="700" alt="Fortify effect (Iron Oath)" src="https://github.com/user-attachments/assets/77bbee8f-ff51-4c1f-80d9-5aa0086b84ce" /> |
| **Heal** | Icon (`EffectVisualComponent`) | A heal icon grows and floats clearly upward as it fades, reading as health rising | <img width="700" alt="Heal effect (Bandage)" src="https://github.com/user-attachments/assets/3b09fff7-9484-424c-a236-2853c3fdb6ef" /> |
| **Strength** | Icon (`EffectVisualComponent`) | A buff icon swells to 1.5× in place with no drift, reading as powering up (placeholder art: enemy buff intent icon) | <img width="700" alt="Strength effect (Inner Focus)" src="https://github.com/user-attachments/assets/05759732-ab82-4413-bc29-166259306ca7" /> |
| **Energy Gain** | Burst / Particles (`EffectBurstComponent`, `ParticleShape.DOT`) | Yellow sparks scatter outward and shrink away to nothing | <img width="700" alt="Energy Gain effect (Astral Ward)" src="https://github.com/user-attachments/assets/6d7a1168-08cd-4b31-a050-a38fb99c98b5" /> |
| **Cleanse** | Burst / Particles (`EffectBurstComponent`, `ParticleShape.SHARD`, gravity on) | Purple shards spin off the player and fall away, like debuffs dropping off | <img width="700" alt="Cleanse effect (Purify)" src="https://github.com/user-attachments/assets/f7bbfa06-a15c-42f2-af1f-85dd9c7ca0f7" /> |

## 7. Enemy Status Effect Animations(POISON, VULNERABLE, FEEBLE)

Enemy status effects use a four-frame application animation followed by a persistent looping animation. Multiple active statuses orbit the enemy while their images remain upright.

| Effect | Style | Look | Demo |
| --- | --- | --- | --- |
| **Poison** | Four-frame sprite animation (`EnemyStatusEffectVisualComponent`) | Green bubbles and mist appear over the enemy, followed by a persistent looping effect. | <img src="POISON_GIF_URL" alt="Poison animation" width="240"> |
| **Vulnerable** | Four-frame sprite animation (`EnemyStatusEffectVisualComponent`) | Red cracks and a broken shield appear over the enemy, followed by a persistent looping effect. | <img src="VULNERABLE_GIF_URL" alt="Vulnerable animation" width="240"> |
| **Feeble** | Four-frame sprite animation (`EnemyStatusEffectVisualComponent`) | Purple downward arrows and a weakening aura appear over the enemy, followed by a persistent looping effect. | <img src="FEEBLE_GIF_URL" alt="Feeble animation" width="240"> |
| **Two active statuses** | Two looping sprites on an elliptical orbit | Two status effects orbit the enemy with 180° spacing. Each image stays upright and continues its frame animation. | <img src="TWO_STATUS_EFFECTS_GIF_URL" alt="Two simultaneous status effects" width="240"> |
| **Three active statuses** | Three looping sprites on an elliptical orbit | Poison, Vulnerable and Feeble orbit the enemy with 120° spacing. Each image stays upright and continues its frame animation. | <img src="THREE_STATUS_EFFECTS_GIF_URL" alt="Three simultaneous status effects" width="240"> |