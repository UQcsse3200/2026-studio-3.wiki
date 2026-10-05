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