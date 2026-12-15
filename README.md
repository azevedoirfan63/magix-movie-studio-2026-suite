<h1 align="center">Magix Movie Studio 2026 Suite - Video Editing and Audio Mixing for Windows 10/11</h1>
​
<p align="center"><img src="https://img.shields.io/badge/Status-Working-166534?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-0a65c2?style=flat" alt="Version 2026.1"></p>
​
<p align="center"><i>Magix Movie Studio 2026 Suite - video editor, timeline editing, audio mixing, video export</i></p>

<p align="center"><img src="./assets/cover.png" alt="Magix Movie Studio 2026 Suite on Windows, reference page banner" width="100%"></p>

<h2 align="center">⬇️ Open the Setup Guide</h2>

<p align="center">
  <a href="https://azevedoirfan63.github.io/magix-movie-studio-2026-suite/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added proxy editing for 4K and 8K source clips, generated automatically in the background and toggled per project from the timeline context menu.
* Fixed an audio drift issue where mixed MP3 and AAC tracks could desync by several frames after a split operation on long timelines.
* Improved export speed for H.264 and HEVC presets by roughly 15 percent through updated hardware encoder detection on NVIDIA and Intel GPUs.
* Removed the legacy DVD authoring wizard from the File menu; disc projects now open in the standard export dialog with a preset dropdown.
* Updated the bundled audio effects to the current build, adding a new de-esser and a limiter to the default track effects list.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.3 | 2026-02-17 | Proxy editing for 4K sources, faster H.264 export, audio drift fix |
| 2026.2 | 2026-01-20 | New de-esser and limiter, HEVC preset refresh, timeline zoom shortcuts |
| 2026.1 | 2025-12-09 | 2026 release, redesigned export dialog, project format update |
| 2025.4.1 | 2025-10-28 | Crash fix on AVCHD import, subtitle font fallback |
| 2025.4 | 2025-09-16 | Motion tracking improvements, MP4 chapter markers, color wheel reset |

## Core features

* Edits multi-track video timelines with trimming, splitting, ripple delete, and nested sequences.
* Mixes audio across unlimited tracks with volume envelopes, panning, and per-track effect chains.
* Exports finished video to MP4, MOV, MKV, and AVCHD with hardware acceleration for H.264 and HEVC.
* Imports footage from camcorders, phones, and screen recordings, including variable frame rate sources.
* Applies color correction through lift, gamma, gain controls and a white balance picker.
* Adds titles and lower thirds with editable text styles and keyframed positioning.
* Supports proxy workflows so 4K and 8K projects remain responsive on mid-range hardware.
* Saves projects in the .MVP format with automatic backup copies written alongside the project file.

## Migration from previous versions

Version 2026 raises the project file format to .MVP revision 12, so projects saved in 2026.1 or later will not open in Movie Studio 2025 or earlier. The DVD authoring wizard has been removed, and any disc export templates you created under 2025 are dropped; the equivalent MP4 and AVCHD presets live in the export dialog instead. Custom effect chains are preserved, but the default track effect slot now assigns the new limiter rather than the older compressor.

Before upgrading, open your projects in 2025 and use File > Export Project Archive to write a copy of each project with its media into a single folder, or copy the whole project folder to a separate drive. After installing 2026, run File > Import Settings from Previous Version to pull over keyboard shortcuts, export presets, and plugin paths; this reads from the Magix folder under %APPDATA% and does not touch your 2025 installation. Uninstall 2025 only after you confirm your archived projects open correctly.

## FAQ

### Do projects from Movie Studio 2025 open in 2026 without conversion?

Yes. Projects are converted on first open and saved as revision 12, which means the converted copy will no longer open in 2025. Keep your 2025 archives until you are sure you will not go back.

### Where did the DVD authoring wizard go?

It was removed in 2026.3. Disc output is now handled by the AVCHD and MP4 presets in the export dialog, and archived disc templates from older versions are not read. Burn to disc from the exported file instead.

### Can I edit on a machine without a dedicated GPU?

Yes. Hardware acceleration is used when available, but H.264 and HEVC export fall back to software encoding. Proxy editing in 2026.3 is the recommended setting for 4K sources on machines without a discrete GPU.

### How large are proxy files and where are they stored?

Proxies are generated at reduced resolution and stored in the project's cache folder, typically 5 to 10 percent of the original footage size. Deleting the cache folder is safe; proxies regenerate on next project open.

## Notes

Magix and Movie Studio are trademarks of MAGIX Software GmbH. Windows is a trademark of Microsoft Corporation. Version numbers here refer to releases of the 2026 product line and may appear differently in the in-app About dialog.

<!-- m:d9155146bb -->

