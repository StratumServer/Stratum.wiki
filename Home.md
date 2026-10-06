# Stratum Wiki

Start with the config pages, then use the feature deep dives for patch-level behavior. For commands, start with the player or staff command reference.

## Pages

- [Player Commands](https://github.com/StratumServer/Stratum/wiki/Commands-Player)
- [Staff Commands](https://github.com/StratumServer/Stratum/wiki/Commands-Staff)
- [Server Config](https://github.com/StratumServer/Stratum/wiki/Server-Config)
- [Feature Index](https://github.com/StratumServer/Stratum/wiki/Feature-Index)
- [Performance](https://github.com/StratumServer/Stratum/wiki/Performance)
- [Hardening](https://github.com/StratumServer/Stratum/wiki/Hardening)
- [Commands and Identity](https://github.com/StratumServer/Stratum/wiki/Commands-and-Identity)
- [Detection and Compatibility](https://github.com/StratumServer/Stratum/wiki/Detection-and-Compatibility)
- [Why Stratum Is a Fork](https://github.com/StratumServer/Stratum/wiki/Why-Stratum-Is-a-Fork)

## Source of Truth

- Config models in `sources/VintagestoryLib/Vintagestory.Server/StratumConfig.cs`
- Runtime behavior in `sources/VintagestoryLib/Vintagestory.Server/`
- Patched behavior in `patches/`

Each page should map behavior to one or more of:

- `StratumConfig` settings
- runtime classes in `sources/VintagestoryLib/Vintagestory.Server/`
- patch files in `patches/`

## Reading Order

1. [Player Commands](https://github.com/StratumServer/Stratum/wiki/Commands-Player) (players and server operators)
2. [Staff Commands](https://github.com/StratumServer/Stratum/wiki/Commands-Staff) (moderation and server controls)
3. [Server Config](https://github.com/StratumServer/Stratum/wiki/Server-Config) (initial setup)
4. [Feature Index](https://github.com/StratumServer/Stratum/wiki/Feature-Index)
5. [Performance](https://github.com/StratumServer/Stratum/wiki/Performance)
6. [Hardening](https://github.com/StratumServer/Stratum/wiki/Hardening)
7. [Commands and Identity](https://github.com/StratumServer/Stratum/wiki/Commands-and-Identity)
8. [Detection and Compatibility](https://github.com/StratumServer/Stratum/wiki/Detection-and-Compatibility)

## Writing Rule

If a statement cannot be tied to config/runtime/patch code, treat it as a hypothesis and do not write it as fact.

## Page Naming Rule

Wiki page titles become filenames in the wiki git repo, so keep them clonable on Windows:

- Do not use `<`, `>`, `:`, `"`, `/`, `\`, `|`, `?`, or `*`.
- Do not end a title with a space or a dot.
- Do not use reserved Windows device names (`CON`, `PRN`, `AUX`, `NUL`, `COM1`-`COM9`, `LPT1`-`LPT9`).

A title containing any of these makes `git clone` of this wiki fail with `error: invalid path` on Windows.
