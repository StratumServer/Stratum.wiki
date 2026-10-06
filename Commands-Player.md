# Player Commands

This page lists all player-facing commands added by Stratum. Most require the base `chat` privilege (default for regular players). Some commands have their own custom privilege configured in `stratum-commands.json`; `/pvecombat`, for example, defaults to `stratum.coopcombat`. A server admin can disable any command or restrict it to specific roles by editing `stratum-commands.json`.

**Tip:** Do not type the `[` and `]` in command syntax examples below. Those are used only to mark optional arguments.

To check which commands are enabled on your server and what privileges they require, an admin can run `/stratum access`. Note that `/uptime` does not appear there; it is always available to players with the `chat` privilege.

---

## /spawn

```
/spawn
```

Teleports you to the server spawn point. If a teleport warmup is configured, you must stand still for the warmup period before the teleport fires.

**Config key:** `Commands.Spawn`

---

## /wilderness

```
/wilderness
```

Teleports you to a random unclaimed location near spawn. The radius and warmup delay are configured by the server admin.

**Config key:** `Commands.Wilderness`

---

## /tpa

```
/tpa <player>
/tpa accept
/tpa decline
/tpa cancel
```

Teleport-request system.

- `/tpa <player>`: sends a request to the named online player asking to teleport to them. The target receives a prompt and has a configurable number of seconds to respond.
- `/tpa accept` or `/tpaccept`: accepts the pending request addressed to you, triggering the teleport.
- `/tpa decline`, `/tpa deny`, `/tpdeny`, or `/tpdecline`: declines the request.
- `/tpa cancel` or `/tpacancel`: cancels your own outgoing request before the target responds.

You cannot send a request to yourself. A cooldown applies between outgoing requests (configured by the server).

**Config key:** `Commands.TeleportRequests.Request`

---

## /tpahere

```
/tpahere <player>
```

Asks the named online player to teleport to you instead. The target receives a prompt; they accept or decline with `/tpa accept` / `/tpa decline`.

Both `Commands.TeleportRequests.Here` and `Commands.TeleportRequests.AllowTpaHere` must be enabled for this command to register.

**Config key:** `Commands.TeleportRequests.Here` + `Commands.TeleportRequests.AllowTpaHere`

---

## /home

```
/home [name]
```

Teleports you to a saved home.

- `/home`: if you have only one home, or a home named `home`, goes there directly. If you have multiple homes with no default, lists the available names.
- `/home <name>`: goes to the named home.

Home names are case-insensitive. If the home position is outside the current world bounds, the teleport is rejected.

**Config key:** `Commands.Homes.Home`

---

## /homes

```
/homes
```

Lists all of your saved homes with their coordinates and how many you have used out of your allowed maximum.

**Config key:** `Commands.Homes.Home`

---

## /sethome

```
/sethome [name]
```

Saves your current position as a home. Without a name, sets or overwrites the home named `home`.

Home names may only contain letters, numbers, hyphens, and underscores (max 32 characters). You cannot exceed the home limit set for your role (`Commands.Homes.DefaultMaxHomes`, overridable per role in `Commands.Homes.MaxHomesByRole`). Overwriting an existing home by name does not count against the limit.

**Config key:** `Commands.Homes.SetHome`

---

## /delhome

```
/delhome [name]
```

Deletes a saved home. Without a name, deletes the home named `home` if it exists, or the only home you have if you have exactly one.

**Config key:** `Commands.Homes.DeleteHome`

---

## /back

```
/back
```

Teleports you to your last Stratum teleport destination or your last death location. Only locations from Stratum-tracked teleports (spawn, home, tpa, wilderness) and deaths are remembered. There is no location stored until you have done at least one of those.

**Config key:** `Commands.Back`

---

## /msg, /tell, /w

```
/msg <player> <message>
/tell <player> <message>
/w <player> <message>
```

Sends a private message to an online player. All three commands are identical. The sender and recipient each see the message; no one else does. The recipient's name is stored so `/reply` works immediately after.

**Config key:** `Commands.Message`

---

## /reply, /r

```
/reply <message>
/r <message>
```

Replies to the last player who sent you a private message, or the last player you sent one to. If your last message partner is no longer online, the command returns an error.

**Config key:** `Commands.Message`

---

## /near

```
/near [radius]
```

Lists players within the given radius (in blocks). Without an argument, uses the server's configured default radius. The maximum allowed radius is set by `Commands.NearMaxRadiusBlocks`. Spectators and vanished staff (who you cannot see) are not listed.

**Config key:** `Commands.Near`

---

## /seen

```
/seen <player>
```

Shows when a player was last online. Works for offline players. If the player is currently online, shows how long they have been connected.

**Config key:** `Commands.Seen`

---

## /uptime

```
/uptime
```

Shows how long the server has been running since the last restart, formatted as days, hours, minutes, and seconds.

Available to any player with the `chat` privilege (not configurable beyond that).

---

## /rules, /discord, /website, /motd

```
/rules
/discord
/website
/motd
```

Shows the server's configured rules text, Discord invite link, website URL, or message of the day respectively. Each command returns an error if the server admin has not configured the corresponding text in `ServerInfo`.

All four commands share the same config key and are enabled or disabled together.

**Config key:** `Commands.InfoCommands`

---

## /class

```
/class
/class list
/class change <class> [reason]
/class cancel
```

Manages your character class.

- `/class` or `/class info`: shows your current class, remaining self-service changes, and any open change request.
- `/class list`: lists the class codes and names available on this server.
- `/class change <class> [reason]`: changes your class. While you have self-service changes remaining, the change applies immediately and one use is deducted. Once you have none left, it sends a request to staff for approval (see `/classrequests`). A player can have at most one open request at a time; a new one replaces the old one. The `reason` argument is optional but staff can see it.
- `/class cancel`: withdraws your open request.

The server controls how many self-service changes each player gets via `Commands.ClassChangeSettings.SelfServiceChanges`. The default is `0`, meaning every change goes through staff approval. A value of `-1` means unlimited self-service changes.

**Config key:** `Commands.ClassChange`

---

## /kit

```
/kit
/kit <name>
```

- `/kit`: lists the kits assigned to you, along with their item counts, cooldowns, and any once-per-life restrictions.
- `/kit <name>`: redeems the named kit. Items are added directly to your inventory. If your inventory is full, overflow items are dropped at your feet. A per-kit cooldown may prevent immediate re-use.

A kit with no role assignment is available to all players with kit access. A kit marked `oneperlife` can only be redeemed once between deaths.

**Config key:** `Commands.Kits`

---

## /pvecombat

```
/pvecombat [on|off|toggle|status]
```

Shows or toggles cooperative PvE combat mode. When on, creature hit invulnerability is reduced so multiple players can damage the same target simultaneously. This is a server-wide setting, not per-player.

**Config key:** `Commands.CoopCombat`

---

## Related References

- [Staff Commands](https://github.com/StratumServer/Stratum/wiki/Commands-Staff)
- [Commands and Identity](https://github.com/StratumServer/Stratum/wiki/Commands-and-Identity)
- [Server Config](https://github.com/StratumServer/Stratum/wiki/Server-Config)
