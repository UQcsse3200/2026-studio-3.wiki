# Card Keyword Tooltips

## 24 October personal gameplay evidence

**24 October final acceptance:** [Sprint 4 Tutorial Acceptance 24 October 2026](Sprint-4-Tutorial-Acceptance-24-October-2026) records main `6c7a8d37`, 15 captures, 2,711 tests/336 suites and the tester-reported combined player journey. The Status prompt/Poison-hover overlap is retained as a known UI limitation; resizing was not tested.

The new ordinary-battle capture shows Poison. Hover dismissal, dragging/playing and End Turn were reported passed; this capture alone does not establish every supported keyword.

![Poison keyword explanation beside a hovered card in an ordinary battle, without tutorial guidance.](https://raw.githubusercontent.com/wiki/UQcsse3200/2026-studio-3/images/joel-sprint4/2026-10-24/S4-12-keyword-tooltip.png)

*Poison keyword explanation beside a hovered card in an ordinary battle, without tutorial guidance.*

Related task: [#448 — Map Introduction, Tutorial Improvements and Card Keyword Tooltips](https://github.com/UQcsse3200/2026-studio-3/issues/448).

Implementation PR: [#449 — Add battle card keyword tooltips](https://github.com/UQcsse3200/2026-studio-3/pull/449); delivered to main through [#531](https://github.com/UQcsse3200/2026-studio-3/pull/531). Reviewed 21 October 2026 against main `80a33a33`.

## Player behaviour

Hovering a battle hand card shows explanations beside its top-right corner. Near the right screen edge, the panel appears on the left. Multiple keywords are shown once each, in their first appearance order in the card description.

The panel follows card movement and disappears when the pointer leaves, the player presses the card, the hand refreshes, the card becomes hidden or disabled, or the battle screen closes. It does not intercept card selection or dragging.

## Supported keywords

| Keyword | Explanation |
| --- | --- |
| Block | Absorbs normal damage. Resets at your next turn's start. |
| Strength | +1 normal attack damage per point this combat. |
| Vulnerable | Receives 50% more normal attack damage. |
| Poison | Deals 1 damage per stack at enemy turn start. Ignores Block and Armour. |
| Feeble | Deals 25% less normal attack damage. |
| Armour | Absorbs normal damage after Block. Persists across turns. |

Both Armour and Armor are recognised as the same keyword. Status duration remains specified in the card's own description.

## Integration

- `CardKeyword.findIn(description)` returns supported keywords using case-insensitive whole-word matching. Each keyword provides `title()` and `description()`.
- `CardKeywordTooltip.attachTo(actor, description)` attaches hover behaviour to an outer interactive card actor. The screen owns the shared tooltip and its skin.
- `BattleScreen.installHandCardWidget()` supplies the button and resolved card description. Hand refresh, screen hide and disposal clear the panel.
- The implementation serves battle hand cards. Current `BattleScreen.installHandCardWidget()` attaches the keyword panel and registers the same outer card actor with Team 6's `CardInspectionController` ([#432](https://github.com/UQcsse3200/2026-studio-3/issues/432)). Joel owns keyword explanations; Team 6 owns inspection. This does not claim keyword-panel coverage across every Library view.
- Main-sync compatibility and interaction regression are recorded in [#500](https://github.com/UQcsse3200/2026-studio-3/pull/500). The original 18-test and screenshot evidence below retains its #449 scope; no tests were rerun solely for this Wiki edit.

## Verification

- 8 keyword tests and 10 tooltip tests passed locally.
- Push CI unit tests and Java formatting passed for commit `e732e42e`.
- Joel confirmed the in-game behaviour and accepted the shortened descriptions.

## Screenshots

Screenshots supplied by Joel in the [PR verification comment](https://github.com/UQcsse3200/2026-studio-3/pull/449#issuecomment-6135540633).

### Single keyword: Defend

Hovering Defend shows the concise Block explanation on the card's right side.

![Defend with its Block explanation displayed on the right](https://github.com/user-attachments/assets/337c5a7a-a44f-4153-910d-e0e6ef14bb47)

### Multiple keywords: Poison Blade

Poison Blade shows Block, Armour and Poison in description order. Block and Armour are recognised because the card mentions bypassing them, even though the card does not grant those defences.

![Poison Blade with Block, Armour and Poison explanations](https://github.com/user-attachments/assets/f94f0c23-a28d-489e-8fa1-bd51656b975b)

### Left-side fallback: Iron Oath

Iron Oath shows the Armour explanation on its left when there is insufficient space on the right.

![Iron Oath with the Armour explanation displayed on the left](https://github.com/user-attachments/assets/88e3bbea-0058-46ab-8924-12837d0ddccc)

## Related Sprint 4 work

[Map Introduction](Map-Introduction), [Tutorial Status Teaching](Tutorial-Status-Teaching), [Tutorial Victory Screen](Tutorial-Victory-Screen) and [acceptance evidence](Tutorial-Acceptance-Test-Plan). Codex assisted with drafting/checking this documentation against current source and retained PR records.
