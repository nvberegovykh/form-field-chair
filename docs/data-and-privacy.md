# Data and privacy

## Current demo

The interface uses illustrative labels and a synthetic chart encoded in static files. Clicking “New session” changes a timestamp in the current page only. Nothing is sent to a server or saved after reload. The “body map” is a generic diagram and is not an image or scan of a person.

## Research record proposal

A future local record should separate:

- **Session context:** pseudonymous participant code, device ID, timestamp/time zone, posture, garment/context, ambient conditions, operator consent state.
- **Module provenance:** hardware revision, firmware, calibration artifact/date, parameters, exposure settings, quality flags.
- **Region/layer registry:** anatomical region label and coordinate convention, acquisition protocol version, coverage/completeness, missingness reason.
- **Signal files:** raw and derived data stored separately, cryptographic checksum, units, preprocessing version, no clinical interpretation.
- **Export manifest:** selected files, format/schema version, destination, user confirmation, export timestamp.

Collect no name, date of birth, location, or contact details unless a reviewed protocol justifies it. Keep the re-identification key separate from measurements. Set retention/deletion rules before any real data collection.

## Defaults before real data

- Local encrypted storage, least privilege, secure boot/updates, and a documented threat model.
- Clear on/off indicators; no hidden capture or automatic upload.
- Consent per study, withdrawal path, delete/export controls, access logs, and breach response.
- No third-party analytics, ad trackers, or remote model inference.
- A security review, privacy review, and approved research protocol before collection.

## Provider integration

There is no provider integration in this prototype. A later interface should export a user-reviewed report with device/protocol provenance and an explicit “research measurement, clinical significance unknown” statement. Any EHR/FHIR workflow must be agreed with a health service and reviewed for privacy, security, interoperability, clinical workflow, and applicable regulation before activation. Avoid sending high-volume raw data to a chart by default.