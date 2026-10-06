# Staff Commands

This page lists all staff and admin commands added by Stratum. Most require the `chat` privilege at minimum; a few require `controlserver`. Each command has a dedicated config block in `stratum-commands.json` that controls whether it is enabled and which privilege grants access to it.

**Tip:** Do not type the `[` and `]` in syntax examples below. Those mark optional arguments.

Run `/stratum access` to see which commands are enabled on your server and what privilege each requires. Note that `/tps`, `/uptime`, and `/revive` do not appear in `/stratum access` output; they are registered outside the access catalog.

---

## Investigation

### /seen

```
/seen <player>
```

Shows when a player was last online. Works for offline players. If the player is currently online, shows how long they have been connected.

Also available to regular players if the server grants it.

**Config key:** `Commands.Seen`

---

### /whois

```
/whois <player>
```

Shows staff investigation details for a player: UID, role, privilege count, first join, last join, last seen timestamp and state, current position (if online), ping, and whether they are currently vanished or frozen.

**Config key:** `Commands.Whois`

---

### /near

```
/near [radius]
```

Lists players within the given radius in blocks. Without an argument, uses the server's configured default. The maximum allowed radius is set by `Commands.NearMaxRadiusBlocks`. Spectators and vanished staff (who the caller cannot see) are excluded.

**Config key:** `Commands.Near`

---

## Teleportation and location

### /back

```
/back
```

Teleports you to your last Stratum teleport destination or last death location. Only Stratum-tracked teleports (spawn, home, tpa, wilderness) and deaths are recorded as back locations.

**Config key:** `Commands.Back`

---

### /setspawn

```
/setspawn
```

Sets the global server spawn point to your current position. The change takes effect immediately. A log entry records who set the spawn and at what coordinates.

**Config key:** `Commands.SetSpawn`

---

## Private messages and chat

### /msg, /tell, /w

```
/msg <player> <message>
/tell <player> <message>
/w <player> <message>
```

Sends a private message to an online player. All three commands are identical.

**Config key:** `Commands.Message`

---

### /reply, /r

```
/reply <message>
/r <message>
```

Replies to the last player who sent you a private message, or the last player you messaged. Fails if that player is no longer online.

**Config key:** `Commands.Message`

---

### /staffchat

```
/staffchat <message>
```

Sends a message visible only to online players who have the `staffchat` privilege. The message appears with a gold `[Staff]` prefix. Muted players cannot use this command.

**Config key:** `Commands.StaffChat`

---

### /staffbroadcast, /sbc

```
/staffbroadcast <message>
/sbc <message>
```

Broadcasts a highlighted staff message to all players across all chat groups.

**Config key:** `Commands.StaffBroadcast`

---

### /slowmode

```
/slowmode [seconds|off|status]
```

Sets, clears, or inspects global chat slowmode.

- `/slowmode` or `/slowmode status`: shows whether slowmode is active and at what interval.
- `/slowmode <seconds>`: sets a minimum interval between messages for all players. Accepts integer seconds or `off`/`0` to disable.
- `/slowmode off`: disables slowmode.

A server-configured maximum (`Commands.SlowmodeMaxSeconds`) limits how high the interval can be set.

**Config key:** `Commands.ChatControl`

---

### /lockchat

```
/lockchat [on|off|toggle|status] [reason]
```

Locks or unlocks global player chat.

- `/lockchat on [reason]`: locks chat. A broadcast notifies all players; the optional reason is included.
- `/lockchat off`: unlocks chat with a broadcast.
- `/lockchat toggle`: flips the current state.
- `/lockchat status`: shows current lock state and reason without changing it.

**Config key:** `Commands.ChatControl`

---

### /chattoggle, /togglechat

```
/chattoggle [global|group|all|status] [on|off|toggle|status]
```

Enables or disables global or group player chat channels.

- `/chattoggle status` or no arguments: shows the current state of both channels.
- `/chattoggle global [on|off|toggle]`: controls the global chat channel.
- `/chattoggle group [on|off|toggle]`: controls group chat channels.
- `/chattoggle all [on|off|toggle]`: controls both simultaneously. Each channel is toggled independently (so `all toggle` does not desynchronize channels that started in different states).

The change is written to config immediately.

**Config key:** `Commands.ChatControl`

---

### /chatclear, /clearchat

```
/chatclear [lines]
```

Clears visible chat history for all online players by sending blank lines. Without an argument, uses the server's configured line count (`Commands.ClearChatLines`, default 80). If you pass a number larger than `ClearChatLines`, it is clamped to that value without an error. The configured maximum is 200. A message informs players that chat was cleared by staff.

**Config key:** `Commands.ChatControl`

---

## Moderation

### /warn

```
/warn <player> <reason>
```

Records a warning against a player with a reason and timestamp. The warning is stored in moderation history. The player is notified.

**Config key:** `Commands.Warn`

---

### /warnings

```
/warnings <player>
```

Lists all active warnings for a player, each with its ID, timestamp, actor, and reason.

**Config key:** `Commands.Warn`

---

### /delwarn

```
/delwarn <player> <id> [reason]
```

Removes a warning by its numeric ID as shown in `/warnings` output. An optional reason is logged.

**Config key:** `Commands.Warn`

---

### /mute

```
/mute <player> <duration> <reason>
```

Mutes a player. The duration format is a number followed by a unit: `10m` (minutes), `2h` (hours), `7d` (days). Use `perm`, `permanent`, or `forever` for a permanent mute. A reason is required.

While muted, the player cannot use global chat, private messages, or staffchat. The mute persists across reconnects.

**Config key:** `Commands.Mute`

---

### /unmute

```
/unmute <player> [reason]
```

Removes an active mute immediately. The optional reason is logged.

**Config key:** `Commands.Mute`

---

### /mutestatus

```
/mutestatus <player>
```

Shows whether a player is currently muted and, if so, when the mute expires (or `permanent`).

**Config key:** `Commands.Mute`

---

### /setjail

```
/setjail
```

Sets the jail location to your current position. Required before `/jail` can be used.

**Config key:** `Commands.Jail`

---

### /jail

```
/jail <player> [reason]
```

Teleports a player to the jail location and keeps them there. The player is notified. Jailed players are teleported back to the jail location if they move away.

**Config key:** `Commands.Jail`

---

### /unjail

```
/unjail <player> [reason]
```

Releases a jailed player and returns them to their pre-jail position or spawn.

**Config key:** `Commands.Jail`

---

### /jailstatus

```
/jailstatus <player>
```

Shows whether a player is currently jailed.

**Config key:** `Commands.Jail`

---

### /note

```
/note <player> add <text>
/note <player> list
/note <player> delete <id>
```

Manages private staff notes for a player. Notes are not visible to the player and are stored with the timestamp and the actor who added them.

**Config key:** `Commands.Notes`

---

### /notes

```
/notes <player>
```

Lists all staff notes for a player with IDs, timestamps, actors, and text.

**Config key:** `Commands.Notes`

---

### /report

```
/report <player> <reason>
```

Files a report against a player. Online staff who have the `Commands.ReportManage` privilege receive a notification.

**Config key:** `Commands.Report`

---

### /reports

```
/reports [list|info|claim|close] [id or status] [resolution]
```

Manages the report queue.

- `/reports` or `/reports list`: shows open reports.
- `/reports info <id>`: shows full details for a specific report.
- `/reports claim <id>`: claims a report, marking it as being handled.
- `/reports close <id> [resolution]`: closes a report with an optional resolution note.

**Config key:** `Commands.ReportManage`

---

## Player state

### /freeze

```
/freeze <player> [on|off|toggle]
```

Freezes or unfreezes an online player. Without a mode, toggles the current state. A frozen player cannot move. The player is notified when frozen or unfrozen.

Accepts Stratum target selectors in addition to plain player names (for example `@staff`).

**Config key:** `Commands.Freeze`

---

### /revive

```
/revive <player>
```

Revives a dead online player in place without sending them to spawn. The player is notified. Intended for one-life server event recovery.

Accepts Stratum target selectors.

**Config key:** `Commands.Revive`

---

### /vanish

```
/vanish [on|off|toggle|status]
/vanish hideothers [on|off|toggle]
```

Controls staff vanish.

- `/vanish` or `/vanish toggle`: toggles your own vanish state. Vanished players do not appear in the player list, on the map, or in `/near` results for non-staff.
- `/vanish on` / `/vanish off`: explicitly enables or disables vanish.
- `/vanish status`: shows your current vanish state and your `hideothers` preference.
- `/vanish hideothers [on|off|toggle]`: sets whether other vanished staff appear in your own player list and map. This is a per-viewer preference and does not affect your own vanish state.

**Config key:** `Commands.Vanish`

---

## Lives system

### /lives

```
/lives [list|leaderboard]
/lives check <player>
/lives give <player|group:<id>> [amount]
/lives take <player|group:<id>> [amount]
/lives set <player|group:<id>> <amount>
```

Manages the optional lives system.

- `/lives` or `/lives list`: lists all tracked players and their current lives.
- `/lives leaderboard`: shows a ranked leaderboard.
- `/lives check <player>`: shows a single player's current lives.
- `/lives give <player> [amount]`: adds lives (default 1).
- `/lives take <player> [amount]`: removes lives (default 1, cannot go below zero).
- `/lives set <player> <amount>`: sets lives to an exact value, including zero.

The `<player>` argument also accepts `group:<id>` to apply the operation to all members of a player group.

**Config key:** `Commands.Lives`

---

## Class management

### /classrequests

```
/classrequests
/classrequests list [pending|approved|denied|cancelled|all]
/classrequests info <id>
/classrequests approve <id> [note]
/classrequests deny <id> [reason]
```

Manages class change requests submitted by players via `/class change`.

- `/classrequests` or `/classrequests list`: lists pending requests, newest first, up to 20 at a time.
- `/classrequests list <status>`: filters by status. Valid values: `pending`, `approved`, `denied`, `cancelled`, `all`.
- `/classrequests info <id>`: shows one request in full, including who settled it and whether it has been applied.
- `/classrequests approve <id> [note]`: approves a pending request. If the player is online, the class changes at once; if offline, it applies on their next join. The optional note is shown to the player.
- `/classrequests deny <id> [reason]`: denies a pending request. The reason is shown to the player when they are online or on next join.

A request can only be settled once. Approving a request for a class the server no longer recognizes will fail; deny it instead.

**Config key:** `Commands.ClassChangeManage`

---

## Kit management

### /kitedit

```
/kitedit list
/kitedit create <name>
/kitedit additem <name>
/kitedit removeitem <name> <index>
/kitedit preview <name>
/kitedit delete <name>
/kitedit rename <name> <newName>
/kitedit setrole <name> <role>
/kitedit setcooldown <name> <seconds>
/kitedit setscope <name> all|hotbar
/kitedit onrespawn <name> on|off
/kitedit oneperlife <name> on|off
/kitedit give <name> <player>
```

Creates and manages kits. Each action:

- `list`: lists all kits with item counts and assignment scopes.
- `create <name>`: snapshots your entire inventory (or only your hotbar, if the kit's scope is `hotbar`) into a new or existing kit. If the kit already exists, the item list is replaced.
- `additem <name>`: adds the item in your active hotbar slot to the kit's item list.
- `removeitem <name> <index>`: removes one item by its 1-based index as shown in `preview`.
- `preview <name>`: shows the kit's items, assignment, cooldown, scope, and flags.
- `delete <name>`: deletes the kit permanently.
- `rename <name> <newName>`: renames the kit. Fails if the new name is already taken.
- `setrole <name> <role>`: toggles the named role in the kit's assignment list. A kit with no assigned roles is available to all players with kit access. Calling this on a role that is already assigned removes it.
- `setcooldown <name> <seconds>`: sets the per-player cooldown in seconds. Use `0` to disable the cooldown.
- `setscope <name> all|hotbar`: sets what `create` captures: `all` includes the full inventory; `hotbar` captures only the hotbar and offhand. Re-run `create` after changing scope to apply the new capture to the item list.
- `onrespawn <name> on|off`: when `on`, the kit is given automatically to assigned players on each respawn.
- `oneperlife <name> on|off`: when `on`, each player can redeem the kit only once per life (resets on respawn).
- `give <name> <player>`: gives the kit to an online player immediately, bypassing cooldown and assignment checks.

**Config key:** `Commands.KitEdit`

---

## World and server controls

### /mobs

```
/mobs [status]
/mobs set <hostile|neutral|passive|all> <on|off>
/mobs scale <0..1>
/mobs wipe <hostile|neutral|passive|all> confirm
```

Controls natural mob spawning.

- `/mobs` or `/mobs status`: shows current spawning state for each category and the natural spawn multiplier.
- `/mobs set <category> on|off`: enables or disables spawning for the named category. Using `all` sets all three categories at once.
- `/mobs scale <0..1>`: sets a multiplier applied to natural spawn rates (1.0 = normal, 0 = no spawns without disabling the toggle).
- `/mobs wipe <category> confirm`: removes all currently loaded creatures of the given category. Requires the word `confirm` as the last argument as a safeguard.

Requires `controlserver` privilege.

**Config key:** `Commands.MobSpawning`

---

### /pvp

```
/pvp [on|off|status]
```

Shows or toggles global PvP. The change is broadcast to all players.

- `/pvp` or `/pvp status`: shows whether PvP is currently on or off.
- `/pvp on` / `/pvp off`: enables or disables PvP server-wide.

**Config key:** `Commands.Pvp`

---

### /friendlyfire

```
/friendlyfire [on|off|toggle|status]
```

Toggles whether players in the same player group can damage each other. Does not affect PvP between players in different groups.

- `/friendlyfire` or `/friendlyfire status`: shows current state.
- `/friendlyfire on`: group members can damage each other (standard behavior).
- `/friendlyfire off`: group members cannot damage each other.
- `/friendlyfire toggle`: flips current state.

**Config key:** `Commands.FriendlyFire`

---

### /clearitems

```
/clearitems [now|cancel]
```

Clears all dropped items on the ground.

- `/clearitems`: starts a countdown warning broadcast to all players, then clears items.
- `/clearitems now`: clears immediately without a countdown.
- `/clearitems cancel`: cancels a pending countdown.

**Config key:** `Commands.ClearItems`

---

### /restart

```
/restart <1-60>
/restart cancel
```

Schedules a server restart with countdown warnings broadcast to players at regular intervals. The delay must be between 1 and 60 minutes. Use `cancel` to abort a pending restart.

**Config key:** `Commands.Restart`

---

### /tps

```
/tps
```

Shows the current server tick rate (TPS) and milliseconds per tick (MSPT) averaged over the last two seconds.

Requires `controlserver` privilege. Not configurable beyond that.

---

### /roles

```
/roles list
/roles info <role>
/roles grant <role> <privilege>
/roles revoke <role> <privilege>
/roles applyall <role> [confirm]
```

Edits server roles at runtime without restarting.

- `list`: lists all configured roles.
- `info <role>`: shows a role's privileges.
- `grant <role> <privilege>`: adds a privilege to the role.
- `revoke <role> <privilege>`: removes a privilege from the role.
- `applyall <role> confirm`: assigns the role to all non-staff players. Without `confirm`, shows a preview of how many players would be affected.

Requires `controlserver` privilege.

**Config key:** `Commands.RoleEditing`

---

## Group administration

### /group admin

```
/group admin info <group>
/group admin add <group> <player> [level]
/group admin remove <group> <player>
/group admin lock <group> <player> [duration]
/group admin unlock <group> <player>
/group admin freeze <group> [on|off]
/group admin kind <group> [kind]
/group admin kinds
/group admin tag <group> [tag]
/group admin relation <group> <otherGroup> [ally|enemy|neutral]
```

Administers player groups with staff authority. Requires `Groups.Enabled = true` in config.

- `info <group>`: shows group details: kind, member count, roster freeze state, tag, relations, and locked members.
- `add <group> <player> [level]`: adds a known player to the group at the given membership level (1 = Member, 2 = Op, 3 = Owner; default 1). If the group's kind is exclusive and the player is already in another group of the same kind, the old group membership is removed first.
- `remove <group> <player>`: removes a player from the group, clearing any lock on them in that group.
- `lock <group> <player> <duration>`: locks a player into the group so they cannot leave voluntarily. Duration format: `30s`, `90m`, `4h`, `3d`, `2w`, or omit/`perm`/`permanent`/`forever` for permanent. The group's kind must have `Lockable = true`.
- `unlock <group> <player>`: removes a lock, allowing the player to leave voluntarily again.
- `freeze <group> [on|off]`: freezes or unfreezes the group roster. A frozen roster prevents players from joining or leaving the group through normal commands. Without an argument, toggles the current state.
- `kind <group> [kind]`: sets or shows the group's kind. Without a kind argument, shows the current kind. Use `none` or `unclassified` to clear the kind. Use `kinds` to list available kinds.
- `kinds`: lists all configured group kinds with their properties (exclusive, max members, lockable, same-side, player-creatable).
- `tag <group> [tag]`: sets or shows the group's display tag. Without an argument, shows the current tag. Use `none` to clear it. The tag length is limited by `Groups.MaxTagLength`.
- `relation <group> <otherGroup> [ally|enemy|neutral]`: sets or shows the relation between two groups. Without a relation argument, shows the current relation. Requires `Groups.RelationsEnabled = true`.

Requires the `manageotherplayergroups` privilege.

**Config key:** `Commands.GroupAdmin`

---

## Related References

- [Player Commands](https://github.com/StratumServer/Stratum/wiki/Commands-Player)
- [Commands and Identity](https://github.com/StratumServer/Stratum/wiki/Commands-and-Identity)
- [Server Config](https://github.com/StratumServer/Stratum/wiki/Server-Config)
