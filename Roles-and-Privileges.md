# Roles and Privileges

Stratum commands do not use the Vintage Story built-in `chat` privilege as their single gate. Each command registers its own named privilege, which you can grant to any role or individual player. This lets you give players `/spawn` without giving them `/vanish`, and give moderators `/warn` without giving them `/restart`.

This page lists every Stratum privilege, what it controls, and whether you are more likely to assign it to players, staff, or admins.

---

## How privileges work

Each command has a config block in `stratum-commands.json` with a `Privilege` field. On startup, Stratum registers that privilege name with the server so it appears in `/list privileges`. The command then checks two things before running: the built-in VS privilege gate (usually `chat`) and the Stratum-specific privilege. A player needs both.

To grant a Stratum privilege to a role:

```
/roles grant <rolename> <privilege>
```

To grant it to one player directly:

```
/player <playername> privilege grant <privilege>
```

To check what a role currently has:

```
/roles info <rolename>
```

To see all registered Stratum privileges and their descriptions:

```
/list privileges
```

The config key for each command lets you change the privilege name or disable the command entirely in `stratum-commands.json`, or at runtime with `/stratum set`.

---

## Player privileges

These are typically granted to the base player role (`suplayer` on a fresh server).

| Privilege | Default config key | Commands |
|---|---|---|
| `stratum.spawn` | `Commands.Spawn` | `/spawn` |
| `stratum.wilderness` | `Commands.Wilderness` | `/wilderness` |
| `stratum.tpa` | `Commands.TeleportRequests.Request` | `/tpa`, `/tpaccept`, `/tpdeny`, `/tpacancel` |
| `stratum.tpahere` | `Commands.TeleportRequests.Here` | `/tpahere` |
| `stratum.home` | `Commands.Homes.Home` | `/home`, `/homes` |
| `stratum.sethome` | `Commands.Homes.SetHome` | `/sethome` |
| `stratum.delhome` | `Commands.Homes.DeleteHome` | `/delhome` |
| `stratum.back` | `Commands.Back` | `/back` |
| `stratum.msg` | `Commands.Message` | `/msg`, `/tell`, `/w`, `/reply` |
| `stratum.near` | `Commands.Near` | `/near` |
| `stratum.seen` | `Commands.Seen` | `/seen` |
| `stratum.info` | `Commands.InfoCommands` | `/rules`, `/discord`, `/website`, `/motd` |
| `stratum.classchange` | `Commands.ClassChange` | `/class` |
| `stratum.kits` | `Commands.Kits` | `/kit` |
| `stratum.coopcombat` | `Commands.CoopCombat` | `/pvecombat` |

---

## Staff privileges

These are typically granted to moderator or trusted roles.

| Privilege | Default config key | Commands |
|---|---|---|
| `stratum.whois` | `Commands.Whois` | `/whois` |
| `stratum.staffchat` | `Commands.StaffChat` | `/staffchat` |
| `stratum.staffbroadcast` | `Commands.StaffBroadcast` | `/staffbroadcast`, `/sbc` |
| `stratum.chatcontrol` | `Commands.ChatControl` | `/slowmode`, `/lockchat`, `/chattoggle`, `/chatclear` |
| `stratum.vanish` | `Commands.Vanish` | `/vanish` |
| `stratum.freeze` | `Commands.Freeze` | `/freeze` |
| `stratum.revive` | `Commands.Revive` | `/revive` |
| `stratum.jail` | `Commands.Jail` | `/setjail`, `/jail`, `/unjail`, `/jailstatus` |
| `stratum.warn` | `Commands.Warn` | `/warn`, `/warnings`, `/delwarn` |
| `stratum.mute` | `Commands.Mute` | `/mute`, `/unmute`, `/mutestatus` |
| `stratum.notes` | `Commands.Notes` | `/note`, `/notes` |
| `stratum.report` | `Commands.Report` | `/report` |
| `stratum.reports` | `Commands.ReportManage` | `/reports` |
| `stratum.lives` | `Commands.Lives` | `/lives` |
| `stratum.classrequests` | `Commands.ClassChangeManage` | `/classrequests` |
| `stratum.kitedit` | `Commands.KitEdit` | `/kitedit` |
| `stratum.pvp` | `Commands.Pvp` | `/pvp` |
| `stratum.friendlyfire` | `Commands.FriendlyFire` | `/friendlyfire` |
| `stratum.clearitems` | `Commands.ClearItems` | `/clearitems` |
| `stratum.restart` | `Commands.Restart` | `/restart` |

---

## Admin privileges

These use the built-in `controlserver` privilege (or a vanilla equivalent) rather than a custom Stratum privilege. They require the role to already have `controlserver`.

| Privilege | Default config key | Commands |
|---|---|---|
| `controlserver` | `Commands.RoleEditing` | `/roles` |
| `controlserver` | `Commands.MobSpawning` | `/mobs` |
| `setspawn` | `Commands.SetSpawn` | `/setspawn` |
| `manageotherplayergroups` | `Commands.GroupAdmin` | `/group admin` |

`/tps` uses `controlserver` directly and has no config key.

---

## Other Stratum privileges

| Privilege | Config key | Purpose |
|---|---|---|
| `stratum.privacy.bypass` | `PlayerPrivacy.StaffOverride` | Lets staff see real map pins when `PlayerPrivacy` is enabled |

---

## Changing a command's privilege

You can point any command at a different privilege. For example, to restrict `/spawn` to a role called `member`:

1. Grant that role a custom privilege: `/roles grant member stratum.spawnaccess`
2. Change the command to require it: `/stratum set Commands.Spawn.Privilege stratum.spawnaccess`
3. Save: `/stratum save`

Or to disable a command entirely: `/stratum set Commands.Spawn.Enabled false`

If you set the `Privilege` field to a blank string, the command falls back to the base VS `chat` privilege, making it available to any player with chat access.

---

## Related References

- [Player Commands](https://github.com/StratumServer/Stratum/wiki/Commands-Player)
- [Staff Commands](https://github.com/StratumServer/Stratum/wiki/Commands-Staff)
- [Server Config](https://github.com/StratumServer/Stratum/wiki/Server-Config)
- [Getting Started](https://github.com/StratumServer/Stratum/wiki/Getting-Started)
