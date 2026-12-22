# Changelog

All notable changes to **Simon Says — Arduino Game** are documented in this file.

**Built by Nabin** · Author: **Muhammad Nabin**

## [Mark 1.0.0] - 2026-12-23

### Added

- First organized GitHub release of the existing Arduino Nano Simon Says game.
- Professional README with:
  - **Built by Nabin** branding
  - Verified feature list from the sketch
  - How-to-play instructions
  - Exact pin map from `arduino_code/simon_says.ino`
  - Component list and documented 18650 / TP4056 / MT3608 power system
  - Sketch upload instructions
  - Repository structure
  - Build gallery using the existing photos and diagram
  - Battery-safety and documentation-accuracy notes
- `CHANGELOG.md` for release history.
- `.gitignore` for common Arduino build outputs and operating-system files.

### Changed

- Replaced the previous MIT License with the custom **Built by Nabin Attribution Licence** for Mark 1.0.0 and future versions/distributions from this repository. Use, copying, modification, and distribution — including commercial use — are permitted only with clear visible credit (**Built by Nabin**, original author **Muhammad Nabin**) retained; claiming original authorship or removing/obscuring credit and notices is not permitted. Copies lawfully obtained earlier under the MIT License retain their MIT rights.

### Clarified
- The current sketch implements four game buttons; it does not implement a separate music button.
- The included circuit diagram is an early prototype reference and does not exactly match the final sketch pin map.
- The TP4056 module visible in the build photo uses a USB-C connector.

### Existing project included in this release

- Arduino Nano Simon Says game sketch in `arduino_code/`
- Four colour buttons and LEDs, three life LEDs, and buzzer feedback
- Growing random sequence with increasing playback speed
- Custom linked-list sequence storage
- Build photos and early circuit diagram in `docs/`

> Mark 1.0.0 is a repository-organization and documentation release. It does not claim a new hardware test or a compiled firmware binary.
