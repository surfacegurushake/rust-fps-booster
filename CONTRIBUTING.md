# Contributing to Rust FPS Booster

Thanks for helping make Rust run smoother. One rule comes before all others: **every fix has to be measured, and every change has to be reversible.**

## Ways to help

- **Report a bug** with the bug template. *Settings → Copy diagnostics* fills most of it and contains no personal data.
- **Propose or improve a fix.** Open a feature request first and include a benchmark (see below).
- **Translate** the UI or the README. Spanish exists; Portuguese, German and Polish are planned.
- **Share benchmark runs** in Discussions → Benchmarks: hardware, server size, route, before and after.

## What a new fix needs

1. It changes only one of: a value in `client.cfg`, a Steam launch option, or a documented Windows option.
2. It is reversible and covered by the backup and restore flow.
3. It never touches the Rust process, game files or memory. No injection, no overlays, no hooks.
4. A **before and after benchmark** on the same 2-minute route, at least 3 runs each, with average FPS, 1% low and freezes over 50 ms. Export the CSV from the Frame time screen and attach it.
5. A short, honest description: what it does, when it helps and when it does nothing. If a flag has no measurable effect, we remove it instead of shipping it.

## Development

```bash
git clone https://github.com/surfacegurushake/rust-fps-booster.git
cd rust-fps-booster
npm install
npm run tauri dev
```

Requirements: Node.js 20+, the Rust toolchain (stable) and the Tauri 2 prerequisites for Windows (WebView2, MSVC build tools).

### Design and screenshots

The UI reference lives in `design/app.html` (all six screens, switch with `#screen=<id>`). Screenshots, GIFs, the banner and the social preview are rendered from it with Playwright and ffmpeg:

```bash
python design/marketing/gen_banner.py      # rebuilds assets/banner.svg and design/marketing/banner.html
python design/render.py .                 # reads design/render.json
```


## Pull requests

- One topic per PR, linked to an issue.
- Update `CHANGELOG.md` under **Unreleased**.
- Re-render screenshots if the UI changed.
- Be kind in reviews. We are all just trying to survive wipe day.

## Code of conduct

Be respectful. Harassment, cheat talk and requests for anti-cheat bypasses are not welcome and will be closed.
