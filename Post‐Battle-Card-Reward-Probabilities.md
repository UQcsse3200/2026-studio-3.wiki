## Gameplay and configuration

Victory still offers mutually exclusive Gold, Item and Card routes. Opening Card displays a
fixed selection of up to three distinct eligible base definitions. Choosing one grants one
fresh persistent level-0 copy; generating or displaying an offer does not grant a card.
This page documents rarity generation and encounter-context handoff, not a replacement
reward screen, item policy or save schema.

Eligibility and probability are separate:

- [cardAcquisitionPool.json](../../source/core/assets/configs/cardAcquisitionPool.json) determines
  which definitions may be offered, shared with acquisition integrations.
- [cardRewardPolicy.json](../../source/core/assets/configs/cardRewardPolicy.json) determines
  relative rarity weights for battle Card rewards.

The current policy is:

```json
{
  "normal": { "COMMON": 70, "UNCOMMON": 25, "RARE": 5 },
  "elite": { "COMMON": 40, "UNCOMMON": 40, "RARE": 20 }
}
```

`CardRewardPolicyLoader` requires exactly these two profiles and exactly these three rarity
fields in each. Values must be numeric, finite and nonnegative, with at least one positive
weight per profile. They are relative weights, not required to sum to 1 or 100. Zero
explicitly excludes a rarity. Unknown, duplicate, missing or incorrectly typed fields,
invalid numbers and unusable files fail with an error rather than fallback probabilities.

Services capture the validated policy at construction. Changing the JSON does not mutate a
live service or an already generated offer; restart/reconstruct the relevant service to use
a new policy. Rarity comes from eligible **base definitions**, not an owned upgraded copy.

## Sampling algorithm

[CardRewardSelectionGenerator](../../source/core/src/main/com/csse3200/game/rewards/CardRewardSelectionGenerator.java)
accepts the pool, policy, `CardRewardProfile` and injectable `Random`.

1. Copy eligible definition IDs into local rarity buckets in stable pool order.
2. Consider only nonempty buckets with a positive weight.
3. Draw one rarity proportionally to its available weight.
4. Uniformly select one ID inside that rarity and remove it from this offer's local bucket.
5. Repeat until the requested count is reached or no positive-weight candidate remains.

For available rarities `A`, the chance of rarity `r` on that draw is
`weight(r) / sum(weight(a), a in A)`. Each card inside that bucket has that chance divided
by the bucket's remaining size. Sampling a rarity first intentionally avoids giving a larger
rarity bucket more total probability merely because it has more card definitions.

Before summing, weights are divided by the largest available weight. This preserves their
ratios while avoiding overflow even when several finite weights approach `Double.MAX_VALUE`.
The cumulative draw uses enum order; a final-available-rarity fallback absorbs rounding
residuals. Injecting a seeded `Random` makes tests reproducible.

| Pool condition | Result |
| --- | --- |
| At least three selectable IDs | Three distinct candidates by default. |
| Only one/two selectable IDs | A smaller selection, with no duplicated filler. |
| A bucket becomes empty | Later draws renormalize over remaining positive-weight buckets. |
| Only zero-weight rarities remain | Stop, even if other eligible IDs still exist. |
| Empty pool or no selectable rarity | `Optional.empty()`; RewardService omits Card but retains Gold/Item. |
| `generate(count)` outside 1–3 | `IllegalArgumentException`. |

The resulting `CardRewardSelection` is immutable and ordered. Selection neither consumes
the shared acquisition pool nor excludes previously owned/discovered definitions. Another
offer may contain the same card, and acquiring it creates another owned copy.

### Public integration example

```java
CardRewardPolicy policy = CardRewardPolicyLoader.loadDefault();
CardRewardSelectionGenerator generator = new CardRewardSelectionGenerator(
    acquisitionPool, policy, CardRewardProfile.ELITE, new Random(20261013L));
Optional<CardRewardSelection> offer = generator.generate();
```

For production screens, pass context into the existing `RewardService` constructor instead
of generating a second offer in the renderer:

```java
RewardService rewards = new RewardService(
    rewardGenerator, cardService, acquisitionPool, policy, profile, cardRandom);
List<RewardOption> fixedOptions = rewards.generateRewardOptions(goldBonusMultiplier);
```

Generate once per reward display. Reopening the Card route, resizing or inspecting UI data
must reuse those options. Default/standalone constructors use Normal for compatibility;
real encounter transitions must pass their actual classification.

## Encounter classification and reward lifecycle

`BattleActions` captures the profile **before** `RunState.completeEncounter(win)` clears the
active node. Reading the node later would lose elite context. An elite or final node selects
`ELITE`; ordinary/standalone victories use `NORMAL`. Defeat uses Normal context but creates
no victory rewards; tutorial completion retains its separate flow.

The value travels through `GdxGame.showBattleResult(won, profile)` to `EndBattleScreen` and
`RewardService`. It is not retained as mutable game-wide context that could leak into the
next normal battle. The separate 80%-health elite Temple gate is not the rarity classifier;
portal/final navigation remains under the existing outcome logic.

```mermaid
sequenceDiagram
    participant Battle as BattleActions
    participant Run as RunState
    participant Game as GdxGame
    participant Screen as EndBattleScreen
    participant Service as RewardService
    participant Display as RewardDisplay
    Battle->>Run: Read active encounter classification
    Note over Battle: Capture NORMAL or ELITE before clearing encounter
    Battle->>Run: completeEncounter(win)
    Battle->>Game: showBattleResult(true, profile)
    Game->>Screen: Construct victory screen with profile
    Screen->>Service: Construct service with profile
    Screen->>Display: Supply service and persistent run
    Display->>Service: Generate fixed options once
    Service-->>Display: Gold, Item, optional Card selection
    Note over Display: Opening Card reveals the fixed candidates
    Display->>Service: claimRunReward(run, option, chosenCardId)
    Service->>Run: Add one fresh base card instance
    Service-->>Display: Successful claim
    Note over Display: Complete using existing return and autosave flow
```

This sequence shows a successful **Card** claim only. Gold/Item remain exclusive alternative
routes. Candidate discovery occurs when the fixed Card candidates are actually displayed,
not during hidden generation. Claim validates offer membership and shared eligibility.
Owned instances and upgrades survive through the existing save/restore path.

Existing display guards prevent repeat/in-progress/disposed callbacks from claiming again.
They are not a durable transaction ledger: calling `RewardService` directly twice can grant
twice, and an unfinished selection is not persisted for reopening after quitting. No new
post-battle F inspection is provided here.

## Interpreting the probabilities

The configured percentages describe a **rarity draw**, not the probability that the entire
three-card offer contains that rarity. With the current 4 Common, 18 Uncommon and 4 Rare
eligible definitions, no bucket empties within three picks. Therefore:

- Normal: chance of at least one Rare is `1 - 0.95^3 = 14.2625%`.
- Elite/final: chance of at least one Rare is `1 - 0.80^3 = 48.8%`.

Within-rarity card chances change as selected IDs are removed. For smaller pools, even the
rarity chances can change after bucket exhaustion, so these formulas do not apply unchanged.

[CardRewardSamplingTest](../../source/core/src/test/com/csse3200/game/rewards/CardRewardSamplingTest.java)
generates 10,000 offers per profile with seed `20261013`. The verified catalogue/policy gives:

| Profile | Rarity | Configured draw | Observed first pick | Offers containing rarity |
| --- | --- | --- | --- | --- |
| Normal | Common | 70% | 69.20% | 97.46% |
| Normal | Uncommon | 25% | 25.69% | 58.78% |
| Normal | Rare | 5% | 5.11% | 14.21% |
| Elite/final | Common | 40% | 39.61% | 78.02% |
| Elite/final | Uncommon | 40% | 39.84% | 78.75% |
| Elite/final | Rare | 20% | 20.55% | 49.39% |

These are seeded experiment results, not a guarantee for an individual run or a balance
playtest. The test checks first-pick frequencies within an absolute `0.02` tolerance and
asserts distinct IDs in every offer; exact boundary/unit tests establish algorithm correctness.
See the [Test Plan](test-plan.md#running-the-checks) for regeneration and report locations.

## Extension and failure diagnosis

- To change chances, edit the dedicated policy, not the eligibility file, card rarity or UI.
- To add an encounter profile, update the enum, policy/loader, transition routing and tests
  together. Do not infer profile from a portal flag after encounter completion.
- If a Card option is absent, inspect the intersection of eligibility, nonempty buckets and
  positive weights. A valid policy does not guarantee a selectable card in a particular pool.
- If a normal victory looks elite-weighted, inspect explicit profile handoff; do not store the
  previous encounter's profile on `GdxGame`.
- Review distribution changes with boundary, exhaustion, large-number and seeded sampling
  tests. Generated reports must record their tested revision separately when the CSV metadata
  uses its default working-tree label.
