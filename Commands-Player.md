# Player Commands

This page covers the commands players use on a Stratum server: teleportation, homes, private messages, player information, class changes, and kits. All of these are configurable; a server admin can disable any command or restrict it to specific roles by editing `stratum-commands.json`.

## How access works

Stratum uses a privilege-based access model inherited from Vintage Story. Each command also has a configurable `Privilege` field in `stratum-commands.json`. If that field is empty, any player with the base privilege for that command (usually `chat`) can use it. If it names a privilege, only players whose role grants that privilege can use it.

To check which commands are enabled and what privileges they require on a running server, an admin can run `/stratum access`.

## Teleportation

### /spawn

Teleports you to the server spawn point. Configurable under `Commands.Spawn`.

### /wilderness

Teleports you to a random unclaimed location near spawn. The server configures the radius and warmup delay. Configurable under `Commands.Wilderness`.

### /tpa, /tpaccept, /tpdeny, /tpdecline, /tpacancel

Teleport-request flow between players. `/tpa <player>` sends a request. The target can accept with `/tpaccept` or decline with `/tpdeny` (also `/tpdecline`). The sender can cancel a pending request with `/tpacancel`.

All five commands share the `Commands.TeleportRequests.Request` config block.

### /tpahere

Requests that another player teleport to you. The target receives a prompt and can accept or decline. Configurable under `Commands.TeleportRequests.Here` and `Commands.TeleportRequests.AllowTpaHere`.

### /back

Teleports you to your last Stratum teleport destination or your last death location. Configurable under `Commands.Back`.

## Homes

### /home [name]

Teleports you to a saved home. Without a name, goes to your default home. Configurable under `Commands.Homes.Home`.

### /homes

Lists your saved homes.

### /sethome [name]

Saves your current position as a home. Without a name, sets or overwrites your default home. The server controls how many homes each role can hold via `Commands.Homes.DefaultMaxHomes` and `Commands.Homes.MaxHomesByRole`. Configurable under `Commands.Homes.SetHome`.

### /delhome <name>

Deletes a saved home. Configurable under `Commands.Homes.DeleteHome`.

## Private messages

### /msg <player> <message>, /tell <player> <message>, /w <player> <message>

Sends a private message to an online player. All three aliases are equivalent.

### /reply <message>, /r <message>

Replies to the last private message you received. Configurable together with `/msg` under `Commands.Message`.

## Player information

### /near

Lists players near you. Configurable under `Commands.Near`.

### /seen <player>

Shows when a player was last online. Works for offline players. Configurable under `Commands.Seen`.

### /uptime

Shows how long the server has been running since the last restart. Available to all players with the `chat` privilege.

## Server information

These commands are available when the server has configured them with text content under `Commands.InfoCommands`:

- `/rules` shows the server rules
- `/discord` shows the server Discord link
- `/website` shows the server website
- `/motd` shows the message of the day

## Class changes

### /class [info|list|change|cancel] [class]

Shows your current class (`/class info`), lists available classes (`/class list`), requests a class change (`/class change <class>`), or cancels a pending change request (`/class cancel`). The exact behavior depends on the server's config for `Commands.ClassChange`. If the command requires staff approval, your request goes into the staff queue (`/classrequests`). Configurable under `Commands.ClassChange`.

## Kits

### /kit [name]

Lists the kits you have been assigned, or redeems a named kit. Kits are created and managed by staff with `/kitedit`. Configurable under `Commands.Kits`.

## PvE combat

### /pvecombat

Toggles cooperative PvE combat mode server-wide (lowers creature hit invulnerability so multiple players can damage the same target). Configurable under `Commands.CoopCombat`.

## Related References

- [Staff Commands](https://github.com/StratumServer/Stratum/wiki/Commands-Staff)
- [Commands and Identity](https://github.com/StratumServer/Stratum/wiki/Commands-and-Identity)
- [Server Config](https://github.com/StratumServer/Stratum/wiki/Server-Config)
