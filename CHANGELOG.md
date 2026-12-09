# Changelog

Notable changes to WeatherXM Gateway Local are recorded here. This project is independently maintained and is not an official WeatherXM project.

## [0.2.1] - 2026-12-09

Stable release following successful testing of beta `v0.2.1b1`.

### Added

- Added the **Station battery voltage** diagnostic sensor and **Station battery low** diagnostic binary sensor for WG1200 firmware 0.9.x.
- Added battery measurements from the existing local `/api/v1/observations` request to downloadable diagnostics.

### Improved

- Added independent validation for station battery voltage and low-battery status. Missing, null, invalid, stale, zero, and unsupported readings remain unavailable; the two measurements do not invalidate each other.
- Added wind-direction regression coverage for valid 0° and nonzero values, and missing readings. The integration preserves values reported by the API; the firmware correction was made upstream by WeatherXM.

### Compatibility

- Older firmware without battery fields remains supported, with the battery entities unavailable.
- No additional API polling was introduced, and existing diagnostic entity defaults are unchanged.
- Existing gateway device identifiers and entity unique IDs remain unchanged.
- Voltage is displayed in volts; no battery percentage or remaining-life estimate is provided. Some WS1001 revisions may not report voltage.

### Validation

- Automated validation passed: 83 tests, Ruff checks, and Home Assistant hassfest.
- Live testing passed with Home Assistant Core 2026.12.1, integration beta 0.2.1b1, WG1200 firmware 0.9.4-g68681d6, and API 1.0.0. The test observed 2.90 V, a Normal low-battery state, and 52° wind direction; the battery values matched the local API and the wind-direction sensor and native weather bearing agreed. Existing weather sensors and diagnostics continued updating, no excessive Activity entries were observed, and downloadable diagnostics were reviewed for redaction.

## [0.2.0] - 2026-11-03

### Added

- Optional estimated weather conditions from local station readings. The default condition remains Unknown; cloud-dependent conditions are not inferred.
- Gateway Visit link and expanded device metadata.
- Downloadable, privacy-redacted diagnostics and additional gateway, station, and SD-card diagnostics.
- Independent integration branding.

### Changed

- Frequently changing diagnostic entities, including Latest observation, uptime, counters, and packet age, are disabled by default to reduce Activity and Recorder noise.
- Documented the WeatherXM WG1200 firmware update path and compatibility caution.

## [0.1.0]

### Added

- Initial local WG1200 integration with manual and Zeroconf setup, weather measurements, native weather entity, and gateway diagnostics.
