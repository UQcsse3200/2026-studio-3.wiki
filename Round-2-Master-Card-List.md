# Round 2 Master Card List

Maintainer: Team 6 Member 1.

Task: [#160 — Guardian Cards and Card Library Standards](https://github.com/UQcsse3200/2026-studio-3/issues/160)

Related pages:

- [Initial Cards](Initial-Cards)
- [Card Data Model](Card-Data-Model)
- [Guardian Cards](Guardian-Cards)
- [Survival Cards](Survival-Cards)
- [Corruption Cards and PIERCE Effect](Corruption-Cards-and-PIERCE-Effect)
- [Card Art Specification](Card-Art-Specification)

Target for Sprint 2: **26 official cards** — the 6 Sprint 1 cards plus 20 new cards, four per Team 6 member.

This page records delivery status against that target. It reflects what is actually present in `cards.json`, not what has been designed or proposed. A card counts as delivered when its configuration is merged, not when its design is agreed.

Last verified: 15 September 2026, against `task/guardian-cards`.

## Summary

| | Count |
| --- | ---: |
| Sprint 1 cards in config | 6 |
| Sprint 2 cards in config | 12 |
| **Total in config** | **18** |
| Implemented on another branch, not merged | 4 |
| Outstanding | 4 |
| **Target** | **26** |

## Sprint 1 Cards (6)

These predate Round 2 and are not part of the 20 expansion slots.

| ID | Cost | Type | Rarity | Target | Effects |
| --- | ---: | --- | --- | --- | --- |
| `strike` | 1 | `ATTACK` | `COMMON` | `SINGLE_ENEMY` | `DAMAGE` 6 |
| `defend` | 1 | `SKILL` | `COMMON` | `SELF` | `BLOCK` 5 |
| `poison_dagger` | 1 | `ATTACK` | `UNCOMMON` | `SINGLE_ENEMY` | `DAMAGE` 4, `POISON` 3 (3t) |
| `expose` | 1 | `SKILL` | `UNCOMMON` | `ALL_ENEMIES` | `VULNERABLE` 2 (2t) |
| `inner_focus` | 2 | `POWER` | `RARE` | `SELF` | `STRENGTH` 2 |
| `bandage` | 1 | `SKILL` | `COMMON` | `SELF` | `HEAL` 6 |

All six are pending a final art pass to the current [Card Art Specification](Card-Art-Specification) — they are still at the Sprint 1 dimensions.

## Guardian — Member 1 (4/4 in config)

| ID | Cost | Type | Rarity | Target | Effects |
| --- | ---: | --- | --- | --- | --- |
| `warding_sweep` | 2 | `ATTACK` | `COMMON` | `ALL_ENEMIES` | `DAMAGE` 4 |
| `sentinels_rebuke` | 1 | `ATTACK` | `UNCOMMON` | `SINGLE_ENEMY` | `DAMAGE` 4, `FEEBLE` 1 (2t) |
| `wardens_judgement` | 2 | `ATTACK` | `UNCOMMON` | `SINGLE_ENEMY` | `DAMAGE` 9 |
| `unseal_the_breach` | 1 | `ATTACK` | `UNCOMMON` | `SINGLE_ENEMY` | `SUNDER` 3, `DAMAGE` 2 |

Introduces the `SUNDER` effect. Details on [Guardian Cards](Guardian-Cards).

*Seal and Restore* was withdrawn during design — its block-plus-heal role overlapped with the Survival set — and `wardens_judgement` took the slot.

## Corruption (4/4 in config)

| ID | Cost | Type | Rarity | Target | Effects |
| --- | ---: | --- | --- | --- | --- |
| `poison_flask` | 1 | `SKILL` | `UNCOMMON` | `SINGLE_ENEMY` | `POISON` 5 (3t) |
| `poison_blade` | 2 | `ATTACK` | `UNCOMMON` | `SINGLE_ENEMY` | `PIERCE` 10, `POISON` 4 (2t) |
| `poison_cloud` | 2 | `SKILL` | `UNCOMMON` | `ALL_ENEMIES` | `POISON` 3 (3t) |
| `poison_mark` | 1 | `SKILL` | `RARE` | `SINGLE_ENEMY` | `VULNERABLE` 2 (2t), `POISON` 2 (2t) |

Introduces the `PIERCE` effect. Details on [Corruption Cards and PIERCE Effect](Corruption-Cards-and-PIERCE-Effect).

## Astral (4/4 in config)

| ID | Cost | Type | Rarity | Target | Effects |
| --- | ---: | --- | --- | --- | --- |
| `starfall` | 2 | `ATTACK` | `UNCOMMON` | `ALL_ENEMIES` | `DAMAGE` 6 |
| `rift_lance` | 1 | `ATTACK` | `UNCOMMON` | `SINGLE_ENEMY` | `DAMAGE` 4, `VULNERABLE` 1 (2t) |
| `astral_ward` | 2 | `SKILL` | `UNCOMMON` | `SELF` | `BLOCK` 4, `STRENGTH` 1, `ENERGY_GAIN` 1 |
| `resurrection` | 5 | `SKILL` | `RARE` | `SELF` | `HEAL` 6 (3t) |

Introduces the `ENERGY_GAIN` effect.

## Survival — Member 4 (4/4 implemented, not yet merged)

Implemented on `task/survival-cards-art-assets`, not present in `cards.json` on the integration branch as of the verification date.

| ID | Cost | Type | Rarity | Target | Effects |
| --- | ---: | --- | --- | --- | --- |
| `makeshift_shelter` | 2 | `SKILL` | `UNCOMMON` | `SELF` | `BLOCK` 7, `HEAL` 3 |
| `rubble_barricade` | 2 | `SKILL` | `UNCOMMON` | `SELF` | `BLOCK` 12 |
| `emergency_salve` | 2 | `SKILL` | `UNCOMMON` | `SELF` | `HEAL` 10 |
| `purify` | 1 | `SKILL` | `UNCOMMON` | `SELF` | `CLEANSE` 1 |

Introduces the `CLEANSE` effect. Details on [Survival Cards](Survival-Cards).

## Forbidden — Member 5 (0/4)

No Forbidden card configurations are present in `cards.json`, and no branch carrying them was identified during verification. Owner to confirm status and expected delivery.

Note for whoever picks this up: the original allocation document suggested same-target combinations such as gaining Strength while suffering Poison, or healing while becoming Vulnerable. The current schema applies one `target` per card across all of its effects, so a card cannot both benefit the player and apply a debuff to the player unless every effect involved is valid on `SELF`. Confirm the design against the effect/target rules before committing to it.

## Effect Types in Use

The current `EffectType` enum has ten constants:

| Effect | Uses duration | Introduced by |
| --- | --- | --- |
| `DAMAGE` | no | Sprint 1 |
| `BLOCK` | no | Sprint 1 |
| `HEAL` | no | Sprint 1 |
| `STRENGTH` | no | Sprint 1 |
| `POISON` | yes | Sprint 1 |
| `VULNERABLE` | yes | Sprint 1 |
| `FEEBLE` | yes | Sprint 1 |
| `SUNDER` | no | Guardian |
| `PIERCE` | no | Corruption |
| `ENERGY_GAIN` | no | Astral |
| `CLEANSE` | no | Survival (not yet merged) |

`CLEANSE` is listed here for planning; it arrives with the Survival merge.

## Cross-Cutting Issues

### Status durations do not tick

`updateStatusEffects()` in `CombatStatsComponent` has no production caller anywhere in `source/core/src/main` — verified 15 September 2026, with a `TODO` at `CombatStatsComponent.java:340` recording that it still needs wiring to Team 3's turn event.

`POISON`, `VULNERABLE` and `FEEBLE` therefore do not expire. Every card below is affected, and its balance should be treated as provisional until Team 7's [#161](https://github.com/UQcsse3200/2026-studio-3/issues/161) lands:

`poison_dagger`, `expose`, `sentinels_rebuke`, `poison_flask`, `poison_blade`, `poison_cloud`, `poison_mark`, `rift_lance`, `resurrection`

That is nine of the eighteen cards currently in the config.

### Armour-removal overlap

`SUNDER` (Guardian) removes armour so that subsequent damage lands on health. `PIERCE` (Corruption) ignores block and armour entirely. Both answer "the target has armour", by different routes. Worth a deliberate balance comparison rather than leaving both in by accident — `poison_blade` deals 10 piercing damage for 2 energy, while `unseal_the_breach` removes 3 armour and deals 2 damage for 1.

### Armour removal is permanent

`clearArmor()` and `resetBlock()` have no production call sites, so armour removed by `SUNDER` does not return at end of turn. Same root cause as the duration issue above.

## Remaining Work

- merge the Survival set into the integration branch
- Forbidden set: confirm owner status and expected delivery
- final art pass on the six Sprint 1 cards
- full 26-card asset audit — see [Card Art Specification](Card-Art-Specification)
- rebalance pass once #161 lands
