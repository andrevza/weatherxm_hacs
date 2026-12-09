# Changelog

Notable changes to WeatherXM Gateway Local are recorded here. This project is independently maintained and is not an official WeatherXM project.

## [0.2.1b1] - 2026-12-09

**This is a beta release intended for testing. Please report any problems before the stable release.**

### Added

- Added the Station battery voltage diagnostic sensor and Station battery low diagnostic binary sensor for WG1200 firmware 0.9.x.
- Added battery readings from the existing local `/api/v1/observations` request to downloadable diagnostics.

### Compatibility

- Older firmware continues working; missing, null, invalid, stale, or unsupported battery readings remain unavailable.
- Battery values use existing polling; no additional API requests were added.
- Existing gateway device identifiers and entity unique IDs remain unchanged.

### Wind direction

- Added regression coverage for valid 0° and nonzero wind directions and for missing readings.
- The integration preserves reported valid directions and leaves missing directions unknown. The firmware correction originates from WeatherXM; this integration does not correct or substitute upstream readings.
- The beta has not yet been validated in Home Assistant against a physical gateway.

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
