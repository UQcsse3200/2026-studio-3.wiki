# Sprint 3 Test Plan — Animation, Items and Card Upgrades

## Test strategy

Sprint 3 testing combines automated unit and integration tests with live game verification. Pure logic, state transitions, boundary conditions and cross-component contracts are covered by JUnit tests. Scene2D layout, texture rendering, animation timing and input behaviour require a live LibGDX/OpenGL context, so those behaviours are verified manually in a running game.

The automated tests prioritise:

- deterministic results through seeded random generators;
- boundary cases such as item stacking and maximum bonus caps;
- persistence across screen disposal and player-entity recreation;
- integration between rewards, run state, battle effects, the shop and HUD events;
- failure and rollback paths that must not partially mutate player state; and
- regression coverage for component lifecycle order and null-safe popup configuration.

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
| `ItemInventory` | Stores duplicate items in acquisition order; counts stacked copies; removes only one copy at a time; reports missing items safely; rejects null item types; and returns an immutable snapshot that cannot mutate the underlying inventory |
| PlayerRunState | Owned items persist across multiple battles and stack on each new player; captured values survive screen disposal; invalid state is rejected without partially changing existing values; `getOwnedItems()` is an immutable view; removing an owned item updates derived effects; battle consumables (Aegis Fragment, Blessed Crest) stay owned until explicitly used |
| PlayerRunState (Shard of Fortune and shop discount) | The Shard of Fortune bonus is 10% of the balance after adding the base reward, rounded with `Math.round` and capped at +20; the preview exactly matches the claimed amount; only one shard is consumed per gold reward; choosing an item reward retains the shard; shop discount still respects its 50% cap across many owned items |
| IntegratedShopTransactionGateway | A purchase charges the discounted price; an unaffordable full price is allowed when the discounted price is affordable; the 50% cap case and the no-discount case; insufficient funds are rejected even with a discount; rollback paths (deck rejects the card, currency update fails, rollback failure) leave the player uncharged |
| MerchantsFavorEffect (Relic of Commerce) | Applies 10% on first use, stacks across applications, capped at 50% |
| EnergyCrystalEffect (Ember of the Divine) | +1 max energy per use; stacks; total max energy capped at 5; fires `updateEnergy` so the HUD refreshes |
| IronAegisEffect (Aegis Fragment) | Applies +5 armour per consumed copy; repeated applications stack correctly (+10 after two copies) |
| WarriorsCrestEffect (Blessed Crest) | Adds one `STRENGTH` status per consumed copy without changing base attack; stacked Strength is read through the Team 7 player-state adapter and increases resolved card damage correctly |
| ItemEffectApplier | Dispatches each item type to the correct effect implementation, including both new combat consumables |
| RewardGenerator | Gold stays within 20–30; the same seed reproduces the same result; the item pool contains every `ItemType`; Ember of the Divine drops less often than every other item over 9,000 seeded draws |
| RewardIntegration | Claimed gold is immediately stored in `PlayerRunState`; Shard of Fortune is consumed only by a gold claim and retained when an item is selected; Ember of the Divine and Relic of Commerce are reapplied through the shared run state |
| ItemFormatting | Each of the 5 `ItemType`s maps to its confirmed display name |
| PopupDisplay | Background, padding, close-button visibility and title style can be configured before component creation without a null `Window`; repeated pre-create background configuration is safe and the last setting is retained |
| ItemLibraryScreen | The texture preload list contains the menu background, button frame and every item's artwork with no duplicates; every item has a distinct, non-blank display name |

**Verified in live builds (not unit-testable):**

| Area | What was checked |
|---|---|
| Shop UI | Discounted price shows as "X GOLD (-Y%)" and the Relic of Commerce count is displayed; the price shown matches the price charged |
| Inventory popup | Items aggregate by type with counts and matching artwork; opens from both battle and map screens; battle consumables show `USE`, decrement by one after successful use and display pixel-style feedback; use is disabled outside the player's turn and on the map screen |
| Battle item effects | Aegis Fragment visibly adds 5 armour; Blessed Crest adds one Strength and increases subsequently resolved card damage; passive items are not accidentally consumed |
| Victory screen | A reward must be chosen before leaving (clicking blank space no longer exits); reward titles, icons and descriptions match the selected `RewardOption`; Shard of Fortune shows the same base, bonus and final total used by the claim logic; the old plain-text heading no longer overlaps the reward panel |
| Gold/HUD integration | Claiming gold updates the durable run balance; after returning to gameplay the HUD receives the `updateMoney` event and displays the persisted amount |
| Popup lifecycle regression | Starting a new game and opening the inventory from the map no longer crashes when `InventoryPopupComponent.create()` runs before `PopupDisplay.create()` |
| Battle and map menu UI | Card Inventory, Item Inventory and End Turn retain their actions after restyling; the map inventory button uses the same themed inventory icon and opens the same shared popup without covering map UI |
| Item Library | Opens from the Library menu; all 5 items show artwork and description; item names match the reward cards |

**Test coverage:** 56 relevant automated tests are present on the team branch and passed together on 5 October 2026: `PlayerRunStateTest` 13, `IntegratedShopTransactionGatewayTest` 12, `ItemFormattingTest` 5, `EnergyCrystalEffectTest` 4, `RewardGeneratorTest` 4, `MerchantsFavorEffectTest` 3, `ItemInventoryTest` 4, `IronAegisEffectTest` 1, `WarriorsCrestEffectTest` 1, `ItemEffectApplierTest` 2, `RewardIntegrationTest` 5 and `PopupDisplayTest` 2. The Item Library branch adds 3 `ItemLibraryScreenTest` tests, giving 59 tests across the related branches.

Team-branch verification command:

```bash
./gradlew core:test \
  --tests "*PlayerRunState*" \
  --tests "*IntegratedShopTransactionGateway*" \
  --tests "*MerchantsFavorEffect*" \
  --tests "*EnergyCrystalEffect*" \
  --tests "*IronAegisEffect*" \
  --tests "*WarriorsCrestEffect*" \
  --tests "*ItemEffectApplier*" \
  --tests "*ItemInventory*" \
  --tests "*RewardGenerator*" \
  --tests "*RewardIntegration*" \
  --tests "*ItemFormatting*" \
  --tests "*PopupDisplay*"
```

Item Library verification command:

```bash
./gradlew core:test --tests "*ItemLibraryScreen*"
```

**Sufficiency:** The reusable data structure, cross-battle persistence, active-consumable dispatch, Strength-to-card-damage integration, reward claim behaviour, shop transactions, popup lifecycle and numerical caps are covered automatically. Boundary coverage includes the +20 Shard of Fortune cap, 50% discount cap, 5 maximum-energy cap, duplicate-item removal and transaction rollback. `ShopDisplay`, `InventoryPopupComponent`, `RewardDisplay`, `EndBattleScreen`, battle-menu controls and the map-screen inventory button construct Scene2D widgets against a live OpenGL context and skin, so exact layout, textures, hover states and click targets cannot be meaningfully asserted in the headless unit suite; these were verified in live builds. The visual redesign and victory-screen blank-click behaviour remain manual checks.

**Status:** `Feature7-Inventory` is merged into the team branch (PR #344, through commit `25a1f052`). The matching map inventory-button styling is in PR #345. The Item Library is in an open PR into `Feature-5` and will be merged after the relevant branch reaches main.

**Test files:**
```
source/core/src/test/com/csse3200/game/maps/PlayerRunStateTest.java
source/core/src/test/com/csse3200/game/encounters/integration/IntegratedShopTransactionGatewayTest.java
source/core/src/test/com/csse3200/game/rewards/EnergyCrystalEffectTest.java
source/core/src/test/com/csse3200/game/rewards/MerchantsFavorEffectTest.java
source/core/src/test/com/csse3200/game/rewards/IronAegisEffectTest.java
source/core/src/test/com/csse3200/game/rewards/WarriorsCrestEffectTest.java
source/core/src/test/com/csse3200/game/rewards/ItemEffectApplierTest.java
source/core/src/test/com/csse3200/game/rewards/ItemInventoryTest.java
source/core/src/test/com/csse3200/game/rewards/RewardGeneratorTest.java
source/core/src/test/com/csse3200/game/rewards/RewardIntegrationTest.java
source/core/src/test/com/csse3200/game/rewards/ItemFormattingTest.java
source/core/src/test/com/csse3200/game/ui/PopupDisplayTest.java
source/core/src/test/com/csse3200/game/screens/ItemLibraryScreenTest.java
```

## Enemy Status Effects & Enemy Attack Animations

**What was tested:**

| Component | Behaviour covered |
|---|---|
| `EnemyStatusEffectVisuals` | Poison, Vulnerable and Feeble use distinct four-frame textures; registration preserves other effects' styles |
| `EnemyStatusEffectVisualComponent` | Application playback and fade; persistent animation loops; centred single effects and elliptical two-/three-status orbits; positioning on tall and short enemies at different scales |
| `BattleAnimationCoordinator` | Correct targets and effect ordering for Poison Dagger, Expose and Sentinel's Rebuke; repeated applications do not duplicate persistent visuals; removal, cleanse, death and screen disposal clean up effects |
| `EnemyAnimationController` | Attack frames and fallback lunge; return to the original position without drift; interruption and listener cleanup; completion callback runs once after attack frames and movement finish |
| Battle-loop integration | Enemies attack sequentially without repeated damage; longer animations delay the next enemy; lethal attacks finish before defeat and prevent further enemy attacks |

**Live verification checks:**

| Area | Expected result |
|---|---|
| Card targeting | Status cards can be dragged onto eligible enemies and display effects on the correct targets |
| Status presentation | Each effect remains recognisable alone and in combinations; animations follow enemies during movement and scaling |
| Status cleanup | Persistent visuals disappear when the corresponding status expires, is removed, or the enemy dies |
| Enemy attacks | Each enemy moves forward and returns before the next attack; repeated turns cause no position drift |

**Test coverage:** 49 automated test methods across three files: 14 visual-component tests, 8 status-integration tests and 27 enemy-animation-controller tests.

Run from `source`:

```bash
./gradlew core:test \
  --tests "*EnemyStatusEffectVisualComponentTest" \
  --tests "*EnemyStatusVisualIntegrationTest" \
  --tests "*EnemyAnimationControllerTest"
```

**Sufficiency:** Automated tests cover frame selection, positioning, target routing, cleanup and attack-completion callbacks. Live checks cover readability, drag targeting and animation timing. Gameplay damage and duration rules remain owned by their respective systems.
Status: Implementation and tests are present on Animation&item&cardupgrade at 1e228b21. Test execution and live-check results require confirmation for the final merged version.

**Test files:**
```
source/core/src/test/com/csse3200/game/components/battle/EnemyStatusEffectVisualComponentTest.java
source/core/src/test/com/csse3200/game/components/battle/EnemyStatusVisualIntegrationTest.java
source/core/src/test/com/csse3200/game/components/enemy/EnemyAnimationControllerTest.java
```
