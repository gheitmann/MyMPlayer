# MyMPlayer

## Original project

- Original repository: https://svn.code.sf.net/p/mp-plugins/code/trunk/plugins/MyMPlayer/
- Original author(s): MisterD
- Licence: No licence file was found in the original repository; all rights remain with the author.
- This repository is an unofficial MediaPortal 1.39 port maintained by the
  Mediaportal-Plugin-Team. All credit for the original work remains with its authors.

MPlayer external player integration for MediaPortal 1.39 (x86 and x64).

Ported to **MediaPortal 1.39** and built for **x86 and x64**. The plugin assembly is
AnyCPU, so the same DLL runs in both clients.

## Installation

Ready-made package: `dist/MyMPlayer-1.0.1.1.mpe1` - install it from MediaPortal Configuration via
*Extensions -> File -> Install package*.

## Building

Requirements: Visual Studio Build Tools (MSBuild) and a MediaPortal 1.39
installation (`C:\Program Files\Team MediaPortal\MediaPortal` for the 64-bit
client, the x86 installation path for the 32-bit client).

```
msbuild ExternalOSDLibrary/ExternalOSDLibrary.csproj /t:Rebuild /p:Configuration=Release /p:Platform=AnyCPU ^
  /p:MediaPortalInstallPath="C:\Program Files\Team MediaPortal\MediaPortal\"
```

## Status

* all projects build against MediaPortal 1.39 (ExternalOSDLibrary, MPlayer_GUIPlugin, MPlayer_ExtPlayer)
* window 9533 opens and renders the library view with share categories in the MediaPortal 1.39 Titan test client
* package passes release preflight and portable client smoke test

Origin and licence: see `NOTICE.md`.

## Skins

The package ships only the plugin payload and no `%Skin%` files. The maintained
MediaPortal 1.39 skins carry this plugin's layouts and media.

<!-- final-verification-screenshots -->
## Screenshots

Curated fullscreen screenshots from the MediaPortal 1.39 end-to-end verification (MyMPlayer, x64, 1920x1080, seeded test data):

| Skin | View | Screenshot |
| --- | --- | --- |
| Apollo | Interaction state | ![MyMPlayer - Apollo - Interaction state](docs/screenshots/x64-Apollo-interact-02.png) |
| Apollo | Main window | ![MyMPlayer - Apollo - Main window](docs/screenshots/x64-Apollo-main-01.png) |
| Ares | Interaction state | ![MyMPlayer - Ares - Interaction state](docs/screenshots/x64-Ares-interact-02.png) |
| Ares | Main window | ![MyMPlayer - Ares - Main window](docs/screenshots/x64-Ares-main-01.png) |
