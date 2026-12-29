# Changelog

All notable changes to BrazilianEngines will be documented in this file.

## v1.6.0

### Features
- PSM microgravity platform kit: configurable experiment module (stack up to 5; with Kerbalism/ROKerbalism, including RP-1, each module has a one-slot Configure experiment selector - 12 experiments (microgravity, fluid physics, materials/crystallization, biology, combustion, protein crystallization, plant growth, heat pipe, alloy solidification, emulsions, radiation dosimetry or component validation), mirroring the RP-1 procedural-avionics slots; without Kerbalism the 12 stock experiments remain available), service/control module with an extra top node for the parachute and staging separation of the aerodynamic cone, motor adapter and recovery parachute with RealChute support, in the dark metallic red finish of the reference photos, with the standard white paint also available on every PSM part and on the VSB-30 fin.
- Sonda III and Sonda IV sounding kits: stage adapters, avionics, experiment module and stabilizing fins, including the Sonda IV fin roll motor.
- Overhauled S30, S31 and S33 motors, with external fin nodes on the S30, S40 and S40TM for 4x symmetry and on the S31 for the VSB-30 3-fin arrangement (3x symmetry).
- Color variants for the remaining solid motors; liquid engines (L5, L15, L75 and the Arion family) keep only their original color. Painted colors now use one standard tone per color on every part: the darker white, the VLS blue, and the standard red, green and orange; the standard green (5,82,56) and orange (237,95,2) match the reference photos.
- Optional Hullcam VDS, RemoteTech, Community Tech Tree and SCANsat support.
- Optional VAB Organizer support for RP-1 installs: with VAB Organizer and the VAB Organizer - RP-1 Configs installed, every part is sorted into the RP-1 editor subcategories (solids by thrust, small liquid engines as thrusters, probes/avionics, fairings, interstages, decouplers, returnable science and parachutes) and the engines carry a Brazil country bulkhead label. The patch is inert without both mods.
- Staging toggles on decouplers, interstages and fairing bases (ROTanks style).
- Vasco da Gama shield flag, 47 flags in total.
- S44 texture variant from a VS-40 flight (blue/white striped scheme), selectable in the editor; its stripes keep their own distinct blue (0,64,98), a declared exception to the one-tone-per-color palette.
- Sonda IV fin restored to its original modeled blue/grey texture as the default variant (declared exception to the one-tone-per-color palette); standard palette variants remain available.

- Part display names are now minimalist in all 9 languages (for example S50 and S50 Vacuum), with only the identification needed in the editor; part descriptions are lean in all 9 languages - a short creative opening plus a brief identification of the part, with the S30 and S31 keeping only their humorous text; the long technical data blocks (AEB panel values, divergences and declared estimates) were removed from the descriptions and remain documented in SOURCES.md; part IDs are unchanged, so saved craft and saves are unaffected.

### Fixes
- RSMP solid motors now form a smoke column outside RO: the RSMP Waterfall templates are flame/core only (upstream RSMP gets its smoke from RealPlume, which has no config for these parts) and the stock smoke/sound EFFECTS was suppressed with RSMP present, so the 19 covered motors burned with a bare flame. Each now carries its stock smoke-trail emitter and running sound alongside the RSMP flame (atmospheric emission raised so the column reads behind the larger flame); in RO the RealPlume Solid-Lower effect keeps providing smoke and sound, with no duplicate EFFECTS.
- S30 RSMP plume retuned to the values set in the Waterfall editor: srb-waterfall scale 0.24/0.24/0.24 at offset z -0.02 and lemon-SRB-core scale 0.3/0.3/0.126 at offset z -0.026.
- RSMP solid plumes now fully replace the RO plumes on the 19 covered solid motors when RSMP and Waterfall are installed: only those motors' RO plume configs are inverse-guarded (!RSMP|!Waterfall, so a stray RSMP folder without Waterfall cannot leave them plumeless) and the RSMP patches run in the FINAL pass, removing any residual RO Waterfall plume, so exactly one solid plume shows on each of them. Liquid engines, RCS and the tiny roll motors have no RSMP plume and keep their RO plumes untouched.
- Motor masses, thrust and burn times cross-checked against the AEB Observatory panel table and Palmerio/IAE sources (table, method and divergences documented in SOURCES.md); where panel values conflict, mean thrust and burn close by total impulse and estimates are labelled. L5 burn time is now 90 s.
- S10-1/S10-2 stage masses corrected to the catalogued 30 kg gross each (dry 15/14 kg, propellant 15/16 kg); burn times close by total impulse (1.2 s / 8 s), documented in SOURCES.md.
- Refined neutral thrust curves on all main solid motors in RSS/RO/RP-1: short ignition ramp, near-flat plateau and gradual tail-off, integral normalized to 1.000 so mean thrust is preserved; inactive in stock by design.
- Sonda II, III and IV fins now attach pointing outward; Sonda II cone node flush with its base.
- RP-1 rollout tags, RealChute guards and Arion entry costs fixed.
- Parachutes fixed in every mode (Sonda I, Sonda II and PSM): the RealChute patches pointed capName at a transform these compartment-only models do not carry, and RealChute dereferences it without a null check, so the chutes broke on initialization/deploy; capName now names the real compartment mesh transform, which hides on deploy and returns on repack. The realistic guard also had the wrong ModuleManager precedence and silently required RealFuels; it now reads RealChute AND (RealismOverhaul OR RealFuels). Without RealChute, the stock module now borrows the stock Mk16 canopy/cap model (scaled to each compartment) with drag pinned to the declared CdA targets, instead of having no canopy to open.
- RealAntennas support removed; stock transmitter and RemoteTech are the supported paths.
- Release zip now contains GameData/BrazilianEngines; extract it into the KSP folder.
- ModuleSurfaceFX thrust-provider indices corrected for RealFuels (L5, L15, L75, N04, N09, N90, S31).
- Sonda IV fin roll motor now has its own RealFuels and TestFlight configuration.
- Editor thumbnails repainted to the standard palette (darker white, VLS blue); legacy BRA-S50 RealFuels modules moved behind a NEEDS[RealFuels] patch so pure stock logs no unknown module; Sonda IV fin roll motor now has a ROWaterfall plume.
- L75 description corrected to 58.5 bar chamber pressure (ethanol variant); panel values, mean-vs-peak thrust and declared estimates for the motors (S20, S23, S30, S31, S40, S43 family, S44, S50, L5, L15, L75) are documented in SOURCES.md instead of long part descriptions.

### Upgrading from 1.5.2
- No parts were removed or renamed.
- Reattach Sonda II/III/IV fins and check Sonda II cone stacks in the editor.
- Saved craft using a removed duplicate-tone variant (light white, Sonda II blue, palette blue, S30 brown/dark green) fall back to the part's standard variant.
- Delete the old GameData/BrazilianEngines folder, then extract the zip into the KSP folder.

Only ModuleManager is required.

Dedicated to the 21 heroes of Alcântara.

## v1.5.2

### Features
- Sonda II sounding kit: experiment/avionics cone, recovery parachute with RealChute support, decoupler and stabilizing fin.
- Overhauled S20 and S23 motors, with external fin nodes on the S20 for 4x symmetry.
- Color variants for all six Sonda II parts, including the original Sonda II blue.
- VS-40 extender/interstage section, separating at its top node.
- RP-1, stock, Kerbalism and RealAntennas support, with localization in 9 languages.

### Fixes
- Fixed the Sonda I avionics color selector.
- Fixed the old S20 texture reference.

### Upgrading from 1.5.1
- No parts were removed or renamed.
- Check stacked S20/S23 craft in the editor, as their node heights changed.
- Delete the old BrazilianEngines folder from GameData before extracting.

## v1.5.1

### Features
- Sonda I sounding kit: nose cone, avionics with meteorological experiment, recovery parachute, decoupler, interstage and stabilizing fins.
- Overhauled S10-1 and S10-2 motors, with external fin nodes for 4x symmetry.
- Color variants for all nine Sonda I parts: red (default), blue, white, green and orange.
- RealChute support for the Sonda I parachute.

### Fixes
- Fixed ModuleManager load errors and the missing VLS-1 RCS plume with BetterRCS.
- VLS-1 fairing shells eject more gently, with the separation motor moved to the shell tip; 2x shell symmetry fixed.
- Corrected S33, S43TM and S50 performance to published data; VLS-1 RCS is now 11.4 N.
- Arion upgrades consolidated; roll motor identified as the solid PIR spin motor.
- RealAntennas support for command parts; TestLite accepted alongside TestFlight.
- Fixed Sonda I fin symmetry, interstage nodes and separation, parachute drag and plume scales.
- VLS-1 avionics massLimit raised to 55 t; equipment bay nitrogen set to 40,000 units.

### Upgrading from 1.5.0
- No parts were removed or renamed.
- Reattach VLS-1 fairing shells; check stacked S10 craft, as node heights changed.
- Reselect S50plus configurations on existing craft.
- Delete the old BrazilianEngines folder from GameData before extracting.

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
