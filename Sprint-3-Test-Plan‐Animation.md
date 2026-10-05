## Offensive Attack Animations

**What was tested:**

| Component | Behaviour verified |
|---|---|
| `EffectVisualStyle` | All fields store exactly as given; icon path can be null for a generated glow; rejects null colour, non-positive duration, non-positive scales |
| `EffectVisualRegistry` | A registered style is returned unchanged on lookup; an unregistered or null type falls back to a default glow instead of null/crash; re-registering the same type replaces the earlier style; register rejects null type/style |
| `EffectBurstComponent` | Damage and Sunder both resolve correctly in battle and visually match the "Card effect resolution" debug panel's resolved value |
| `EffectProjectileComponent` | Pierce resolves correctly in battle and visually matches the debug panel's resolved value |
| `BattleAnimationCoordinator` | Multiple resolved effects on one card (e.g. Sunder + Damage on Unseal the Breach) play staggered in sequence rather than overlapping |

**Test coverage:** 11 dedicated unit tests across `EffectVisualStyleTest.java` and `EffectVisualRegistryTest.java`, all passing. Verified via `./gradlew core:test --tests "*EffectVisual*"`.

**Sufficiency:** Covers every boundary condition in the style/registry layer that the rest of the team's visuals depend on — null handling, fallback behaviour, and replace-on-reregister. The renderer components (`EffectBurstComponent`, `EffectProjectileComponent`) draw directly via SpriteBatch/Pixmap against a live OpenGL context, so their output can't be asserted in a headless unit test; these were verified through live builds instead, cross-checking each effect's visual against the debug panel's resolved value rather than just confirming a visual played.

**Status:** Merged to the team branch (commit b97073a2 / cfe3335b).

**Test files:**
```
source/core/src/test/com/csse3200/game/components/battle/EffectVisualStyleTest.java
source/core/src/test/com/csse3200/game/components/battle/EffectVisualRegistryTest.java
```