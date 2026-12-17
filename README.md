# BrazilianEngines - Mod for KSP RP-1

**BrazilianEngines** is a mod for *Kerbal Space Program* with *Realism Overhaul* and *RP-1*, which adds a collection of Brazilian rocket engines, real and fictional, powered by liquid and solid propellants, inspired by Brazil's space program.

## About the Mod

BrazilianEngines brings engines inspired by Brazil's space program, combining historical designs with fictional creations that celebrate Brazil's aerospace potential. This is a version in development that seeks to honor the legacy of the national space program and, in particular, the 21 heroes of Alcântara.

It runs in two modes: a realistic real-scale mode with *Realism Overhaul*, *Real Solar System* and *RP-1* (the mode it was designed for), and a balanced stock mode for the Kerbol system when Realism Overhaul is not installed. See [INSTALLATION.md](INSTALLATION.md) for both.

## Features

### Included Engines

#### S-Series (Solid Motors)
- **S10-1, S10-2** - New low-thrust engines
- **S20, S23** - First generation engines
- **S30, S31, S33** - Second generation engines
- **S40, S43, S44** - Third generation engines (VLS-1)

#### ML-BR Program
- **N04, N09, N90** - Nauru solid motors with custom 3D models
- Avionics rings for the three stages, interstage adapters, base skirt and payload fairing with base

#### Liquid Engines
- **L5, L15, L75** - Brazilian liquid engines in development at IAE
- **Arion** family (Early/Mid/Advanced)

#### S50
- **S50 SL / S50 Vac** - VLM-1 first-stage motor, sea-level and vacuum versions, plus the S50+ 550 kN variant
- Fairing base, 4 m and 5 m single-piece fairings and interstage ring for the VLM-1

### 3D Models
- Custom 3D models for all S-series engines
- Progressive reduction of third-party dependency

## Dependencies

**ModuleManager** is the only hard dependency (it applies the patches for
each game mode).

- **Realistic mode (RO/RP-1)**: with **Realism Overhaul**, **Real Solar
  System**, **ROEngines** (Arion models), **Waterfall** and **RealPlume**
  installed, the mod runs at real scale with RP-1 tech tree, TestFlight
  and ROWaterfall plumes.
- **Balanced stock mode**: without Realism Overhaul, a ModuleManager
  patch rebalances thrust, propellant, mass, Isp, costs and career for
  the Kerbol system and adds stock plumes/sounds, without touching the
  values RO/RP-1 uses. The Arion family stays hidden without ROEngines
  (external models). Without ModuleManager there is no patch and stock
  uses the real-scale values, oversized and without plume/sound.

## Installation

1. Download the latest version of the mod from the [releases page](https://github.com/Cross-Space/BrazilianEngines/releases).
2. Extract the `.zip` file and copy the `BrazilianEngines` folder to your *Kerbal Space Program* `GameData` folder.
3. Make sure ModuleManager is installed, plus the realistic-mode mods above if you play RO/RP-1.
4. Launch KSP and enjoy the Brazilian engines in your missions!

## Current Status

This is an actively developed project. Version 1.4.0 includes:

- ✅ S-series solid engines with custom 3D models
- ✅ Complete ML-BR (motors, avionics, adapters, skirt and fairing)
- ✅ Historical texture variants (S30, S20) and hypothetical white S50 variant
- ✅ S50 SL / S50 Vac overhaul with new models, plus VLM-1 fairings and interstage
- ✅ Liquid engines L5, L15, L75 and the Arion family
- ✅ Full RP-1 integration (tech tree, TestFlight, EntryCost)
- ✅ ROWaterfall plumes per stage and pt-BR/en-us localization

We are working to improve the mod with more accurate descriptions, complete history of Brazilian space programs, and additional resources based on real projects.

## Note on Research Artifacts

Auxiliary files generated during the research phase (temporary reports, notes, and summary patches) were removed to keep the repository lean. If you need to regenerate these artifacts, please check the commit history.

## How to Contribute

Want to help make BrazilianEngines even better? The community is welcome to:

- 🐛 Report bugs and compatibility issues
- 💡 Suggest new engines or improvements
- 🎨 Contribute 3D models
- 📝 Improve documentation and descriptions

Open an issue or submit a pull request on the [GitHub repository](https://github.com/Cross-Space/BrazilianEngines).

## Tribute

This mod is dedicated to the **21 heroes of Alcântara**, whose lives were lost on August 22, 2003, in pursuit of advancing Brazil's space program. Their sacrifice inspires this project and our mission to celebrate Brazil's aerospace history.

## Acknowledgments

We thank the KSP community, the developers of *Realism Overhaul*, and the *ROEngines* team for the resources that made this mod possible.

## Screenshots

<img width="1440" height="900" alt="screenshot427" src="https://github.com/user-attachments/assets/2ff27c77-7882-4063-ba7e-fdf8df7f422e" />
<img width="1440" height="900" alt="screenshot421" src="https://github.com/user-attachments/assets/f9c00896-df3f-4166-9303-9be311c11509" />
<img width="1440" height="900" alt="screenshot428" src="https://github.com/user-attachments/assets/945a52e8-0c7b-4e4a-9c2f-5b54f95b59ba" />
<img width="1440" height="900" alt="screenshot407" src="https://github.com/user-attachments/assets/11d1b0c2-c5a0-4066-a175-6fb5654a652c" />
<img width="1440" height="900" alt="screenshot406" src="https://github.com/user-attachments/assets/f0efbc80-39e8-4e5b-ba2f-b9ffaeced975" />
<img width="1440" height="900" alt="screenshot392" src="https://github.com/user-attachments/assets/0f4a0a93-671b-4a6c-9a65-a66a6b95996f" />
<img width="1440" height="900" alt="screenshot362" src="https://github.com/user-attachments/assets/c25209ef-1cf9-4440-a267-5e44faf6ca18" />
<img width="1440" height="900" alt="screenshot330" src="https://github.com/user-attachments/assets/438e9b04-c64b-45a7-b82d-045db088b070" />
<img width="1440" height="900" alt="screenshot431" src="https://github.com/user-attachments/assets/ef96220c-0e50-469b-a1f7-b39c96960a4e" />

---

— Cross Space Team