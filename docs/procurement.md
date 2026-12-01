# Procurement register

This is a staged sourcing plan, not a verified shopping cart. See the [prototype pricing estimate](pricing-estimate.md) for sourced reference prices and explicit fabrication allowances. Vendor availability, specifications, price, certifications, and support can change. Confirm each datasheet and intended use before purchase. No selected sensor has demonstrated cancer-screening performance.

| Stage | Item | Candidate class / selection criteria | Qty | Status |
| --- | --- | --- | ---: | --- |
| 0 | Rated chair base | Commercial ergonomic base with documented load rating; do not modify until engineering review | 1 | Select to fit user population |
| 0 | Human-factors mockup stock | Plywood, cardboard, foam, adjustable clamps; no participant sensing | 1 set | Buy locally |
| 1 | Rail stock | Aluminum extrusion or CNC plate; corrosion-resistant, documented section properties | 1 set | Size after envelope study |
| 1 | Linear motion | Manual or low-speed guarded stage, end stops, hard limit switches, manual release | 1 | Compare after optical bench design |
| 1 | Reflector / optics | Coated reflector or optical element specified by wavelength, curvature, surface quality | 1+ | **Unspecified** pending modality |
| 1 | Posture / geometry camera | [Luxonis OAK-D Lite](https://docs.luxonis.com/hardware/products/OAK-D%20Lite) is one off-the-shelf stereo-depth candidate for seat-position and geometry experiments. It combines stereo monochrome cameras and a color camera over USB. Treat image capture as sensitive; test only with a calibration target first. It is not a cancer sensor. | 2 | Candidate only; verify field of view at intended close distance |
| 1 | Low-rate wireless telemetry MCU | [Espressif ESP32-S3-WROOM-1](https://www.espressif.com/en/products/socs/esp32-s3/) is a commodity 2.4 GHz Wi-Fi / BLE module candidate for pod health, session markers, and small metadata packets | 2 | Development candidate only; not a medical-grade radio or validated sensor |
| 1 | Sensor modules | Non-ionizing optical modules with raw-data access, fixed exposure controls, calibration support, documented interface, and vendor lifecycle info | 2–4 | **KAT definition required** |
| 1 | Calibration targets | Traceable reflectance/color/geometry targets appropriate to chosen modality | 1 set | Select with sensor |
| 1 | Edge compute | [Raspberry Pi 5](https://www.raspberrypi.com/documentation/computers/sbcs.html) is a candidate edge controller for an early USB 3 bench prototype; assess thermals, enclosure, power, and encrypted storage before chair integration | 1 | Candidate only; select after module interface |
| 1 | Power | Certified isolated low-voltage supply sized to measured loads, fused distribution, accessible power-off | 1 set | Electrical review required |
| 1 | Enclosures/connectors | Keyed low-voltage connectors, strain relief, grounded/shielded enclosure as required | 1 set | Select after wiring design |
| 1 | Accessory caddies | Removable three-well arm-end organizers, sealed empty demo vessels, washable liners | 2 | Dry storage only; no liquid ports |
| 1 | Lower storage drawer | Removable divided organizer for sealed, user-owned water/gel containers | 1 | Storage only; no dispensing/pumping path |
| 1 | Phone holders | Mechanical clamp with optional removable low-force magnet puck | 2 | Verify phone/implant compatibility; remove magnet option when unsure |
| 2 | Clinical-device parking | Separate vendor-approved stand/dock for a device selected by a responsible care team | As required by care site | Not supplied, electrically isolated, no control/data/fluid connection to chair |
| 1 | Fabrication | CNC rail fixtures, printed non-structural pod shells, upholstery panels | 1 set | Local mid-scale vendors |
| 2 | Safety instrumentation | Force gauge, multimeter, lux meter, temperature logger, displacement gauge as risk assessment requires | 1 set | Lab resources may substitute |

## Purchase gates

1. Define each signal and measurement claim before naming a module.
2. Request manufacturer datasheet, interface documentation, calibration method, eye/skin exposure limits, firmware support period, and data retention policy.
3. Prefer components with raw-data access and explicit license terms; avoid black-box “cancer detection” claims.
4. Assess electrical, optical-radiation, mechanical, cleaning, cybersecurity, and supply-chain risks.
5. Record supplier, SKU, revision, quotation date, lead time, and approved alternative in a future `hardware/bom.csv`.

Do not buy modules solely because they are marketed as health, AI, or wellness sensors.

The candidate camera and compute board are listed only for spatial positioning, geometry, and acquisition-control experiments. Their presence does not validate a clinical signal. Confirm vendor specs, lifecycle, data access, licenses, and current availability directly before ordering.

The Wi-Fi module is limited to non-critical metadata in an initial bench prototype. Wireless links reduce cross-chair data cabling but do not improve optical precision. If the selected sensor needs raw high-rate capture or tight synchronization, use its documented acquisition interface and a shared time reference; evaluate wireless separately for packet loss, latency, coexistence, security, and electromagnetic compatibility. FDA describes these as system-level considerations for wireless medical devices. Clinical devices are not to be procured as chair components; model and mounting decisions belong to the responsible clinical engineering team and the product manufacturer.
