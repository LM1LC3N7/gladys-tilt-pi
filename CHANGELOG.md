# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.3] - 2026-12-09

### Changed

- Trademark notice for Tilt (no logo: the Tilt terms of use forbid using its logos and trademarks without written permission)

## [0.1.2] - 2026-12-04

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.1] - 2026-10-24

### Added

- Your Tilt hydrometers in Gladys, read only, from the Tilt Pi app on your
  network (its local HTTP API, `GET /macid/all`): the address of the Tilt
  Pi, nothing else; no cloud, no Bluetooth in Gladys.
- One device per Tilt colour: the specific gravity (a sensor without unit,
  the core has none for a density) and the temperature in °C (a probe, kept
  out of the room average), converted from the °F the Tilt Pi API always
  gives; a temperature that disagrees with the Tilt Pi display is not sent.
- The "ID by MAC" mode of the Tilt Pi (`RED:aa:bb:...`); a changed MAC
  address on a colour holds its values back until the same new address is
  read twice in a row (a replaced Tilt); an address already replaced coming
  back within 24 hours (two Tilts taking turns) locks the colour, kept
  across restarts, until a single address is read alone for 24 hours and
  in enough reads (the status says only one Tilt per colour is supported).
- A Tilt Pi hearing no Tilt (`{}`) is a working Tilt Pi, not an error.
- Read every 5 minutes by default, never faster: not by the test button, a
  reconnection, a saved configuration, the Discovery tab nor a restart.
  A 429 or 5xx pauses the reads (Retry-After, else 5 minutes doubling,
  between 1 minute and 6 hours), also across a restart.
- Each reading is handed to Gladys once; a silent Tilt is never shown alive
  (nothing is sent, the status says "no recent reading"); a reading is
  current up to 3 minutes old, dated up to 15 minutes, never older (on the
  Tilt Pi clock).

[Unreleased]: https://github.com/LM1LC3N7/gladys-tilt-pi/compare/v0.1.3...HEAD
[0.1.3]: https://github.com/LM1LC3N7/gladys-tilt-pi/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-tilt-pi/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-tilt-pi/releases/tag/v0.1.1
