# Digital service coverage plan

Repository: badrpk/Voltara

This is a proposed service inventory. Entries are not verified implementations or a measured popularity ranking. Check existing code before adding functionality.

| ID | Product | Service | Status |
|---:|---|---|---|
| 61 | Bijli | Solar equipment search | Proposed |
| 62 | Bijli | Battery comparison | Proposed |
| 63 | Bijli | Inverter quotes | Proposed |
| 64 | Bijli | Installer discovery | Proposed |
| 65 | Bijli | Energy estimate | Proposed |
| 66 | Bijli | Equipment warranty | Proposed |
| 67 | Bijli | Roadside energy request | Proposed |
| 68 | Bijli | Meter reading | Proposed |
| 69 | Bijli | Energy delivery quote | Proposed |
| 70 | Bijli | Supplier profile | Proposed |

## Delivery checks

- Map each service to its existing screen, API and owner. Record gaps before implementation.
- Use selection controls and sensible defaults where possible. Request only data needed for the action.
- Verify success, empty, loading, error and permission states. Test each actionable control on Android and against a test backend.
- Protect private data and validate authorization on the server. Confirm any required provider credentials and regulatory approvals before enabling a service.
- Mark a service available only after its end-to-end tests pass.

## Research basis

The inventory is a curated planning selection informed by [Google Play categories](https://support.google.com/googleplay/android-developer/answer/9859673) and [Fiverr marketplace categories](https://www.fiverr.com/cp/explore-marketplace). It is not a ranked usage dataset.
