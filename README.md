<div align="center">

<img src="docs/banner.png" alt="SM2-Recomp" width="100%">

# Spider-Man 2 — Xbox Recomp

A native Windows recompilation of the original Xbox release of *Spider-Man 2* (2004).

[![Status](https://img.shields.io/badge/status-early%20development-e3061a)](#current-status)
[![Platform](https://img.shields.io/badge/platform-Windows%20x64-0a2a4f)](#getting-started)
[![Renderer](https://img.shields.io/badge/renderer-Direct3D%2011-0a2a4f)](#features)
[![License](https://img.shields.io/badge/license-source--available-555)](#license)

[Website](https://sm2-recomp.app) · [Features](#features) · [In progress](#in-progress) · [Roadmap](#roadmap)

</div>

---

## About

SM2-Recomp is an unofficial fan project. It takes the original Xbox version of *Spider-Man 2* and rebuilds it as a native Windows game. It is not an emulator. The game's code is translated into native PC code ahead of time, and a small compatibility layer provides the Xbox services the game expects.

You need your own copy of the game. This repository contains no original game content: no executable, disc image, textures, audio or video.

> **Note:** SM2-Recomp is still in early development. It is very playable, but it is not a finished PC port. You may run into bugs, so keep backups of your saves.

---

## Current status

The game boots, plays, and has been stable through every chapter tested so far (Chapters 1–4). Most of the major rendering problems from earlier builds have been fixed. Work is now focused on performance, polish, and testing the full game from start to finish.

🟢 Working  ·  🟡 Experimental  ·  🟠 Partial  ·  ⚪ Planned

| Area | Status | Notes |
|:--|:--|:--|
| Recompiled game | 🟢 Working | Boots straight into the game |
| XISO game-data streaming | 🟢 Working | Default method; no extraction needed |
| Direct3D 11 renderer | 🟢 Working | Native GPU rendering |
| Widescreen and ultrawide | 🟢 Working | 4:3, 16:10, 16:9, 21:9 and 32:9 |
| Render resolution | 🟢 Working | Up to 4K |
| Frame-rate limits and V-Sync | 🟢 Working | 30, 60, 120, 144 or unlocked |
| Native UI | 🟢 Working | A few older 2D screens remain |
| Soft shadows and ambient occlusion | 🟢 Working | Optional |
| Draw distance and population density | 🟢 Working | Recently added; still being tuned |
| Controller support | 🟢 Working | Xbox, DualShock 4, DualSense, DualSense Edge |
| Keyboard and mouse | 🟢 Working | Mouse currently behaves like a right stick |
| Native audio (XAudio2) | 🟢 Working | Some edge cases still being fixed |
| Save and load | 🟢 Working | Still being tested over longer sessions |
| Cheats | 🟢 Working | |
| Costumes | 🟡 Experimental | |
| Motion modifiers | 🟡 Experimental | |
| Mod loading | 🟡 Experimental | Results vary with third-party mods |
| Direct3D 12 and Vulkan renderer | 🟡 Experimental | Falls back to Direct3D 11 |
| In-game translations | 🟠 Partial | Launcher is fully translated |
| Native mouse look | ⚪ Planned | |
| Upscaling, frame generation, ray tracing | ⚪ Planned | Will require Direct3D 12 |

---

## Features

### Graphics

- Native Direct3D 11 rendering.
- Widescreen and ultrawide support (Auto, 4:3, 16:10, 16:9, 21:9 and 32:9). The HUD and menus are positioned individually rather than stretched.
- Render resolutions from the original 640×480 up to 4K.
- A native UI that draws menus, button prompts and subtitles sharply at any resolution, with redrawn menu artwork. You can switch back to the original UI at any time.
- Optional soft shadows, which smooth the hard edges of the game's shadows.
- Optional ambient occlusion (Low or High).
- Draw distance settings that bring people, cars and props in from up to three times further away.
- Population density settings for up to four times as many cars and pedestrians.
- Fixes for the intro cutscenes, stencil shadows, and night-time sky and fog rendering.

### Performance and timing

- Frame-rate limits of 30 (original), 60, 120 and 144 FPS, plus an unlocked option.
- A V-Sync setting that is separate from the frame-rate limit.
- A native high-resolution game clock and frame limiter for more consistent frame pacing.
- Some movies and menu transitions intentionally keep the original 30 FPS timing.

### Controls

- Support for Xbox, DualShock 4, DualSense and DualSense Edge controllers.
- Rumble driven by in-game events such as swinging, landing and taking hits.
- DualSense adaptive trigger effects.
- Button prompts that match the connected controller, both in the launcher and in game.
- Fully rebindable keyboard and mouse controls, with adjustable mouse sensitivity.

### Audio

- Native XAudio2 output by default, replacing the emulated Xbox sound hardware.
- The emulated sound path is still available as a fallback for troubleshooting.

### Game data and saves

- The game runs directly from your Xbox disc image (`.iso` / XISO).
- Saving and loading work, and earlier save issues have been fixed.

### Extras

- **Cheats:** Invincibility, Infinite Reflex Slow-Mo, and a Hero Points multiplier (2×, 5×, 10× or a custom value from 1× to 100×). The multiplier applies only to rewards, never to purchases.
- **Costumes:** Alternate suits can be selected from a costume page in the in-game menu. Suits unlock as you earn the matching awards.
- **Motion modifiers (experimental):** Optional movement changes that carry your momentum through wall runs, web zips and landings, plus a head-first dive on L3.
- **Mods:** Mods placed in the `Mods` folder can be enabled or disabled from the launcher.
- **Developer options (experimental):** A panel that exposes the game's original developer settings.

Back up your saves before enabling cheats or mods.

### Launcher

- A full launcher covering settings, controls, mods and cheats, usable with a mouse or a controller.
- An in-game pause menu for changing most options without quitting.
- Launcher available in English, French, German, Italian and Spanish.
- A one-click builder that downloads and sets up everything it needs.

---

## In progress

- **Full-game testing.** Chapters 1–4 are stable. Later chapters have not yet been tested to the same degree, so issues there are possible.
- **Performance and frame pacing.** Ongoing work to replace the remaining translated graphics code with direct native rendering.
- **Direct3D 12.** An experimental renderer is included and falls back to Direct3D 11 if it cannot start. It will be the foundation for upscaling and ray tracing.
- **Advanced graphics options.** Texture filtering, anti-aliasing, reflections, ray tracing, window interiors, DLSS / FSR upscaling, frame generation and render scale are listed in Settings but not yet available.
- **Native mouse look.** The mouse currently acts as a right stick. A proper mouse camera is planned.
- **Remaining 2D screens.** A small number of older screens still need to move to the native UI.
- **Audio.** Some effects and edge cases are still being checked.
- **Translations.** The launcher is translated, but in-game text is not yet fully covered.

---

## Roadmap

### Already implemented

- XISO game-data streaming
- Render resolutions up to 4K
- Widescreen and ultrawide support with correct UI placement
- 30, 60, 120, 144 and unlocked frame-rate limits, with V-Sync
- Native UI with redrawn menu artwork
- Soft shadows and ambient occlusion
- Draw distance and population density settings
- Intro cutscene, shadow, sky and fog rendering fixes
- Save/load, animation timing and gameplay fixes
- Native XAudio2 audio
- Xbox and PlayStation controller support, including rumble and adaptive triggers
- Rebindable keyboard and mouse controls
- Cheats, costumes, motion modifiers and mod support
- In-game pause menu and translated launcher
- Experimental Direct3D 12 renderer

### Public Release

The goal for the first public release1 is a stable baseline that can be played from start to finish.

- Stability testing for the full game beyond Chapter 4
- Save testing across a complete playthrough
- A final frame pacing and performance pass
- Moving the remaining older 2D screens to the native UI
- Fixing the remaining audio edge cases

### After first public release

- Direct3D 12 as a complete renderer
- DLSS / FSR upscaling and frame generation
- Ray-traced reflections and window interiors
- Texture filtering, anti-aliasing and render scale options
- Native mouse look
- Complete in-game translations
- Broader support for community mods and costumes
- Vulkan support (under consideration)

Priorities may change as testing uncovers new issues.

---

## Technical overview

SM2-Recomp uses static recompilation. The builder reads your copy of the Xbox executable and generates native code from it locally. No original game code is stored in this repository.

A compatibility runtime provides the Xbox kernel and system services the game depends on. Graphics, audio, input and file access are handled by native Windows implementations.

| Component | Implementation |
|:--|:--|
| Original platform | Microsoft Xbox |
| Target platform | Windows (x64) |
| Languages | C++20 and C |
| Build system | CMake, Ninja and a PowerShell builder |
| Graphics | Direct3D 11 (default), Direct3D 12 (experimental), software path for development |
| UI | Native Direct3D UI, text and button prompts |
| Timing | Native swap chain, high-resolution clock and frame limiter |
| Input | XInput, direct PlayStation HID support, keyboard and mouse |
| Audio | XAudio2 (default), emulated fallback |
| Game data | XISO streaming (default), extracted-file fallback |
| Mods | Per-folder `mod.ini`, `.pak` resource overlays, launcher mod manager |

---

## Credits

- [XboxRecomp](https://github.com/sp00nznet/xboxrecomp) by sp00nznet and contributors, which provides the static recompilation toolchain and runtime this project is built on.
- Saira and Archivo Narrow fonts, used under the SIL Open Font License.

Full attribution and licence details are in [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).

---

## License

SM2-Recomp's original code and assets are released under the SM2-Recomp Source-Available Personal Use License. It permits personal use, study, modification and contribution while the project is in active development. The licence may become more permissive in future, but any change will not affect the terms of copies already distributed.

Third-party components remain under their own licences. See [`LICENSE.md`](LICENSE.md) and [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).

---

## Disclaimer

SM2-Recomp is an unofficial, fan-made project. It is not affiliated with, authorised by, sponsored by or endorsed by Activision, Treyarch, Marvel, Microsoft or any other rights holder.

Spider-Man, Spider-Man 2, Xbox and all related names, characters, trademarks and game content are the property of their respective owners. This project does not include any original game files. You must use a copy of the game that you legally own.
