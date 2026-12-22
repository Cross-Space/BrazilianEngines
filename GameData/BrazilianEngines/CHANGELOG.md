# Changelog

All notable changes to BrazilianEngines will be documented in this file.

## Unreleased

### Features
- Sonda I sounding kit (class 0.114 m): nose cone, avionics with
  meteorological payload experiment, recovery parachute compartment,
  payload decoupler, interstage and stabilizing fins for both stages,
  plus overhauled S10-1/S10-2 motor models with four external fin
  nodes each (4x stack symmetry fills all four). The interstage stays
  with the upper stage; the payload decoupler separates at its top
  node. Localization for the new parts in all 9 KSP languages.
  Note: the new S10 thrustTransforms sit at the model origin instead
  of the nozzle exit, so plume offsets compensate to the exit in
  every mode; re-exporting the motors with the transform at the exit
  removes the need for the offsets. Existing craft keep working, but
  S10 node heights changed with the new models, so check stacked
  S10 craft in the editor.

### Fixes and improvements
- Sonda I fin symmetry: the four external fin nodes on the S10-1/S10-2
  were numbered as opposite pairs (+X/-X/+Z/-Z); the editor maps
  symmetry counterparts by node order, so the 90-degree counterpart
  landed on the opposite node and 4x symmetry did not fill. Nodes are
  now numbered sequentially around the axis (fin1 +X, fin2 +Z,
  fin3 -X, fin4 -Z); positions and directions are unchanged. Craft
  saved with v123 fins: remove and re-place the fins. Fin lift/pressure
  offsets now match the centre of mass offset.
- Sonda I interstage material converted from Unity Standard to
  KSP/Specular (white SpecColor, Shininess 0.3) and its single
  non-convex collider replaced with 16 convex ring wedges, so the
  bore stays open; the visual mesh is unchanged.
- Arion Advanced ROWaterfall plume offset corrected to the value
  checked in the WaterfallFX Editor (template
  rowaterfall-hypergolic-superdraco, offset Z 0.46 instead of 0.44;
  scale 0.23/0.23/0.2 unchanged), seating the plume at the long
  nozzle exit.
- SASServiceLevel moved into the base config of the remaining
  avionics (ML-BR avionics 1/2/3, VLM fairing base, CubeSat
  1U/2U/4U and SARA at level 3; SCD at level 1, matching the
  existing stock and Kerbalism values), so RO without
  RP-1/Kerbalism gets the declared SAS modes instead of stability
  assist only. The now-redundant stock-mode SAS patch was removed.
- VLS-1 equipment bay cold-gas capacity set to 40,000 units of
  nitrogen in RealFuels/RO (200 L ServiceModule tank, about 50 kg),
  as requested; the stock MonoPropellant load is now 12.5 units,
  the same propellant mass and RCS endurance.
- VLS-1 roll motors igniting under liquid-engine rules in
  RealFuels/TestFlight: the RealFuels patch deleted the base engine
  module (which declares EngineType = SolidBooster) and the
  replacement ModuleEnginesRF did not repeat it, so the motor fell
  back to the LiquidFuel default; its TestFlight entry also lacked
  ignition/cycle reliability and isSolid, leaving generic defaults.
  Both fixed with solid-motor values (thrust, Isp, burn time and the
  halved plume unchanged). The N04/N09/N90 RealFuels modules had
  the same missing EngineType and were corrected the same way.
- VLS-1 control bay avionics: RP-1 massLimit raised from 50 t to
  55 t (the real vehicle lifts off at about 50.7 t plus payload, so
  the full stack sat above the limit and the avionics would not
  command it at liftoff), and SASServiceLevel 3 moved into the base
  config so RO without RP-1/Kerbalism gets full SAS instead of
  stability assist only.
- VLS-1 RCS BetterRCS compatibility: explicit correctly rotated
  Waterfall jet replaces the generic BetterRCS config, which assumes
  the stock RCS transform convention and missed this part's
  engine-convention nozzles (useZaxis).
- VLS-1 fairing shell symmetry: the two shell nodes on the fairing
  base sat coincident on the axis at the 2.7 joint height, so 2x
  editor symmetry never filled the second shell (a node on the axis
  rotates onto itself). The base nodes moved out to the sides
  (0.5 m from the axis, same 2.7 height) and the shell node moved
  the same amount, so the assembled fairing is unchanged and 2x
  symmetry now places both shells. Reattach shells on existing
  craft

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
