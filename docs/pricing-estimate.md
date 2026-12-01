# Prototype pricing estimate

**Planning estimate, USD, checked 2026-12-01.** This is a single non-clinical prototype budget, not a vendor quote, shopping cart, sale price, or manufacturing cost. Allowances cover small-quantity sourcing and one-off CNC/printing; regional tax, freight, import duties, and rework are excluded.

## Headline estimate

| Build scope | Planning range | Includes |
| --- | ---: | --- |
| Geometry / electronics bench stack | **$850–$1,200** | Two depth cameras, one edge computer, two low-rate MCU development boards, basic power/storage/cabling, and calibration-target allowance |
| Chair prototype materials and outsourced fabrication | **$2,450–$7,550** | Rated chair core, foundation/rail machining, passive reflector carriages, silicone lattice-panel tooling/materials, cushions/accessories, enclosure/wiring, and one-off fabrication setup |
| One-off prototype subtotal before contingency | **$3,300–$8,750** | Bench stack plus furniture/fabrication allowances |
| 20% planning contingency | **$660–$1,750** | Iteration, shipping variability, and scrap allowance |
| **Parts + outsourced fabrication budget** | **$4,000–$10,500** | Rounded planning range; excludes engineering labor and validation |
| Optional engineering labor allowance | **$4,500–$18,000** | 60–120 hours at an assumed $75–$150/hour; replace with local quotes |
| **Fully burdened one-off study** | **$8,500–$28,500** | Materials, outside fabrication, contingency, and the labor allowance above |

These ranges are intentionally broad because the chair has no released CAD, rated structure, chosen scan modality, sensor performance requirements, or manufacturing quote. They should not be treated as a production unit cost.

## Priced and estimated line items

| Item | Qty | Low | High | Basis |
| --- | ---: | ---: | ---: | --- |
| Luxonis OAK-D Lite geometry cameras | 2 | $538 | $538 | Vendor listing at $269 each, checked on the estimate date. Geometry/posture experiments only. |
| Raspberry Pi 5, 4 GB | 1 | $110 | $110 | Manufacturer product brief list price. 4 GB selected as an early controller allowance; reassess workload and market pricing before purchase. |
| ESP32-S3 DevKitC development boards | 2 | $26 | $34 | $13–$17 each based on the linked Mouser listing and Espressif reference price. Development boards only. |
| Power, storage, USB/data cables, hubs, connectors | 1 lot | $100 | $250 | Planning allowance; interface and power budget are not designed. |
| Calibration targets | 1 set | $75 | $250 | Planning allowance; final target depends on the selected measurement modality. |
| Rated commercial chair core | 1 | $300 | $800 | Planning allowance; select a model with documented load rating and suitable adjustment range. |
| Symmetric foundation, carrier rail, brackets, CNC machining | 1 lot | $500 | $1,500 | Planning allowance; no structural drawings or supplier quote exist. |
| Manual X reflector carriages and passive optics | 2 | $200 | $600 | Planning allowance; optical curve, coating, aperture, and tolerances remain open. |
| Silicone gyroid panels, moulds, and material waste | 1 lot | $500 | $1,800 | Planning allowance for coupons, tooling, small batches, and rejects; not inferred from a bulk silicone price. |
| Cushions, arm caddies, lower drawer, phone clamps, leg/foot support | 1 lot | $300 | $900 | Planning allowance for off-the-shelf and locally fabricated parts. |
| Compute enclosure, low-voltage distribution and wiring | 1 lot | $150 | $450 | Planning allowance; no electrical/thermal design is released. |
| Printing, CNC setup, finishing and assembly fixtures | 1 lot | $500 | $1,500 | One-off outside-fabrication allowance; obtain local quotes against released drawings. |
| **KAT sensor module(s)** | TBD | **Not priced** | **Not priced** | “KAT scanner curve” is not sufficiently defined to identify a real product, modality, quantity, or specification. |
| Clinical infusion, catheter, feeding, or life-support equipment | Excluded | **Not priced** | **Not priced** | Separate manufacturer-selected systems; not chair components and not integrated by this concept. |

The item allowances above are rounded planning values and may not sum exactly to the rounded budget bands. The known camera, compute, and MCU prices form a reference floor; all custom mechanical, elastomer, and fabrication costs remain estimates.

## Price references

- [Luxonis OAK-D Lite store listing](https://shop.luxonis.com/products/oak-d-lite-1?RGB+Camera+Focus=Fixed-focus) — $269 per unit at the time checked.
- [Raspberry Pi 5 product brief](https://pip-assets.raspberrypi.com/categories/892-raspberry-pi-5/documents/RP-008348-DS-10-raspberry-pi-5-product-brief.pdf) — current manufacturer list prices by RAM option; 4 GB listed at $110.
- [Mouser ESP32-S3-DevKitC-1 listing](https://www.mouser.com/ProductDetail/Espressif-Systems/ESP32-S3-DEVKITC-1-N16R8?qs=Imq1NPwxi75eb%252B4MbE%252BQ4A%3D%3D) and [Espressif DevKit reference](https://www.espressif.com/en/products/devkits/esp32-s3-series/esp32-s3-devkitc-1) — board variants/reference prices around $13–$17; confirm variant and stock at order time.
- [Smooth-On Ecoflex 00-30 product information](https://www.smooth-on.com/products/ecoflex-00-30/) — product sizes and material information only. No specific kit-price assumption is used for the moulded gyroid allowance.

## What this does not include

No clinical sensor or diagnostic capability is priced. The candidate depth cameras are for geometry/posture experiments; they are not a cancer sensor. No therapy-device hardware, patient-specific modifications, clinical engineering, regulatory work, human-subject study, cybersecurity assessment, structural certification, cleaning validation, insurance, or commercial support is included. Wireless is treated as a data-cabling choice, not an accuracy upgrade.

Before procurement, confirm quantities, current prices, stock, shipping, duties, ratings, and revisions with the suppliers. Update this estimate when the modality, CAD, manufacturing route, and engineering quotes are available.
