# Stratum Wiki

Start here if you are setting up a server for the first time, then use the command references and feature deep dives.

## Pages

- [Getting Started](https://github.com/StratumServer/Stratum/wiki/Getting-Started)
- [Player Commands](https://github.com/StratumServer/Stratum/wiki/Commands-Player)
- [Staff Commands](https://github.com/StratumServer/Stratum/wiki/Commands-Staff)
- [Server Config](https://github.com/StratumServer/Stratum/wiki/Server-Config)
- [Feature Index](https://github.com/StratumServer/Stratum/wiki/Feature-Index)
- [Performance](https://github.com/StratumServer/Stratum/wiki/Performance)
- [Hardening](https://github.com/StratumServer/Stratum/wiki/Hardening)
- [Commands and Identity](https://github.com/StratumServer/Stratum/wiki/Commands-and-Identity)
- [Detection and Compatibility](https://github.com/StratumServer/Stratum/wiki/Detection-and-Compatibility)
- [Why Stratum Is a Fork](https://github.com/StratumServer/Stratum/wiki/Why-Stratum-Is-a-Fork)
- [Roles and Privileges](https://github.com/StratumServer/Stratum/wiki/Roles-and-Privileges)

## Source of Truth

- Config models in `sources/VintagestoryLib/Vintagestory.Server/StratumConfig.cs`
- Runtime behavior in `sources/VintagestoryLib/Vintagestory.Server/`
- Patched behavior in `patches/`

Each page should map behavior to one or more of:

- `StratumConfig` settings
- runtime classes in `sources/VintagestoryLib/Vintagestory.Server/`
- patch files in `patches/`

## Reading Order

1. [Getting Started](https://github.com/StratumServer/Stratum/wiki/Getting-Started) (new server operators)
2. [Player Commands](https://github.com/StratumServer/Stratum/wiki/Commands-Player) (players and server operators)
3. [Staff Commands](https://github.com/StratumServer/Stratum/wiki/Commands-Staff) (moderation and server controls)
4. [Server Config](https://github.com/StratumServer/Stratum/wiki/Server-Config) (initial setup)
5. [Feature Index](https://github.com/StratumServer/Stratum/wiki/Feature-Index)
6. [Performance](https://github.com/StratumServer/Stratum/wiki/Performance)
7. [Hardening](https://github.com/StratumServer/Stratum/wiki/Hardening)
8. [Commands and Identity](https://github.com/StratumServer/Stratum/wiki/Commands-and-Identity)
9. [Detection and Compatibility](https://github.com/StratumServer/Stratum/wiki/Detection-and-Compatibility)

## Writing Rule

If a statement cannot be tied to config/runtime/patch code, treat it as a hypothesis and do not write it as fact.

## Page Naming Rule

Wiki page titles become filenames in the wiki git repo, so keep them clonable on Windows:

- Do not use `<`, `>`, `:`, `"`, `/`, `\`, `|`, `?`, or `*`.
- Do not end a title with a space or a dot.
- Do not use reserved Windows device names (`CON`, `PRN`, `AUX`, `NUL`, `COM1`-`COM9`, `LPT1`-`LPT9`).

A title containing any of these makes `git clone` of this wiki fail with `error: invalid path` on Windows.
