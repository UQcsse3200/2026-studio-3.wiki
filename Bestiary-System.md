# Bestiary System

**Team 5, Sprint 2** | Enemy definitions, discovery progress, Library UI and Save/Load integration | Branch: `Feature-5`

The Bestiary is the game's progress-aware enemy encyclopedia. Its combat facts come from Team 1's enemy roster, while Team 5 owns presentation descriptions, unlock progress, the Bestiary UI and persistence. For the player-facing roster and artwork, see [Enemy Bestiary](Enemy-Bestiary).

## Data Ownership

| Source | Owner | Purpose |
|---|---|---|
| `configs/enemies.json` | Enemy System (Team 1) | Stable ID, name, tier, base stats, behaviour and sprite path. |
| `configs/bestiary.json` | Bestiary (Team 5) | Player-facing description keyed by the same stable enemy ID. |
| `BestiaryService` | Bestiary (Team 5) | Combines both sources and owns unlock progress for the active game. |

The Bestiary never identifies an enemy from UI text or artwork. `enemyId` is the contract shared by enemy creation, tracking, display and saves.

## Unlock States

| State | Visible information |
|---|---|
| `LOCKED` | Tier and a hidden `???` entry only. |
| `ENCOUNTERED` | Name and artwork; combat stats and description remain hidden. |
| `DEFEATED` | Full description, health, attack, armour and behaviour. |

Progress only moves forward. Recording an encounter or defeat again is a no-op, and a direct defeat also implies the enemy has been encountered.

## Runtime Flow

```mermaid
flowchart LR
    Factory[EnemyFactory] -->|stable enemyId| Tracker[BestiaryTrackingComponent]
    Tracker -->|entity created| Encountered[recordEncountered]
    Damage[CombatStatsComponent.takeDamage] --> EnemyStats[EnemyStatsComponent]
    EnemyStats -->|enemyDefeated event| Tracker
    Tracker --> Defeated[recordDefeated]
    Encountered --> Service[BestiaryService]
    Defeated --> Service
    Service -->|ENTRY_UPDATED_EVENT| Display[BestiaryDisplay]
```

`EnemyFactory` attaches `BestiaryTrackingComponent` only when the current `BestiaryService` contains the configured ID. The component records `ENCOUNTERED` when the entity is created and listens for the existing `enemyDefeated` lifecycle event. The UI subscribes to `ENTRY_UPDATED_EVENT`, refreshes the active tier immediately and unregisters when disposed.

## Library UI

The main menu opens `LibraryScreen`. Its Enemy Library action opens `BestiaryScreen`, which builds `BestiaryDisplay` from the game's shared service. The Back action returns to the Library.

The display provides:

- Normal, Elite and Boss filters.
- A scrollable enemy list and detail panel.
- Hidden art and `???` text for locked records.
- Progress-aware names, descriptions, stats and behaviour.
- Enemy artwork loaded from the roster's atlas path, with the default enemy atlas as fallback.

## Save/Load Integration

`GameStateSnapshotProvider` stores every non-locked entry as `BestiaryProgressSaveData(enemyId, unlockState)` inside `ProgressSaveData.bestiary`. `SaveGameRestoreService` validates IDs, duplicate entries and enum values before applying any loaded state, then restores progress through `BestiaryService.replaceProgress()`.

Old saves without a `bestiary` field are treated as an empty list, so all entries remain locked. IDs removed from a later roster are safely ignored during restore. See [Save/Load System](Save-Load-System) for the complete save format.

```json
"progress": {
  "pendingRewardId": "",
  "resumeScreen": "MAP",
  "bestiary": [
    { "enemyId": "lesser_shade", "unlockState": "DEFEATED" },
    { "enemyId": "boss_knight", "unlockState": "ENCOUNTERED" }
  ]
}
```

## Adding an Enemy

1. Team 1 adds the combat definition and atlas using a stable ID in `configs/enemies.json`.
2. Team 5 adds one entry with the same ID to `configs/bestiary.json`.
3. Confirm the ID appears in the expected tier and that the atlas contains `default` or `idle` artwork.
4. Test locked, encountered, defeated and save/restore behaviour.

## Test Coverage

The complete rationale, case matrix, manual steps and evidence placeholders are maintained in [Bestiary System Test Plan](Bestiary-System-Test-Plan).

- `BestiaryServiceTest`: default roster and descriptions, unlock rules, tier queries, events and progress replacement.
- `BestiaryTrackingComponentTest`: real damage through `enemyDefeated` to `DEFEATED`.
- `EnemyFactoryTest`: production component wiring and the complete defeat path.
- `BestiaryDisplayTest`: hidden/revealed content, live event refresh and listener cleanup.
- `GameStateSnapshotEndToEndTest`: Bestiary progress across save, relaunch and restore.

## Related Pages

- [Enemy Bestiary](Enemy-Bestiary)
- [Bestiary System Test Plan](Bestiary-System-Test-Plan)
- [Save/Load System](Save-Load-System)
- [Enemy System Interface Contract](Enemy-System-—-Interface-Contract)
