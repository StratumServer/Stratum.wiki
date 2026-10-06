# Staff Commands

This page covers the commands available to staff and administrators on a Stratum server. All of these require a configured privilege; none are available to players by default unless a server operator explicitly grants access.

Each command has a config block in `stratum-commands.json`. The `Privilege` field controls which role can use it. If a command is disabled (`"Enabled": false`), it is not registered and typing it returns the default "unknown command" error.

Admins can run `/stratum access` to see which commands are enabled and what privilege each requires.

## Moderation

### /warn <player> <reason>

Records a warning against a player and stores it in moderation history. Configurable under `Commands.Warn`.

### /warnings <player>

Lists active warnings for a player.

### /delwarn <player> <id> [reason]

Removes an active warning by its numeric ID (shown in `/warnings` output).

### /mute <player> <duration> <reason>

Mutes a player for a duration or permanently. Duration examples: `10m`, `2h`, `7d`. Use `perm`, `permanent`, or `forever` for a permanent mute. Configurable under `Commands.Mute`.

### /unmute <player> [reason]

Removes an active mute.

### /mutestatus <player>

Shows whether a player is currently muted.

### /jail <player> [reason]

Teleports a player to the jail location. Set the jail location first with `/setjail`. Configurable under `Commands.Jail`.

### /unjail <player> [reason]

Releases a jailed player to their previous location or spawn.

### /jailstatus <player>

Shows whether a player is jailed.

### /setjail

Sets the jail location to your current position.

### /note <player> <add|list|delete> [text or id]

Adds, lists, or deletes a private staff note for a player. Notes are not visible to the player. Configurable under `Commands.Notes`.

### /notes <player>

Lists all staff notes for a player.

## Reports

### /report <player> <reason>

Files a report against a player and notifies online staff. Configurable under `Commands.Report`.

### /reports [list|info|claim|close] [id] [resolution]

Manages the report queue. Staff with the `Commands.ReportManage` privilege can list, claim, and close reports.

## Player state

### /freeze <player> [on|off|toggle]

Freezes or unfreezes an online player. Configurable under `Commands.Freeze`.

### /revive <player>

Revives a dead online player in place without sending them to spawn. Intended for one-life event recovery. Configurable under `Commands.Revive`.

### /whois <player>

Shows staff investigation details for a player: connection info, prior names, and other metadata. Configurable under `Commands.Whois`.

### /seen <player>

Shows when a player was last online. Also available to regular players if the server grants it. Configurable under `Commands.Seen`.

## Lives system

### /lives [list|leaderboard|check|give|take|set] [player or group:<id>] [amount]

Manages the optional lives system. `/lives leaderboard` shows a public ranking. Other subcommands require staff access. Configurable under `Commands.Lives`.

## Class change management

### /classrequests [list|info|approve|deny] [id] [note]

Manages class change requests submitted by players via `/class change`. Configurable under `Commands.ClassChangeManage`.

## Kit management

### /kitedit [create|edit|delete|list|assign|unassign] ...

Creates and manages kits. Use `/kitedit` without arguments to see the subcommand list. Configurable under `Commands.KitEdit`.

## Chat controls

### /staffchat <message>

Sends a message visible only to online staff. Configurable under `Commands.StaffChat`.

### /staffbroadcast <message> (/sbc)

Broadcasts a highlighted message to all players, marked as a staff announcement. Configurable under `Commands.StaffBroadcast`.

### /slowmode [seconds|off]

Sets or clears global chat slowmode. Configurable under `Commands.ChatControl`.

### /lockchat [on|off]

Locks or unlocks player chat entirely.

### /chattoggle [group]

Enables or disables global or group chat.

### /chatclear (/clearchat)

Clears visible chat history for all online players.

## World and server controls

### /setspawn

Sets the server spawn point to your current position. Configurable under `Commands.SetSpawn`.

### /mobs [status|set|scale|wipe] [category] [confirm]

Controls natural mob spawning and can wipe all loaded creatures. Requires `controlserver` privilege. Configurable under `Commands.MobSpawning`.

### /pvp [on|off|toggle]

Shows or toggles global PvP. Configurable under `Commands.Pvp`.

### /friendlyfire [on|off|toggle|status]

Toggles whether players in the same player group can damage each other. Does not affect PvP between players in different groups. Configurable under `Commands.FriendlyFire`.

### /clearitems [now|cancel]

Clears all dropped items on the ground. Without `now`, starts a countdown warning visible to players. Configurable under `Commands.ClearItems`.

### /restart <minutes|cancel>

Schedules a server restart with countdown warnings broadcast to players. Use `cancel` to abort a pending restart. Configurable under `Commands.Restart`.

### /tps

Shows current server tick rate and milliseconds per tick. Requires `controlserver` privilege.

### /roles [list|info|grant|revoke|applyall] ...

Edits server roles at runtime without restarting. Requires `controlserver` privilege. Configurable under `Commands.RoleEditing`.

## Group administration

### /group admin ...

Administers player groups: manage kinds, locks, roster freezes, relations, and tags. Requires the `manageotherplayergroups` privilege. Configurable under `Commands.GroupAdmin`.

## Vanish

### /vanish [hideothers]

Toggles staff vanish. Vanished staff are hidden from player lists and map pins. `/vanish hideothers` hides other vanished staff from your own view. Configurable under `Commands.Vanish`.

## Related References

- [Player Commands](https://github.com/StratumServer/Stratum/wiki/Commands-Player)
- [Commands and Identity](https://github.com/StratumServer/Stratum/wiki/Commands-and-Identity)
- [Server Config](https://github.com/StratumServer/Stratum/wiki/Server-Config)
