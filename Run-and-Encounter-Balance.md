## Purpose

This page records Team 6's Sprint 4 run and encounter balance work ([#431](https://github.com/UQcsse3200/2026-studio-3/issues/431)). It covers:

- where each tunable run value lives and which team owns it;
- encounter pressure baselines for normal, elite and boss fights;
- findings for Teams 1, 2 and 7;
- verification that Forbidden cards survive the full reward, save, load and next-battle journey.

Card values and accept/retest decisions are on [Card Values and Balance Review](https://github.com/UQcsse3200/2026-studio-3/wiki/Card-Values-and-Balance-Review). This page does not change any card numbers except the Doom Sigil+ fix below, and no other team's systems were edited.

Paths are relative to `source/core/`.

## Balance inventory

| Value | Default | Source | Applied by | Owning team | Notes |
| --- | --- | --- | --- | --- | --- |
| Player current HP | 100 | `assets/configs/player.json` → `health` | `PlayerFactory` → `CombatStatsComponent`; kept in `PlayerRunState` | Team 7 | Saved as `PlayerSaveData.currentHealth`. Changed by combat, Chance, Campfire and Temple. |
| Player max HP | 100 | `player.json` → `maxHealth` | `PlayerFactory` / `PlayerRunState` | Team 7 | Temple Vitality +20. Saved. |
| Player base attack | 10 | `player.json` → `baseAttack` | `PlayerFactory` | Team 7 | Not saved. |
| Starting gold | 50 | `player.json` → `gold` | `PlayerFactory` / `InventoryComponent` | Team 7 | Java `PlayerConfig` default is 10; the JSON value wins. |
| Max energy | 3 | `player.json` → `maxEnergy` | `EnergyComponent` via `PlayerFactory.resolveMaxEnergy` | Team 7 | Energy Crystal / Temple Focus +1 via `RunState.playerMaxEnergy`. **Not saved** in `PlayerSaveData`. |
| Energy refill | Full each turn | Hardcoded | `EnergyComponent.onTurnStart`, called by `BattleController` | Team 7 | No config. |
| Opening hand | 5 | Hardcoded `BattleScreen.AMOUNT_OF_CARDS_IN_DECK` | `BattleDeck.drawCards(5)` | Team 6 | No separate per-turn draw value. |
| Starter deck | 11 cards | Hardcoded `PlayerDeckFactory.STARTER_DECK_CARD_IDS` | `RunState.getOrCreatePlayerDeck` | Team 6 | Restored from `DeckSaveData`. |
| Campfire rest heal | 30% max HP (min 1) | Hardcoded `CampfireScreen.REST_HEAL_PERCENT` | `CampfireScreen.applyRest` | Team 2 | Capped at max HP. |
| Post-battle gold | 20–30 | Hardcoded `RewardGenerator.MIN_GOLD` / `MAX_GOLD` | `RewardService` | Team 6 | Lucky Coin multiplies. |
| Card reward choices | Up to 3 | `CardRewardSelection.MAX_CHOICES` + `assets/configs/cardAcquisitionPool.json` | `CardRewardSelectionGenerator` | Team 6 | Normal/elite rarity weights: see [Post-Battle Card Reward Probabilities](https://github.com/UQcsse3200/2026-studio-3/wiki/Post%E2%80%90Battle-Card-Reward-Probabilities). |
| Shop prices | COMMON 20±5, UNCOMMON 35±5, RARE 50±5 | Hardcoded `ShopInventoryGenerator` | Shop screens | Team 2 | `shopItems.json` is **not** used by the live shop. |
| Shop offers and stock | 3 offers, stock 1–3 | Hardcoded `ShopInventoryGenerator` | `ShopInventoryGenerator.createShop` | Team 2 | Live shop path. |
| Chance HP / gold changes | e.g. shrine −10 HP / +25 gold, healer +20 HP / −10 gold | `assets/configs/chanceEncounters.json` | `ChanceOutcomeApplier` | Team 2 | Fountain and dice use hardcoded behaviour values; their JSON values are zero. |
| Enemy base HP / ATK / armour | See `enemies.json` | `assets/configs/enemies.json` | `EnemyFactory` / `BattleGameArea` | Team 1 | Armour is not scaled. |
| Enemy progression scaling | NORMAL and BOSS +8% HP / +5% ATK per step; ELITE +10% / +7% | Hardcoded `EnemyScaling` | `BattleGameArea` | Team 1 | Applied on top of the JSON base values. |
| Encounter line-ups | COMBAT / ELITE / FINAL | `assets/configs/encounters.json` | `BattleEncounterSelector` | Team 1 | Weighted, gated by progression. |
| Map room mix | Combat 60 / event 20 / elite 10 / shop 10 | Hardcoded `MapGenerationConfig` / `NodePoolGenerator` | `NodePoolGenerator` | Team 2 | Campfire forced at `MAP_HEIGHT - 1`. |
| Saved player fields | HP, max HP, gold | Save schema | `GameStateSnapshotProvider` / `SaveGameRestoreService` | Team 5 | Not saved: max energy, owned items (Lucky Coin, Merchant's Favor, Energy Crystal). |

### Curse items

Shattered Aegis, Brand of the Damned and Blood-Oath Sigil are applied once per owned copy when a battle starts (`BattleScreen`) and last for that battle. Ashen Ember is applied once when acquired.

| Curse | Effect | Applied in | Introduced in | Cards affected |
| --- | --- | --- | --- | --- |
| Shattered Aegis | Each Block gain −1 per copy, minimum 0 | `ShatteredAegisEffect` → `CursePenalties.BLOCK_PENALTY`, read by `CardEffectHandler` and `Team7PlayerStateAdapter` | `d02dac21` | BLOCK: Defend, Sealed Pact, Astral Ward, Humble Sanctuary, Consecrated Rampart. **FORTIFY is not reduced**: Iron Oath goes through `addArmour` with no penalty. |
| Brand of the Damned | Each Strength gain −1 per copy, minimum 0 | `BrandOfTheDamnedEffect` → `CursePenalties.STRENGTH_PENALTY`, same call sites plus Warrior's Crest | `1a1f7c54`, reworked in `d02dac21` | STRENGTH: Inner Focus, Sealed Pact, Astral Ward. Block is not affected. |
| Blood-Oath Sigil | Lose 2 HP per copy at the start of each player turn, never below 1 HP; bypasses Block and Armour | `BattleController.applyBloodOathAtTurnStart` | `8d5a1ed0` | None directly; makes long fights more costly. |
| Ashen Ember | Max energy −1, minimum 1 | `AshenEmberEffect` via `ItemEffectApplier` | `1a1f7c54` | From base 3 energy, 3-cost Sealed Pact and Blood Price cannot be played unless max energy is raised first. |

## Encounter baselines

Snapshot of `enemies.json`, `encounters.json` and `EnemyScaling` taken on 13 Oct 2026. Team 1 owns these numbers; this is a review snapshot, not a test lock. The player starts at 100 HP with 3 energy and a 5-card opening hand.

### Progression 0

| Tier | Encounter | Total enemy HP | Notable ATK | Notes |
| --- | --- | --- | --- | --- |
| Normal | `crawler_alone` (bone_crawler) | 30 | 5 (+2 armour) | Low-pressure opener |
| Normal | `shade_pair` (2× lesser_shade) | 48 | 6 each | Two sources of chip damage; erratic AI |
| Normal | `crawler_and_shade` | 54 | 5 / 6 | Mixed |
| Elite | `guardian_and_shade` | 96 | 10 (+5 armour) / 6 | Taunt and shield-break retaliation |
| Elite | `void_knight_alone` | 40 | **16** | Low HP, high burst |
| Boss | `boss_knight` (Vitium) | 150 | 14 (+8 armour) | Phased AI |

### Progression 5

| Enemy | Scaled HP | Scaled ATK | Armour |
| --- | --- | --- | --- |
| bone_crawler | 42 | 6 | 2 |
| lesser_shade | 34 | 8 | 0 |
| tomb_guardian | 108 | 14 | 5 |
| void_knight | 60 | 22 | 0 |
| boss_knight | 210 | 18 | 8 |

Live playtest results for these encounters were not recorded this sprint.

## Findings for other teams

These findings were prepared for the owning teams and have not yet been confirmed with them. No other team's code was changed.

| # | Finding | Evidence | Possible change | Owner | Status |
| --- | --- | --- | --- | --- | --- |
| 1 | Void Knight ATK 16 (22 at progression 5) on 40–60 HP can produce burst deaths when the player has little Block or Armour | `enemies.json`, `EnemyScaling` | Lower early ATK, add a telegraph, or keep as the elite's identity | Team 1 | Open |
| 2 | Boss HP uses the NORMAL scaling rates; at progression 5 it reaches 210 HP, so long fights may come from HP length rather than threat | `EnemyScaling`, `boss_knight` | Separate boss curve or phase HP caps, only if playtests confirm stalling | Team 1 | Open |
| 3 | Enemy `DEFEND` calls `CombatStatsComponent.addArmour`, so enemy Armour persists and stacks across turns, unlike player Block. Defensive AIs (defend 4–5) can build permanent Armour and stall fights | `EnemyBehaviourComponent.defend()`, AI `DEFEND_AMOUNT` constants | Make enemy DEFEND clear each turn, cap it, or document permanent Armour as intended | Team 1 | Open |
| 4 | `shopItems.json` prices are unused; the live shop uses hardcoded rarity prices | `ShopInventoryGenerator` | Use one source of truth | Team 2 | Open |
| 5 | Chance fountain and dice outcomes are hardcoded; their JSON values are placeholders | Behaviour classes vs `chanceEncounters.json` | Align JSON with live values | Team 2 | Open |
| 6 | Campfire rest heal is hardcoded at 30% | `CampfireScreen.REST_HEAL_PERCENT` | Optional config value | Team 2 | Open |
| 7 | Max energy upgrades are not saved | `PlayerSaveData` | Save max energy and owned items | Team 5 / Team 7 | Open |
| 8 | Starting gold is 50 in JSON but 10 as the Java default | `player.json` / `PlayerConfig` | Align the Java default to 50 | Team 7 | Open |

### Status rules resolved on main

Checked on `main` at `43474905` (19 Oct 2026). The tests are in `ArmourAndStatusEffectTest` and pass on JDK 21.

| Rule | Merged in | Covering tests | Effect on Team 6 cards |
| --- | --- | --- | --- |
| Strength gains add to the existing value and keep the longer duration; permanent Strength wins | [#489](https://github.com/UQcsse3200/2026-studio-3/pull/489) (`c41809a7`) | `strengthReapplicationAddsToTheExistingValue`, `strengthReapplicationKeepsTheLongerDurationAndNotifiesEachTime`, `permanentStrengthWinsInEitherApplicationOrder` | Sealed Pact, Inner Focus and Astral Ward stack. Boss-fight retest is tracked on [Card Values and Balance Review](https://github.com/UQcsse3200/2026-studio-3/wiki/Card-Values-and-Balance-Review). |
| Vulnerable never stacks intensity and keeps the longer remaining duration; permanent Vulnerable wins | [#476](https://github.com/UQcsse3200/2026-studio-3/pull/476) (`a716285d`) | `vulnerableReapplicationExtendsShorterDuration`, `vulnerableReapplicationUsesRemainingDurationWithoutStacking`, `permanentVulnerableWinsInEitherApplicationOrder`, `mergedVulnerableExpiresWithOneNotificationPerApplicationAndRemoval` | Doom Sigil+ (3 turns) is not cut short by a later 2-turn Expose, Poison Mark or Rift Lance. |

#476 also made Strength non-stacking; #489 replaced that part. The Vulnerable rule from #476 is unchanged.

## Forbidden card upgrades

| Card | Base | Upgrade |
| --- | --- | --- |
| Sealed Pact | 3 energy: 3 Strength + 6 Block | 4 Strength + 9 Block |
| Blood Price | 3 energy: 20 damage | 28 damage |
| Doom Sigil | 2 energy: 1 Vulnerable for 2 turns + 4 Poison for 3 turns | 1 Vulnerable for **3 turns** + 6 Poison for 3 turns |
| Iron Oath | 1 energy: FORTIFY 4 (Armour) | FORTIFY 6 |

**Doom Sigil+ fix:** the upgrade previously raised Vulnerable's value. Vulnerable is a fixed 1.5× multiplier (`StatusEffectCalculator`), so a higher value had no effect. The upgrade now extends the duration from 2 to 3 turns, in line with [Card Upgrade Standard](https://github.com/UQcsse3200/2026-studio-3/wiki/Card-Upgrade-Standard).

## Full-journey verification

`ForbiddenRewardPersistenceTest` checks that each Forbidden card survives the whole run journey:

| Step | What is checked |
| --- | --- |
| Claim reward | `RewardService.claimRunReward` adds a `CardInstance` to the run deck |
| Save | `SaveGameService` saves the run |
| Load | `SaveGameRestoreService.restore` restores the same `instanceId` and `cardId` |
| Next battle | The next `BattleDeck` draw pile contains that instance |

The test covers all four Forbidden cards, plus an upgraded Iron Oath that stays upgraded after save and load. `ForbiddenCardsTest` checks the configured values and that upgraded copies resolve to the upgraded numbers; `CardUpgradeStandardTest` checks the upgrades meet the standard.

To verify manually: claim a Forbidden card after a battle, quit and load the run, then enter the next combat and play that card.
### Manual check (20 Oct 2026) — Zeyu Wang

| Step | Result |
| --- | --- |
| Acquire Forbidden (Iron Oath) | Pass |
| Campfire upgrade to Iron Oath+ (6 Armour) | Pass |
| Save then Load; upgraded copy persists | Pass |
| Next battle: play Iron Oath+ (FORTIFY 6) | Pass |
| Quit without saving after upgrade | Upgrade lost (expected without save) |

Automated `ForbiddenRewardPersistenceTest` (base + upgraded) still Pass.

Still open for #431: live baselines table; joint-review sign-off with Teams 1 / 2 / 7 (owners on the findings table).

## Ownership

- Card numbers are reviewed by Yu Zhu; each author changes their own cards.
- Reward weights: Ray built the mechanism and Yu Zhu supplies the values.
- Team 7 confirmed the Block/Armour rules were stable this sprint, so Block and FORTIFY issues are treated as correctness bugs rather than balance changes.
- Enemy and encounter numbers belong to Team 1. When they change, Zeyu Wang updates the baselines on this page.

## Related

- [Card Values and Balance Review](https://github.com/UQcsse3200/2026-studio-3/wiki/Card-Values-and-Balance-Review)
- [Forbidden Cards and FORTIFY Effect](https://github.com/UQcsse3200/2026-studio-3/wiki/Forbidden-Cards-and-FORTIFY-Effect)
- [Card Upgrade Standard](https://github.com/UQcsse3200/2026-studio-3/wiki/Card-Upgrade-Standard)
- Pull requests: [#451](https://github.com/UQcsse3200/2026-studio-3/pull/451), [#511](https://github.com/UQcsse3200/2026-studio-3/pull/511)
