<h1 align="center">Spitfire Audio Chamber Strings - Small Ensemble String Library on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-4c9a2a?style=flat&labelColor=555" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-2ea44f?style=flat&labelColor=555" alt="Version 2026"></p>

<p align="center"><i>Spitfire Audio Chamber Strings - chamber strings library, film scoring strings, close and ambient mics, small ensemble samples</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Spitfire Audio Chamber Strings on Windows, reference page banner" width="100%"></p>

<h2 align="center">Install in One Click</h2>

<p align="center">
  <a href="https://marcusdeshmukh.github.io/spitfire-audio-chamber-strings/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a mic position mixer panel for balancing Close, Ambient, and Outrigger signals inside the plugin window.
* Fixed sample loading stalls that occurred when articulations were switched during playback in 48 kHz projects.
* Improved memory handling so unused articulations are purged from RAM when a new patch is loaded.
* Removed the legacy standalone launcher, which is now replaced by the plugin panel in your DAW.
* Updated the installer to register the library path in the Windows registry so the plugin locates content without manual browsing.

## Recent releases
​
| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2 | 2026-02-19 | Mic position mixer, faster articulation loading, legacy launcher removed |
| 2026.1 | 2026-01-08 | RAM purge for unused articulations, installer path fixes |
| 2025.4 | 2025-10-22 | Articulation switching fixes, 48 kHz playback stability |
| 2025.3 | 2025-07-14 | New legato transitions, UI scaling on high DPI displays |
| 2025.2 | 2025-04-03 | Sample path validation, license activation fixes |

## Core features

* Close, Ambient, and Outrigger mic positions are mixed per patch in real time.
* Articulations cover spiccato, staccato, and legato for each string section.
* Small-ensemble section sizes are sampled separately for violins, violas, cellos, and basses.
* Round robin and dynamic layers cycle through recorded variations on repeated notes.
* Expression and dynamics respond to MIDI CC1 and CC11 for scoring automation.
* Patches load as VST3 instruments in 64-bit Windows DAWs.
* Library content installs to a single folder that you can relocate later.

## Migration from previous versions

Version 2026.2 moves articulation and mic balance settings out of the per-project state and into a shared library settings file stored under the Spitfire Audio application data folder. Projects saved with older versions still recall their mic balances, but edits to those balances now persist across all projects unless you switch to project-scoped sets. The standalone launcher has been removed, so any desktop shortcuts pointing at it will no longer open.

To upgrade, export your current mic and articulation presets from the old panel, then run the 2026.2 installer over the existing installation so the registry path is written. After installation, import the exported presets from the new mic mixer panel and confirm the content path in the plugin settings before reopening your scoring templates. Keep a copy of the exported presets until you have verified a session recalls balances correctly.
​
## FAQ

### Does the mic mixer support per-articulation balance?

Yes. Each articulation keeps its own mic levels and you can lock them so they carry over when you switch articulations or load a new patch.

### Can I install the library on a drive other than C?

Yes. The installer lets you choose a content folder on any local drive, and the plugin stores that path in its settings so relocation only requires re-selecting the folder.

### Which DAWs are supported?

The VST3 instrument loads in 64-bit Windows DAWs that host VST3 plugins, including Cubase, Nuendo, Studio One, Reaper, and Ableton Live.

### Do older projects still recall their mic settings?

Yes. Pre-2026.2 sessions read their saved mic balances from the project file on first open, and you can then promote those balances to the shared settings file if you want them everywhere.

## Notes
​
Spitfire Audio and Chamber Strings are trademarks of Spitfire Audio Holdings Ltd. Windows is a trademark of Microsoft Corporation. This page describes release history for the Windows version of the library and is not affiliated with or endorsed by Spitfire Audio.

<!-- m:3d1411cd56 -->

