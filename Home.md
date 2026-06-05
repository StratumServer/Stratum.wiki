# Stratum Wiki

Start with the config pages, then use the feature deep dives for patch-level behavior.

## Pages

- [Server Config](https://github.com/trevorftp/Stratum/wiki/Server-Config)
- [Feature Index](https://github.com/trevorftp/Stratum/wiki/Feature-Index)
- [Performance](https://github.com/trevorftp/Stratum/wiki/Performance)
- [Hardening](https://github.com/trevorftp/Stratum/wiki/Hardening)
- [Commands and Identity](https://github.com/trevorftp/Stratum/wiki/Commands-and-Identity)
- [Detection and Compatibility](https://github.com/trevorftp/Stratum/wiki/Detection-and-Compatibility)
- [Why Not Harmony](https://github.com/trevorftp/Stratum/wiki/Why-Not-Harmony)

## Source of Truth

- Config models in `sources/VintagestoryLib/Vintagestory.Server/StratumConfig.cs`
- Runtime behavior in `sources/VintagestoryLib/Vintagestory.Server/`
- Patched behavior in `patches/`

Each page should map behavior to one or more of:

- `StratumConfig` settings
- runtime classes in `sources/VintagestoryLib/Vintagestory.Server/`
- patch files in `patches/`

## Reading Order

1. [Server Config](https://github.com/trevorftp/Stratum/wiki/Server-Config)
2. [Feature Index](https://github.com/trevorftp/Stratum/wiki/Feature-Index)
3. [Performance](https://github.com/trevorftp/Stratum/wiki/Performance)
4. [Hardening](https://github.com/trevorftp/Stratum/wiki/Hardening)
5. [Commands and Identity](https://github.com/trevorftp/Stratum/wiki/Commands-and-Identity)
6. [Detection and Compatibility](https://github.com/trevorftp/Stratum/wiki/Detection-and-Compatibility)

## Writing Rule

If a statement cannot be tied to config/runtime/patch code, treat it as a hypothesis and do not write it as fact.
