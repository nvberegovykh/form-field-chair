# FORM / FIELD system architecture · v0.2

**Status:** concept design. No medical-device integration is implemented. All dimensions and interfaces below are study targets, not approved specifications.

## Design intent

Organize a seated research workflow around visible human clearances, replaceable paired sensor pods, a low-back compute bay, a symmetric foundation, and a local-first record. The user can enter and exit without moving a pump, reservoir, cable bundle, or scanner arm. The concept does not deliver treatment and does not decide clinical care.

## Functional blocks

| Block | Location | Responsibility | Boundary |
| --- | --- | --- | --- |
| Foundation / spine | Centerline below seat | Stable interface between the rated chair chassis, seat, foot support, and service bay | Must be engineered and tested for load, tipping, fatigue, and floor stability |
| Silicone gyroid shell | Seat/back outer panels | Removable, cleanable tactile lattice over the chassis | Silicone is assumed from “silicon”; it is not a rated primary load path in v0.2 |
| Bilateral sensor pods | Left and right rail, outside personal space | Hold independently characterized sensing modules at repeatable positions | Wireless data link; no treatment-device control |
| Sensor carrier | Symmetric open arc | Maintains pod mount coordinates and allows clinician/researcher adjustment | Manual adjustment only in this concept; no moving scan cycle |
| Compute bay | Low back, rear centerline | Time-stamped acquisition, local buffering, calibration/provenance, user-reviewed export | No autonomous interpretation, no remote control of other devices |
| Head/foot references | Above crown and between feet | Non-contact positioning references and geometric calibration | Passive targets only; no beam, irradiation, or body contact |
| Accessory trays | Armrest ends | Phone clamp, capped storage bays, labels, removable liners | Dry storage only; no liquid ports or tubing connection |
| Lower drawer | Beneath seat | Segregated storage for sealed, user-owned water/gel containers | No pumps, fluid routing, food dispensing, or connection to the body |
| Clinical devices | Separate manufacturer-supplied units | If a care team later approves, may be parked on a separate docking surface | Remain independently powered, configured, monitored, and controlled under their own labeling |
| Companion app | Phone or local display | Session context, layer coverage, module health, provenance, export | Synthetic demo only; no clinical score or provider write-back |

## Data and timing

```text
left pod ── Wi-Fi ──┐
                    ├── local compute (rear low bay) ── local store ── reviewed export
right pod ─ Wi-Fi ──┘
                         └── wired trigger/time reference when the chosen sensors require it
```

Wireless removes a data cable across the open sides. It does not remove the rail, mount, power source, thermal needs, or calibration geometry. Nor does radio connectivity make a measurement more precise. Precision depends on sensor physics, optics, mounting repeatability, calibration, timing, motion control, and validation. Use Wi-Fi for non-critical data transfer after coexistence testing; where synchronized capture matters, use a shared time reference or wired trigger and compare against wireless timestamps.

The sensor pod must retain locally if the link drops. The session marks missing packets, timestamp uncertainty, signal quality, and recovery. It never silently treats incomplete data as complete. Avoid streaming identifiable video by default; prefer derived geometry where possible, explicit consent, and deletion controls.

## Mechanical interface concept

- Pair of mirrored, quick-release pod mounts keyed left/right.
- Dovetail or captive T-slot interface on the open carrier rail, with a hand-lock and witness scale.
- Compute module attached to the rear spine on vibration-isolating standoffs; accessible without removing upholstery.
- Armrest trays use removable dry caddies with three wide, capped storage wells; no fluid connectors.
- Phone holder accepts a removable mechanical clamp. A magnetic puck is an optional accessory only after checking the phone and the user's implanted-device guidance.
- Leg support pivots on a mechanical lock; foot reference target mounts between, and clear of, the feet.
- Head clearance reference is an overhead passive target. It does not contact the user and is not an emitter.

See [drawing index](drawings.md), [layer map](layer-map.md), and [assembly concept](assembly.md).

## Interoperability boundary

No chair API can program, start, stop, silence alarms, or change a clinical device. No port, catheter, infusion line, feeding line, or reservoir connects to the chair. The only future interoperability candidate is user-authorized export of non-interpreted research records after partner, security, privacy, regulatory, and clinical workflow review. A vendor's wireless capability is not proof of compatibility with this chair or its network.

FDA guidance identifies wireless selection, quality of service, coexistence, security, and electromagnetic compatibility as device-system considerations. FDA also defines device interoperability in terms of safe, secure, effective information exchange. Those are future engineering gates, not features this prototype has passed. See [FDA wireless medical device guidance](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/radio-frequency-wireless-technology-medical-devices-guidance-industry-and-fda-staff) and [FDA medical device interoperability](https://www.fda.gov/medical-devices/digital-health-center-excellence/medical-device-interoperability).
