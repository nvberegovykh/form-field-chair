# Passive reflector carriage · v0.2

This module preserves the original X-adjustable reflector idea as a bench-research component. It is a passive optical/mechanical concept only; it is not a body scanner and does not perform a scan sequence.

## Arrangement

- A replaceable curved reflector sits on a short X-axis slide adjacent to each sensor pod.
- Each carriage has a captive hand lock, an engraved position scale, and travel stops.
- The reflector shape, coating, aperture, orientation, and distance are variables in a bench optical study. “Parabolic” remains a hypothesis until the sensor modality and optical path are specified.
- Left/right carriages share a mechanical datum but can be independently set to account for geometry. They do not automatically traverse the body or move while a person is seated.
- A sensor pod and passive reflector remain separate serviceable parts; either can be removed without disturbing the chair or any accessory storage.

## Test sequence

1. Fix one sensor and one reflector above an optical bench.
2. Use non-human calibration targets to compare a flat mirror and candidate curves at documented angles and distances.
3. Record source/detector geometry, band or wavelength, exposure/illumination settings, reflector surface, ambient conditions, alignment tolerance, and calibration target.
4. Repeat with a fixed mount before adding an X slide. Quantify whether adjustability improves repeatability or merely adds another alignment variable.
5. Add the manual slide only if evidence shows a useful range. Define detents, position readout, and lock repeatability from that result.
6. Keep powered or automated traversal out of the first prototype; add movement only after separate hazard, control, and human-factors review.

See the [detail drawing](../assets/reflector-detail.svg) and [layer parameter register](layer-map.md). No body-region-specific optic or clinical interpretation is defined here.
