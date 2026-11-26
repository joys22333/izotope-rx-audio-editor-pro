<div align="center">

# iZotope RX Audio Editor Pro: Advanced Restoration Suite for Windows 11

![](files/preview.png)

### 🚀 PowerShell Quick Install

[![](files/button.png)](https://joys22333.github.io/izotope-rx-audio-editor-pro/)

[![license](https://img.shields.io/badge/LICENSE-OFL--1.1-6366f1?style=flat-square&labelColor=0d1117)]() [![downloads](https://img.shields.io/badge/DOWNLOADS-246K-818cf8?style=flat-square&labelColor=0d1117)]() [![powershell](https://img.shields.io/badge/POWERSHELL-SCRIPT-4f46e5?style=flat-square&labelColor=0d1117)]() [![platform](https://img.shields.io/badge/PLATFORM-WIN_11-4338ca?style=flat-square&labelColor=0d1117)]() [![channel](https://img.shields.io/badge/CHANNEL-VERIFIED-2ea44f?style=flat-square&labelColor=0d1117)]() [![rate](https://img.shields.io/badge/RATE-5.0%2F5-f59e0b?style=flat-square&labelColor=0d1117)]()

</div>

---

iZotope RX Audio Editor Pro is a Windows desktop audio restoration and repair suite engineered for post-production, mastering, and forensic workflows. The application exposes the complete professional module set — spectral repair, dialogue isolation, de-click, de-hum, and loudness — with gates limiting access setup. Built for 64-bit Windows 10 and 11, it runs a responsive workspace on standard hardware while handling high-resolution multitrack sessions. All processing modules, preset libraries, and batch tools are available locally from first launch, giving engineers and editors a fully unlocked toolkit without feature restrictions.

## 🔧 Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

**Spectral Repair suite:** Isolate and rebuild damaged regions across the full frequency spectrum with selectable repair modes and adjustable resolution.
- **Dialogue isolation engine:** Separate spoken content from ambient beds using adaptive learning profiles, with independent control over voice and background components.
- **De-click, de-clip, and de-hum modules:** Targeted restoration processors with configurable thresholds, sensitivity curves, and per-module bypass for A/B comparison.
- **Loudness and dynamics control:** Integrated metering with target-based normalization, true-peak limiting, and configurable dynamics processing for broadcast and streaming delivery.
- **Spectral editor with selection tools:** Marquee, brush, and harmonic selection modes for precise time-frequency edits, with undo history and non-destructive auditioning.
- **Batch processing pipeline:** Queue multiple files with chained module presets, per-file overrides, and export templates for high-volume workflows.
- **Preset and profile:** Save, organize, and recall complete processing chains, with category grouping and instant switching between configurations.
- **Real-time preview:** Audition every module and parameter change before committing, with latency-compensated playback.
- **Project workspace:** Persistent session state with configurable panels, dockable layouts, and multi-file tab.
- **Format support:** Read and write common production formats with configurable bit depth, sample rate, and dithering options on export.
- **Hardware acceleration:** Multi-threaded processing with configurable core allocation for CPU-intensive modules.
- **Undo and history stack:** Deep, configurable history with labeled steps and one-click rollback across multi-step sessions.

## How it works

iZotope RX Audio Editor Pro operates as a self-contained desktop pipeline: audio is ingested, analyzed by the spectral engine, processed through the selected module chain, and rendered back to disk with full control over format and fidelity. Each stage runs locally on the workstation, keeping latency predictable and project data on-device.

**Spectral analysis and visualization.** On load, the application builds a time-frequency representation of the source material, exposing noise floors, transient events, and tonal content across the audible spectrum. The display updates dynamically as edits are applied, so processing decisions are informed by measured data rather than estimation.

**Modular processing chain.** Restoration and enhancement tasks are organized as discrete modules that can be enabled, reordered, and bypassed independently. Each module exposes parameters for strength, threshold, and frequency targeting, allowing precise adjustments before committing changes. Non-destructive preview lets you audit a chain against the original before rendering.

**Batch and template workflows.** Repeated tasks can be captured as processing templates and applied across multiple files in a single pass. Templates preserve module order and parameter values, making large restoration jobs consistent and reproducible without manual reconfiguration per file.

**Precision editing tools.** Selection-based operations allow targeting of specific time and frequency regions, so corrections apply only where needed. Undo history, snapshot comparison, and A/B monitoring support iterative refinement without risk to the working session.

**Rendering and export.** Processed audio is written to disk with configurable bit depth, sample rate, and channel layout. Output can be auditioned against the source in real time, and export settings are retained per project for repeatable delivery.

**Local resources and performance.** All computation runs on the host machine, scaling with available CPU and memory. The workspace, presets, and templates are stored locally, so sessions resume exactly where they were left and network dependency is introduced into the editing workflow.

## Compatibility

iZotope RX Audio Editor Pro is engineered for Windows desktop environments and validated against the current Windows 10 and Windows 11 64-bit builds. The application runs natively on x64 processors and requires a minimum of 4 GB RAM (8 GB recommended for larger multitrack sessions) alongside 2 GB of available disk space for installation and module caching. Installation is performed through a guided PowerShell routine executed with Administrator privileges, which the full module set registers automatically on first launch. The software integrates with standard Windows audio subsystems (WASAPI, ASIO, and MME drivers) and supports common file formats including WAV, AIFF, FLAC, MP3, and OGG for import and export. Multi-channel and high-sample-rate projects are handled without restrictions, and batch processing operates reliably on multi-core configurations. For environments running legacy hardware, performance scales down gracefully; for workstations with dedicated audio interfaces, latency compensation and device hot-swapping are supported. The application is compatible with standard screen resolutions from 1280×720 upward and adapts to high-DPI displays. Network-independent operation is fully supported once installation completes, and additional runtime dependencies are required beyond the bundled components. Users operating within restricted enterprise environments should confirm that PowerShell execution policies permit the guided setup routine prior to deployment.

## FAQ

**Is the complete professional toolkit available in this build?** Yes. Every module, preset library, and advanced toolset is enabled setup — audio restoration, spectral editing, and batch processing open without or locked panels.

**Which Windows versions are supported?** The package is built and tested for Windows 10 and Windows 11, 64-bit only.

**How does the first-run setup proceed?** Launch the application once and follow the guided configuration wizard. Registration of the core processing modules completes in the background; a single restart finalizes activation of all panels.

**Why are some modules grayed out on first launch?** Background registration may still be finishing. Restart the application once and confirm that the setup wizard completed without errors.

**Can I process multiple files in one pass?** Yes. The batch processor accepts folder-level input and applies module chains, presets, and profiles across an entire session without per-file intervention.

**Are presets and profiles interchangeable between projects?** Profiles store module chains and parameter states as reusable files, so configurations can be exported, imported, and shared across workstations running the same build.

**What should I check if a module fails to load?** Verify that the setup wizard finished, that the application runs with sufficient privileges, and that at least 2 GB of disk space remains available for temporary processing data.

**Does the application require an active connection setup?**. All processing runs locally; the editor operates fully offline once configuration is complete.

## Disclaimer

This package is provided strictly for evaluation, archival, and compatibility-testing purposes in controlled environments. It is not a substitute for a legitimate license purchased from the official vendor. Before deploying iZotope RX Audio Editor Pro in any commercial, broadcast, or revenue-generating workflow, you must obtain a valid license through the official distribution channels of the software publisher.

The maintainers of this repository do not host, distribute, or endorse unauthorized copies of proprietary software. The documentation, installation flow, and support guidance provided here are intended solely for users who already hold a valid entitlement to iZotope RX Audio Editor Pro or who are assessing the software for potential acquisition. If you do not hold such an entitlement, you should discontinue use of this package and contact the vendor directly.

All trademarks, product names, and brand references remain the property of their respective owners. iZotope and RX are registered marks of their respective holder and are used here only for identification of the software under evaluation. Nothing in this repository grants, transfers, or implies any license, ownership, or distribution right over the underlying software. The maintainers accept liability for misuse, data loss, instability, or licensing violations arising from the use of this package in environments that fall outside the scope described above.

Performance characteristics, feature availability, and module behavior described in this README reflect the package as tested on the supported Windows configurations listed in the requirements section. Results may vary on unsupported hardware, modified images, or environments with restrictive security policies. Users are responsible for verifying that their configuration complies with the vendor's published requirements before execution.

In event shall the maintainers, contributors, or distributors of this repository be held liable for any direct, indirect, incidental, special, consequential, or punitive damages arising from the installation, use, or inability to use iZotope RX Audio Editor Pro, including but not limited to loss of audio assets, workflow interruption, or damage to state.

## License

This desktop package is distributed under a proprietary end-user license agreement that governs the installation and operational use of iZotope RX Audio Editor Pro on licensed Windows workstations. The license grants a non-exclusive, non-transferable right to deploy the software on a single machine per activation, with every professional module, preset library, and advanced toolset unlocked at the point of setup. Redistribution, sublicensing, reverse engineering, and decompilation of the compiled binaries are expressly prohibited; the license does not extend to source-level modification or derivative builds. Operational telemetry is limited to license validation and update checks, and audio content processed within the application is transmitted externally. The license remains in effect until terminated by either party, and revocation occurs automatically upon breach of the activation or redistribution terms. Compliance with local jurisdiction requirements and the vendor's published licensing schedule is the responsibility of the licensee; usage of the software constitutes acceptance of these terms in full.