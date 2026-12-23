**English** | [Español](README.es.md)

# FrostXL

**FrostXL** (formerly *Skyrim in Unity*) is an independent project aiming to reimplement the entirety of *The Elder Scrolls V: Skyrim Special Edition* in Unity, featuring a **1.5× exterior world scale** and **seamless interiors without loading screens**.

The project is under active development. The current release is an early playable build covering **Riverwood and its surroundings** along with the core gameplay systems implemented so far, on the road toward porting the full game.

- 🎥 **Development updates & gameplay:** [YouTube (@FrostXLProject)](https://www.youtube.com/@FrostXLProject)
- 📦 **Downloads:** [GitHub Releases](../../releases)
- ☕ **Support development:** [Ko-fi (frostxlproject)](https://ko-fi.com/frostxlproject)

> [!IMPORTANT]
> **This repository hosts release binaries (GitHub Releases) and issue tracking only.** The source code is not public.

> [!NOTE]
> **Legal Notice & Ownership Requirement:** FrostXL is a free, independent fan project and **does not include or redistribute** any original *Skyrim* models, textures, audio, text, or game data. A legitimate, up-to-date local PC installation of **Skyrim Special Edition** is required. Original game files are opened strictly in read-only mode to generate local prepared data on your machine. Not affiliated with or endorsed by Bethesda Game Studios or ZeniMax Media.

---

## Current Build Scope

While the long-term goal is to support the entire game, the current build includes:

- **Playable Area (Riverwood & Surroundings):** 156 detailed exterior cells reconstructed automatically from the official installation, surrounded by distant Tamriel terrain, trees, water, and landmarks.
- **1.5× Exterior Scale:** Expanded landscape, roads, rivers, and mountain relief while preserving 1× architectural proportions for buildings and settlements.
- **Seamless Interiors:** All six Riverwood buildings (Sleeping Giant Inn, Riverwood Trader, and the homes of Alvor, Gerdur, Faendal, and Sven/Hilde), Anise's Cabin cellar, and Embershard Mine integrated directly into the exterior with no loading screens.
- **NPCs & Wildlife:** All 14 Riverwood residents with daily schedules, furniture interactions, dialogue, lip-synced voices, and door traversal, alongside ambient fauna and hostile wolves.
- **Combat, Stealth & Exploration:** First- and third-person cameras, melee combat (one-handed, shield, greatswords, battleaxes/warhammers), bows and crossbows, stealth, skills & perks, inventory, waiting, save/load, day/night cycle, and dynamic weather.
- **Original UI & 9 Languages:** Menus reconstructed from the original files (title screen, journal, map, inventory, skills, wait menu, HUD, and loading screens). Launcher and text available in all 9 official languages (English, Spanish, French, German, Italian, Polish, Russian, Japanese, and Chinese), with an independent voice language selector (8 voiced languages).
- **Keyboard/Mouse & XInput Controller:** Automatic switching with dynamic on-screen button prompts.

---

## Requirements

- **OS:** Windows 10 / 11 (64-bit).
- **Required Base Game:** An up-to-date local installation of **Skyrim Special Edition** (including its 3 official DLCs and the 4 free Creation Club contents bundled with the official update).
  - *Mods and modified official game files are not supported.*
- **Disk Space:** Additional free space inside the FrostXL folder for the locally prepared data generated during import (`PreparedDemo/`).

---

## Security & Privacy

- **100% offline:** FrostXL does not connect to the internet, collect telemetry, or require any account (you can run it offline or block it in Windows Firewall without affecting anything).
- **Portable & no admin required:** It only reads your Skyrim installation in read-only mode and only writes inside its own folder (`PreparedDemo/`, `Saves/`, `UserData/`).
- **Windows SmartScreen:** Because the executable is not signed with a commercial certificate, Windows SmartScreen will show an *"Unknown publisher"* warning on first launch. VirusTotal scan links are included in each release description.

---

## Installation & First Launch

1. Download the `.zip` archive from **[Releases](../../releases)**.
2. Extract it to a folder with write permissions (e.g. `C:\Games\FrostXL`; avoid `C:\Program Files`).
3. Run **`FrostXL.exe`** *(or `SkyrimUnity.exe` if you kept the original binary name)*.
   - *If Windows SmartScreen appears, click **More info → Run anyway**.*
4. In the **launcher**:
   - Select your *Skyrim Special Edition* installation folder (Steam libraries are detected automatically).
   - Choose your **Text** and **Voices** languages, and adjust resolution or visual settings in the **Graphics** tab if desired.
   - Click **Import pending**. The first import converts game content and distant LOD; LOD takes several minutes, but only runs once and is reused on future launches.
5. Once all categories are up to date, click **Play**.

---

## Basic Controls

| Action | Keyboard & Mouse | Controller (XInput) |
| --- | --- | --- |
| Move / Look | `WASD` / Mouse | Left Stick / Right Stick |
| Walk / Run | `Left Shift` (hold) / `Caps Lock` | Left Stick tilt |
| Sprint | `Left Alt` | `LB` |
| Jump | `Space` | `Y` |
| Sneak | `Left Ctrl` | `L3` |
| Interact | `E` | `A` |
| Ready / Sheathe Weapon | `R` | `X` |
| Attack / Block (or Bash while blocking) | Left Click / Right Click | `RT` / `LT` |
| Toggle Camera (1st / 3rd Person) | `F` | `R3` |
| Tween Menu / Inventory / Map | `Tab` / `I` / `M` | `B` (Tween Menu) |
| Journal / Pause | `Esc` or `J` | `Start` |
| Wait | `T` | `View` / `Back` |
| Quick Save / Quick Load | `F5` / `F9` | — |
| Performance Overlay | `F3` | — |

---

## Reporting Issues

If you run into a bug, please open an **[Issue](../../issues)** and include:

- FrostXL release version.
- GPU, CPU, and display resolution.
- Steps to reproduce the issue (plus a screenshot and `SkyrimUnityLauncher.import.log` or the game log if relevant).

---

## Support the Project

FrostXL is completely free. If you enjoy the project and would like to support its continued development, you can optionally contribute on **[Ko-fi](https://ko-fi.com/frostxlproject)**.
