# BrazilianEngines — Installation Guide

Version 1.6.0. BrazilianEngines runs in two modes; pick the one that
matches your installation. **ModuleManager is the only hard dependency**
in both modes — it applies the patches that switch the mod between them.

## Mode 1 — Balanced stock (Kerbol)

For a stock Kerbol-system game, without Realism Overhaul.

**Required:**
- Kerbal Space Program (1.12.x; `.version` declares 1.12, minimum 1.8)
- ModuleManager

**How it works:** without Realism Overhaul, `Patches/StockBalance.cfg`
rebalances thrust, propellant, dry mass, Isp, costs and career placement
for the Kerbol system and adds stock plumes/sounds. The real-scale values
used by RO/RP-1 are not touched. The Arion family stays hidden in this
mode because its models come from ROEngines.

**Not tested / not promised:** without ModuleManager there is no
rebalance patch, so a pure-stock install without it loads the parts at
real-scale values, oversized and without plume/sound. Install
ModuleManager for the balanced stock mode. The stock balance is a first
pass and may still be tuned after playtesting.

## Mode 2 — Realistic (RO/RP-1, recommended)

The mode the mod was designed for: real scale, real propellants, RP-1
career integration.

**Required:**
- Kerbal Space Program (1.12.x)
- ModuleManager
- Realism Overhaul
- Real Solar System
- ROEngines (provides the Arion family models)

**Recommended:**
- RP-1 (tech tree, entry costs, avionics mass limits)
- RealFuels and TestFlight (engine configs and reliability)
- Waterfall + RealPlume (ROWaterfall plumes)
- RSMP (optional; on the 19 solid motors it covers, its plume replaces
  the RO plume — liquids, RCS and tiny roll motors keep theirs)

With Realism Overhaul installed, the stock-balance patch stays inert and
the parts run at real scale with the RP-1 tech tree, TestFlight data and
ROWaterfall plumes.

## Installation steps

1. Download `BrazilianEngines-1.6.0.zip` from the
   [releases page](https://github.com/Cross-Space/BrazilianEngines/releases)
   (or install via CKAN once the NetKAN entry is live).
2. Extract it into your KSP folder. The zip contains
   `GameData/BrazilianEngines/`, so the result is
   `KSP/GameData/BrazilianEngines/`.
3. Make sure ModuleManager is installed, plus the realistic-mode mods
   above if you chose Mode 2.
4. Launch KSP and check the parts appear in the VAB/SPH (search `BRA-`
   or the engine name, e.g. `S30`, `N90`, `S50`).

## Directory verification

```
KSP/
└── GameData/
    ├── BrazilianEngines/
    │   ├── .version
    │   ├── Localization/
    │   ├── Parts/
    │   ├── Patches/
    │   ├── Flags/
    │   └── ...
    ├── ModuleManager.dll (or ModuleManager folder)
    └── ... (RealismOverhaul/, ROEngines/, RealSolarSystem/ in Mode 2)
```

## Localization

Part titles and descriptions are localized in 9 languages (pt-BR, en-us,
es-es, fr-fr, de-de, it-it, ru, zh-cn and ja) and follow your KSP
language setting.

## Troubleshooting

**Parts not appearing**
- Check the folder is exactly `GameData/BrazilianEngines/` (not nested
  twice) and ModuleManager is installed.
- In an RP-1 career, parts appear only after their tech node is
  researched and the entry cost is paid; check the sandbox first to
  separate package problems from career progression.
- After updating the mod in place, deleting `PartDatabase.cfg` and the
  ModuleManager cache in `GameData/` forces a clean rebuild.

**No plume/sound in stock mode**
- The balanced stock mode needs ModuleManager; without it the parts load
  at real-scale values with no plume/sound (see Mode 1).

**Arion engines missing**
- The Arion family uses ROEngines models and is hidden without ROEngines,
  by design, in both modes.

**Logs**
- `KSP/KSP.log` — search for `BrazilianEngines` errors and include the
  relevant lines when reporting an issue.

## Uninstallation

Delete `GameData/BrazilianEngines/`. Crafts/saves using BrazilianEngines
parts will lose those parts, as with any part mod.

## Support

- Issues: [GitHub Issues](https://github.com/Cross-Space/BrazilianEngines/issues)
  (include KSP version, game mode, mod list and log excerpts)
- Contributing: see [CONTRIBUTING.md](CONTRIBUTING.md)

## License

MIT — see [LICENSE](LICENSE).
