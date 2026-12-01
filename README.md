# FORM / FIELD

**A chair for seeing patterns.** An open research concept for modular sensing furniture, a repeatable home observation ritual, and a privacy-first data companion.

> **Scope:** This repository contains concept design, a non-load-rated furniture study, and a synthetic-data interface mockup. It is not a medical device. It does not detect cancer, perform screening, diagnose, or provide therapy. Do not use it to make healthcare decisions or change recommended screening.

## Preview

- **Live site:** https://nvberegovykh.github.io/form-field-chair/
- **Repository:** https://github.com/nvberegovykh/form-field-chair

The static landing page is `index.html`. The companion app demo is embedded in the page and runs entirely in the browser. It contains synthetic data only; session actions update local interface state and do not upload or persist health data.

## Concept at a glance

- Gyroid-inspired chair shell with conventional serviceable base and upholstery.
- Adjustable carrier rail with modular, non-ionizing optical sensor pods.
- An X-axis reflector carriage concept for repeatable positioning.
- A local-first companion for session metadata, region/layer coverage, and exportable research records.
- CNC, additive manufacturing, and off-the-shelf electronics wherever suitable.

“KAT scanner curve” is retained as a working module name from the original brief. Its expansion, sensing modality, performance requirements, and intended measurements are unknown and must be specified before hardware selection. It is not treated as an existing validated product.

## Project map

| Path | Purpose |
| --- | --- |
| `index.html` | GitHub Pages landing page and app mockup |
| `assets/chair-concept.png` | Concept render, not fabrication geometry |
| `docs/architecture.md` | System boundaries and data flow |
| `docs/assembly.md` | Conceptual assembly sequence and drawing notes |
| `docs/procurement.md` | Staged bill of materials and sourcing criteria |
| `docs/data-and-privacy.md` | Data model, export, and privacy decisions |
| `docs/safety-and-scope.md` | Non-clinical scope and research gates |
| `docs/roadmap.md` | Milestones and evidence gates |

## Run locally

Open `index.html` directly, or serve the folder with any static web server. There are no build steps or runtime dependencies. Google Fonts are optional; system fonts remain available if offline.

## Contribute

Start with an issue describing the question, intended test, safety considerations, and what evidence would change your mind. Please avoid adding personal health data, clinical claims, or unreviewed screening recommendations. See [CONTRIBUTING.md](CONTRIBUTING.md) and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

## License

Code, documentation, and original project assets are offered under the MIT License. Third-party names and marks remain with their owners. See [LICENSE](LICENSE).
