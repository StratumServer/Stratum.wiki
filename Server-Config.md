# Server Config

Stratum does not piggyback on vanilla server config. It loads its own config files at startup and keeps the main config split into sidecars.

## Source of Truth

- Config model: `sources/VintagestoryLib/Vintagestory.Server/StratumConfig.cs`
- Config load/save: `sources/VintagestoryLib/Vintagestory.Server/StratumRuntime.cs`
- Startup wiring: `sources/VintagestoryLib/Vintagestory.Server/ServerSystemStratum.cs`

## Files

- `stratum.json`
- `stratum-commands.json`
- `stratum-performance.json`

`StratumRuntime.LoadOrCreateConfig` sets those paths under the game config folder, reads each file if it exists, runs any pending migration, and writes all three back out.

```csharp
ConfigPath = Path.Combine(GamePaths.Config, "stratum.json");
CommandsConfigPath = Path.Combine(GamePaths.Config, "stratum-commands.json");
PerformanceConfigPath = Path.Combine(GamePaths.Config, "stratum-performance.json");
```

Every load ends with `SaveConfig()`, which rewrites all three files. Edit the files while the server is stopped, or run `/stratum reload` immediately after an edit to pick up the change before the next write overwrites it.

## Startup Wiring

`ServerSystemStratum.OnBeginConfiguration` is where Stratum loads config and applies the startup-only pieces:

```csharp
bool loaded = StratumRuntime.LoadOrCreateConfig(server, out string message);
if (StratumRuntime.Config.Diagnostics.LogStartupSummary)
{
    LogStartupSummary(loaded, message);
}

StratumBlockEntityInitConfig beInit = StratumRuntime.Config.Performance.BlockEntityInit;
BlockEntity.StratumDefaultInitialDelaySpreadMs = (beInit != null && beInit.Enabled) ? beInit.MaxStaggerMs : 0;
```

That same method also applies the timer-resolution setting and optional startup preflight.

`OnBeginRunGame` then wires runtime services and identity config keys (`stratum`, `stratumVersion`, `stratumBaseGameVersion`).

## Top-Level Sections

`StratumConfig` is split into these top-level areas. Sections marked *(sidecar)* live in a separate file.

| Section | File | Purpose |
|---|---|---|
| `Diagnostics` | `stratum.json` | Startup logging, preflight check, update checker alerts |
| `UpdateChecker` | `stratum.json` | Periodic Stratum update checks; notifies staff in-game |
| `Hardening` | `stratum.json` | Packet monitoring, block break guards, inventory and entity packet guards |
| `PacketLimits` | `stratum.json` | Per-client packet rate caps and violation-based kicks |
| `PacketBackPressure` | `stratum.json` | Main-thread packet drain budget per tick (disabled by default) |
| `BlockBreakGuards` | `stratum.json` | Server-side block break validation |
| `Anticheat` | `stratum.json` | Server-side anticheat checks covering movement, reach, combat, no-fall, multi-break, and movement authority (disabled by default) |
| `ClientModPolicy` | `stratum.json` | Client mod whitelist enforcement |
| `LoginProtection` | `stratum.json` | Damage immunity window on join |
| `PlayerPrivacy` | `stratum.json` | Map pin disclosure and coordinate snapping |
| `CrowdSpawn` | `stratum.json` | Spreads new players near each other at world spawn when server is crowded |
| `MobSpawning` | `stratum.json` | Per-category mob spawn toggles and a global spawn rate multiplier |
| `Worldgen` | `stratum.json` | Parallel terrain generation pass; disable when mods conflict with it |
| `CoopCombat` | `stratum.json` | Cooperative PvE: reduces creature hit invulnerability so multiple players can damage the same target (disabled by default) |
| `FriendlyFire` | `stratum.json` | Whether players in the same group can damage each other |
| `CombatLog` | `stratum.json` | Combat log prevention: penalties for disconnecting during PvP (disabled by default) |
| `Groups` | `stratum.json` | Group kinds, roster freeze, membership locks, and group relations for `/group admin` |
| `Backup` | `stratum.json` | Scheduled automatic world backups (disabled by default) |
| `Announcements` | `stratum.json` | Timed rotating server announcements (disabled by default) |
| `ServerStats` | `stratum.json` | Anonymous opt-out telemetry: player count and version posted to a configurable endpoint |
| `ServerInfo` | `stratum.json` | Text shown by `/rules`, `/discord`, `/website`, `/motd` |
| `Appearance` | `stratum.json` | Theme (join/leave/disconnect styling), role prefixes, and nametags |
| `Chat` | `stratum.json` | Global and group chat channel toggles, URL linkification, rate limiting, and join/leave message visibility |
| `LoadTesting` | `stratum.json` | Allows unauthenticated bot clients; for load testing only (disabled by default) |
| `Commands` | `stratum-commands.json` *(sidecar)* | Per-command enable/disable and privilege settings |
| `Performance` | `stratum-performance.json` *(sidecar)* | Chunk sending, entity ticking, autosave smoothing, pathfinding, physics, and more |

The config also carries a `ConfigVersion` integer used by the migration step.

## Versioning

Current config version is `4`, defined in `StratumConfigMigration.CurrentVersion`. The migration code only touches values that match the old defaults exactly, so custom settings stay custom.

## Practical Reading

If you want to understand what a setting does, the order is:

1. The config class in `StratumConfig` (defaults are inline in property initializers)
2. The runtime class that consumes it
3. The patch file that changes the live behavior

## Related References

- [Feature Index](https://github.com/StratumServer/Stratum/wiki/Feature-Index)
- [Feature: Startup Wiring and Timer Resolution](https://github.com/StratumServer/Stratum/wiki/Feature-Startup-Wiring-and-Timer-Resolution)
- [Detection and Compatibility](https://github.com/StratumServer/Stratum/wiki/Detection-and-Compatibility)
