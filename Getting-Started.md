# Getting Started

This page is for server operators setting up Stratum for the first time.

**Tip:** Do not type the `[` and `]` in command examples below. Those mark optional arguments.

---

## Installation

Stratum is a server-side fork of Vintage Story. You run it in place of the standard server binary; no client mod is required.

1. Download the Stratum release for your game version from the [Releases page](https://github.com/StratumServer/Stratum/releases).
2. Extract it into its own directory.
3. Start the server once. Stratum creates three config files:
   - `stratum.json`: main config (hardening, packet limits, chat, theme, nametags, login protection, player privacy, and more).
   - `stratum-commands.json`: controls which commands are registered and what privilege each requires.
   - `stratum-performance.json`: performance tuning (chunk sending, entity ticking, autosave smoothing, and so on).

These files live in the same directory as `serverconfig.json`. On first boot, Stratum writes the defaults. On every subsequent boot or `/stratum reload`, it reads the files and writes them back out. If you edit a file by hand, do it while the server is stopped, or use `/stratum reload` immediately after to pick up the change before the next save overwrites it.

---

## Config files at a glance

| File | What it controls |
|---|---|
| `stratum.json` | Packet limits, back-pressure, block break guards, client mod policy, login protection, player privacy, chat, theme, nametags, diagnostics |
| `stratum-commands.json` | Whether each command is enabled, and what privilege grants access to it |
| `stratum-performance.json` | Chunk sending, entity ticking, pathfinding, autosave, block ticks, and other hot-path tuning |

You do not need to edit any of these files to run a functional server. The defaults are conservative. Enable or tighten settings as your server grows.

---

## Checking config on a running server

`/stratum status` shows a summary of what is currently active: packet limits, performance features, client mod policy state, and the current config version.

`/stratum get <path>` reads one config value without restarting. For example:

```
/stratum get Performance.Pregen.Enabled
/stratum get Commands.Spawn
```

`/stratum set <path> <value>` writes one config value and applies it immediately where possible. Some settings (like timer resolution) only take effect on restart:

```
/stratum set Commands.Spawn.Enabled false
/stratum set Commands.Homes.DefaultMaxHomes 5
```

`/stratum reload` re-reads all three config files from disk. Use this after editing the files by hand.

`/stratum save` writes the current in-memory config back to disk. This is done automatically after most `/stratum set` changes, but can be run manually.

---

## Commands

Stratum adds two sets of commands on top of what Vintage Story already provides.

**Player commands** (`Commands-Player.md`) cover teleportation, homes, private messages, kits, and class changes. They are enabled by default for the `suplayer` role (standard players). Start there if you are setting up a server for a community.

**Staff commands** (`Commands-Staff.md`) cover moderation (warn, mute, jail), chat controls, mob spawning, server restarts, and group administration. Most require a custom privilege set per command in `stratum-commands.json`.

To see what is currently enabled and what privilege each command requires:

```
/stratum access
```

Note that `/tps`, `/uptime`, and `/revive` are not shown by `/stratum access`; they are registered outside the access catalog.

---

## Enabling player commands

Commands are enabled by default. If you want to disable a command, set its `Enabled` field to `false` in `stratum-commands.json` or via `/stratum set`:

```
/stratum set Commands.TeleportRequests.Request.Enabled false
```

To restrict a command to a specific role, set its `Privilege` field to a privilege name that only that role holds:

```
/stratum set Commands.Wilderness.Privilege stratum.wilderness
/roles grant moderator stratum.wilderness
```

---

## Verifying Stratum is running

Client mods and server mods can detect Stratum through world config keys set at startup:

- `stratum` (bool, `true`)
- `stratumVersion` (string)
- `stratumBaseGameVersion` (string)

From the console, `/stratum status` confirms the version and what features are active. See [Detection and Compatibility](https://github.com/StratumServer/Stratum/wiki/Detection-and-Compatibility) for the full detection API.

---

## Related References

- [Server Config](https://github.com/StratumServer/Stratum/wiki/Server-Config)
- [Player Commands](https://github.com/StratumServer/Stratum/wiki/Commands-Player)
- [Staff Commands](https://github.com/StratumServer/Stratum/wiki/Commands-Staff)
- [Hardening](https://github.com/StratumServer/Stratum/wiki/Hardening)
- [Performance](https://github.com/StratumServer/Stratum/wiki/Performance)
- [Detection and Compatibility](https://github.com/StratumServer/Stratum/wiki/Detection-and-Compatibility)
