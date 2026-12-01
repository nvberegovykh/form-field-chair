# Body layer and parameter register · v0.2

The layer map is a **research acquisition map**, not a map of cancer, lesions, organs, or treatment targets. The current app uses synthetic data only. Region coverage does not establish clinical significance.

## Coordinate convention

- Origin `A0`: seat center projected to floor along the chair centerline.
- `X`: left/right across the seated person's frontal plane; positive is the user's left.
- `Y`: floor-to-crown vertical axis.
- `Z`: anterior/posterior depth, positive toward the user's front.
- Each module reports its own pose in `A0` coordinates and its transform revision. Measurements are not combined unless the transform and calibration pass defined quality gates.

## Layers and parameters

| Layer | Region / role | Minimum record fields | Missing-data reason |
| --- | --- | --- | --- |
| L0 Position envelope | Seat/back alignment, head and foot clearance, posture class | chair revision, seat height, head-reference gap, foot-reference gap, posture protocol, position quality flag | posture not repeatable; reference occluded; user opted out |
| L1 Surface coverage | Protocol-defined exterior regions: head/neck, left/right upper limb, anterior torso, lateral torso, lower limb | region code, side, sensor ID, coverage fraction, timestamp window, coordinate transform, calibration ID | clothing/occlusion, movement, sensor unavailable, consent limit |
| L2 Optical signal | Only after a modality is named and bench-verified | modality, wavelength/band, exposure or illumination setting, gain, frame rate, integration time, units, raw-data checksum, preprocessing revision | saturation, low signal, motion, packet loss, calibration fail |
| L3 Geometry / motion | Relative pose and acquisition repeatability | module pose, range estimate, transform covariance, motion flag, time sync offset, sample drop count | range invalid, sync uncertainty, view occlusion |
| L4 Device / environment provenance | Device identity and ambient acquisition context | model, serial pseudonym, firmware, calibration date, module temperature, ambient temperature, ambient illumination, radio link quality | sensor status error, ambient monitor unavailable |
| L5 Session / export | User and protocol context | pseudonymous session ID, protocol version, local timestamp/time zone, consent flag, export choices, review timestamp | withdrawn, interrupted, export not reviewed |

The exact region set, modality-specific fields, units, and calibration limits must be set by the research protocol after sensor selection. Do not infer omitted values. `null` means not recorded, never zero.

## Quality and wireless fields

For each pod record RSSI or vendor link-quality indicator, packet loss, retransmission count if exposed, monotonic capture timestamp, wall-clock timestamp, clock offset to reference, buffering duration, and reconnect event. These characterize communications; they do not measure sensor accuracy. If synchronization exceeds the modality's verified tolerance, mark the paired capture incomplete and exclude it from repeatability summaries.

## Example export

See [`report-schema.json`](report-schema.json) for a synthetic JSON shell. Before any health-service report is designed, agree with the receiving service on purpose, units, provenance, retention, consent, human review, and any interoperability profile. Nothing is sent by the current demo.
