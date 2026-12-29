# BrazilianEngines

Brazilian rocket engines, real and fictional, for Kerbal Space Program.
Version 1.6.0.

With Realism Overhaul and RP-1 the mod runs at real scale, the mode it
was designed for. Without them, a ModuleManager patch rebalances it for
the stock Kerbol system.

Contents: the IAE S-series solid motors (S10 to S50), the complete
ML-BR microlauncher (Nauru N04/N09/N90 motors, avionics, adapters,
skirt, fairing and stabilizing fin), the S50 SL/Vac motors and VLM-1
structure (fairing base, 4 m and 5 m fairings, interstage and the
VS-50/VLM tail fin), the VLS-1 fairing with two
separating shells and payload adapter over the overhauled S44, the
L5/L15/L75 liquid engines and the Arion family (liquid engines keep
only their original color, no color variants), the SARA capsule and
Brazilian CubeSat buses (1U/2U/4U, body-fixed solar panels, stack
or surface mounting; no built-in decoupler on the buses), the SCD
data-collection satellite (SCD-2 standard, SCD-1 and SCD-2A texture
variants), the S43TM movable-nozzle variant of the S43 (the S43
itself now has a fixed nozzle; S43B/S43C keep their earlier models
for now) and a dedicated 1.00 m VLS payload decoupler ring that
separates at its top node, with a ROTanks-style staging toggle, plus
the VLS-1 control bay (avionics) and equipment bay (cold-gas
nitrogen storage) with their solid roll motors and cold-gas RCS
blocks on external nodes, a VS-40 extender/interstage section
reusing the VLS-1 equipment bay shell (1.00 m, matching the S40;
empty structure separating at its top node, staying with the S40),
the Sonda I sounding kit (nose cone,
avionics with meteorological payload, recovery parachute, payload
decoupler, interstage and fins for the overhauled S10-1/S10-2
motors, whose external fin nodes fill with 4x symmetry; all nine
kit parts carry red/blue/white/green/orange color variants, red by
default), and the Sonda II sounding kit (experiment and avionics
cone with the recovery parachute coupled inside its base, payload
decoupler separating at its top node and stabilizing fins for the
overhauled S20 motor, whose external fin nodes fill with 4x
symmetry; all six kit parts carry the standard palette color
variants, modeled colors by
default, and the S20 keeps its historical patterned variants), the Sonda
III kit (stage adapters and stabilizing fins for the overhauled
S30 motor, whose external fin nodes fill with 4x symmetry) and
the Sonda IV kit (avionics/nose cone with two downward nodes,
experiment module, two-part S40-to-S30 adapter whose lower half
is the first-stage avionics, and S40 fins with a small roll
motor at the tip to spin the rocket and stabilize the S30 before
separation), the PSM microgravity platform kit (configurable
experiment modules with a Kerbalism/RP-1 experiment slot
(microgravity, fluid physics, materials/crystallization or
biology, one per module),
service/control module with an extra top node for the recovery
parachute and staging separation of the aerodynamic cone, motor
adapter and RealChute-supported parachute). The S30, S31 and S33 motors were overhauled with
new models; all kit parts carry the standard palette color
variants with the shared painted white by default (the Sonda IV
fin keeps its original modeled blue/grey texture by default), and
the S30 keeps its historical variants repainted on the new UV.
Historical texture variants for the S30 and S20 (the S40TM VLS-1
v01/v02 variants await repainting on the new model UV), a hypothetical white
variant for both S50 motors, an optional blue variant for the VLS-1
fairing shells and base (S43 booster blue, white remains standard),
one standardized tone per painted color across parts (darker white,
VLS blue, standard red/green/orange; declared exceptions: the
Sonda IV fin's original blue/grey and the VS-40 S44 stripes' own
blue), segmented convex colliders on hollow
parts, PNG part textures, ROWaterfall plumes per stage, pt-BR/en-us/es-es/fr-fr/de-de/it-it/ru/zh-cn/ja
localization, 47
flags (Brazilian space program, Latin American countries and the
Vasco da Gama shield) and
the Natal (CLBI) launch site under RSS (Alcântara is provided by
RSS itself), plus Latin American and African CommNet tracking stations that RSS
does not define (Natal CLBI, Cuiabá, Punta Lobos, Córdoba, Tolhuin,
Matjiesfontein, Sunyani, Abuja and Egyptian Space City; Kourou,
Santiago, Malargüe, Hartebeesthoek/Johannesburg, Kano, Libreville
and Malindi come from RSS, so they are not duplicated here).

Editor locations: SCD and CubeSats are in the Command (Pods) tab
(probe cores, manufacturers INPE / INPE - AEB), the VLS decoupler in
Coupling (IAE), the ML-BR/VLM fins in Aero (CENIC / AVIBRAS - IAE),
the VLS-1 control bay in Pods, the equipment bay in Payload, the RCS
block in Control and the roll motor in Engine; the Sonda I avionics
are in Pods, cone and fins in Aero, parachute in Utility, decoupler
in Coupling and interstage in Structural; the Sonda II cone is in
Pods, fin in Aero, parachute in Utility and decoupler in Coupling;
the VS-40
extender/interstage is in Structural; searching "SCD",
"CubeSat", "VLS", "Sonda" or "empenagem" also finds them. In career they only
appear after researching their tech node and buying the entry cost:
stock unmannedTech (SCD/CubeSats), generalRocketry (decoupler and the
VLS-1 bays/RCS/roll motor) and stability (fins); RP-1 solids1992
(SCD, decoupler and the VLS-1 bays/RCS/roll motor) and solids2009
(CubeSats/fins). Sandbox shows everything. Install by extracting the
release zip into your KSP folder (the zip contains
GameData/BrazilianEngines); delete the old GameData/BrazilianEngines
folder first so no stale files or ModuleManager cache hide new parts.

## Dependencies and game modes

Hard dependency: **ModuleManager** (applies the patches for each mode).

- **Realistic (RO/RP-1)**: with Realism Overhaul / RealFuels / RP-1
  installed, the mod runs at real scale with TechTree, TestFlight,
  EntryCost and ROWaterfall plumes. ROEngines provides the models for
  the Arion family and the legacy BRA-S50 (hidden, kept only so old
  saves do not break).
- **Balanced stock**: without Realism Overhaul, `Patches/StockBalance.cfg`
  adjusts thrust, propellant, mass, Isp, costs and career for Kerbol
  and adds stock plumes and sounds, without touching the values RO/RP-1
  uses. Without ROEngines the Arion family stays hidden (external
  model). Without ModuleManager there is no patch and pure stock uses
  the real-scale values, disproportionate and without plume/sound —
  install ModuleManager for the balanced stock mode.

Solid thrust curves are part of the RSS + RO + RP-1 configuration:
RealFuels activates them through `curveResource`. In stock mode they
stay inactive by design (no `useThrustCurve`), so stock thrust is the
flat StockBalance value. The refined neutral curve has a short
ignition ramp, a near-flat plateau and a gradual tail-off, with its
integral normalized to 1.000 (see SOURCES.md for the keys).

Plume matrix by installation (Tier 2, 2026-12-17):

| Installation | Plumes |
|---|---|
| Stock + ModuleManager | Stock KSP plumes and sounds |
| Stock + Waterfall and/or RealPlume (no ROWaterfall) | Stock KSP plumes and sounds (the ROWaterfall plume nodes only apply when ROWaterfall is installed, so these middle-ground installs are never left without a plume) |
| RO/RP-1 + RealPlume | RealPlume |
| RO/RP-1 + Waterfall + ROWaterfall | Hand-tuned ROWaterfall plumes per stage |

The Sonda I and Sonda II recovery parachutes work with the stock module and,
when RealChute is installed, through a RealChuteModule compatibility
patch that borrows RealChute's canopy model (the part model is only
the compartment).

Recommended for the realistic mode: Realism Overhaul, ROEngines, Real
Solar System, Waterfall, RealPlume, SmokeScreen, Kopernicus + KSCSwitcher (launch
sites), TestFlight (RP-1 reliability) and RealChute (recovery
parachutes).

Optional compatibility: RSMP (`Compatibility/RSMP/`). Note that RSMP
**replaces** the hand-tuned ROWaterfall plumes of the 19 covered solid engines with its own plume set (liquid engines and the tiny roll motors keep their ROWaterfall plumes):
the RO solid plume configs are inverse-guarded with `!RSMP` and the RSMP patches run in the FINAL pass removing any residual RO plume, so exactly one solid plume shows per motor. Install it only if you prefer the RSMP look.

Compatibility matrix (checked 2026-12-22, Hullcam/RemoteTech/CTT/SCANsat added 2026-12-25 against the RP-1 express install and RO/RP-1 dependency lists):

| Mod | Status |
|---|---|
| RP-1 / Realism Overhaul / RealFuels / TestFlight or TestLite | Compatible — TechTree, EntryCost, avionics mass limits, engine tags, TestFlight/TestLite reliability on all 27 visible engines. Local RP-1/RO configs are overlap-guarded: if the upstream RP-1/RO configs (migrated by PR) are present, the local copies stand down instead of duplicating engine configs, tanks or reliability data |
| Kerbalism + ROKerbalism | Compatible — `Compatibility/Kerbalism.cfg` (only applies with Kerbalism installed): SARA, CubeSat and SCD science as timed experiments, the PSM experiment module with a one-slot Kerbalism Configure selector (12 experiments per module (microgravity, fluid physics, materials/crystallization, biology, combustion, protein crystallization, plant growth, heat pipe, alloy solidification, emulsions, radiation dosimetry or component validation), mirroring the RP-1 procedural-avionics experiment slots; without Kerbalism the 12 stock experiments stay available), hibernation and SAS level on the avionics, CubeSat, SCD, PSM control and VLS-1 control-bay command parts. The body-fixed solar panels are stock always-active generators (eclipse not modelled), which Kerbalism supports only partially in background simulation, with a 1000x warp limit on loaded vessels. Fins and the VLS decoupler need no Kerbalism config. No life-support config is needed, no part is crewed, so radiation shielding does not apply. The SARA cold-gas RCS is inactive until its part overhaul |
| Waterfall + ROWaterfall / SmokeScreen / Kopernicus + RSS | Compatible — hand-tuned plumes, Natal (CLBI) launch site and Latin American and African tracking stations not already in RSS |
| RealPlume | Partial — no dedicated RealPlume config; RO installs get RealPlume's generic plumes, stock installs get the stock plumes (see plume matrix above) |
| BetterRCS (+ BetterRCS RO Config) | Compatible — the VLS-1 RCS nozzles use the engine convention (useZaxis, exhaust +Z), so an explicit patch replaces BetterRCS' generic Y-axis plume with a correctly rotated Waterfall jet, applied LAST so no generic or RO-config regex can re-point it; exactly one plume in stock, stock+BetterRCS, RO and RO+BetterRCS(+RO Config). Thrust and nitrogen feed are unaffected |
| FAR / RealHeat / Kerbal Joint Reinforcement / TweakScale | Compatible — no part config needed; fins are ModuleLiftingSurface parts FAR voxelizes from colliders, temperatures are in Kelvin RO ranges, no TweakScale module is added (RP-1 parts are not tweakable) |
| MechJeb / Principia / Trajectories / Kerbal Engineer | Compatible — no part config needed; fairings use their own stage so MechJeb treats them as fairings |
| Hullcam VDS Continued | Compatible — `Compatibility/HullcamVDS.cfg` adds onboard cameras to the Sonda/ML-BR/VLM/VLS avionics and bays, SCD, SARA and CubeSats (guarded on the installed `HullCameraVDS` folder) |
| RemoteTech | Compatible — `Compatibility/RemoteTech.cfg` converts the internal antenna of the 15 command parts to a passive omni (50 km sounding, 500 km launcher avionics, 2.5 Mm satellite buses; declared estimates) |
| Community Tech Tree | Compatible — `Compatibility/CommunityTechTree.cfg` places all 78 parts in the stock career tree (sounding kits early, VLM/VLS command bays in specialized command modules, SCD in orbital surveys, SARA in specialized science); RP-1's tree wins when present |
| SCANsat | Compatible — `Compatibility/SCANsat.cfg` gives SCD and CubeSat 4U a low-res altimetry scanner and SARA a multispectral scanner, with declared balance; gameplay representation, not a claim about the real instruments |
| VAB Organizer (RP-1 configs) | Compatible — `Compatibility/VABOrganizerRP1.cfg`, inert unless VAB Organizer and the VAB Organizer - RP-1 Configs are both installed; sorts all 78 parts into the RP-1 editor subcategories (solids by thrust, thrusters, probes, fairings, interstages, decouplers, returnable science, parachutes) and labels the engines with a Brazil country bulkhead |
| B9PartSwitch | Not used — texture variants are stock ModulePartVariants, no extra dependency |

## Motor data and sources

Motor masses, thrust and burn times are cross-checked against the
AEB Observatory panel (Painel de Foguetes Suborbitais e Lançadores de
Satélites) and Palmerio/IAE references. Where the panel values are
mutually inconsistent (notably S31, and S30/S31 propellant), mean
thrust and burn time close by total impulse and the divergence is
documented instead of hidden; unsourced values are labelled as
estimates in `SOURCES.md` (part descriptions stay lean). The panel table as read, the
method and every documented divergence (S31 dry mass, S23 burn-time
conflict, S40 liftoff vs mean thrust, L5/L15/L75 liquid data) are in
`SOURCES.md` in this folder.

## License

MIT — see `LICENSE`. Institutional logos in `Flags/` are third-party
trademarks of their respective institutions and are not covered by the
MIT license; see `Flags/FLAGS_CREDITS.txt`.

Dedicated to the 21 heroes of Alcântara.

