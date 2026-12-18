# Demon's Souls Ultimate Trainer

**Windows Trainer & Save Editor for Demon's Souls Remake on KytyPS5**

Public Beta · Windows x64 · Offline Single-player

[**Download Trainer**](https://github.com/usamathaer33-arch/Demons-Souls-Ultimate-Trainer/releases/tag/v1.1.0-beta.1) | [Report an Issue](https://github.com/usamathaer33-arch/Demons-Souls-Ultimate-Trainer/issues)

---

## Overview

Demon's Souls Ultimate Trainer brings gameplay modifiers, item management and save editing together in a dedicated Windows application.

It features a dark Obsidian interface, searchable item catalogs and separate workflows for live gameplay and save-copy editing.

## Screenshots

Interface screenshots from the V1.1 Polished RC retained in the Public Beta. Character and inventory examples use synthetic test data.

### Trainer

![Trainer](screenshots/01-trainer.png)

### Item Spawner

![Item Spawner](screenshots/09-save-copy-catalog.png)

### Player Editor

![Player Editor](screenshots/04-player-editor.png)

<details>
<summary>More screenshots</summary>

### Dashboard
![Dashboard](screenshots/02-dashboard.png)

### Live Item Spawner
![Live Item Spawner](screenshots/03-item-spawner.png)

### Equipment
![Equipment](screenshots/05-equipment.png)

### World Editor
![World Editor](screenshots/06-world-editor.png)

### Save Manager
![Save Manager](screenshots/07-save-manager.png)

### Settings
![Settings](screenshots/08-settings.png)

### Infinite Items & Ammo
![Infinite Items & Ammo](screenshots/10-infinite-items-mode.png)

</details>

---



## Features

| Feature | Status |
|---|---|
| Untouchable | Available |
| Infinite Stamina | Available |
| Infinite Items & Ammo | Separate launch required |
| Live Souls Editor | Available |
| Item Spawner | Available with restrictions |
| Character Attribute Editor | Save copy |
| Inventory & Storage | Save copy |
| World & Character Tendency | Save copy |
| Save Export & Recovery | Available |
| Automatic Mana Refill | Not Available Yet |
| Infinite MP | Not Available Yet |

## Item Catalog

- 2,291 reference entries
- 2,149 creatable save-copy entries
- 411 live-eligible items

Individual gameplay verification does not cover every catalog entry.

## Compatibility

- Windows x64
- KytyPS5 v20261120
- Demon's Souls Remake
- Title ID: PPSA01341
- Game version: 01.007.000
- Microsoft Visual C++ v14 x64, version 14.44.35211 or newer

## Download

Visit the [Releases page](https://github.com/usamathaer33-arch/Demons-Souls-Ultimate-Trainer/releases) and download:

**ULTIMATE_V1_1_QUALIFICATION_01.zip**

No separate Python installation is required.

## Getting Started

1. Install the [Microsoft Visual C++ Redistributable](https://aka.ms/vc14/vc_redist.x64.exe) if required.
2. Verify the downloaded archive against SHA256SUMS.
3. Extract all files into a private local folder.
4. Back up your saves.
5. Run START_ULTIMATE_QT.exe.
6. Configure your existing emulator and game paths.

Read the release documentation before using live modifiers or save-editing features.

## Important Limitations

- Intended exclusively for offline single-player use.
- Infinite Items & Ammo requires a separate Trainer-managed launch and may increase inventory beyond carrying capacity.
- Item Spawner requires refill mode to be disabled and free Item Burden to be entered manually.
- Do not repeat an uncertain item request.
- Edited saves are exported separately.
- The launcher is unsigned.
- Independent-machine and additional gameplay acceptance tests remain deferred.
- A previous acquisition persisted but produced an unexplained inventory reconciliation mismatch.

## Beta & Security Notice

This is an experimental public beta, not a stable release.

The current build passed 41 automated tests and disconnected Windows startup checks. An ESET scan of the named ZIP reported zero detections on December 15, 2026. This does not establish complete security or guarantee compatibility.

Use trusted local saves, private application and temporary directories, and maintain verified recovery backups.

See the release notes for further acceptance and security limitations.

## Third-Party Components

This project incorporates components from:

- Qt, PySide6 and Shiboken
- sekhnat/des-save-editor
- labanmne
- Lucide
- Feather
- Other third-party contributors

See THIRD_PARTY_NOTICES.md and the included licenses for applicable terms.

Corresponding LGPL library sources and replacement instructions are available alongside the application in GitHub Releases.

## Feedback & Support

Report reproducible problems through [GitHub Issues](https://github.com/usamathaer33-arch/Demons-Souls-Ultimate-Trainer/issues).

Please provide your Trainer version, emulator version, Windows version and reproduction steps.

Do not publicly upload personal saves, account information, private logs or memory dumps.

## Disclaimer

This is an unofficial, independent project and is not affiliated with Sony Interactive Entertainment, Bluepoint Games, FromSoftware or the KytyPS5 developers.

No game or emulator binaries are included.

All third-party trademarks belong to their respective owners.
