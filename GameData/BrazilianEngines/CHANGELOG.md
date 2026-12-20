# Changelog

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
