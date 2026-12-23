# BrazilianEngines

Brazilian rocket engines and spacecraft parts for Kerbal Space Program,
built for Realism Overhaul / RP-1 / RSS and balanced to also work in
pure stock.

## What's inside (v1.5.2)

- **27 visible engines** from the Brazilian space program: the S-series
  solids (S10-1/S10-2, S20, S23, S30, S31, S33, S40, S40TM, S43, S43TM,
  S43B/S43C legacy, S44, S50 SL/Vac), the Nauru N04/N09/N90, the L5/L15/L75
  liquids and the Arion family (with ROEngines).
- **VLS-1 upper-stage set**: two-shell fairing (white and blue), equipment
  bay, control bay, cold-gas RCS blocks, solid roll-control motors and a
  dedicated decoupler ring.
- **Sonda I sounding kit**: nose cone, avionics with meteorological
  experiment, recovery parachute (RealChute compatible), decoupler,
  interstage, fins and overhauled S10-1/S10-2 motors, in five color
  variants (red, blue, white, green, orange).
- **Sonda II sounding kit**: experiment/avionics cone, recovery
  parachute (RealChute compatible), decoupler, stabilizing fins and
  overhauled S20/S23 motors, in the standard palette variants plus
  the original Sonda II blue; the S20 keeps its historical variants.
- **VS-40 extender/interstage**: empty 1.00 m section reusing the
  VLS-1 equipment bay shell, separating at its top node.
- **Payloads**: SCD-1 satellite, CubeSat 1U/2U/4U and the SARA suborbital
  platform.
- **ML-BR / VLM structure**: avionics rings, adapters, interstage, skirt,
  fins and fairings.
- **46 flags** (Brazilian space program + Latin American) and 9 additional
  Latin American / African tracking stations for RSS.
- **Localization in all 9 official KSP languages**: English, Portuguese,
  Spanish, French, German, Italian, Russian, Chinese and Japanese.

## Requirements

- ModuleManager (hard dependency).
- Recommended: Realism Overhaul, ROEngines, RSS, Waterfall, RealPlume.
  Also supported: RealFuels, TestFlight, Kerbalism, RSMP, BetterRCS,
  Kopernicus + KSCSwitcher (tracking stations).
- Pure stock works: a stock balance patch rescales thrust, mass and cost
  when RO/RealFuels are absent.

## Installation

Download the release zip and extract it into your KSP folder, so that
`GameData/BrazilianEngines` exists. See
[INSTALLATION.md](INSTALLATION.md) and the in-package README for editor
locations, career nodes and the plume compatibility matrix.

## Upgrading from 1.5.1

Back up your save first. No part was removed or renamed. S20/S23
have new models and node heights (+/-1.31 and +/-0.72), so check
stacked craft in the editor; craft without a stored S20 variant
now spawn in the new standard gray. Delete the old
BrazilianEngines folder from GameData before extracting.

## License

MIT. Flag credits are listed in
`GameData/BrazilianEngines/Flags/FLAGS_CREDITS.txt`.
