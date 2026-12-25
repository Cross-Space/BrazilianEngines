# Motor data sources

How the motor numbers in BrazilianEngines were chosen, so every value
can be checked. Values that could not be sourced are labelled as
estimates in the part descriptions; nothing below is presented as more
certain than it is.

## Main source: AEB Observatory panel

Painel de Foguetes Suborbitais e Lançadores de Satélites, Observatório
da Agência Espacial Brasileira (panel updated 2026-10-01; read
2026-12-25 through the "Saiba Mais" (+) table of each vehicle):
https://observatorio.aeb.gov.br/pagina-inicial/dados-e-indicadores/sistemas-espaciais/veiculos-espaciais/painel-de-foguetes-suborbitais-e-lancadores-de-satelites/

Motor table as displayed in the panel (diameter mm, vacuum thrust kN,
propellant kg, structural mass kg, action time s, length mm, Isp s,
chamber pressure — the column is labelled "Pa" but the values only
make sense as MPa):

| Motor | Diam. | Thrust | Propellant | Structural | Time | Length | Isp | Pressure |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| S10-1 | 127 | 27 | — | — | — | 1,146 | — | — |
| S10-2 | 114 | 4.2 | — | — | — | 1,536 | — | — |
| S20 | 300 | 32 | 237 | 96 | 22 | 2,984 | 259 | 5.3 |
| S30 | 557 | 103.37 | 615 | 262 | 18.5 | 3,279 | 263 | 5.92 |
| S31 | 557 | 240 | 877 | 277 | 32 | 3,790 | 262 | 5.92 |
| S40 | 1,007 | 254 | 4,244 | 1,028 | 40 | 5,041 | 275 | 6.32 |
| S43 | 1,007 | 340 | 7,185 | 1,267 | 65 | 7,378.8 | 280 | 6.46 |
| S44 | 1,009 | 39 | 814 | 150 | 57.3 | 1,710 | 280 | 6.39 |
| S50 | — | — | — | — | — | — | — | — |

Vehicles in the panel (mass kg / length mm): Sonda I 59 / 3,950;
Sonda II 382 / 4,534; Sonda III 1,615 / 6,717 (S30+S20);
Sonda IV 7,270 / 11,000 (S40+S30); VS-30 1,508 / 8,525;
VS-40 6,736 / 7,390 (S40+S44); VS-50 15,600 / 12,000 (S44+S50);
VSB-30 2,500 / 12,583 (S31+S30); VLS-1 49,700 / 19,500
(S40+S43+S44). The S50, Orion and Avibras training motors have empty
motor tables in the panel.

## Method: close by total impulse

The panel is not internally consistent for every motor: thrust × time
does not always equal propellant × Isp × g0. Where that happens the
mod keeps the panel propellant/structural masses and Isp, treats the
panel thrust as peak/nominal, and sets `maxThrust` as **mean thrust**
and `ratedBurnTime` as the main burn so that
mean thrust × burn ≈ propellant × Isp × g0. The refined neutral
thrust curve then preserves that mean in RSS/RO/RP-1; in stock the
curve is inactive by design. With x = propellant fraction remaining,
its keys are 1.000→0.9212, 0.998→1.0093, 0.995→1.0193,
0.900→1.0193, 0.500→1.01734, 0.100→1.0133, 0.050→0.9963,
0.035→0.9062, 0.020→0.6859, 0.010→0.4256 and 0.000→0.1202:
a short ignition ramp, a near-flat plateau (peak 1.0193× mean) and
a gradual tail-off over the last 5% of propellant. The trapezoidal
integral is 0.999999, so total impulse and mean thrust are preserved.
The small VLS-1/Sonda IV roll motors keep a flat 1.0 curve.

## Documented divergences

- **S31**: structural mass 277 kg is the panel value, adopted as-is.
  Other references cite 219 kg (VSB-30) to 240 kg dry mass. The panel
  thrust/propellant/time (240 kN, 877 kg, 32 s) cannot all be true
  together (877 kg at 262 s Isp is about 2.25 MN·s, i.e. roughly
  70 kN mean over 32 s or 240 kN for about 9.4 s), so the mod keeps
  its ~650 kg tank, 104.4 kN mean thrust and 16 s burn.
- **S23** (not in the panel): published stage data are 200 kg gross,
  69 kg without propellant, 131 kg propellant, 18 kN. Secondary
  tables disagree on burn time: 20 s in one, 10.3 s in the Palmerio
  Sonda III M1 table. At 260 s Isp (declared estimate) the impulse
  closes at about 19 s, which the mod adopts; 10.3 s would need
  roughly 33 kN mean thrust. The conflict is stated in the part
  description instead of hidden.
- **S30**: panel propellant (615 kg) and S31 panel propellant
  (877 kg) look swapped against the vehicle masses and Palmerio
  (S31 about 670 kg); the mod keeps 864 kg for the S30 and 650 kg
  for the S31, with the panel structural masses (262/277 kg) and
  Isp (263/262 s).
- **S40**: panel structural mass (1,028 kg) mixes the S40E/S40T
  configurations; the mod keeps Palmerio's 620 kg (S40E, Sonda IV)
  and 890 kg (S40T/TM). The historical 203 kN is Sonda IV liftoff
  thrust; the panel cites 254 kN; the mod mean is 221 kN over 51 s.
- **S43**: panel Isp 280 s belongs to the core/altitude nozzle
  (mod S43C/S43TM: 277 s, 320.6 kN, 58 s); the strap-on
  configuration (S43/S43B) uses 303 kN mean, 265/225 s, 60 s.
  Older Harpia test figures (7,100 kg, 280 kN nominal) are superseded
  by the panel masses (7,185 kg, 1,267 kg).
- **S20**: panel 32 kN / 237 kg / 96 kg / 259 s / 22 s action time;
  mod mean 32 kN with a 19 s main burn by total impulse. Older
  36 kN figures in secondary sources are not used.
- **S10-1/S10-2**: only thrust, diameter and length are in the panel.
  Stage gross/dry masses (30/15 kg and 30/14 kg) come from a secondary
  catalogue (Encyclopedia Astronautica via Wikipedia), so propellant is
  15/16 kg and the two stages sum to the panel's 59 kg vehicle class.
  Burn times close by total impulse at Isp 220 s (declared estimate):
  S10-1 27 kN mean x 1.2 s, S10-2 4.2 kN mean x 8 s. The catalogue's
  32 s S10-2 burn cannot coexist with 4.2 kN mean and 16 kg propellant
  (it would imply Isp ~856 s), so 4.2 kN is treated as mean thrust and
  32 s is not used. Liftoff TWR ~45 is historical for this short-burn
  booster, not a thrust error.
- **S50**: published 450 kN is maximum/initial thrust; the mod uses
  mean thrust 388.8 kN (sea level) / 400.9 kN (vacuum), 82 s burn,
  about 12,000 kg propellant. S50+ is a gameplay addition, mod only.
- **N04/N09/N90** are preliminary ML-BR project data; **Arion**
  values are concepts. Neither is presented as historical.

## Liquid engines

- **L5**: flew as the EPL on VS-30 V13, Operação Raposa, Alcântara,
  2014-09-01, LOX/ethanol, 90 s burn (Ministério da Defesa / IAE).
  The 314 s Isp belongs to the original LOX/kerosene design
  (Torres et al., JATM 2009); the ethanol Isp is not published, so
  the mod's 290 s is a declared estimate.
- **L15**: published design point (Torres et al., JATM 2009) is
  15 kN **vacuum** thrust, 240 s Isp, 16.5 bar chamber pressure,
  O/F 1.58, 6.37 kg/s — despite secondary texts saying "15 kN at
  sea level". Sea-level Isp (195 s) and dry mass (15 kg) in the mod
  are declared estimates.
- **L75**: ethanol variant reference point is 75 kN vacuum, 315 s
  Isp, 58.5 bar chamber pressure (Almeida & Pagliuco, JATM 2014;
  Almeida et al., DLR/IAE 2016). The 400 s burn and mass below
  270 kg are published mission requirements; the mod's 120 s nominal
  burn and 45 kg mass are declared gameplay values. About 70 bar
  was the earlier kerosene design, not the ethanol one.
- **VLS-1 roll control (SCR)**: published system is four UDMH/NTO
  thrusters of 400 N each (Oliveira & Villas Bôas, ENCIT 2002); the
  mod's cold-gas RCS is a declared gameplay simplification, an order
  of magnitude below the real system.

## Other references

- Palmerio, "Introdução à Tecnologia de Foguetes" (2017) — S-series
  lengths and stage masses used for modelling and cross-checks.
- Torres et al., "Propulsão líquida no IAE", JATM 1(1), 2009.
- Almeida & Pagliuco, "Development Status of L75", JATM 6(4), 2014.
- IAE/DCTA and AEB/gov.br pages for L5 flight, L25 and VS-50/VLM-1.
