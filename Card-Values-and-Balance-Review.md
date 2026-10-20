## Purpose and evidence

This review documents configured card values, compares their intended roles and identifies priorities for further validation.

All 26 cards currently define an upgrade. This confirms configuration coverage, not final gameplay balance. The base Poison group has completed its first round of functional playtesting. Other findings below are configuration observations, theoretical calculations or recommendations requiring further testing.Subsequent targeted tests also verified the Inner Focus / Sealed Pact Strength combination and the principal upgraded Poison effects; detailed results and limitations are recorded under Sprint 4 outcome.

## Review method

Damage, healing and prevention per Energy are starting points rather than complete balance measures. Comparisons also consider:

- Immediate versus delayed effects.
- Single-target versus all-enemy effects.
- Defence, status interactions and effect order.
- Overkill, overhealing and unused Block.
- Card availability, repeated access and setup costs.

Poison totals assume every configured tick resolves. Ordinary damage totals are before defensive reductions. Block and healing are not added together as guaranteed effective HP. Utility effects are assessed separately, and zero-cost cards are not assigned an efficiency value by dividing by zero.

## Initial cards

### Strike

**Base:** 1 Energy, 6 ordinary damage.  
**Upgrade:** 1 Energy, 12 ordinary damage.

Strike provides an immediate-damage baseline. Its upgrade doubles the damage without increasing cost, so higher-cost attacks should demonstrate a useful advantage through damage, timing or additional effects.

**Recommendation:** Retain provisionally and include Strike+ in attack comparisons.

### Defend

**Base:** 1 Energy, 5 Block.  
**Upgrade:** 1 Energy, 8 Block.

Nominal Block efficiency increases from 5 to 8 per Energy. Actual prevention depends on incoming damage and how much Block remains unused.

**Recommendation:** Retain provisionally; measure absorbed damage during playtests.

### Poison Dagger

**Base:** 1 Energy, 4 ordinary damage and 3 Poison for 3 turns.  
**Upgrade:** 1 Energy, 6 ordinary damage and 4 Poison for 3 turns.

Calculated full-resolution totals are 13 and 18 damage respectively, before mitigation of the ordinary hit. The immediate hit provides value when a target will not survive the full Poison duration.

**Recommendation:** Retain provisionally and compare with Poison Flask at different encounter lengths.

### Expose

**Base:** 1 Energy, Vulnerable to all enemies for 2 turns.  
**Upgrade:** 1 Energy, Vulnerable to all enemies for 3 turns.

The upgrade extends the setup window while retaining Vulnerable value 1. Its benefit depends on follow-up attacks during the active duration.

**Recommendation:** Retain provisionally; assess actual follow-up damage rather than treating Vulnerable as direct damage.

### Inner Focus

**Base:** 2 Energy, 2 Strength for the rest of combat.  
**Upgrade:** 2 Energy, 3 Strength for the rest of combat.

Its payoff depends on subsequent eligible attacks and the current Strength rules. Spending Energy on setup may be costly in short encounters.

**Recommendation:** Compare with Astral Ward and Sealed Pact on the final integrated build.

### Bandage

**Base:** 1 Energy, heal 6 HP.  
**Upgrade:** 1 Energy, heal 9 HP.

Nominal healing efficiency increases from 6 to 9 HP per Energy. Overhealing and repeated availability affect realised value.

**Recommendation:** Retain provisionally and monitor repeated sustain.

## Guardian cards

### Warding Sweep

**Base:** 2 Energy, 4 ordinary damage to all enemies.  
**Upgrade:** 2 Energy, 6 ordinary damage to all enemies.

Against two enemies, nominal total damage is 8 or 12. Starfall has higher damage at the same cost, but a different rarity.

**Recommendation:** Retain provisionally; evaluate accessibility and enemy count when comparing the two cards.

### Sentinel’s Rebuke

**Base:** 1 Energy, 4 damage and 1 Feeble for 2 turns.  
**Upgrade:** 1 Energy, 6 damage and 1 Feeble for 3 turns.

The upgrade improves both attack damage and the defensive window. Feeble’s value depends on whether the affected enemy attacks while it is active.

**Recommendation:** Retain provisionally and record actual damage prevented.

### Warden’s Judgement

**Base:** 2 Energy, 9 ordinary damage.  
**Upgrade:** 2 Energy, 13 ordinary damage.

Its base version needs a clearer role relative to Poison Blade, which costs the same and provides 10 immediate piercing damage plus Poison. The upgraded version has a slightly larger immediate hit than Blade+, but ordinary damage remains subject to defence.

Modifiers, acquisition and immediate-damage requirements may change the comparison.

**Recommendation:** Prioritise a role review before deciding whether to adjust values.

### Break the Seal

**Base:** 1 Energy, reduce Armour by 3, then deal 2 damage.  
**Upgrade:** 1 Energy, reduce Armour by 5, then deal 4 damage.

Sunder resolves before the attack. Its value depends on existing Armour and the benefit to following attacks.

**Recommendation:** Retain provisionally; compare Armour-heavy and Armour-free encounters.

## Poison cards

### Poison Flask

**Base:** 1 Energy, 5 Poison for 3 turns.  
**Upgrade:** 1 Energy, 7 Poison for 3 turns.

Calculated full-duration damage increases from 15 to 21 HP. The base three-tick sequence was confirmed during playtesting. Upgraded numerical balance still requires validation.

**Recommendation:** Retain provisionally; compare realised damage in short and long encounters.

### Poison Cloud

**Base:** 2 Energy, 3 Poison to all enemies for 3 turns.  
**Upgrade:** 2 Energy, 4 Poison to all enemies for 3 turns.

Calculated damage increases from 9 to 12 HP per enemy. Against two surviving targets, totals are 18 and 24 HP.

**Recommendation:** Retain provisionally; assess target count and how often all ticks resolve.

### Poison Blade

**Base:** 2 Energy, 10 piercing damage and 4 Poison for 2 turns.  
**Upgrade:** 2 Energy, 12 piercing damage and 5 Poison for 2 turns.

Calculated combined damage increases from 18 to 22 HP. The card combines an immediate defence-bypassing hit with delayed damage.

**Recommendation:** Retain provisionally and compare its practical value with other 2-Energy attacks, especially Warden’s Judgement.

### Poison Mark

**Base:** 1 Energy, Vulnerable for 2 turns and 2 Poison for 2 turns.  
**Upgrade:** 1 Energy, Vulnerable for 2 turns and 3 Poison for 2 turns.

Calculated Poison damage increases from 4 to 6 HP. Vulnerable remains value 1 and uses the fixed 1.5× multiplier; its additional attack damage is conditional and is not included in the Poison total.

**Recommendation:** Retain provisionally; verify attack sequencing and status timing on the integrated build.

### Flask and Dagger comparison

Before defence and assuming full Poison resolution, base Flask deals 15 total damage and base Dagger deals 13. Their cumulative damage is equal after the second tick: 10 HP each.

For upgrades, Flask+ deals 21 total damage and Dagger+ deals 18. Dagger+ provides 6 immediately, while Flask+ provides none on play.

**Decision:** Keep both roles provisionally. Total damage alone does not establish that either card is unbalanced.

## Celestial cards

### Starfall

**Base:** 2 Energy, 6 ordinary damage to all enemies.  
**Upgrade:** 2 Energy, 9 ordinary damage to all enemies.

Against two enemies, nominal damage increases from 12 to 18. Unlike Cloud, its damage is immediate but subject to ordinary mitigation.

**Recommendation:** Retain provisionally; compare immediate kills with delayed Poison output.

### Rift Lance

**Base:** 1 Energy, 4 damage followed by Vulnerable value 1 for 2 turns.  
**Upgrade:** 1 Energy, 6 damage followed by Vulnerable value 2 for 2 turns.

Increasing Vulnerable’s value does not improve its fixed damage multiplier. The damage increase already provides a meaningful upgrade.

**Recommendation:** Ask the author to normalise upgraded Vulnerable to value 1 and update the wording. Any duration increase should be a separate balance decision.

### Astral Ward

**Base:** 2 Energy, 4 Block, 1 Strength and restore 1 Energy.  
**Upgrade:** 2 Energy, 6 Block, 2 Strength and restore 1 Energy.

The card requires 2 Energy upfront, even when its refund reduces the eventual net expenditure. Its combined defence and lasting offensive benefit warrant comparison with other setup cards.

**Recommendation:** Prioritise repeated-access, refund and Strength-interaction testing.

### Restoring Light

**Base:** 5 Energy, heal 6 HP at the start of the next 3 turns.  
**Upgrade:** 5 Energy, heal 9 HP at the start of the next 3 turns.

Calculated healing totals are 18 and 27 HP. Healing is delayed and capped by missing HP.

**Recommendation:** Establish whether players can realistically reach 5 available Energy in the final integrated game. High-Energy test fixtures do not prove ordinary-run affordability.

## Ruin Survival cards

### Humble Sanctuary

**Base:** 2 Energy, 7 Block and heal 3 HP.  
**Upgrade:** 2 Energy, 10 Block and heal 4 HP.

The card combines current-turn protection and recovery. Its value depends on both incoming damage and missing HP.

**Recommendation:** Accept provisionally; record actual prevention and healing separately.

### Consecrated Rampart

**Base:** 2 Energy, 12 Block.  
**Upgrade:** 2 Energy, 18 Block.

Nominal efficiency increases from 6 to 9 Block per Energy. It concentrates prevention into one card activation, but excess Block may be wasted.

**Recommendation:** Accept provisionally and compare with Defend under different incoming damage levels.

### Balm of Grace

**Base:** 2 Energy, heal 10 HP.  
**Upgrade:** 2 Energy, heal 15 HP.

Its healing per Energy is lower than Bandage’s, but it provides more healing in one activation.

**Recommendation:** Accept provisionally; assess overhealing, card access and repeated sustain.

### Purify

**Base:** 1 Energy, remove Poison, Vulnerable and Feeble from yourself.  
**Upgrade:** 0 Energy, remove the same three status types.

Reducing the cost provides a meaningful upgrade without changing the supported cleansing effects. CLEANSE’s configured value is not a count of statuses removed.

**Recommendation:** Retain provisionally. Verify removal of Poison, Vulnerable and Feeble, preservation of positive statuses, and repeated access. The earlier recording showed an unidentified negative-status indicator remaining after use; this alone does not establish a cleansing bug because other negative statuses are outside Purify’s supported scope.

## Forbidden cards

### Sealed Pact

**Base:** 3 Energy, 3 Strength and 6 Block.  
**Upgrade:** 3 Energy, 4 Strength and 9 Block.

Its value combines protection with future offensive benefit. The high upfront cost must be justified against other setup options.

**Recommendation:** Compare with Inner Focus and Astral Ward using actual eligible attacks and current Strength rules.

### Blood Price

**Base:** 3 Energy, 20 ordinary damage.  
**Upgrade:** 3 Energy, 28 ordinary damage.

Nominal damage efficiency increases from approximately 6.67 to 9.33 per Energy. The configuration contains no HP-payment effect; the name and lore must not be treated as a mechanical drawback.

**Recommendation:** Retain provisionally and assess burst value, mitigation and overkill.

### Doom Sigil

**Base:** 2 Energy, Vulnerable for 2 turns and 4 Poison for 3 turns.  
**Upgrade:** 2 Energy, Vulnerable for 3 turns and 6 Poison for 3 turns.

Calculated Poison damage increases from 12 to 18 HP. The upgrade also extends Vulnerable’s duration while retaining value 1.

**Recommendation:** Retain provisionally. Compare its larger delayed output with Mark’s cheaper setup, and align descriptions with unnumbered Vulnerable wording.

### Iron Oath

**Base:** 1 Energy, gain 4 Armour.  
**Upgrade:** 1 Energy, gain 6 Armour.

Armour should be evaluated through its actual absorption and persistence rules, rather than treated as ordinary one-turn Block.

**Recommendation:** Retain provisionally and assess encounter-level prevention and stacking.

## Findings and follow-up

1. Resolve the Rift Lance+ Vulnerable configuration and wording inconsistency with its author.
2. Establish a useful role for Warden’s Judgement relative to other attacks.
3. Verify Restoring Light’s practical affordability on the final integrated build.
4. Inner Focus / Sealed Pact boss stacking verified: Strength increased from 0 to 2 to 5, persisted into the next player turn, and Strike reported 11 damage. Broader repeated-access balance remains under review.
5. Validate healing, zero-cost cleansing and Poison timing in actual encounters.

These are review findings, not approved numerical changes. No card values were modified as part of this review.

## Final balance approval

As Team 6’s card balance reviewer, I approve retaining the current card values for Sprint 4 based on the configuration review, recorded gameplay and targeted combat tests. No further numerical adjustments are recommended for this release, except for the proposed Rift Lance+ standards correction.

Defend, Sealed Pact, Iron Oath, Humble Sanctuary and Consecrated Rampart are approved unchanged. The four implemented Poison upgrades are accepted at their current values. The recorded Inner Focus / Sealed Pact boss test confirms Strength stacking and the expected Strike damage calculation.

This is a release balance decision within the available evidence. Two complete playtest-and-revision rounds were not completed. Remaining coverage includes Cloud+ multi-target and post-expiry checks, Mark+ post-expiry attack comparison, and separate campfire confirmation evidence.

Rift Lance+ is excluded from unchanged approval: I recommend Vulnerable value 1 / duration 3, retaining 6 damage and cost 1, subject to implementation and verification by its owner. I also approve Raymond’s proposed rarity weights: normal 70/25/5 and elite 40/40/20 for Common/Uncommon/Rare.


## Sprint 4 outcome

### Playtest records

I reviewed two recordings: one gameplay progression session and one debug-assisted boss session. These are not two controlled playtest-and-revision rounds. Seeds were not captured and are recorded as unavailable.

**Session 1 — Gameplay progression**

- **Evidence:** `play_test_1.mp4`, recorded 17 October, approximately 13 minutes.
- **Build:** Previously recorded local baseline `4141880d`; the commit is not shown in the video.
- **Seed:** Not recorded.
- **Starting HP:** 100/100 in early combat; 100/100 at the recorded boss entry.
- **Deck and choices:** I changed five-card selections through Card Inventory during the run. One early selection was Poison Dagger, Strike, Defend, Strike and Rift Lance. A boss-entry selection was Bandage, Strike, Defend, Poison Dagger and Consecrated Rampart. These selections are not a complete deck inventory.
- **Progression and outcome:** I progressed through several encounters and reached the final boss. The boss encounter used a four-energy maximum and ended in defeat. Silence prevented card play during the later fight.
- **Decision:** Retain the reviewed card values provisionally. The recording shows the practical use of defence, healing and delayed damage, but does not isolate a card that requires an immediate numerical change. Refer the Silence concern to the mechanic owner.
- **Limits:** Exact map seed, complete deck history and every reward or route choice were not captured. This session does not validate the later integrated Strength stacking change.

**Evidence:** [Watch playtest 1](https://drive.google.com/file/d/1X8hacOu_Itw8fYj_D1lA9ixDSTQDhHnj/view?usp=drive_link)


**Session 2 — Debug-assisted boss test**

- **Evidence:** `play_test_2.mp4`, recorded 20 October, approximately 2 minutes 34 seconds.
- **Build:** Exact commit not captured.
- **Seed:** Not recorded.
- **Starting conditions:** 100/100 HP, 50 gold and a three-energy maximum at boss entry. The boss had a 150-HP maximum.
- **Setup and choices:** The recording includes the map debug terminal and direct access to the final encounter. Card Inventory selections included Astral Ward, Poison Flask, Humble Sanctuary and Poison Blade+. Poison Mark was also visible in the combat hand.
- **Observed result:** At approximately 2:15, player HP was 31 and boss HP was 46/150. The game displayed “You are silenced and cannot play cards.” Displayed player Strength increased from 1 to 3 across inspected frames.
- **Decision:** Record this as an additional boss interaction check. It supports the Silence observation and confirms that Blade+ was available in combat, but does not independently verify its complete damage sequence.
- **Limits:** Debug assistance and different conditions prevent a controlled comparison with Session 1. The final encounter outcome was not verified in this review. This is not the requested Inner Focus / Sealed Pact combination test.

**Evidence:** [Watch playtest 2](https://drive.google.com/file/d/1A1MZ3IcB6cY16oIrA7KOKNYSLI2c9Vku/view?usp=drive_link)

**Coverage statement:** One gameplay progression session and one supplementary debug-assisted boss session are documented. Two controlled revision rounds have not been completed. The separate nine-card base-effect tests remain supporting functional evidence rather than additional complete balance rounds.

### Reward weights decision

I agree with Raymond’s proposed reward rarity weights:

- **Normal battle:** Common 70%, Uncommon 25%, Rare 5%.
- **Elite battle:** Common 40%, Uncommon 40%, Rare 20%.

Normal rewards favour Common cards while keeping higher-rarity cards available. Elite rewards increase access to Uncommon and Rare cards, providing a stronger reward for the more demanding encounter.

This is my approval of the proposed settings, not a claim that I implemented them or statistically verified the runtime distribution. Keep these settings provisionally and monitor acquisition and deck outcomes.

### Implemented changes and retention decisions

**Poison upgrades — implemented**

Commit `a6c805df`, included in PR #456, added previously absent upgrade definitions:

- **Poison Flask+:** cost 1; 7 Poison for 3 turns. The base remains 5 Poison for 3 turns. The upgrade strengthens its single-target delayed-damage role.
- **Poison Cloud+:** cost 2; 4 Poison to all enemies for 3 turns. The base remains 3 Poison for 3 turns. The upgrade strengthens its group-damage role.
- **Poison Blade+:** cost 2; 12 piercing damage and 5 Poison for 2 turns. The base remains 10 piercing damage and 4 Poison for 2 turns. Both existing damage components improve without changing effect order.
- **Poison Mark+:** cost 1; Vulnerable for 2 turns and 3 Poison for 2 turns. The base retains 2 Poison for 2 turns. The upgrade improves Poison while preserving the existing support window.

These additions preserve base-card costs, targeting and rarity. They are new upgrade definitions, not increases to base-card values. Final upgraded-card numerical approval remains provisional.

**Poison Mark standards correction — implemented**

Commit `0bf9299a` changed VULNERABLE value 2 to 1 in the base and upgraded definitions and revised their descriptions. Duration remained 2 turns. This follows Card-Upgrade-Standard: the multiplier is fixed at 1.5×, so increasing the value field does not strengthen it.

**Reviewed and unchanged**

Defend, Sealed Pact, Iron Oath, Humble Sanctuary and Consecrated Rampart retain their current values based on the available configuration review and historical or current playtest evidence. Their intended roles remain useful, and the evidence does not justify an immediate numerical adjustment. This does not certify every upgraded version or interaction.

**Purify clarification**

Purify removes Poison, Vulnerable and Feeble; it does not remove every negative status. Earlier observations of an unidentified Debuff remaining after use do not independently prove a cleansing failure. Further checks must use an identified, supported status.

Other members’ upgrade additions are configuration coverage, not changes I personally implemented. Their numerical rationale and validation should be attributed to their owners.

### Rift Lance upgrade decision

I recommend changing Rift Lance+ VULNERABLE from **value 2, duration 2** to **value 1, duration 3**, while retaining its existing damage increase from 4 to 6 and its 1-energy cost.

Value 2 does not increase the fixed 1.5× multiplier, so there is no demonstrated balance benefit to retaining it as an exception. Duration 3 provides a real improvement to the follow-up attack window and follows the upgrade standard.

**Status:** Recommended, not yet confirmed implemented or playtested. The duration extension is provisional and should be checked alongside the existing damage increase. The card owner should make and verify the configuration and wording change.

### Targeted combat verification update

These recordings supersede the earlier pending status for the specific Strength combination and provide upgraded Poison combat evidence. Tests used the local debug-assisted setup with main merged into the upgrade UI test branch. Exact commit and seed were not captured in the clips.

**Inner Focus / Sealed Pact — recorded case passed.** Inner Focus produced 2 Strength. Sealed Pact increased the total to 5, which remained on the following player turn. Strike reported DAMAGE 11, matching 6 + 5. The boss had defence, so this does not mean it lost 11 HP.

**Poison Flask+ — recorded case passed.** Energy changed 3 → 2. Boss HP changed 150 → 143 → 136 → 129, confirming three ticks of 7. Later turns showed no additional Poison damage.

**Poison Blade+ — recorded case passed.** Energy changed 3 → 1. Boss HP changed 150 → 138 from the direct hit, followed by 133 and 128 from two Poison ticks of 5. Later turns showed no additional Poison damage.

**Poison Cloud+ — single-target sequence passed.** Energy changed 2 → 0. Boss HP changed 147 → 143 → 139 → 135, confirming three ticks of 4. The clip does not verify upgraded multi-target coverage or a complete extra turn after the final tick.

**Poison Mark+ — cost, Poison output and attack amplification supported.** Energy changed 3 → 2. Two Poison ticks of 3 were observed. Strike reported DAMAGE 9 while Vulnerable was active. The HP sequence was 150 → 147, then 146 after the defended Strike, then 143 after the second Poison tick. A controlled attack comparison after Vulnerable expires remains unverified.

**Evidence files:**
- [Inner Focus＋Sealed Pact.mp4](https://drive.google.com/file/d/14ePuZom77C1G4DR2pYay7Vn1DYUMvHiF/view?usp=sharing)
- [poison_flask+.mp4](https://drive.google.com/file/d/1WtuWFhCbUr7ISjNJ1p1mg3lZJgTW8PmB/view?usp=sharing)
- [poison_blade+.mp4](https://drive.google.com/file/d/1UUysvIwKnZoFE7qmM-wDFgNssBOzJiDL/view?usp=sharing)
- [poison_cloud+.mp4](https://drive.google.com/file/d/126gfa6gET3rf4PX6Bqdt_EgdgbvLUXdc/view?usp=sharing)
- [poison_mark+.mp4](https://drive.google.com/file/d/1VmYUJEepHi7apbA3B7Rt3SMAQvaKU4me/view?usp=sharing)

**Decision:** Accept the implemented Poison upgrade values for Sprint 4, with the documented testing limitations. The specific boss Strength stacking check is complete, and the four Poison upgrades have runtime evidence. Remaining checks include Cloud+ multi-target coverage and post-expiry observation, Mark+ post-expiry attack damage, and separate evidence of campfire upgrade confirmation. These checks do not constitute a second complete progression playtest round.