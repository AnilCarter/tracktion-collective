<h1 align="center">Tracktion Collective - Multisample Instrument Host on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2ea44f?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-23a5d5?style=flat" alt="Release 2026"></p>

<p align="center"><i>Tracktion Collective - sample library manager, multisampled instruments, VST3 plugin host, instrument workspace</i></p>

<p align="center"><img src="./assets/cover.png" alt="Tracktion Collective on Windows, reference page banner" width="100%"></p>

<h2 align="center">Windows 10/11 Download</h2>

<p align="center">
  <a href="https://anilcarter.github.io/tracktion-collective/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a tag browser to the instrument rack that filters libraries by articulation, microphone position, and recorded dynamic layer.
* Fixed a bug where streaming instruments cut off their final release tail when the host sample rate changed mid-session.
* Improved background indexing speed for libraries over 200 GB by deferring waveform peak generation until a patch is first loaded.
* Removed the legacy `.tcx` bank importer from the File menu; existing banks are converted on first open in the new project format.
* Updated the bundled VST3 host layer for compatibility with current Windows 10 and Windows 11 audio driver builds.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.3 | 2026-02-11 | Tag browser, streaming tail fix, faster indexing |
| 2026.2 | 2025-11-19 | Named microphone mixes, rack presets, library relocate tool |
| 2026.1 | 2025-08-27 | New project format, per-articulation gain trim, crash fixes |
| 2025.4 | 2025-05-14 | Batch key range editor, disk streaming buffer options |
| 2025.3 | 2025-02-06 | Sample rate follow fix, MIDI CC learn for rack macros |
​
## Core features

* Organize multisampled instrument libraries into a single workspace with folder, format, and tag browsing.
* Play sample libraries directly inside the plugin, with per-articulation control over gain, pan, and tuning.
* Stream large sample sets from disk with adjustable preload buffers for each library.
* Load third-party VST3 instruments alongside internal sample instruments in the same rack.
* Map MIDI CC and host automation to instrument macros and rack controls.
* Edit key ranges, velocity layers, and round-robin groups without leaving the workspace.
* Save and recall complete rack states as presets that reference library content by ID.
* Scan and relocate sample folders when library paths change or drives are remounted.

## Migration from previous versions

Projects saved in the 2025.x format open with their instrument racks intact, but the older `.tcx` bank importer is gone, so any banks referencing it must be converted once from the File menu's "Convert legacy bank" option. Settings now live in `%APPDATA%\Tracktion\Collective`, replacing the previous `Documents\Collective` settings folder, and per-library buffer overrides moved into the project rather than application preferences.
​
Before upgrading on Windows, copy `Documents\Collective\libraries.json` and your saved rack presets folder to a backup location, then install 2026.3 over the existing installation. On first launch, Collective detects the prior settings folder and offers an import; accept it so library paths and MIDI mappings carry over, then confirm each library's resolved path in the Libraries pane.

## FAQ

### Does Collective rescan every library when a drive letter changes?
No. It stores library IDs separately from paths, so a changed drive letter triggers a single relocate prompt per library rather than a full rescan.

### Can I keep multiple microphone positions loaded for one instrument?
Yes. Microphone positions appear as articulations in the rack, and each can carry its own gain trim, pan, and output routing.

### Why do some instruments take longer to load the first time after upgrading?
The first load after an upgrade rebuilds waveform peaks and range metadata for each patch. Subsequent loads read that cached data from the project folder.
​
### What happens to MIDI mappings made in 2025.x?
They are imported during the settings carry-over step and stored per library. Mappings that pointed at removed controls are listed in the import summary for manual reassignment.

## Notes

Windows is a trademark of Microsoft Corporation. Tracktion and Collective are trademarks of their respective owners. Sample library formats and VST3 naming conventions referenced here belong to their original developers.

<!-- m:3a211293f2 -->

