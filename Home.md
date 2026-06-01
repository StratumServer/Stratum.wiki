# Stratum Wiki

Welcome! This wiki is code-backed documentation for Stratum.

## Pages

- [Server Config](https://github.com/trevorftp/Stratum/wiki/Server-Config)
- [Feature Index](https://github.com/trevorftp/Stratum/wiki/Feature-Index)
- [Performance](https://github.com/trevorftp/Stratum/wiki/Performance)
- [Hardening](https://github.com/trevorftp/Stratum/wiki/Hardening)
- [Commands and Identity](https://github.com/trevorftp/Stratum/wiki/Commands-and-Identity)
- [Detection and Compatibility](https://github.com/trevorftp/Stratum/wiki/Detection-and-Compatibility)
- [Why Stratum Is a Fork](https://github.com/trevorftp/Stratum/wiki/Why-Stratum-Is-a-Fork)

## Source of Truth

- Config models in `sources/VintagestoryLib/Vintagestory/Server/StratumConfig.cs`
- Runtime behavior in `sources/VintagestoryLib/Vintagestory/Server/`
- Patched behavior in `patches/`

## Writing Rule

If a statement cannot be tied to config/runtime/patch code, treat it as a hypothesis and do not write it as fact.

Each page should map behavior to one or more of:

- `StratumConfig` settings
- runtime classes in `sources/VintagestoryLib/Vintagestory/Server/`
- patch files in `patches/`
