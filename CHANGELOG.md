# Changelog

All notable changes to BrazilianEngines will be documented in this file.

## v1.5.0 - 2026-12-18

### Features
- VLS-1 fairing in two separating shells with payload adapter over the overhauled S44, optional blue variant in the S43 booster tone (white remains standard), and fairing-base separation on the top node for VLM and VLS
- Stabilizing fins for the ML-BR and the VS-50/VLM first stage
- CubeSat 1U/2U/4U payload buses with embedded solar panels and control, scaled for RO/RP-1 and ROKerbalism; separation is handled by dedicated decoupler parts, no built-in decoupler
- SCD satellite (SCD-2 standard, SCD-1 and SCD-2A variants): octagonal body with fixed solar panels, UHF/S-band transmitter and data-collection science, no propulsion, as on the real spacecraft
- VLS-1 payload decoupler ring with ROTanks-style staging toggle in editor and flight, ejection force calibrated for satellites
- Latin American and African CommNet tracking stations that RSS does not define (Natal CLBI, Cuiaba, Punta Lobos, Cordoba, Tolhuin, Matjiesfontein, Sunyani, Abuja and Space City), plus the Natal CLBI launch site linked to its ground station
- Kerbalism/ROKerbalism compatibility patch: timed science experiments, hibernation and SAS level on avionics and CubeSat command parts

### Improvements
- SARA completed with ablative heat shield and nose-first reentry center of mass; no parachute and cold-gas RCS inactive until the part overhaul, by design
- Filament-wound carbon texture, alodine chromate finish on the S50 metal, light surface imperfections and a standardized painted-white tone across parts; clean rockets by default, no stickers or insignias
- Segmented convex colliders reduced across hollow parts, corrected structural masses (S23, S40, S40TM), standardized part tags and manufacturers, converted flag images to real PNG
- PNG part textures throughout
- Engine Isp audited against published data and class benchmarks: corrected vacuum/sea-level pairs across the solid and liquid families (e.g. S30 263 s, S50 Vac 279 s, L15 240 s vacuum) with coherent vacuum-to-sea-level deltas
- Payload adapters accept surface attachment anywhere on the top face; CubeSat surface attachment inverted so the body sits outside the parent part
- Fairing separation tuning: reduced ejection forces, small separation motors on the VLS shells and VLM fairings, and base colliders recessed so fairings leave without scraping

## v1.4.0 - 2026-12-16

### ✨ Features
- ML-BR completo: motores Nauru N04/N09/N90 com modelos próprios, aviônicos dos três estágios (com `massLimit` de controle RP-1), adaptadores/interstages, saia da base e carenagem com base (peça única desacoplável)
- Variantes históricas de textura: S30 (VS-30 laranja, Sonda III, Sonda IV voo e exposição, VSB-30, VS-30 V15 e verde-escuro) e S20 (azul/branco da foto e branco/vermelho de réplica); variante branca hipotética do S50 SL e do S50 Vac
- Overhaul dos S50: novos modelos S50 SL e S50 Vac com materiais por textura (carbono, proteção térmica, branco fosco e metal), variante S50+ de 550 kN
- Estrutura do VLM-1: base da carenagem, carenagens de peça única de 4 m e 5 m e interstage, com colliders segmentados e cobertura RP-1
- Motores líquidos L5, L15 e L75 e família Arion com configs RO/RP-1
- Localização pt-BR/en-us ligada aos títulos e descrições das peças
- Suporte stock balanceado para o Kerbol: sem Realism Overhaul, patch do ModuleManager ajusta desempenho, custos e carreira, adiciona as plumas stock do próprio KSP (chama, luz, faíscas, fumaça e som por família, com escala por motor; nos sólidos grandes, a pluma longa do SRB grande stock tipo Pollux/Kickback) orientadas pelo bocal e rodas de reação nos aviônicos do ML-BR e na base da carenagem do VLM, sem mudar a experiência RO/RP-1

### 🔧 Improvements
- Colliders segmentados convexos nas peças vazadas e simplificados nas sólidas (o furo dos anéis/aviônicos agora é acessível)
- Plumas ROWaterfall por estágio: híbrida com glow nos estágios atmosféricos, vácuo com glow nos superiores
- Auditoria de consistência: fonte única de Waterfall, cobertura completa de TechTree/TestFlight/EntryCost, empuxo/Isp/rated alinhados entre stock, RealFuels e TestFlight, thrust curves renormalizadas
- Flags reorganizadas: mantidas as do programa espacial brasileiro e as dos países latino-americanos (bandeiras em alta resolução do Wikimedia Commons, domínio público, incluindo América Central, Caribe, Guianas e CONAE/CNIE); demais flags descartadas e nomes de arquivo padronizados
- README e LICENSE dentro do pacote; `.version` atualizado para 1.4.0

### 📦 Assets
- BrazilianEngines-v1.4.0.zip

### 📥 Installation
1. Download the asset from this release.
2. Extract it into your KSP folder (it contains `GameData/BrazilianEngines`).
3. ModuleManager is the only hard dependency. For the realistic RO/RP-1 mode also install Realism Overhaul, ROEngines, Real Solar System, Waterfall and RealPlume; without Realism Overhaul the mod runs in balanced stock mode. See INSTALLATION.md.

---
## v1.2.0 - "Programa Sonda" - 2026-09-07

### ✨ Features
- New solid motors S10-1 and S10-2
- Custom 3D models for S-series engines (S20, S23, S30, S31, S33, S40, S43, S44)
- Enhanced CommNet RSS support with Sites_RSS.cfg file
- Improved file structure organization for better compatibility
- CommNet sites integration for Real Solar System

### 🔧 Improvements
- Renamed Sites.cfg to Sites_RSS.cfg for clarity and better RSS compatibility
- Added CommNet_Sites_RSS.cfg for seamless Real Solar System integration
- Removed duplicate structures and unused configurations
- Repository cleanup (removed North_Iran_Engines directory)
- Consolidated engine configurations for better maintainability

### 📋 Commits Included
- dd433d6 Add CommNet_Sites_RSS.cfg file (Cross Aerospace, 2026-09-07)
- 13820ac Rename Sites.cfg to Sites_RSS.cfg (Cross Aerospace, 2026-09-07)
- 225a3c7 Add engines and 3D models for S-series engines (Cross Aerospace, 2026-09-07)
- 756ec7c Delete GameData for great update (Cross Aerospace, 2026-09-07)
- cc6001f Delete GameData/North_Iran_Engines directory (Cross Aerospace, 2026-09-02)

### 📦 Assets
- brazilianengines-v1.2.0.zip

### 📥 Installation
1. Download the latest asset from this release.
2. Extract the folder into your KSP `GameData` folder.
3. Ensure all dependencies are installed:
   - ROEngines
   - Realism Overhaul
   - Real Solar System
4. Launch KSP and enjoy the new engines!

### ⚠️ Important Notes
- Test in a separate KSP profile before using on main saves
- Custom 3D models may still be undergoing fine-tuning
- Future releases will bring liquid engines (L5, L15, L75) and MLBR program engines

### 🔮 Roadmap
- Integration of Brazilian liquid rocket engines (L5, L15, L75)
- MLBR Program solid motors (N04, N09, N90)
- Arion liquid engine configuration
- Complete RP-1 tech tree integration
- Enhanced engine descriptions with historical context

---

## v1.0.0-unified - 2025-11-30

This release consolidates TechTree and Waterfall templates and removes per-engine fragments.

### 📋 Commits Included
- ec8e530 Docs: document unified configs and mark as definitive (add README note and headers) (Cross Aerospace, 2025-11-30)
- cb09ab0 Finalize unified configs: fix TechTree syntax and mark unified TechTree/Waterfall as definitive (Cross Aerospace, 2025-11-30)
- 38da747 Merge pull request #4 from Cross-Space/fix/move-unified-files (Cross Aerospace, 2025-11-30)
- 6aa8fcb Remove duplicate WaterfallUnified.cfg in Engines/ (keep single copy under GameData/BrazilianEngines) (Cross Aerospace, 2025-11-30)
- c81938b Move unified TechTree to GameData/BrazilianEngines and remove duplicate Waterfall copy (Cross Aerospace, 2025-11-30)

### 📦 Assets
- brazilianengines.zip (SHA256: 4a9308b512fd545eef66e01739dfe26bb13696f2ba4e8250c99df8f839860fcb)

### 📥 Installation
1. Download the asset from the release.
2. Extract the folder into your `GameData` folder.
3. Ensure dependencies are installed:
   - ROEngines
   - Realism Overhaul
   - Real Solar System

### ⚠️ Notes
- Test in a separate KSP profile before using on main saves

---

## v1.1.0 - "Sonda" - 2025-10-21

[View full changelog](https://github.com/Cross-Space/BrazilianEngines/compare/v1.0.0...v1.1.0)

---

## v1.0.0 - "21 Heroes of Alcântara" - 2025-08-26

Initial release presenting a collection of Brazilian rocket engines for KSP RP-1.

**Dedicated to the 21 heroes of Alcântara** 🇧🇷

This release introduces:
- Real and fictional Brazilian rocket engines
- Integration with Realism Overhaul and Real Solar System
- Tribute to Brazil's space program heritage

[View full release](https://github.com/Cross-Space/BrazilianEngines/releases/tag/v1.0.0)