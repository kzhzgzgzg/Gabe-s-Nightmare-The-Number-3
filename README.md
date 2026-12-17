# Gabe's Nightmare: The Number 3

A Steam-inspired clicker with a humorous horror atmosphere.

## Game overview

Help Valve solve the mystery of the number 3. Complete five campaign chapters and earn **3,333,333 points** so Valve can finally release Half-Life 3.

- Estimated play time: 2–3 hours.
- Languages: Russian and English (switch between RU / EN in the game header).
- Platform: Windows 10/11 x64.
- Python is not required to run the Windows executable.

## Game features

- **Gabe Newell mode:** every visible digit `3` in the interface is replaced with `?`. The game manual says the curse is lifted after the first chapter.
- **8 upgrades:** Steam Server, Developer, Gabe's Gaming Mouse, Employee Gabe, Valve Coffee Machine, Steam Moderator, Steam Deck Production Line, and Half-Life 3 Hype Train.
- **5 campaign chapters:** from The Secret of Three (333 points) to Half-Life 3 (3,333,333 total points).
- **12 achievements** with automatic unlock notifications.
- **Player profile:** edit nickname, status, and profile picture.
- **Friends:** add friends by nickname; friend lists, codes, and avatars are saved locally.
- **Autosave:** progress is saved periodically and after important actions.

## Repository status

The repository includes project documentation. The Windows executable is supplied in the companion upload package under `Game/GabeNightmare.exe`; it still needs to be added to this GitHub repository as a binary file through GitHub's web upload interface.

The editable Python source has not been supplied. The file previously named `GabeNightmare.py` is actually a Windows PE32+ executable packaged with PyInstaller, not a Python source file. See [source/README.md](source/README.md).

## Repository structure

- `Game/` — Windows build, manual, license, third-party notices, and checksum.
- `docs/` — changelog, known issues, feature notes, and development roadmap.
- `source/` — original Python source and assets, when available.

## Documentation

- [Changelog](docs/CHANGELOG.md)
- [Known issues](docs/BUG_REPORTS.md)
- [Friends feature](docs/FRIENDS_FEATURE.md)
- [Roadmap](docs/ROADMAP.md)
- [Source files required](source/README.md)

## Save files

The game manual identifies these save locations:

```text
%APPDATA%\\GabeNightmare\\save.json
%APPDATA%\\GabeNightmare\\avatar.png
```

## Important

This project is a free fan-made parody. Steam, Valve, and Half-Life are trademarks of Valve Corporation. The game is not affiliated with or endorsed by Valve. See the included game license and third-party notices.
