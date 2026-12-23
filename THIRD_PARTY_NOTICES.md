# SM2-Recomp Third-Party Notices

SM2-Recomp includes, uses, or builds upon software and assets created by third parties.

The SM2-Recomp Source-Available Personal Use License (Version 1.1) applies only to material for which Sir Symo, also known as Symo, owns the copyright or otherwise has authority to grant rights.

Third-party material remains subject to its own copyright notices and licence terms. Nothing in the SM2-Recomp licence replaces, restricts, or overrides rights granted under an applicable third-party licence.

These notices describe the current native-engine source package (as of December 23rd 2026) and the external components used by its build process. They do not replace the complete applicable third-party licence texts.

## Archivo Fonts

Files:

- `assets/fonts/sm2_black.ttf`
- `assets/fonts/sm2_bold.ttf`
- `assets/fonts/sm2_semi.ttf`
- `assets/fonts/sm2_ui.ttf`
- `assets/fonts/OFL.txt`

Copyright 2020 The Archivo Project Authors (https://github.com/Omnibus-Type/Archivo).

Licence: SIL Open Font License 1.1 (OFL-1.1).

The four SM2-named fonts are modified and renamed versions of Archivo used by the launcher and builder. Their original copyright and licensing information is retained in the font metadata.

The complete licence is supplied in `assets/fonts/OFL.txt`. The launcher font files and their OFL notice are copied to the built application's `Data/assets/fonts/` directory.

These font files, including their modifications, remain licensed under the SIL Open Font License and are not relicensed under the SM2-Recomp Source-Available Personal Use License.

## Saira Fonts

Files:

- `assets/fonts/Saira/SairaExpanded-BlackItalic.ttf`
- `assets/fonts/Saira/SairaExpanded-ExtraBold.ttf`
- `assets/fonts/Saira/OFL.txt`
- `assets/fonts/sm2_title.ttf`

Copyright 2020 The Saira Project Authors (https://github.com/Omnibus-Type/Saira).

Licence: SIL Open Font License 1.1 (OFL-1.1).

Saira is used for game-interface typography and the modified, renamed SM2 Title launcher font. The original Saira fonts are embedded as resources in the compiled game application's executable.

The complete licence is supplied in `assets/fonts/Saira/OFL.txt`. The modified title font retains Saira's copyright and licence information in its internal font metadata. The Saira licence is also included in the combined `Licence.txt` produced by the builder.

The font software, including its modified versions, is not relicensed under the SM2-Recomp Source-Available Personal Use License.

## Archivo Narrow Fonts

Files:

- `assets/fonts/ArchivoNarrow/ArchivoNarrow-Bold.ttf`
- `assets/fonts/ArchivoNarrow/OFL.txt`

Copyright 2019 The Archivo Narrow Project Authors (https://github.com/Omnibus-Type/ArchivoNarrow).

Licence: SIL Open Font License 1.1 (OFL-1.1).

Archivo Narrow is used for in-game text and is embedded as a resource in the compiled game application's executable.

The complete licence is supplied in `assets/fonts/ArchivoNarrow/OFL.txt` and included in the combined `Licence.txt` produced by the builder.

## Font-Derived Interface Resources

The native game interface also uses generated or baked glyph resources, including the font atlases in `assets/ui/baked/` and glyph-coordinate data in `engine/gfx/ui/sm2_nui_font_baked.inc`.

To the extent these resources contain or derive from the font software identified above, the applicable original attribution and licence requirements remain in effect. Use of an OFL font does not, by itself, place unrelated rendering code or interface artwork under the OFL.

Further information: https://openfontlicense.org/

## Lucide and Feather Icons

File:

- `assets/images/ui_icons.png`

The SM2-Recomp launcher icon sheet contains Lucide icons, including icons derived by Lucide from the Feather project.

Lucide:

Copyright (c) 2026 Lucide Icons and Contributors.

Licence: ISC License.

Feather-derived icons:

Copyright (c) 2013-present Cole Bemis.

Licence: MIT License.

The complete notices and the list of Feather-derived icons are supplied in the third-party icon licensing section of `tools/Licence.txt`. They are also included in the combined `Licence.txt` generated for the built application.

The icon artwork remains subject to those licences and is not relicensed under the SM2-Recomp Source-Available Personal Use License.

Upstream licensing information:

https://lucide.dev/license/

## Mark Adler puff / DEFLATE Reference Code

Relevant SM2-Recomp file:

- `src/app/modules/png_images.inc` (the `Inflate` function, included by `src/app/main.cpp`)

Portions of the compact DEFLATE decoder used by the launcher are based on Mark Adler's puff reference implementation, originally distributed as puff.c and puff.h in the zlib project.

Copyright (C) 2002-2013 Mark Adler.

Licence: zlib-style licence, as specified in puff.h.

The SM2-Recomp implementation is a modified version adapted for the launcher's PNG image loader. The original copyright and applicable licence notice must be retained in source distributions, and altered source versions must be identified as such.

This attribution applies only to the puff-derived portions and does not apply the puff licence to unrelated launcher or image-processing code.

Upstream reference and complete licence notice:

https://github.com/madler/zlib/tree/develop/contrib/puff

https://github.com/madler/zlib/blob/develop/contrib/puff/puff.h

## Build-Time Tools and Dependencies

The native-engine build uses the following separately downloaded development tools, pinned by the current build scripts:

### Python 3.12.10

The Windows embeddable Python distribution is obtained by `tools/Build-Worker.cmd` to run the builder and native translation tools.

Python is distributed under the Python Software Foundation licence and accompanying component-specific notices.

https://www.python.org/

https://docs.python.org/3.12/license.html

### LLVM-MinGW (20260922, UCRT, x86-64)

The compiler toolchain is obtained by `engine/build.py` and used to build the native game and launcher executables.

LLVM-MinGW incorporates components from the LLVM and mingw-w64 projects, including Clang, LLD, compiler and C/C++ runtime libraries and Windows-targeting headers and libraries.

LLVM project components are generally distributed under the Apache License 2.0 with LLVM exceptions. The mingw-w64 project contains material under several terms, including ZPL-2.1, BSD and other component-specific licences and public-domain material. The applicable notices supplied with the actual toolchain release govern each component.

Both SM2-Recomp executables are built with static linking enabled. To the extent third-party runtime or library code is incorporated into an executable, that code remains subject to its applicable licence, including any applicable exceptions. Required runtime copyright and licence notices must accompany any redistribution.

Upstream references:

https://github.com/mstorsjo/llvm-mingw

https://llvm.org/docs/DeveloperPolicy.html#new-llvm-project-license-framework

https://github.com/mingw-w64/mingw-w64

### Capstone 5.0.9

Capstone is obtained separately by `engine/build.py` and used by `engine/translator/code.py` for disassembly during recompilation.

Licence: BSD licence, together with any component-specific notices supplied in the Capstone distribution.

Capstone is a build-time dependency; the current build scripts do not package the Capstone library as part of the finished game or launcher.

https://github.com/capstone-engine/capstone

https://www.capstone-engine.org/

### Build Tool Distribution

The external tool downloads are kept in the local `.toolchain` directory rather than included in the ordinary `dist` output. Their licences are separate from the SM2-Recomp licence.

Merely downloading or invoking a build tool does not make that tool part of the SM2-Recomp Materials. If a release redistributes the toolchain, Python, Capstone or any of their files, the applicable notices and licence requirements for the redistributed components must be followed.

## Microsoft Windows and Platform Components

SM2-Recomp uses Microsoft Windows APIs and system components, including Win32, GDI, Direct3D 11, Direct3D 12, DXGI, Direct3D shader compilation, XAudio2 and Windows input and device services.

The builder also uses Windows PowerShell and a locally available .NET Framework C# compiler to compile its graphical builder.

These platform components and any installed system fallback fonts are subject to their respective terms. They are not relicensed by SM2-Recomp. The ordinary build output does not intentionally redistribute the Windows system DLLs or installed system fonts themselves.

## Spider-Man 2, Platform Branding and Original Game Material

Spider-Man 2 (2004) and its original executable code, game data, artwork, textures, models, audio, video, scripts, text, characters, trademarks and other original game material are third-party intellectual property.

SM2-Recomp does not grant any rights in original Spider-Man 2 material. The native translation and build process is designed to use original game files supplied separately by the user.

The source package includes title-specific technical material used for compatibility and recompilation, including executable layout information, addresses, imports, translation seeds and game-specific interfaces. This does not confer ownership or distribution rights in the underlying game.

The source package also contains launcher imagery and interface resources in `assets/images/` and `assets/ui/baked/`, and replacement resources in `bundled_mods/SM2-Recomp_Base/`. To the extent these resources incorporate, reproduce or adapt third-party artwork, game material, logos, controller designs or symbols, the rights of the respective owners remain unaffected. This notice does not assert that all such resources are independently owned or that permission to redistribute third-party material has been obtained.

Activision, Treyarch, Marvel, Microsoft, Xbox, Sony Interactive Entertainment, PlayStation, DualShock, DualSense, Spider-Man, Spider-Man 2 and other third-party names, marks, characters and properties remain the property of their respective rights holders.

SM2-Recomp is unofficial and is not affiliated with or endorsed by those rights holders.

## Licence Priority

Third-party material is not relicensed merely because it is included in, linked with, generated into, embedded in, or used by SM2-Recomp.

If the SM2-Recomp Source-Available Personal Use License and a third-party licence appear to conflict with respect to third-party material, the applicable third-party licence controls for that material.

Copyright notices, attribution and licence notices belonging to third parties must be preserved where required by their respective licences. This notice is not a substitute for the applicable full licence texts or for any permissions necessary to distribute third-party material.

---

SM2-Recomp

Copyright © 2026 Sir Symo (also known as Symo).

This notice does not alter the terms of any third-party licence.
