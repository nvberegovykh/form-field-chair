# System architecture

## Intent

Explore whether a familiar seated posture can support repeatable, non-invasive optical observations under controlled conditions. This is a systems hypothesis, not evidence of an effective cancer screening method. The concept starts with engineering repeatability and data provenance.

## Blocks

1. **Furniture structure:** base, seat, back, adjustable supports, removable shell panels. Structural safety and ergonomic fit must be assessed independently of sensing.
2. **Carrier rail:** adjustable frame around a seated person. The illustrated loop is conceptual; an engineer must define accessible entry, pinch clearances, load paths, adjustability, and emergency release.
3. **Sensor pods:** replaceable modules with documented modality, wavelength/energy, field of view, calibration, firmware, and data interface. No module is approved or selected yet.
4. **Reflector carriage:** an X-translation positioning stage for a curved reflector/optical path concept. Optical bench tests must establish its purpose, alignment tolerance, and whether it provides useful information.
5. **Edge computer:** captures timestamps and module metadata, buffers research data locally, and exposes an explicit export action. The first prototype should use synthetic or calibration-target data.
6. **Companion app:** session metadata, layer/region registry, device status, provenance, and user-controlled export. Do not show disease labels, risk scores, or treatment advice.

## Data flow

`module → local acquisition service → calibration/provenance record → local session store → user-reviewed export`

No cloud, account, or provider integration is included in v0.1. A future health-system connection needs explicit consent, minimum necessary data, authentication, an agreed interoperability profile, audit logs, retention controls, and clinical/regulatory review. FHIR is a possible later exchange standard, not an implemented integration or a reason to send unvalidated signals to a medical record.

## Open engineering questions

- What exactly does “KAT scanner curve” mean? What modality, target, range, resolution, and vendor/API?
- Which optical signal is measured and why could it be repeatable or clinically relevant?
- Is the reflector for illumination, collection, polarization, or another optical geometry?
- What range of body sizes, postures, clothing, and accessibility needs must fit?
- What calibration artifacts, ambient-light controls, and motion checks are required?
- What evidence supports each proposed body region and longitudinal parameter?

## Non-goals for this concept

Autonomous cancer screening, diagnosis, treatment, triage, replacing standard screening, medical-record write-back, remote monitoring, and collection of real patient data.