# FORM / FIELD

**A chair for seeing patterns.** An open research concept for body-aware furniture, modular sensing, and a privacy-first data companion.

> **Scope:** This repository contains concept design, a non-load-rated furniture study, and a synthetic-data interface mockup. It is not a medical device. It does not detect cancer, perform screening, diagnose, or provide therapy. Do not use it to make healthcare decisions or change recommended screening.

## Preview

- **Live site:** https://nvberegovykh.github.io/form-field-chair/
- **Repository:** https://github.com/nvberegovykh/form-field-chair
- **Energy / Field proposal:** https://nvberegovykh.github.io/energy-field-biogas/

The static landing page is `index.html`. The companion app demo is embedded in the page and runs entirely in the browser. It contains synthetic data only; session actions update local interface state and do not upload or persist health data.

## Concept at a glance

- Gyroid-inspired chair shell with conventional serviceable base and upholstery.
- Adjustable carrier rail with modular, non-ionizing optical sensor pods.
- An X-axis reflector carriage concept for repeatable positioning.
- A local-first companion for session metadata, region/layer coverage, and exportable research records.
- CNC, additive manufacturing, and off-the-shelf electronics wherever suitable.

"KAT scanner curve" is retained as a working module name from the original brief. Its expansion, sensing modality, performance requirements, and intended measurements are unknown and must be specified before hardware selection. It is not treated as an existing validated product. Silicone elastomer is assumed for the gyroid; the internal chassis carries loads while the lattice remains a removable shell pending durability tests.

The visual shows storage and accessory parking only. No infusion, catheter, feeding, liquid-delivery, alarm, or clinical-device control system is integrated with the chair. See [device boundaries](docs/device-boundaries.md).

## Project map

| Path | Purpose |
| --- | --- |
| `index.html` | GitHub Pages landing page and app mockup |
| `assets/chair-concept-v02.jpg` | Updated seated-figure human-factors concept render |
| `assets/side-section.svg` | Side-section schematic |
| `assets/layer-map.svg` | Front-view region and module map |
| `assets/reflector-detail.svg` | Manual X-axis reflector carriage detail |
| `docs/architecture.md` | System boundaries and data flow |
| `docs/assembly.md` | Datum, envelope targets, assembly concept, material schedule |
| `docs/drawings.md` | Drawing index and detail-sheet requirements |
| `docs/layer-map.md` | Body-layer and measurement-parameter register |
| `docs/reflector-module.md` | Passive reflector concept and bench test plan |
| `docs/device-boundaries.md` | Boundaries for third-party clinical devices |
| `hardware/bom.csv` | Staged bill of materials |
| `docs/procurement.md` | Candidate modules and sourcing gates |
| `docs/pricing-estimate.md` | Sourced prototype budget bands and allowances |
| `docs/funding-estimate.md` | Collection-wide pilot, tooling, inventory, and crowdfunding planning model |
| `docs/data-and-privacy.md` | Data model, export, and privacy decisions |
| `docs/safety-and-scope.md` | Non-clinical scope and research gates |
| `docs/roadmap.md` | Milestones and evidence gates |

## Run locally

Open `index.html` directly, or serve the folder with any static web server. There are no build steps or runtime dependencies. Google Fonts are optional; system fonts remain available if offline.

## Contribute

Start with an issue describing the question, intended test, safety considerations, and what evidence would change your mind. Please avoid adding personal health data, clinical claims, or unreviewed screening recommendations. See [CONTRIBUTING.md](CONTRIBUTING.md) and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

## License

Code, documentation, and original project assets are offered under the MIT License. Third-party names and marks remain with their owners. See [LICENSE](LICENSE).
