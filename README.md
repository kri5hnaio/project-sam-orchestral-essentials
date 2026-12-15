<h1 align="center">Project Sam Orchestral Essentials - Orchestral Sample Library for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2b8a3e?style=flat&labelColor=24292e" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-6f42c1?style=flat&labelColor=24292e" alt="Release 2026"></p>

<p align="center"><i>Project Sam Orchestral Essentials - orchestral sample library, film scoring presets, section articulations, ensemble patches</i></p>

<p align="center"><img src="./assets/cover.png" alt="Project Sam Orchestral Essentials on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">💻 Setup and Launch</h2>

<p align="center">
  <a href="https://kri5hnaio.github.io/project-sam-orchestral-essentials/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a "Rebuild Database" command to the Library menu that rescans all mounted sample folders and regenerates the instrument index without restarting the host.
* Fixed an audio drop-out that occurred when switching between ensemble patches while the multi-timbral engine was set to more than 8 MIDI channels.
* Improved loading time for the strings section patches by roughly 30 percent through a rewritten disk-streaming prefetch routine.
* Removed the legacy 32-bit VST2 wrapper from the installer, leaving VST3 and AAX as the supported plug-in formats.
* Updated the bundled preset converter to read scoring presets saved by version 2025.4 and earlier without manual path mapping.

## Recent releases

| Version | Date | Highlights |
|---------|------|------------|
| 2026.2 | 2026-02-18 | Rebuild Database command, prefetch rewrite, VST2 wrapper removed |
| 2026.1 | 2026-01-09 | Brass articulation fixes, preset converter update, installer cleanup |
| 2025.4 | 2025-10-22 | Woodwinds ensemble patches, percussion mapping editor, faster index scan |
| 2025.3 | 2025-07-30 | Legato transition tuning, multi-timbral channel fix, UI scaling |
| 2025.2 | 2025-04-14 | Film scoring preset bank, strings sul tasto, crash fixes on close |

## Core features

* Strings, brass, woodwinds and percussion sections with per-section articulation switching from a single instrument window.
* Ensemble patches that layer full sections across the keyboard for sketching and temp tracks.
* Film scoring presets organized by cue type, loadable as complete multi-instrument setups.
* Multi-timbral engine supporting up to 16 MIDI channels per instance with independent articulation state.
* Disk-streaming sample engine with adjustable prefetch buffer and per-library memory limits.
* Articulation keyswitches and MIDI CC mapping editable per patch and saved with the project.
* Preset browser with tag filtering by instrument family, articulation and cue type.
* VST3 and AAX plug-in builds for Windows hosts, with offline sample path remapping.

## Migration from previous versions

Version 2026.2 drops the 32-bit VST2 wrapper, so projects that reference the old VST2 plug-in ID will open with a missing plug-in prompt and must be reassigned to the VST3 build. Sample folders and preset files keep their existing formats, but the instrument index is rebuilt on first launch and the old index cache under the user data folder is deleted. Any custom keyswitch maps saved in version 2025.x are read and converted automatically.

Before upgrading, open the Preset Manager and use Export Preset Bank to write a backup of your custom patches and keyswitch maps to a folder outside the install directory. Run the 2026.2 installer, launch your host once so the index rebuild completes, then use Import Preset Bank to restore the backup. Finally, reopen each existing project and reassign any VST2 instances to the VST3 plug-in, keeping the same preset and MIDI channel assignments.

## FAQ
​
### Can I keep version 2025.4 installed alongside 2026.2?
Yes. The installer places 2026.2 in a separate versioned folder and registers only the VST3 and AAX builds, so the older install remains usable for projects that still depend on the VST2 wrapper.

### Why does the first launch after upgrading take longer?
The sample index is regenerated from scratch because the database schema changed. Once the rebuild finishes, subsequent launches return to normal load times and the old index cache is no longer read.

### Where are my custom keyswitch maps stored after the upgrade?
They are converted in place and written to the Preset Manager under the Custom Maps category. Use Export Preset Bank if you want a portable copy outside the user data folder.

### Does the percussion mapping editor support third-party sample folders?
Yes. The editor accepts any folder of WAV or AIFF one-shots and writes the mapping into a preset that references those files by path, which you can then remap per machine.

## Notes

Project Sam Orchestral Essentials is a commercial sample library. Project Sam and Orchestral Essentials are trademarks of their respective owner. Windows, VST and AAX are trademarks of Microsoft, Steinberg and Avid respectively. Sample content and preset formats remain subject to the vendor's license terms.

<!-- m:3fd42dc538 -->
