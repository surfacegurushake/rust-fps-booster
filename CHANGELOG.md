# Changelog

All notable changes to Rust FPS Booster are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/).

## [Unreleased]

## 1.0.9 — 29 December 2026

A maintenance release.

### Fixes

- Best Rust settings per GPU class
- FSR presets per resolution

## 1.0.8 — 28 December 2026

A maintenance release.

### Fixes

- Best Rust settings per GPU class
- FSR presets per resolution

## 1.0.7 — 26 December 2026

A maintenance release.

### Fixes

- Best Rust settings per GPU class
- FSR presets per resolution

## 1.0.6 — 25 December 2026

A maintenance release.

### Fixes

- Best Rust settings per GPU class
- FSR presets per resolution

## 1.0.5 — 24 December 2026

A maintenance release.

### Fixes

- Best Rust settings per GPU class
- FSR presets per resolution

## [1.0.4] - 2026-11-27

First public release.

### Added
- **Boost** screen: one Apply for the memory cleanup buffer, graphics preset and launch options, with a before and after frame-time chart.
- **Memory cleanup buffer**: `gc.buffer` sized from installed RAM (4096 MB with 32 GB, 2048 MB with 16 GB, default with 8 GB), with a manual override.
- **Graphics** presets for `client.cfg`: Potato, Raid ready, Balanced and Original, with the FPS cost of each setting.
- **Launch options** builder: keeps `-gc.buffer`, `-window-mode exclusive` and `-nolog`, detects and removes placebo flags (`-high`, `-cpuCount`, `-exThreads`, `-malloc=system`, `-maxMem`), copies the line or writes it to Steam while Steam is closed.
- **Frame time** benchmark: 2-minute runs with average FPS, 1% low, freezes over 50 ms and worst frame; run history and CSV export.
- **Backups**: automatic backup before every change and after Rust updates that reset `client.cfg`, diff view, one-click restore, permanent "Original settings" backup.
- **Windows options**: Game Mode, hardware-accelerated GPU scheduling, power plan and Game Bar background recording, all reversible.
- Re-apply after Rust updates.
- English and Spanish interface.

[Unreleased]: https://github.com/surfacegurushake/rust-fps-booster/compare/v1.0.4...HEAD
[1.0.4]: https://github.com/surfacegurushake/rust-fps-booster/releases/tag/v1.0.4
