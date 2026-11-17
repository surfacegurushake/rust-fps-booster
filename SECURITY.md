# Security policy

## Supported versions

| Version | Supported |
|---|---|
| 1.0.x | ✅ |
| < 1.0 | ❌ |

## Reporting a vulnerability

Please **do not open a public issue** for security problems.
Use GitHub's private reporting: **Security → Report a vulnerability** at
https://github.com/surfacegurushake/rust-fps-booster/security/advisories/new

Include the version, Windows version, steps to reproduce and the impact you expect. We aim to reply within 7 days and to ship a fix or mitigation within 30 days for confirmed issues.

## Scope

In scope: the Rust FPS Booster app, its installer and updater, and how it reads and writes `client.cfg`, Steam's launch options and Windows settings.

Out of scope: Rust itself, Steam, Easy Anti-Cheat and Windows. Report those to Facepunch, Valve, Epic Games or Microsoft.

## What the app does and doesn't do

- It reads and writes `Rust\cfg\client.cfg`, Steam's launch options for Rust (only while Steam is closed) and a small set of Windows settings.
- It stores backups in `%APPDATA%\RustFPSBooster\backups`.
- The only network request is the optional update check against GitHub Releases.
- It never opens, reads or writes the Rust process memory and never modifies game files.

Release binaries come with `SHA256SUMS.txt`. Verify them before running a build you got from anywhere other than the GitHub Releases page.
