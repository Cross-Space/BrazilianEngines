# Changelog

All notable changes to BrazilianEngines will be documented in this file.

## v1.5.0

### Features
- VLS-1 control bay (avionics) and equipment bay (cold-gas storage)
  with four external nodes each: solid roll motors on the control bay
  and cold-gas RCS blocks on the equipment bay, filling all four
  nodes with 4x stack symmetry. Stock mode stores MonoPropellant;
  RealFuels/RO stores pressurized nitrogen. The RCS plume works in
  every mode (stock particle, BetterRCS in stock, its own Waterfall
  jet in RO)
- CubeSat 1U/2U/4U payload buses with body-fixed solar panels,
  command, battery, transmitter and generic science, scaled for
  RO/RP-1 and ROKerbalism; no built-in decoupler
- SCD data-collection satellite (SCD-2 standard, SCD-1 and SCD-2A
  texture variants): octagonal body, fixed solar panels, UHF/S-band
  transmitter and data-collection science, no propulsion
- Stabilizing fins for the ML-BR and the VS-50/VLM first stage
- S43TM movable-nozzle variant of the S43; new S40, S40TM and S43
  models. The S43 itself now has a fixed nozzle (use the S43TM for
  thrust-vector control); S43B/S43C keep their earlier models
- Nine localizations, complete in every language: pt-BR, en-us,
  es-es, fr-fr, de-de, it-it, ru, zh-cn and ja, including editor
  search tags in each language

### Fixes and improvements
- Engine Isp audited against published data and class benchmarks:
  corrected vacuum/sea-level pairs across the solid and liquid
  families (e.g. S30 263 s, S50 Vac 279 s, L15 240 s vacuum) with
  coherent vacuum-to-sea-level deltas. This changes delta-v of
  ongoing careers compared to 1.4.x
- Separation colliders: the VLS-1 bays and decoupler are hollow
  rings with segmented convex colliders and an open bore, recessed
  from the node planes, so motor nozzles and decoupler latches no
  longer collide on separation; VLS decoupler ejection force doubled
- Stack-node symmetry: bays declare stackSymmetry so RCS and roll
  motors fill all four external nodes; VLS fairing shell nodes are
  named shell1/shell2 so 2x symmetry fills the second shell
- Payload adapters accept surface attachment anywhere on the top
  face; CubeSat and fin surface attachment places the body outside
  the parent part
- Compatibility: Kerbalism/ROKerbalism timed science, hibernation
  and SAS levels; RSMP plume option for 19 solid engines;
  BetterRCS/Waterfall RCS plume coverage; RealFuels, TestFlight,
  TechTree and EntryCost coverage for every visible engine;
  RP-1 express anti-pruning for every part
- Flag images normalized to the KSP 256x160 flag format with
  transparent padding (no stretching); part descriptions and editor
  search tags corrected in all nine languages

### Upgrading from 1.4.2
Back up your save first. No part was removed or renamed, so saves
load, but review craft that use these parts:
- S40/S40TM/S43 have new models and node positions (S43 nodes moved
  from -5.35/+1.25 to -3.4/+3.4; S40 lower node to -2.6): existing
  stacks may show gaps or overlaps and should be reattached
- S43 lost its gimbal (fixed nozzle now); use the S43TM for
  thrust-vector control
- S40TM historical texture variants were removed pending repainting
  on the new model UV; craft using them fall back to the standard
  texture
- The VLS decoupler now decouples at the top node only; craft that
  used its former bottom separation lose that function
- VLS fairing shell nodes were renamed (shell_a/shell_b to
  shell1/shell2); reattach the shells on existing craft

Only ModuleManager remains a hard dependency; the balanced stock
mode and the RO/RP-1 mode are both preserved. Delete the old
BrazilianEngines folder from GameData before extracting.

Dedicated to the 21 heroes of Alcântara.

## v1.4.2

### Localization
- Added Spanish (es-es), French (fr-fr) and German (de-de) localizations,
  complete alongside pt-BR and en-us: 147 keys each
  (142 part/action keys plus 5 RealFuels engine-configuration
  description keys)
- Editor search tags now include Spanish, French and German terms
  (carenado/coiffe/Nutzlastverkleidung, cohete/fusée/Rakete and more)
- RealFuels engine configuration descriptions (Arion, L5, L15, L75) are
  now in English instead of Portuguese: RealFuels reads them raw without
  the KSP localizer, so English matches the RO interface; translations
  are kept as localization keys for when RealFuels localizes them
- Corrected outdated descriptions in every language: SARA (no parachute,
  cold-gas RCS inactive until the part overhaul), L75 (gas-generator
  turbopump, open cycle, ~70 bar chamber pressure) and S50 (thrust/Isp
  follow published program values with declared gameplay adjustments)

No part, model, texture or performance changes from 1.4.1. Only
ModuleManager remains a hard dependency; balanced stock mode and
RO/RP-1 mode are both preserved. Delete the old BrazilianEngines
folder from GameData before extracting.

Dedicated to the 21 heroes of Alcântara.

## v1.4.1

### Features
- VLS-1 fairing in two separating shells with payload adapter over the
  overhauled S44; optional blue variant in the S43 booster tone, white
  remains standard; small separation motor on each shell
- VLS-1 payload decoupler: dedicated 1.00 m ring with gentle
  satellite-calibrated separation and ROTanks-style staging toggles
  (top decoupler staged, bottom off by default; both toggleable in
  the editor and in flight)

### Fixes and improvements
- Clean PNG part textures by default, with filament-wound carbon,
  alodine chromate finish on the S50 metal, light surface
  imperfections and a standardized painted-white tone; no stickers
  or insignias
- Converted flag images to real PNG and standardized part tags and
  manufacturers
- Reduced segmented convex colliders on hollow parts and corrected
  structural masses (S23, S40, S40TM)
- SARA completed with ablative heat shield and nose-first reentry
  center of mass; no parachute and cold-gas RCS inactive until the
  part overhaul, by design
- Fairing-base separation moved to the top node, base colliders
  recessed and ejection forces recalibrated so fairings leave
  without scraping; small separation motors on the VLM fairings
- Kerbalism/ROKerbalism compatibility patch for avionics and SARA
- Latin American and African CommNet tracking stations that RSS does
  not define, plus the Natal CLBI launch site linked to its ground
  station

Engine performance is unchanged from 1.4.0. Only ModuleManager
remains a hard dependency; balanced stock mode and RO/RP-1 mode are
both preserved. Delete the old BrazilianEngines folder from GameData
before extracting, so no stale files hide the new parts.

Dedicated to the 21 heroes of Alcântara.
