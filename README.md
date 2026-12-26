# Budokai3-nx — Dragon Ball Z: Budokai 3 HD for Nintendo Switch

Unofficial homebrew port of **Dragon Ball Z: Budokai 3 HD** for Nintendo Switch, based on the Xbox 360 edition of *Dragon Ball Z: Budokai HD Collection*. ReXGlue recompiles the game's PowerPC code to ARM64. The port processes the Xenos graphics commands and renders with Deko3D.

[Release](https://github.com/ramonDias07/Budokai3-nx/releases/latest) · [Install](#install) · [Reporting bugs](#reporting-bugs) · [Building from source](#building-from-source) · [Gameplay screenshots](#gameplay-screenshots) · [Legal notice](#legal-notice)

To play, download `B3deko-0.1.62.zip` from the release and use the single-file installer (see [Install](#install)). It builds the SD folder **on your PC, from your own disc**: no game file and no shader derived from it is distributed here.

## Credits and references

**How I work:** honestly, I'm more of a Dr. Frankenstein. I take techniques and pieces from many ports, fit them together, and create whatever is still missing for each game to run. The biggest gains come from people who build things from scratch: **ChanseyIsTheBest** (the renut_nx base behind almost all the new 360 ports) and **StevensND** (NFSMW-NX, LM-NX, Gears-NX, and years of Switch mods and 60 fps patches). Without them, almost nothing here would run as well as it does, or get here so fast. Thank you! This port starts from NovaPowers' PC port, with StevensND's NFSMW renderer work and pieces from LoS1-nx, SA2-nx (ChanseyIsTheBest) and reNut.

### Original game

- **Dragon Ball Z: Budokai 3** was developed by **Dimps** and published by **Bandai** in Japan and by **Atari** in North America and Europe (PlayStation 2, 2004).
- **Dragon Ball Z: Budokai HD Collection** (Xbox 360 and PlayStation 3, 2012), the edition this port is based on, was published by **Namco Bandai Games**, now **Bandai Namco Entertainment**.
- **Dragon Ball** was created by **Akira Toriyama**. The manga is published by **Shueisha** and the animated series is produced by **Toei Animation**. ©BIRD STUDIO/SHUEISHA, TOEI ANIMATION.

The game, characters, art, music, voices and design belong to these companies and the teams who made them. If you like this port, please support the official versions.

### Port and tools

- **NovaPowers** for the original PC port and the recompilation base. [DBZ-Budokai-3-HD-Collection](https://github.com/novapowers0/DBZ-Budokai-3-HD-Collection)
- **Tom Clay, the Xenia contributors and nx-mod** for the recompiler, runtime and Switch support. [ReXGlue](https://github.com/rexglue/rexglue-sdk) · [ReXGlue SDK NX](https://github.com/nx-mod/rexglue-sdk-nx)
- **StevensND** for the work on the Deko/NFSMW renderer and the reused shader, drawing and cache routines. [nfsmw-nx](https://github.com/StevensND/nfsmw-nx)
- **FurryLilManChild**, **ChanseyIsTheBest**, **masterspike52** and contributors for the LoS1-nx, SA2-nx and reNut projects. The XDVDFS extractor and the SPIR-V to GLSL/Deko adaptation came from the LoS1-nx tree. [LoS1-nx](https://github.com/FurryLilManChild/LoS1-nx) · [sa2-nx](https://github.com/ChanseyIsTheBest/sa2-nx)
- **hedge-dev**, **devkitPro** and **Khronos** for the tools used in shader translation. [XenosRecomp](https://github.com/hedge-dev/XenosRecomp) · [uam](https://github.com/devkitPro/uam) · [SPIRV-Cross](https://github.com/KhronosGroup/SPIRV-Cross)

### Brazilian Portuguese translation

- **TheRalf** for the Brazilian Portuguese fan translation of *Dragon Ball Z: Budokai 3* on PS2 (patch v1.2). It was made the old-fashioned way, redrawing dialogues, menus, capsules and graphics by hand, and took a long time. All the credit for the translation is his. The port converts that work to the HD version and offers it ready to use, as a package attached to the release, so players don't need the PS2 ISO or the patch.

### Tools bundled in the installer

`B3deko-Installer.exe` carries **ReXGlue**, **XenosRecomp**, **DirectX Shader Compiler** (Microsoft), **SPIRV-Cross**, **uam**, the **LLVM-MinGW** runtime, **Python** and **PyInstaller**. None of them is affiliated with this project; the license texts are in [`licenses/`](licenses/).

See where each part came from, and how other ports handle installation and original data, in [References](docs/referencias.md) (in Portuguese).

## Install

Windows 10/11 x64 only. No Python, devkitPro or compiler needed.

1. Download `B3deko-0.1.62.zip` from the [release](https://github.com/ramonDias07/Budokai3-nx/releases/latest) and extract it.
2. Run `B3deko-Installer.exe` and pick your own **USA/Japan Xbox 360** `.iso` of *Dragon Ball Z Budokai HD Collection*.
3. Wait a few minutes (about 3 on the test PC). About 3 GB of free space is needed.
4. Copy the `switch` folder it creates in `sd\` (next to the installer) to the root of the SD card.
5. Open **B3deko** from the Homebrew Menu in application mode.

Nothing is sent over the internet: everything runs on your PC. The game files and shaders are generated from your own disc and are not distributed. Windows SmartScreen may warn you because the `.exe` is not signed; the source is in [`tools/b3_installer.py`](tools/b3_installer.py) and you can rebuild it with [`tools/build_installer.ps1`](tools/build_installer.ps1).

**When updating:** keep the `budokai3/` folder (saves) and delete or rename the old `budokai3.toml` to get the new defaults.

**Language:** the release `budokai3.toml` starts in English. For TheRalf's Brazilian Portuguese translation: quick menu (`+` and `−` together) → **LANGUAGE** → **PORTUGUESE (BR)**, save and restart the game.

## Status

Updated 4 Dec (B3deko **0.1.62**, same zip as the v0.1.62-installer release): the port writes `achievements/names.toml` (achievement names, descriptions and gamerscore, read from the game itself) at every start, so stores like [PortZone](https://github.com/JohnUzoka/portzone-nx) can show the achievements. Tested on the Switch.

Highlights of **v0.1.62** (B3deko 0.1.57 to 0.1.62):

- **Special attacks under GAME TIME:** the beam and the fire no longer disappear the first time a scene loads.
- **General code review** (0.1.61): shader constants written in blocks, fewer shader lookups per draw, and a game clock with no loss in conversion.
- **Audio under GAME TIME:** seamless joins near normal speed, and a stable effect delay when the game runs slower.
- **Logs off by default:** the port only writes logs to the card with LOG TO FILE turned on in the menu.

Still there from earlier versions: one-click Windows installer (`install.bat`), Brazilian Portuguese translation by **TheRalf** ([details](docs/traducao-ptbr.md), in Portuguese), quick-menu legend, 40 FPS fights at the stock CPU clock, clean audio, DEFAULT, PERFORMANCE and NO OVERCLOCK profiles, official GPU boost, achievements with icons, and experimental docked options.

| Area | Status |
| --- | --- |
| Physical Switch | Tested on the console up to 0.1.61, including the legend, effect shaders, Brazilian Portuguese translation and the performance packages. **Not tested on the console yet:** the 0.1.62 log option, the achievement detail card and the docked options. Each 0.1.61 change has its own option to turn it off in `budokai3.toml` ([list](docs/release-v0.1.62.md), in Portuguese). **Known issue:** in some comic-style dialogues right after a fight, the background stays frozen on the last frame of the fight. |
| Performance | Fight at 40 FPS, handheld, CPU 1,020 MHz, boost GPU 460 MHz + RAM 1,600 MHz: **39.8 FPS** average, GPU at **20.0 ms** per frame. Audio dropouts per 10 s at the stock CPU clock: 54 to 260 (0.1.46 and 0.1.48) against **1.3** in 0.1.49. [Measurements and method](docs/performance.md) (in Portuguese) |

## Reporting bugs

Bugs can show up. To report one:

1. Open the quick menu (`+` and `−` together) → **LOGS AND DIAGNOSTICS** → turn on **LOG TO FILE**.
2. Save and restart the game.
3. Repeat the problem. If it is a picture problem, press `L3 + R3` once on the bad frame to save a capture.
4. Open an [issue](https://github.com/ramonDias07/Budokai3-nx/issues) and attach `/switch/B3deko/logs/` (all files), `/switch/B3deko/budokai3.toml`, the `b3_deko_diag` capture if you made one and, if the console froze or closed the game, the newest files from `/atmosphere/crash_reports/` and `/atmosphere/fatal_reports/`.
5. Afterwards, turn **LOG TO FILE** off again.

## Building from source

An alternative to the installer, for those who want to build everything. You need your own `.iso` dump of the **USA/Japan Xbox 360** disc (executable `DBZ3/yae3_xenon.xex`, SHA-256 `b40bba40cfd6c90cb269ebf5020818924f43109bcc86827a3cc37124c052a26b`). On Windows, install devkitPro, download **Source code** from the release and double-click `install.bat`; the manual steps are in [`docs/build.md`](docs/build.md) (in Portuguese). The output goes to `out/sd/switch/B3deko/`.

## What's in the code

| Folder | Contents |
| --- | --- |
| `app/` | Manifest, USA/Japan recompilation adjustments, graphics integration, effect sync, menus and default settings. |
| `patches/` | Changes to the SDK and FFmpeg, applied to fixed versions of the dependencies. |
| `tools/` | Disc extraction, local shader rebuilding, SDK setup and packaging. |
| `docs/` | Build guide, dump requirements, references and measurements on the Switch. |

## On the Switch

| Command | Menu |
| --- | --- |
| `+` and `−` | Profile, scene options and audio. |
| `L + R + →` | Advanced settings. `L` and `R` switch tabs. |
| `L + R + ←` | Achievements. `A` opens the details, `B` goes back. |

Press `B` to close. In **normal pace** mode the soundtrack keeps its own pace, while voices and effects follow the fight.

**Dragon Rush** has its own ABXY layout for the Switch. With the default settings, each button matches the command shown in the center of the screen.

## Gameplay screenshots

Captured on the Switch with build 0.1.38, showing the Dragon Rush layout kept in 0.1.40.

![Dragon Rush with Super Saiyan 4 Goku and the Switch ABXY layout](docs/screenshots/dragon-rush.jpg)

![Attack during the Dragon Rush sequence](docs/screenshots/combate.jpg)

Main menu with the optional Brazilian Portuguese translation (by TheRalf), captured on the Switch on 22 Nov 2026.

![Main menu translated to Brazilian Portuguese](docs/screenshots/traducao-ptbr-menu.jpg)

## Contributing

Suggestions and optimization pull requests are welcome. If you test it on the console, tell us what worked and open an issue if you find a problem. Include the port version, the scene, the graphics profile, the console clocks and, if possible, the relevant part of the log. To propose an optimization, include before and after measurements of the same scene. English or Portuguese are both fine. [Issues](https://github.com/ramonDias07/Budokai3-nx/issues) · [Contributors](CONTRIBUTORS.md)

If you find the project useful, leave a star on GitHub to follow the repository.

## Support

If you enjoy my work and want to support me:

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/houndbrramon)

## Legal notice

This is an unofficial, non-commercial fan project. It is **not affiliated with, sponsored or endorsed by** Bandai Namco Entertainment, Dimps, Atari, Shueisha, Toei Animation, Bird Studio, Microsoft or Nintendo.

- *Dragon Ball*, *Dragon Ball Z* and *Budokai* are trademarks and protected works of their respective owners. ©BIRD STUDIO/SHUEISHA, TOEI ANIMATION. The game is © Bandai Namco Entertainment Inc.
- *Xbox 360* is a trademark of Microsoft Corporation and *Nintendo Switch* is a trademark of Nintendo. The names appear here only to indicate compatibility.
- This repository **does not distribute** the game, its executables, data files, audio, video, recompiled code or keys. The only exception is TheRalf's fan translation, attached to the release as the `ptbr.b3tr` package: it only contains the translated screens, works only on top of the player's own 360 disc files, and follows the way fan translations are usually distributed. You need a legally acquired original disc and a dump you made yourself. Do not ask for or share ISOs or NROs that contain game data.
- The captures in `docs/screenshots/` are only there to document how the port works. The game images still belong to their owners.
- Rights holders with a concern can open an [issue](https://github.com/ramonDias07/Budokai3-nx/issues), and the material will be reviewed or removed promptly.

## Licenses

This port's code is under GPL-3.0. Third-party components keep their licenses in [`licenses/`](licenses/) and in their own trees. GPL-3.0 applies only to the code in this repository and does not cover the original game or data extracted from it. The dump, game executables, generated recompilation, derived caches, extracted art files, saves and generated NROs stay on the PC of whoever builds it.
