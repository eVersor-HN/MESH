# Changelog

## 1.9.603 — 2026-07-14

### Added
- New mesh-node logo in the app and on the home screen.
- Navigation, search and SOS translated into all 16 languages.

### Changed
- The app opens directly into the network; the intro screen is removed.
- Location access is requested at first start, so radar, SOS and rally points work from the first use.
- Radar redesigned: scan head with live range indicator, simpler filters, controls in the accent colour.
- Device identity is bound on first contact and checked on every request; the pairing comparison code is longer.
- Existing pairings are re-established once; all devices need this version to communicate.
- Pins on the radar can only be changed or removed by the device that placed them.
- The background service is classified so that current Android versions no longer stop the mesh after a few hours.
- The alarm stops after three minutes.
- Header, radar and field tools redraw only on change, which reduces load.
- Search opens the found tool directly.

## 1.9.602 — 2026-07-14

### Added
- Global search for every feature, tool and setting.
- Back navigation on every screen.

### Changed
- Navigation uses five fixed sections (Map, Chat, Community, Tools, More) instead of the radial menu.
- SOS is in the header and reachable from every screen.
- Chat is split into open sector and direct messages; Community holds forum, market and polls.
- License: the unmodified APK may be passed on free of charge. Selling, modifying and reverse engineering remain prohibited.

### Removed
- Arcade mini-game.

## 1.9.601 — 2026-07-05

### Changed
- The unit converter shows unit names (pound, ounce, inch, nautical mile, cup, gallon, knots, hectare and others) in all 16 languages; symbols such as kg, psi and km/h stay international.

## 1.9.600 — 2026-07-05

### Changed
- Larger buttons in the quick-navigation menu.

### Fixed
- The autostart row under Settings → Background & Alarms is translated in all 16 languages instead of always German.

## 1.9.599 — 2026-07-04

### Added
- Section About & Authenticity under Settings → System: author, official repository and signing fingerprint of the running build.

### Changed
- Network hardening; resource use in file transfer is bounded.
- The microphone guard handles restarts and missing permission.
- Release build hardened against tampering and analysis.

### Fixed
- The alarm timer keeps ringing in power-save mode and shows over the lock screen. Android 14 and newer: allow the full-screen notification permission when asked.
- Alarm and SOS notifications no longer conflict.

## 1.9.598 — 2026-06-28

### Added
- First published build.
