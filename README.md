# Gabe's Nightmare: The Number 3

A Steam-inspired clicker / humorous horror game project.

## Project status

This repository currently contains the project overview and development documentation. The editable Python source and a newly built Windows executable have not yet been added.

## Planned fixes and features

- In **Gabe Newell mode**, display every visible digit `3` as `?`, including the timer. This is a presentation-only rule: game values, elapsed time, scores, prices, and save data must remain numeric and unchanged.
- Restore a local friends list: add by nickname, prevent duplicates, list saved friends, remove entries, and persist the list between launches.
- Do not display fake online statuses. Real online/offline presence and joining friends require a server or online service.
- Preserve the recognizable Steam-inspired palette: `#171a21`, `#1b2838`, `#2a475e`, `#a3cf06`.

## Repository structure

- `docs/` — changelog, known issues, feature requirements, and roadmap.
- `source/` — original Python source and assets should be added here when available.
- `Game/` — Windows builds and checksums can be stored here when added.

## Documentation

- [Changelog](docs/CHANGELOG.md)
- [Known issues and Gabe mode timer bug](docs/BUG_REPORTS.md)
- [Friends feature requirements](docs/FRIENDS_FEATURE.md)
- [Development roadmap](docs/ROADMAP.md)
- [Source files needed](source/README.md)

## Important source note

The previously uploaded file named `GabeNightmare.py` was identified as a PyInstaller-packaged Windows executable, not a text-based Python source file. Renaming an EXE to `.py` does not convert it into source code. See [source/README.md](source/README.md).

## Current browser prototype

The redesigned browser interface is a separate prototype, not a replacement for the Windows executable. It should not be described as a new Windows build.
