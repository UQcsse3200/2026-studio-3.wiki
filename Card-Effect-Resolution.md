**Team 5** | Card Data & Effect Resolution — implemented, integration pending | Branch: `Team5-Team6-integration-for-team5-test`

---

## Overview

This page describes how other teams get and use the *result* of a played card. Team 5 reads a card's definition from [Team 6's Card Library](Card-Library-API), applies Team 5's own resolution rules (currently: the player's Strength modifier), and hands back a plain data object — it does **not** touch player HP, enemy HP, or armour directly.

**Team 5 computes numbers. Team 1 and the Player system apply them.** This mirrors what's already been agreed with both teams: Team 5 sends `DAMAGE 8 to SINGLE_ENEMY`, and it's up to the receiving system whether that turns into 8 lost health, 3 after armour, or 0 because of a dodge.

For the deck side (Draw Pile / Hand / Discard Pile, and the player's owned deck), see [Player & Battle Deck](Player-and-Battle-Deck) *(Team 5, Zilin Xia)*.

---

## Quick Start

The recommended entry point is `CardEffectResolutionService` — it owns the resolver, the combat-long `PlayerEffectState`, and a record of this turn's results, so you don't need to wire those together yourself.

```java
CardService cardService = ServiceLocator.getCardService(); // Team 6's library
CardEffectResolutionService cardEffects = new CardEffectResolutionService(cardService);

// Play "Inner Focus" (+2 Strength, targets self)
cardEffects.resolve("inner_focus");

// Play "Strike" (6 damage, targets a single enemy) — Strength is already applied
CardEffectResolution strike = cardEffects.resolve("strike");

for (ResolvedCardEffect effect : strike.enemyEffects()) {
  // effect.value() == 8 here (6 base + 2 Strength)
  enemy.getComponent(EnemyStatsComponent.class).takeDamage(effect.value());
}

// Later in the turn, from anywhere else that holds a reference to the service:
List<ResolvedCardEffect> allEnemyEffectsThisTurn = cardEffects.getEnemyEffects();
```

One `CardEffectResolutionService` should be created once per combat and shared by whatever code plays cards — that's what keeps Strength (and future modifiers) and the turn's result history consistent across every card played. See [Result Store](#result-store--querying-this-turns-effects) below for the query methods, and [Resolving a Card](#resolving-a-card) if you need the lower-level `CardEffectResolver` directly instead (e.g. for tests).

---

## Result Store — Querying This Turn's Effects

**Not yet on the integration branch — currently on `Anran_zhang_Team5` only (commit `fec7baa`).** Documented here so the shape is visible before it merges, since it fills what was previously listed as a gap.

[CardEffectResolutionService](../blob/Anran_zhang_Team5/source/core/src/main/com/csse3200/game/cards/effects/CardEffectResolutionService.java) records every successful `resolve()` call into a [CardEffectResultStore](../blob/Anran_zhang_Team5/source/core/src/main/com/csse3200/game/cards/effects/CardEffectResultStore.java) (implemented by `TurnEffectStore`, in-memory), so anything holding a reference to the service can ask what's happened so far this turn without re-deriving it.

| Method | Description |
|---|---|
| `CardEffectResolution resolve(String cardId)` / `resolve(CardConfig card)` | Resolves the card and records the result |
| `List<CardEffectResolution> getResolutions()` | Every card resolution so far this turn, in play order |
| `List<ResolvedCardEffect> getEnemyEffects()` | All enemy-targeting effects so far this turn — **for Team 1** |
| `List<ResolvedCardEffect> getPlayerEffects()` | All self-targeting effects so far this turn — **for Team 7** |
| `List<ResolvedCardEffect> getEffectsOfType(EffectType type)` | Filter across the turn's effects by type |
| `void clearTurnResults()` | Clears the recorded history — Strength and other combat-long state in `PlayerEffectState` are untouched |

This is a read-only history — like everything else on this page, it does not apply effects to real entities. It exists so Team 1 / Team 7 can pull results without needing a reference to Team 5's resolver or calculation internals directly.

---

## Resolving a Card

[CardEffectResolver](../blob/Team5-Team6-integration-for-team5-test/source/core/src/main/com/csse3200/game/cards/effects/CardEffectResolver.java) is the entry point.

| Method | Description |
|---|---|
| `CardEffectResolution resolve(CardConfig card, PlayerEffectState playerState)` | Resolves a card you've already looked up yourself |
| `CardEffectResolution resolve(String cardId, PlayerEffectState playerState)` | Looks the card up via the `CardService` passed to the constructor, then resolves it |

Construct it with a `CardService` if you want to resolve by ID:

```java
CardEffectResolver resolver = new CardEffectResolver(cardService);
```

Without one, only the `CardConfig`-argument overload works — calling `resolve(String, ...)` throws `IllegalStateException`.

### Validation

`resolve()` throws `IllegalArgumentException` if:
- `playerState` is `null`
- the card fails Team 6's `CardValidator.validate()`
- the card's `effects` array contains a `null` entry

---

## The Result

Each resolved card returns a [CardEffectResolution](../blob/Team5-Team6-integration-for-team5-test/source/core/src/main/com/csse3200/game/cards/effects/CardEffectResolution.java) — an immutable record holding one [ResolvedCardEffect](../blob/Team5-Team6-integration-for-team5-test/source/core/src/main/com/csse3200/game/cards/effects/ResolvedCardEffect.java) per entry in the card's `effects` array, in order.

| Method | Description |
|---|---|
| `String cardId()` | The card that was played |
| `List<ResolvedCardEffect> effects()` | Every resolved effect, in declaration order |
| `List<ResolvedCardEffect> enemyEffects()` | Effects targeting anything other than `SELF` — **this is what Team 1 should read** |
| `List<ResolvedCardEffect> playerEffects()` | Effects targeting `SELF` — **this is what the Player system should read** |
| `List<ResolvedCardEffect> effectsOfType(EffectType type)` | Filter across all effects by type, regardless of target |

### ResolvedCardEffect fields

| Field | Type | Meaning |
|---|---|---|
| `cardId` | `String` | Which card produced this effect |
| `type` | `EffectType` | `DAMAGE` / `BLOCK` / `HEAL` / `POISON` / `VULNERABLE` / `STRENGTH` |
| `target` | `TargetType` | `SELF` / `SINGLE_ENEMY` / `ALL_ENEMIES` |
| `value` | `int` | Final resolved amount — Team 5's modifiers (e.g. Strength) are already applied |
| `duration` | `int` | Turns remaining, only meaningful for `POISON` / `VULNERABLE` |
| `sequence` | `int` | Position within the card's effect list (`0`, `1`, ...) — use this to apply multi-effect cards like Poison Dagger in the right order |

### Usage

```java
CardEffectResolution result = resolver.resolve("strike", playerState);

for (ResolvedCardEffect effect : result.enemyEffects()) {
  if (effect.type() == EffectType.DAMAGE) {
    target.getComponent(EnemyStatsComponent.class).takeDamage(effect.value());
  }
  // POISON / VULNERABLE: no confirmed call yet — see Open Questions
}
```

There isn't yet a confirmed way to apply `POISON` / `VULNERABLE` results on the receiving side — see [Open Questions](#open-questions) below.

---

## Effect Rules

What each `EffectType` means, and which targets it's valid for:

| Type | Valid target | `value` means | Uses `duration`? |
|---|---|---|---|
| `DAMAGE` | enemy only | damage, **+ player Strength** | No — always `0` |
| `BLOCK` | self only | block granted | No — always `0` |
| `HEAL` | self only | health restored | No — always `0` |
| `POISON` | enemy only | stacks | Yes — turns remaining |
| `VULNERABLE` | enemy only | stacks | Yes — turns remaining |
| `STRENGTH` | self only | stacks added to `PlayerEffectState` | No — lasts the whole combat |

**Playing a card with the wrong type/target combination throws `IllegalArgumentException`** — e.g. a `DAMAGE` effect with `target: SELF` is rejected, it's not silently ignored. This is enforced in [EffectExecutor](../blob/Team5-Team6-integration-for-team5-test/source/core/src/main/com/csse3200/game/cards/effects/EffectExecutor.java).

`STRENGTH` is special: it doesn't get returned for someone else to apply. `EffectExecutor` calls `playerState.addStrength(value)` immediately and *also* returns it as a `playerEffects()` entry, mainly so a UI can show "+2 Strength" without needing to separately track it.

---

## PlayerEffectState

[PlayerEffectState](../blob/Team5-Team6-integration-for-team5-test/source/core/src/main/com/csse3200/game/cards/effects/PlayerEffectState.java) is Team 5's own scratch state for modifiers that affect *how Team 5 resolves later cards* — right now, just Strength.

| Method | Description |
|---|---|
| `PlayerEffectState()` | Starts at 0 Strength |
| `PlayerEffectState(int strength)` | Starts at a given Strength (useful for tests, or resuming) |
| `int getStrength()` | Current Strength modifier |
| `void addStrength(int amount)` | Adds Strength — called internally when a `STRENGTH` effect resolves |

**This is Team 5's calculation-only modifier state, not the player's real stats.** It exists purely so `DAMAGE` results come out already-adjusted by Strength — it is not a source of truth for anything shown to the player or shared elsewhere. **Team 7 remains the source of truth for the player's actual HP, block, and energy.**

---

## Current Limitations

| Item | Current state |
|---|---|
| Applying results to Team 1 / the Player system | Not built. This page shows the shape of `ResolvedCardEffect`, but no adapter or calling code exists yet that reads results and calls into `EnemyStatsComponent` or the player's stats component |
| Per-turn / per-combat effect history | Built (`CardEffectResolutionService` + `TurnEffectStore`), but **not yet on the integration branch** — see [Result Store](#result-store--querying-this-turns-effects) |
| Energy-cost effects (`GAIN_ENERGY`, `DRAW`, `DISCARD`) | Not supported — Team 6's `EffectType` enum doesn't have these yet. `EffectExecutor` will need extending once they're added |
| UI / drag-and-drop / battle flow | Out of scope for this page — see Team 3 |

---

## Open Questions

### Q1: `POISON` / `VULNERABLE` values don't match Team 7's status-effect API. **Needs Team 5 + Team 7 sign-off.**

Zilin proposed `applyDebuff(String debuffId, int value, int duration)` to Team 1 on Aug 27, but that method doesn't exist anywhere yet. Instead, Team 7 (branch `Feature-7`) has already built a status-effect system on the shared `CombatStatsComponent` — their own wiki page even says the damage formula is "pending Team 5/6 sign-off," so this is on us to respond to, not something to wait on.

Their shape is `CombatStatsComponent.applyStatusEffect(StatusEffect effect)`, where `StatusEffect(String effectId, float effectValue, int duration)`. Two mismatches with what we produce:

- **`effectValue` is a `float` multiplier** (their only implemented case is `"vulnerable"` at `0.5f`, meaning +50% incoming damage). Our `ResolvedCardEffect.value` for `VULNERABLE` is an `int` **stack count**, from Team 6's `EffectConfig`. Nothing currently converts "2 stacks of Vulnerable" into a multiplier — we need to agree with Team 7 whether stacks map to a fixed multiplier, a multiplier per stack, or something else.
- **`POISON` isn't implemented on Team 7's side at all** — only `"vulnerable"` is hard-coded into their damage formula. Damage-over-time has nowhere to go yet on either the enemy or player side.

Also unresolved: `applyStatusEffect` lives on the *shared* `CombatStatsComponent`, not split between Team 1 (enemy) and Team 7 (player) the way Zilin originally described — Team 7's own page flags this as still needing confirmation. Worth checking whether that changes who Team 5 should be talking to about this at all.

**Team 1's side is simpler and already usable**: `takeDamage(int)` exists on `EnemyStatsComponent` now, and `DAMAGE` results (which already include Strength) can be sent there as shown above. This question is specifically about `POISON` / `VULNERABLE`.

### Q2: Who calls `resolve()`, and when?

Not yet settled with Team 3. Candidates: Team 5 exposes a "play this card" event listener that Team 3's drag-and-drop triggers, or Team 3 calls `CardEffectResolver` directly once a card+target is confirmed. Affects where `PlayerEffectState` needs to live and who owns its lifecycle (created once per combat, presumably — but by whom?).

---

## Where to Get It

**Currently on**: `Team5-Team6-integration-for-team5-test` — a temporary branch combining Team 5's effect resolution with Team 6's `Feature6` card data, per tutor guidance, to avoid pulling Team 6's commit history into Team 5's PR before Team 6 merges to `main`.

Not yet on `main`. Please don't merge other team branches into this one directly — pull `Team5-Team6-integration-for-team5-test` if you need to build against it now.

**Contact**: Team 5 (Anran Zhang, Luqishu Wu, Manpreet Singh — card data & effects)

**Reviewed by**: Luqishu Wu, Zilin Xia, Anran Zhang (Aug 2026)

---

## Related Pages

- [Card Library API](Card-Library-API) — Team 6, where `CardConfig` / `EffectConfig` / `CardService` come from
- [Initial Cards](Initial-Cards) — Team 6's six Sprint 1 example cards
- [Player & Battle Deck](Player-and-Battle-Deck) — Team 5 player-owned deck and combat draw/hand/discard state
- [Enemy System — Interface Contract](Enemy-System-—-Interface-Contract) — Team 1
