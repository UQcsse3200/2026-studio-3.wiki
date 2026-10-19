## Previewing upgrades

Select a discovered card in the Card Library and tick **Upgraded**. The face and details
switch together to its configured upgraded name, cost, description and ordered effects.
Untick to return to the base version. The preview does not grant or upgrade a card, charge
resources, write a save or advance discovery.

The catalogue in [cards.json](../../source/core/assets/configs/cards.json) contains 26 base
definitions and 26 nested upgrade blocks. Upgrades are not additional catalogue entries.
For example, Strike previews 6 damage versus Strike+'s 12, while Purify previews cost 1
versus Purify+'s cost 0. A cost is only different if its configured value actually changes.

Preview choice is remembered independently per card for the lifetime of this display.
Matching searches and viewport resize preserve it; filtering a card out clears its visible
details, not its remembered choice. Relocking removes that choice. Disposal clears it, and
a newly opened Library starts in base mode.

Locked entries hide and disable the control. Discovered definitions without an upgrade
disable it. Those missing-data paths remain supported for fixtures/future content even
though all 26 current production definitions have upgrades. Lore remains the base card's
lore in either preview mode. The Library list and search continue using base names and
base rarity, so a preview does not reorder the list or add a separate `Strike+` result.

### Identity and read-only resolution

| Value | Used for |
| --- | --- |
| `cardId` | Shared definition, discovery lookup and offer selection. |
| `instanceId` | One owned copy used for play, actual upgrades and persistence. |
| `library-preview-<cardId>` | Synthetic base Library presentation identity. |
| `upgrade-preview-<cardId>` | Synthetic upgraded Library presentation identity. |

Synthetic IDs must never be saved, added to a deck or sent to card-play/upgrade-commit APIs.

[CardDiscoveryService.getUpgradePreview](../../source/core/src/main/com/csse3200/game/cards/CardDiscoveryService.java)
returns `Optional<ResolvedCard>`. Unknown/null IDs, entries below `SEEN` and missing upgrade
blocks return empty. Valid data is resolved through `CardResolver` using that discovery
service's registered definition, not a separate global catalogue. Invalid upgrade data is
not silently replaced with base values.

```java
// Only render if this discovery-aware query permits the preview.
discovery.getUpgradePreview(selectedCardId).ifPresent(face::setCard);
```

`ResolvedCard` defensively copies mutable `EffectConfig` objects on construction and access.
Editing a returned effect cannot change the source configuration, an owned copy or the next
preview. `CardLibraryDisplay` reuses its face actor and guards checkbox updates with
`setProgrammaticChangeEvents(false)` to avoid recursive change events.

The actual upgrade path remains separate:

```java
CardInstance upgraded = playerDeck.upgradeCard(selectedInstanceId);
ResolvedCard current = resolver.resolve(
    cardService.getCard(upgraded.cardId()).orElseThrow(), upgraded);
face.setCard(current);
```

This preserves the owned instance ID and upgrades only the selected copy. A second upgrade
is rejected. Live upgrade selection uses `CardUpgradeSelection.forPlayerDeck(...)` and
refreshes after committing; clearing checked IDs alone would leave already-upgraded copies
in a stale option list. The Library checkbox never calls this commit path.

### Configuration and rendering contract

`CardUpgradeConfig` explicitly supplies name, description, cost, rarity and effects. Type,
target, base ID and artwork are inherited from `CardConfig`; omitted upgrade fields do not
automatically inherit cost/rarity because the JSON DTO has defaults.

For example, Purify's current nested block is:

```json
"upgrade": {
  "name": "Purify+",
  "description": "The stain of corruption is washed away by grace. Remove Poison, Vulnerable and Feeble from yourself.",
  "cost": 0,
  "rarity": "UNCOMMON",
  "effects": [{ "type": "CLEANSE", "value": 1, "duration": 0 }]
}
```

The catalogue standard is checked by
[CardUpgradeStandardTest](../../source/core/src/test/com/csse3200/game/cards/CardUpgradeStandardTest.java):
same ID/type/target/rarity and effect sequence, name `<base name>+`, no increased cost or
weakened numeric effects, a distinct description and at least one improved cost/value/duration.
Its pending-upgrade set is currently empty. This is a content/test standard, not an additional
runtime calculator inside the UI.

Shared upgraded styling applies to real upgraded faces as well as previews: light-green
names/costs, dark-green parchment rules, a `+` marker and retained brown keywords. Library
side-panel name, rules and cost also become green. Rebinding to base resets colours locally.
See [presentation and colour details](card-presentation-and-inspection.md#keyword-and-upgrade-colours).

When adding/changing an upgrade, update its authored rules and ordered effects together,
preserve stable IDs, and extend the standard, preview and representative live-combat tests.
A preview shows resolved configuration, not a prediction of damage after enemy defences or
status multipliers.

## Searching the two libraries

Both libraries use [LibraryNameSearch](../../source/core/src/main/com/csse3200/game/ui/LibraryNameSearch.java).
`normalize(query)` trims leading/trailing whitespace and lowercases with `Locale.ROOT`;
`matches(displayedName, query)` performs a literal, case-insensitive substring check. Inputs
must be non-null. Punctuation is not regular-expression syntax, and there is no fuzzy,
accent-insensitive, ID, description or lore search.

The helper deliberately knows nothing about discovery. Each screen must gate eligible
entries **before matching names**; the matcher is not a security/reveal policy.

| Behaviour | Card Library | Enemy Library / Bestiary |
| --- | --- | --- |
| Nonempty query | Only entries at least `SEEN`. | Only entries at least `ENCOUNTERED` in the active tier. |
| Empty/whitespace query | Original catalogue, including locked `???` slots. | Discovered entries only, still in the active tier. |
| Ordering | Common → Uncommon → Rare, then base name. | Existing stable order within Normal/Elite/Boss. |
| Clear | Empty query; restore original list. | Empty query; retain selected tier. |
| Visible count | Matching visible entries, never hidden-name matches. | Matching discovered entries in the selected tier. |
| Detail permissions | Locked rules/art/lore and upgrade previews remain hidden. | Encountered name/art visible; lore/stats require defeat. |

Search fields update on text-change events, not by rebuilding every frame. Discovery events
reapply the active filter. Query changes reset list scroll, while resize retains the query.
Search performs no discovery writes.

If the selected entry still matches, details remain. If it is removed by filtering or
relocking, details/artwork clear and old detached button callbacks cannot restore hidden
data. During nonempty searches a new selection is explicit; Bestiary retains its existing
first-entry selection on empty-query/category/discovery refreshes. A selected enemy's defeat
can reveal its details without discarding the query.

Both screens have a search field, Clear control, count and empty-result state. They remove
their search/discovery listeners and owned keyboard/scroll focus on disposal. Reopening
starts with an empty query. The Bestiary keeps long details inside a vertical scroll pane,
leaving tier and search controls outside the scrolled record.

### Integrating or extending search safely

1. Query the progress-aware entry view, not raw hidden configuration names.
2. Apply the screen's reveal threshold and category filter, then call the name matcher.
3. Retain ordering; count only the resulting entries. Do not offer hidden-name suggestions.
4. Re-resolve current entry state in selection callbacks and reject detached/filtered actors.
5. Clear invalid selection, reapply on discovery updates and unregister listeners on disposal.

F remains text while the search field owns focus. **Neither Library currently adopts the
new F inspector**; selecting a card and ticking Upgraded uses ordinary Library details.
Adding inspection later requires discovery-aware sources, filter-driven dismissal and input
navigation tests, not a global F handler that reads the complete catalogue.

This separation prevents a name match, cached actor or preview checkbox from becoming an
unlock path. The per-card preview toggle also avoids requiring two complete faces side by
side in the already constrained Library detail allocation.
