# BrazilianEngines

Brazilian rocket engines and spacecraft parts for Kerbal Space Program,
built for Realism Overhaul / RP-1 / RSS and balanced to also work in
pure stock.

## What's inside (v1.6.0)

- **27 visible engines** from the Brazilian space program: the S-series
  solids (S10-1/S10-2, S20, S23, S30, S31, S33, S40, S40TM, S43, S43TM,
  S43B/S43C legacy, S44, S50 SL/Vac), the Nauru N04/N09/N90, the L5/L15/L75
  liquids and the Arion family (with ROEngines). Solid motors carry
  color variants in one standard tone per color (darker white, VLS
  blue, standard red/green/orange); liquid engines keep only their
  original color.
- **Sonda I and Sonda II sounding kits**: cones, avionics, experiment
  payloads, recovery parachutes (RealChute compatible), decouplers,
  interstage and stabilizing fins.
- **Sonda III and Sonda IV sounding kits**: stage adapters, avionics,
  experiment module and stabilizing fins, including the Sonda IV fin
  roll motor; overhauled S30/S31/S33 motors, with external fin nodes
  on the S30, S40 and S40TM for 4x symmetry.
- **VLS-1 upper-stage set**: two-shell fairing (white and blue), equipment
  bay, control bay, cold-gas RCS blocks, solid roll-control motors and a
  dedicated decoupler ring.
- **VS-40 extender/interstage**: empty 1.00 m section reusing the
  VLS-1 equipment bay shell, separating at its top node.
- **Payloads**: SCD satellite, CubeSat 1U/2U/4U and the SARA suborbital
  platform.
- **ML-BR / VLM structure**: avionics rings, adapters, interstage, skirt,
  fins and fairings.
- **Decoupler staging toggles** (ROTanks style) on decouplers,
  interstages and fairing bases.
- **47 flags** (Brazilian space program, Latin American and the Vasco
  da Gama shield) and 9 additional Latin American / African tracking
  stations for RSS.
- **Localization in all 9 official KSP languages**: English, Portuguese,
  Spanish, French, German, Italian, Russian, Chinese and Japanese.
- **Motor data documented** in
  `GameData/BrazilianEngines/SOURCES.md`: masses, thrust and burn times
  cross-checked against the AEB Observatory panel table and
  Palmerio/IAE sources, with divergences and declared estimates.

## Requirements

- ModuleManager (hard dependency).
- Recommended: Realism Overhaul, ROEngines, RSS, Waterfall, RealPlume.
  Also supported: RealFuels, TestFlight, Kerbalism, RSMP, BetterRCS,
  Hullcam VDS, RemoteTech, Community Tech Tree, SCANsat, RealChute,
  Kopernicus + KSCSwitcher (tracking stations).
- Pure stock works: a stock balance patch rescales thrust, mass and cost
  when RO/RealFuels are absent. The refined neutral thrust curves are
  part of the RSS/RO/RP-1 path and stay inactive in stock by design.

## Installation

Download the release zip and extract it into your KSP folder, so that
`GameData/BrazilianEngines` exists. See
[INSTALLATION.md](INSTALLATION.md) and the in-package README for editor
locations, career nodes and the plume compatibility matrix.

## Upgrading from 1.5.2

Back up your save first. No part was removed or renamed. Reattach
Sonda II/III/IV fins (they now attach pointing outward) and check
Sonda II cone stacks in the editor; saved craft using a removed
duplicate-tone variant fall back to the part's standard variant.
Delete the old BrazilianEngines folder from GameData before
extracting.

## License

MIT. Flag credits are listed in
`GameData/BrazilianEngines/Flags/FLAGS_CREDITS.txt`.

Dedicated to the 21 heroes of Alcântara.
