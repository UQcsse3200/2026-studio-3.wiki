Team 7 | Core API: stable, Settlement flow: stable, Card upgrade: not implemented | Issues: #143, #133

Overview
This page describes the post-battle reward system: how rewards are generated, displayed to the player, claimed, and applied. The system is split across two owners:
Rewards Logic & Data (Keira) — RewardService, RewardGenerator, RewardOption, RewardType. Decides what gets rewarded.
Settlement UI & Process Link (Team 7 / Celeste) — RewardDisplay, plus the RunState/BattleScreen/EndBattleScreen wiring. Decides how the reward is shown, claimed, and carried across screens.
There is no live player entity at the point a reward is claimed — switching screens destroys the player entity (confirmed with Team 3). The reward is therefore stashed in RunState and only actually applied once the next battle's player entity exists. This is the single most important thing to know before touching this system.

Quick Start
Real game (from EndBattleScreen)
java
RewardService rewardService = new RewardService();
ui.addComponent(new RewardDisplay(rewardRecord, rewardService, game.getRunState()));

Tests / isolated usage — apply an item effect directly, no screen flow needed
java
Entity player = new Entity().addComponent(new EnergyComponent(3));
player.create();

new EnergyCrystalEffect().apply(player);   // +1 max energy, fires updateEnergy
Core Reward API

<head></head><div dir="ltr" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">
Method | Description
-- | --
List<RewardOption> RewardService.generateRewardOptions() | Returns exactly one GOLD option and one ITEM option. No-arg — not a random count
void RewardService.claimReward(Entity player, RewardOption selected) | Applies the chosen option to a live player entity. GOLD adds gold via InventoryComponent; ITEM dispatches to ItemEffectApplier; CARD_UPGRADE throws UnsupportedOperationException (not yet implemented, see Limitations)
RewardOption RewardGenerator.generateGoldRewardOption() | Rolls a random gold amount within a fixed range
RewardOption RewardGenerator.generateItemRewardOption() | Picks uniformly from ItemType.values()
void ItemEffectApplier.applyItemEffect(ItemType id, Entity player) | Dispatches to the matching ItemEffect implementation

</div>

Usage
java
RewardService rewardService = new RewardService();
List<RewardOption> options = rewardService.generateRewardOptions(); // [GOLD, ITEM]

// later, once a live player entity exists:
rewardService.claimReward(player, options.get(0));

<head></head><p dir="ltr" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Item Effects</p><div dir="ltr" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">
Item | Effect | Class | Stacks?
-- | -- | -- | --
LUCKY_COIN | See LuckyCoinEffect (Keira) | LuckyCoinEffect | —
ENERGY_CRYSTAL | Permanently +1 max energy | EnergyCrystalEffect | Yes
MERCHANTS_FAVOR | Permanently +5% shop discount, capped at 50% | MerchantsFavorEffect

</div>

<head></head><p dir="ltr" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">All three are drawn with equal probability from<span class="Apple-converted-space"> </span><code>ItemType.values()</code><span class="Apple-converted-space"> </span>—<span class="Apple-converted-space"> </span><code>LUCKY_COIN</code><span class="Apple-converted-space"> </span>is included (confirmed with Keira, not excluded).</p><p dir="ltr" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Settlement Flow (RunState bridge)</p><div dir="ltr" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">
Step | What happens | Where
-- | -- | --
1. Battle ends | BattleController fires BATTLE_ENDED_EVENT | BattleController.enterVictory()
2. Screen switches | BattleActions.onBattleEnd() calls game.setScreen(VICTORY), constructing EndBattleScreen | BattleActions
3. Options shown | RewardDisplay.create() calls generateRewardOptions() and renders two buttons | RewardDisplay
4. Player claims | claimOption() stores the choice in RunState.pendingReward — not applied yet, no live player exists — then returns to the map | RewardDisplay
5. Next battle starts | BattleScreen's constructor creates the new player entity, reads RunState.getPendingReward(), calls claimReward(), then clears it | BattleScreen

</div><p dir="ltr" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Open Questions</p><p dir="ltr" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Should permanent-sounding item effects (Energy Crystal, Merchant's Favor) actually persist across the whole run, not just the next battle?</p><p dir="ltr" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Confirmed with the team — the current "next battle only" behaviour is accepted as-is. If this needs to change, it requires a separate persisted list of granted bonuses in<span class="Apple-converted-space"> </span><code>RunState</code>, reapplied to every newly created player entity, rather than a single<span class="Apple-converted-space"> </span><code>pendingReward</code><span class="Apple-converted-space"> </span>slot.</p><p dir="ltr" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Should<span class="Apple-converted-space"> </span><code>LUCKY_COIN</code><span class="Apple-converted-space"> </span>be included in the random item pool?</p><p dir="ltr" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Confirmed with Keira — yes. Originally excluded pending confirmation; a merge conflict surfaced two different implementations (one excluding it via a fixed array, one including it via<span class="Apple-converted-space"> </span><code>ItemType.values()</code>) and the team settled on including it.</p><p dir="ltr" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Where to Get It</p><p dir="ltr" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Currently on:<span class="Apple-converted-space"> </span><code>main</code><span class="Apple-converted-space"> </span>(merged). Contact: Celeste116 (Team 7)</p><p dir="ltr" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Related Pages</p><ul dir="ltr" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li>Energy Component API</li><li>Combat Stats System</li><li>Game Screens</li><li>Event System</li></ul>
