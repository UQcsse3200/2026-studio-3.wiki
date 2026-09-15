## Overview

The Forbidden card set was created for the Team 6 Sprint 2 card expansion (Member 5). It adds four cards based on forbidden archive rituals:

* Sealed Pact
* Blood Price
* Doom Sigil
* Eclipse Decree

These cards support a Strength/burst line and a poison/control line. Each card has a complete data-driven configuration, optional upgrade values, automated configuration tests and an individual pixel-art illustration without embedded text, cost badges or card frames. Card names, costs and descriptions are rendered separately by the card UI.

This set also introduces a new effect for the Round 2 new-effect requirement:

* **FORTIFY** — instantly increases the player's armour pool
* Companion card: **Iron Oath**

The implementation is delivered through:

* [feat(cards): Forbidden cards, FORTIFY effect, and Iron Oath](https://github.com/UQcsse3200/2026-studio-3/pull/244)

Related work:

* [[Team 6] Cards Expansion](https://github.com/UQcsse3200/2026-studio-3/issues/134)

## Card Collection

| Card | Cost | Target | Effects | Intended role |
| --- | ---: | --- | --- | --- |
| Sealed Pact | 3 | Self | Strength 3 + Block 6 | Expensive setup for the Strength/burst line |
| Blood Price | 3 | Single enemy | Damage 20 | High-impact attack after Strength setup |
| Doom Sigil | 2 | Single enemy | Vulnerable 1 (2 turns) + Poison 4 (3 turns) | Opens the poison/control line |
| Eclipse Decree | 3 | All enemies | Feeble 1 (2 turns) | Multi-enemy incoming-damage reduction |
| Iron Oath | 1 | Self | FORTIFY 4 | Grants lasting armour (distinct from Block) |

## Card Artwork

Artwork follows the Team 6 shared Round 2 specification:

* 4:3 landscape, final size 1024×768 (nearest-neighbour upscale)
* PNG under 500 KB
* Illustration only — no baked text, cost, borders or icons
* Filename equals card ID under `source/core/assets/images/cards/`

## Card Design

### Sealed Pact

Sealed Pact is the setup power for the Strength/burst line. Compared with Inner Focus, it costs more energy in exchange for additional Strength and immediate Block.

Upgrade draft: Strength 4 + Block 9.

### Blood Price

Blood Price is a high-commitment single-target attack. Its value increases after Sealed Pact because Strength modifies normal Damage resolution.

Upgrade draft: Damage 28.

### Doom Sigil

Doom Sigil applies Vulnerable and Poison without dealing immediate damage. It prepares a priority target for follow-up attacks while Poison applies delayed pressure.

Upgrade draft: Vulnerable 2 + Poison 6 (same durations).

### Eclipse Decree

Eclipse Decree applies Feeble to all enemies. It is intended for multi-enemy encounters and spends a full turn of energy for group defence.

Upgrade draft: Feeble duration extended to 3 turns.

### Iron Oath

Iron Oath is the representative card for `FORTIFY`. It grants armour through `CombatStatsComponent.addArmor`, which is distinct from per-turn Block.

Upgrade draft: FORTIFY 6.

## New Effect: FORTIFY

### Behaviour

`FORTIFY` immediately increases the player's armour by a flat amount. It does not create a status-effect entry and does not depend on `updateStatusEffects()`.

| Field | Definition |
| --- | --- |
| `usesDuration` | `false` (instant; duration must be 0) |
| Valid targets | `SELF` only |
| Strength / modifiers | Not modified by Strength or `CardEffectResolutionContext` |
| Where it writes | `CombatStatsComponent.armor` via `addArmor(value)` |
| Stacking | No residual FORTIFY state; repeated plays add armour again |

### Integration

Wired on the player path:

* `EffectType.FORTIFY`
* `EffectExecutor` both `resolveSelfEffect` overloads
* `CardValidator.isCompatibleWithTarget` (SELF, including upgrade blocks)
* `Team7PlayerStateAdapter` (switch + allow-list)
* `BattleController.applyPlayerEffects`

Not enemy-facing: `Team1EnemyStateAdapter` is unchanged for this effect.

### Relation to SUNDER

`SUNDER` reduces enemy armour; `FORTIFY` grants player armour. Both use the same `CombatStatsComponent.armor` field and are complementary rather than conflicting.

## Deck Strategies

### Strength / burst

1. Play Sealed Pact for Strength and temporary Block.
2. Play Blood Price on a later turn.
3. Confirm Strength increases resolved Damage.

### Poison / control

1. Play Doom Sigil on a priority enemy.
2. Use the Vulnerable window for follow-up attacks.
3. Use Eclipse Decree in multi-enemy fights to reduce incoming damage.

## Test Entry Point

Production reward/shop acquisition remains an external dependency. Until that route is confirmed, use:

```java
PlayerDeck testDeck = PlayerDeckFactory.createForbiddenTestDeck();
```

The starter deck is intentionally unchanged.

## Verification

Automated coverage includes:

* `ForbiddenCardsTest` — config loading, fields and upgrades
* `FortifyIronOathTest` — Iron Oath / FORTIFY config and validation
* `EffectExecutorTest` — FORTIFY on SELF; enemy targets rejected
* `Team7PlayerStateAdapterTest` — armour increases; block unchanged
* `CardValidatorTest` — FORTIFY SELF accepted; enemy-target upgrade rejected
* `PlayerDeckFactoryTest` — forbidden test-deck contents

## Branch / PR

* Branch: `Feature6-zeyu-round2`
* PR: https://github.com/UQcsse3200/2026-studio-3/pull/244

## AI Disclosure

Card illustrations were generated with Cursor image generation using the Team 6 shared Round 2 art prompt, then resized with nearest-neighbour scaling. Card concepts, mechanics, configuration values and final asset selection were reviewed by Zeyu Wang. This use should also be listed in the team AI declaration.
