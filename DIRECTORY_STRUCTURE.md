# BrazilianEngines — Directory Structure

This document describes the repository as it actually is in v1.6.0.
The staging tree and the release zip are the canonical package; there is
no nested `BrazilianEngines/GameData/` folder and no separate
`Models/`, `FX/` or `Resources/` tree.

## Repository root

```
.
├── BrazilianEngines.netkan   # CKAN metadata (submitted to NetKAN, not installed)
├── CHANGELOG.md
├── CONTRIBUTING.md
├── DIRECTORY_STRUCTURE.md    # this file
├── INSTALLATION.md
├── LICENSE                   # MIT
├── PLANNED_CONTENT.txt       # contributor planning note (not in the game package)
├── README.md
└── GameData/
    └── BrazilianEngines/     # the installed mod folder
```

Only `GameData/BrazilianEngines/` goes into a player's KSP installation.
The release zip (`BrazilianEngines-1.6.0.zip`) contains exactly that
`GameData/BrazilianEngines/` tree.

## Installed mod folder

```
GameData/BrazilianEngines/
├── .version                         # KSP-AVC / CKAN version file (1.6.0)
├── LICENSE
├── README.md                        # in-package readme
├── SOURCES.md                       # motor data sources and method
├── CommNet_Sites.cfg                # RSS CommNet sites (Kopernicus-gated)
├── Sites.cfg                        # RSS launch sites (Kopernicus-gated)
├── Waterfall_Liquid_Classic.cfg     # ROWaterfall plumes, liquid engines
├── Waterfall_SRB_Local.cfg          # ROWaterfall plumes, solid motors
├── Compatibility/
│   └── RSMP/
│       └── RSMP_Compatibility.cfg   # optional RSMP plume compatibility
├── Flags/                           # 47 flags + FLAGS_CREDITS.txt
├── Localization/
│   └── 9 languages (pt-BR, en-us, es-es, fr-fr, de-de, it-it, ru, zh-cn, ja)
├── Parts/
│   ├── @thumbs/                     # editor thumbnails
│   ├── Adapter/                     # ML-BR adapters/skirt, VLM interstage
│   ├── Avionics/                    # ML-BR avionics rings
│   ├── Engines/
│   │   ├── Liquid/                  # L5, L15, L75, Arion family
│   │   └── Solid/                   # S-series, Nauru N04/N09/N90, S50 SL/Vac
│   ├── Fairing/                     # ML-BR and VLM-1 fairings and bases
│   └── Payloads/                    # SARA capsule
└── Patches/
    ├── ENTRYCOST.cfg                # RP-1 entry costs (:NEEDS[xxxRP0])
    ├── EnginesGimbal.cfg            # gimbal range/response
    ├── RealFuels.cfg                # RealFuels configs (:NEEDS[RealFuels])
    ├── StockBalance.cfg             # balanced stock mode (:NEEDS[!RealismOverhaul])
    ├── StockHygiene.cfg             # stock/RP-1 gating (avionics limits, hidden parts)
    ├── TESTFLIGHT.cfg               # TestFlight reliability data
    └── TechTreeUnified.cfg          # RP-1 tech tree (:NEEDS[xxxRP0])
```

## Conventions in the current tree

- Each part keeps its `.cfg`, `.mu` model and `.png` texture(s) together
  in the same `Parts/<type>/` folder. There is no separate assets tree.
- Part `name` values all use the `BRA-` prefix and are a public contract:
  crafts and saves store the name, so names do not change in patch
  releases. Some older cfg/model/texture file names predate the prefix
  (for example `S30.cfg`, `MLBR_coifa.mu`); file names are cosmetic and
  are only standardized when a part is reworked anyway.
- Patches are grouped by responsibility and gated with ModuleManager
  `:NEEDS[...]` so each game mode only gets its own layer: RP-1/RealFuels
  patches stay inert without those mods, and `StockBalance.cfg` stays
  inert when Realism Overhaul is installed.
- Localization strings live in `Localization/en-us.cfg` and
  `Localization/pt-br.cfg`; part titles/descriptions reference them by
  key, and both languages define the same key set.
- `PLANNED_CONTENT.txt` is a repository-level planning note. It is
  deliberately outside `GameData/` so it does not ship to players.

## Adding a part

1. Put the part `.cfg`, `.mu` and texture(s) in the matching
   `Parts/<type>/` folder (engines under `Parts/Engines/Solid/` or
   `Parts/Engines/Liquid/`).
2. Add title/description keys to both localization files.
3. Add RP-1 coverage (tech tree, entry cost, TestFlight where
   applicable) in `Patches/`, gated like the neighboring entries.
4. Add the plume assignment (`Waterfall_SRB_Local.cfg` or
   `Waterfall_Liquid_Classic.cfg`) and, if the part needs different
   stock numbers, a `StockBalance.cfg` entry.
5. Generate the editor thumbnail in `Parts/@thumbs/`.
6. Update `CHANGELOG.md` and this file if the tree changes.
