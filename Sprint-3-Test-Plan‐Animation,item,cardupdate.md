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

## Item Inventory, Shop Discount & Item Library

**Item names:** items are shown to players under their final names. Code, enum values and test names still use the original identifiers:

| Display name | Code name |
|---|---|
| Shard of Fortune | Lucky Coin (`LUCKY_COIN`) |
| Ember of the Divine | Energy Crystal (`ENERGY_CRYSTAL`) |
| Relic of Commerce | Merchant's Favor (`MERCHANTS_FAVOR`) |
| Aegis Fragment | Iron Aegis (`IRON_AEGIS`) |
| Blessed Crest | Warrior's Crest (`WARRIORS_CREST`) |

**What was tested:**

| Component | Behaviour verified |
|---|---|
| PlayerRunState | Owned items persist across multiple battles and stack on each new player; captured values survive screen disposal; invalid state is rejected without partially changing existing values; `getOwnedItems()` is an immutable view; removing an owned item updates derived effects; battle consumables (Aegis Fragment, Blessed Crest) stay owned until explicitly used |
| PlayerRunState (Shard of Fortune and shop discount) | The Shard of Fortune bonus is previewed identically to what is claimed; with several shards only one is used per gold reward; the total bonus is capped at +20; shop discount still respects its 50% cap across many owned items |
| IntegratedShopTransactionGateway | A purchase charges the discounted price; an unaffordable full price is allowed when the discounted price is affordable; the 50% cap case and the no-discount case; insufficient funds are rejected even with a discount; rollback paths (deck rejects the card, currency update fails, rollback failure) leave the player uncharged |
| MerchantsFavorEffect (Relic of Commerce) | Applies 10% on first use, stacks across applications, capped at 50% |
| EnergyCrystalEffect (Ember of the Divine) | +1 max energy per use; stacks; total max energy capped at 5; fires `updateEnergy` so the HUD refreshes |
| RewardGenerator | Gold stays within 20–30; the same seed reproduces the same result; the item pool contains every `ItemType`; Ember of the Divine drops less often than every other item over 9,000 seeded draws |
| ItemFormatting | Each of the 5 `ItemType`s maps to its confirmed display name |
| ItemLibraryScreen | The texture preload list contains the menu background, button frame and every item's artwork with no duplicates; every item has a distinct, non-blank display name |

**Verified in live builds (not unit-testable):**

| Area | What was checked |
|---|---|
| Shop UI | Discounted price shows as "X GOLD (-Y%)" and the Relic of Commerce count is displayed; the price shown matches the price charged |
| Inventory popup | Items aggregate by type with counts; opens from both the battle screen and the map screen |
| Victory screen | A reward must be chosen before leaving (clicking blank space no longer exits); the old plain-text heading no longer overlaps the reward panel |
| Item Library | Opens from the Library menu; all 5 items show artwork and description; item names match the reward cards |

**Test coverage:** 44 dedicated unit tests, all passing: 41 on `Feature7-Inventory` (`PlayerRunStateTest` 13, `IntegratedShopTransactionGatewayTest` 12, `ItemFormattingTest` 5, `EnergyCrystalEffectTest` 4, `RewardGeneratorTest` 4, `MerchantsFavorEffectTest` 3) and 3 in `ItemLibraryScreenTest`. Verified via `./gradlew core:test --tests "*PlayerRunState*" --tests "*IntegratedShopTransactionGateway*" --tests "*MerchantsFavorEffect*" --tests "*EnergyCrystalEffect*" --tests "*RewardGenerator*" --tests "*ItemFormatting*"` and `./gradlew core:test --tests "*ItemLibraryScreen*"`.

**Sufficiency:** The logic the rest of the team depends on (persistence across battles, Shard of Fortune and discount maths and caps, drop weighting, name mapping, texture preloading, purchase rollback) is covered, including boundary cases (+20 Shard of Fortune cap, 50% discount cap, 5 max-energy cap, rollback). `ShopDisplay`, `InventoryPopupComponent`, `EndBattleScreen` and the map-screen inventory button build Scene2D widgets against a live OpenGL context and skin, so they can't be asserted in a headless unit test; they were verified in live builds instead. The victory-screen click fix has no automated test.

**Status:** `Feature7-Inventory` is merged into the team branch (PR #344, then later commits up to `25a1f052`). The Item Library is in an open PR into `Feature-5` and will be merged after this branch reaches main.

**Test files:**
- source/core/src/test/com/csse3200/game/maps/PlayerRunStateTest.java
- source/core/src/test/com/csse3200/game/encounters/integration/IntegratedShopTransactionGatewayTest.java
- source/core/src/test/com/csse3200/game/rewards/EnergyCrystalEffectTest.java
- source/core/src/test/com/csse3200/game/rewards/MerchantsFavorEffectTest.java
- source/core/src/test/com/csse3200/game/rewards/RewardGeneratorTest.java
- source/core/src/test/com/csse3200/game/rewards/ItemFormattingTest.java
- source/core/src/test/com/csse3200/game/screens/ItemLibraryScreenTest.java