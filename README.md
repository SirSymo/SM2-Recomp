<div align="center">

<img src="docs/banner.png" alt="SM2-Recomp" width="100%">

# Spider-Man 2 — Native Recompilation

A native Windows recompilation of the original Xbox release of *Spider-Man 2* (2004).

**Now powered by a brand-new static translator, build toolchain, runtime and native game engine, all custom-built from the ground up specifically for this project.**

Fully native rendering, audio and input.

[![Status](https://img.shields.io/badge/status-early%20development-e3061a)](#current-status)
[![Platform](https://img.shields.io/badge/platform-Windows%20x64-0a2a4f)](#getting-started)
[![Renderer](https://img.shields.io/badge/renderer-Direct3D%2011%20%2F%2012-0a2a4f)](#features)
[![License](https://img.shields.io/badge/license-source--available-555)](#license)

[Website](https://sm2-recomp.app) · [Features](#features) · [In progress](#in-progress) · [Roadmap](#roadmap)

</div>

---

## About

SM2-Recomp is an unofficial fan project. It takes the original Xbox version of *Spider-Man 2* and rebuilds it as a native Windows game. It is not an emulator. The game's code is translated into native PC code ahead of time by a custom static translator written specifically for this game. A purpose-built runtime and game engine provide the system services the original game expects, with fully native rendering, audio and input. The translation toolchain and runtime are independent of any external recompilation framework.

You need your own copy of the game. This repository contains no original game content: no executable, disc image, textures, audio or video.

> **Note:** SM2-Recomp is still in early development. It is very playable, but it is not a finished PC port. You may run into bugs, so keep backups of your saves.

---

## Current status

The game boots and plays using the new custom engine and translation toolchain. Chapters 1–4 were stable in earlier builds; full-game testing on the new engine is ongoing. Work is now focused on validating the new systems, performance, polish, and testing the full game from start to finish.

🟢 Working / implemented  ·  🟡 Experimental / in progress  ·  🟠 Partial  ·  ⚪ Planned

| Area | Status | Notes |
|:--|:--|:--|
| Recompiled game | 🟢&nbsp;Working | Custom static translator and runtime; boots straight into the game |
| XISO game-data streaming | 🟢&nbsp;Working | Default method; no extraction needed |
| Direct3D 11 renderer | 🟢&nbsp;Working | Native GPU rendering; default backend |
| Direct3D 12 renderer | 🟢&nbsp;Implemented | Native backend passes renderer tests; gameplay testing ongoing |
| Widescreen and ultrawide | 🟢&nbsp;Working | 4:3, 16:10, 16:9, 21:9 and 32:9 |
| Render resolution | 🟢&nbsp;Working | Up to 4K |
| Frame-rate limits and V-Sync | 🟢&nbsp;Working | 30, 60, 120, 144 or unlocked |
| Native UI | 🟢&nbsp;Working | A few older 2D screens remain |
| Soft shadows and ambient occlusion | 🟢&nbsp;Working | Optional |
| Draw distance and population density | 🟡&nbsp;Experimental | Carried over to the new engine; further testing and tuning needed |
| Controller support | 🟢&nbsp;Working | Xbox, DualShock 4, DualSense, DualSense Edge; rumble and DualSense adaptive triggers |
| Keyboard and mouse | 🟢&nbsp;Working | Native mouse camera and rebindable controls |
| Native audio (XAudio2) | 🟢&nbsp;Working | Some edge cases still being fixed |
| Save and load | 🟢&nbsp;Working | Still being tested over longer sessions |
| Cheats | 🟡&nbsp;Experimental | Carried over to the new engine; needs further testing |
| Costumes | 🟡&nbsp;Experimental | |
| Motion modifiers | 🟡&nbsp;Experimental | |
| Mod loading | 🟡&nbsp;Experimental | Results vary with third-party mods |
| In-game translations | 🟠&nbsp;Partial | Launcher is fully translated |
| Upscaling, frame generation, ray tracing | 🟡&nbsp;In&nbsp;progress | Targeted for the first public release |
| Texture filtering, anti-aliasing and render scale | 🟡&nbsp;In&nbsp;progress | Targeted for the first public release |

---

## Features

### Graphics

- Fully native rendering through custom Direct3D 11 and Direct3D 12 backends. Direct3D 11 is the default while Direct3D 12 undergoes further gameplay testing. No emulated Xbox GPU.
- Widescreen and ultrawide support (Auto, 4:3, 16:10, 16:9, 21:9 and 32:9). The HUD and menus are positioned individually rather than stretched.
- Render resolutions from the original 640×480 up to 4K.
- A native UI that draws menus, button prompts and subtitles sharply at any resolution, with redrawn menu artwork. You can switch back to the original UI at any time.
- Optional soft shadows, which smooth the hard edges of the game's shadows.
- Optional ambient occlusion (Low or High).
- Experimental draw distance settings for people, cars and props, with further work needed beyond 2×.
- Experimental population density settings for up to four times as many cars and pedestrians.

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
- Fully rebindable native keyboard and mouse controls, with adjustable mouse sensitivity and direct mouse camera movement.

### Audio

- Fully native XAudio2 audio, using the project's own sound system to handle the game's original DirectSound calls, without emulating Xbox sound hardware.

### Game data and saves

- The game runs directly from your Xbox disc image (`.iso` / XISO), with background reads for asynchronous disc requests.
- Saving and loading work, and earlier save issues have been fixed.

### Extras

- **Cheats:** Invincibility, Infinite Reflex Slow-Mo, and a Hero Points multiplier (2×, 5×, 10× or a custom value from 1× to 100×). The multiplier applies only to rewards, never to purchases.
- **Costumes:** Alternate suits can be selected from a costume page in the in-game menu. Suits unlock as you earn the matching awards.
- **Motion modifiers (experimental):** Optional movement changes that carry your momentum through wall runs, web zips and landings, plus a head-first dive.
- **Mods:** Mods placed in the `dist/Data/Mods` folder can be enabled or disabled from the launcher.
- **Developer options (experimental):** A panel that exposes the game's original developer settings.

Back up your saves before enabling cheats or mods.

### Launcher

- A full launcher covering settings, controls, mods and cheats, usable with a mouse or a controller.
- An in-game pause menu for changing most options without quitting.
- Launcher available in English, French, German, Italian and Spanish.
- A custom one-click builder that downloads and verifies its build tools, translates the game locally and compiles the native game and launcher.

---

## Getting started

1. Place your own disc image (`.iso`) of the original Xbox release (World) in the `game` folder.
2. Run `Build_Win_SM2Recomp.cmd` and follow the builder. The first build downloads and verifies the required tools; later builds reuse them from `.toolchain`.
3. Start `dist/SM2 - Launcher.exe`.

Nothing needs to be installed on your PC. Settings, saves, mods and costumes are kept in `dist/Data`. If a build fails, check `logs/build.log`.

---

## In progress

- **Full-game testing.** Chapters 1–4 were stable in earlier builds. The new engine needs further testing across the entire game.
- **Performance and frame pacing.** Tuning the new native engine, including background shader and pipeline compilation, shader caching, asynchronous disc reads and frame pacing. Remaining graphics command-list paths can be replaced with direct renderer calls over time.
- **Direct3D 12.** The native backend is implemented and passes renderer tests. Further gameplay testing and optimisation are ongoing. It falls back to Direct3D 11 if it cannot start and provides the foundation for upscaling and ray tracing.
- **Advanced graphics options.** DLSS / FSR upscaling and frame generation, ray-traced reflections and window interiors, texture filtering, anti-aliasing and render scale are in development for the first public release.
- **Input.** Native mouse look and adaptive trigger effects are implemented. Mouse and keyboard interaction on the game's original pages needs further testing.
- **Remaining 2D screens.** The new native pause menu is implemented; save/load and a few other screens still use the game's original UI.
- **Audio.** Some effects and edge cases are still being checked.
- **Translations.** The launcher is translated, but in-game text is not yet fully covered.

---

## Roadmap

### Already implemented

- Custom static translation toolchain, runtime, builder and game engine
- Fully native rendering, audio and input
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
- Rebindable keyboard and mouse controls with native mouse look
- Cheats, costumes, motion modifiers and mod support
- In-game pause menu and translated launcher
- Native Direct3D 11 and Direct3D 12 rendering backends

### In progress for first public release

The goal for the first public release is a stable game that can be played from start to finish, with the following features and improvements in development or undergoing testing.

- Stability testing for the full game on the new engine
- Save testing across a complete playthrough
- A final frame pacing and performance pass
- Moving the remaining older 2D screens to the native UI
- Fixing the remaining audio edge cases
- Testing the ported cheats, motion modifiers, draw distance and population settings
- Further Direct3D 12 gameplay testing and optimisation
- DLSS / FSR upscaling and frame generation
- Ray-traced reflections and window interiors
- Texture filtering, anti-aliasing and render scale options

### After first public release

- Complete in-game translations
- Broader support for community mods and costumes
- Vulkan support
- Additional platform builds
  
Priorities may change as testing uncovers new issues.

---

## Technical overview

SM2-Recomp uses its own static recompilation toolchain, designed specifically for *Spider-Man 2*. The custom translator reads the XBE executable from your disc image, discovers its code and translates x86, x87, MMX and SSE instructions into C ahead of time. The builder then compiles that code into a native Windows x64 executable locally. No original game executable or generated game code is stored in this repository.

The custom runtime provides memory, threading, files, saves and the system calls the game depends on. The game's logic remains intact, while the purpose-built native game engine handles graphics, audio, input, windowing and timing. The renderer converts the game's vertex programs and texture combiners into HLSL and draws through a native Direct3D backend, without emulating the original graphics hardware.

| Component | Implementation |
|:--|:--|
| Original platform | Microsoft Xbox |
| Target platform | Windows (x64) |
| Languages | C, C++20, Python and C# |
| Translation | Custom XBE reader, code discovery and x86 / x87 / MMX / SSE-to-C translator using Capstone |
| Runtime | Custom native runtime for system calls, memory, threading, files and saves |
| Build system | Custom Python builder, LLVM-MinGW and a Windows builder GUI |
| Graphics | Custom native Direct3D 11 (default) and Direct3D 12 backends |
| UI | Native Direct3D UI, pause menu, text and button prompts |
| Timing | Native swap chain, high-resolution clock and frame limiter |
| Input | Native XInput, direct PlayStation HID support, rumble, adaptive triggers, keyboard and direct mouse camera |
| Audio | Custom native audio system using XAudio2 |
| Game data | Native XISO streaming with asynchronous disc reads |
| Mods | Per-folder `mod.ini`, `.pak` resource overlays, launcher mod manager |

---

## Credits

- Capstone, LLVM-MinGW and Python, used by the custom build toolchain.
- Archivo, Saira and Archivo Narrow fonts, used under the SIL Open Font License.

Full attribution and licence details for the bundled components are included in the generated `dist/Licence.txt`.

---

## License

SM2-Recomp's original code and assets are released under the SM2-Recomp Source-Available Personal Use License (version 1.1). It permits personal use, study, modification and contribution while the project is in active development. The licence may become more permissive in future, but any change will not affect the terms of copies already distributed.

Third-party components remain under their own licences. See [`tools/Licence.txt`](tools/Licence.txt) and the generated `dist/Licence.txt`.

---

## Disclaimer

SM2-Recomp is an unofficial, fan-made project. It is not affiliated with, authorised by, sponsored by or endorsed by Activision, Treyarch, Marvel, Microsoft or any other rights holder.

Spider-Man, Spider-Man 2, Xbox and all related names, characters, trademarks and game content are the property of their respective owners. This project does not include any original game files. You must use a copy of the game that you legally own.
