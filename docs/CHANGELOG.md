# Changelog

All project updates are recorded here, newest first. Only changes that have actually been added or verified should be described as completed.

## 2026-12-17 — Game package documentation

### Added
- Restored the repository README to English.
- Documented the supplied Windows game's campaign, upgrades, achievements, profile, friends, languages, and save locations.
- Added a `Game/` folder guide and the executable's SHA-256 checksum.
- Updated the friends documentation using the manual included in the Windows package.

### Still pending
- Upload the Windows executable binary to the repository. The current GitHub connector can commit text files but does not support raw binary file uploads; the prepared ZIP package can be uploaded through GitHub's web interface.
- Obtain the editable Python source and assets.
- Investigate and fix the reported timer display issue in Gabe Newell mode.
- Build and test a new Windows executable after source changes become possible.

## 2026-12-17 — Initial repository documentation

### Added
- Added a dedicated `docs/` section for bugs, feature requirements, and roadmap.
- Documented the expected Gabe Newell mode digit-masking behavior, including the timer.
- Documented the source files required for safe modification.
