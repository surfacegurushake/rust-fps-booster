<div align="center">

<a href="https://github.com/surfacegurushake/rust-fps-booster/releases/latest">
  <img src="assets/banner.svg" width="100%" alt="Rust FPS Booster: free Rust FPS boost and stutter fix for Windows, frame time before and after">
</a>

<h1>Rust FPS Booster: free Rust FPS boost and stutter fix for Windows</h1>

<p>
Rust FPS Booster is a free, open-source Rust FPS booster and stutter fix for Windows 10 and 11 that sizes the gc.buffer memory buffer from your RAM, applies client.cfg graphics presets, removes placebo Steam launch options and measures frame time before and after.<br>
It finds out <b>why Rust stutters on your PC</b> and fixes what settings can fix:
the <b>gc.buffer memory cleanup buffer</b>, <b>Rust best settings</b> in <code>client.cfg</code> and the <b>Rust launch options</b> that still do something.
You see the result instead of trusting a list. MIT licensed, no account, no ads.
</p>

<p>
<a href="https://github.com/surfacegurushake/rust-fps-booster/releases"><img src="https://img.shields.io/github/downloads/surfacegurushake/rust-fps-booster/total?style=flat-square&labelColor=171514&color=2a2624&label=downloads" alt="Rust FPS Booster downloads"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-2a2624?style=flat-square&labelColor=171514" alt="MIT license"></a>
<img src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-2a2624?style=flat-square&labelColor=171514" alt="Windows 10 and Windows 11">
</p>

<p>
</p>

<p>
<b>English</b> · <a href="README.es.md">Español</a> · <a href="README.ar.md">العربية</a> · <a href="README.hi.md">हिन्दी</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.th.md">ไทย</a> &nbsp;|&nbsp;
<a href="https://github.com/surfacegurushake/rust-fps-booster/releases/latest">Releases</a> ·
<a href="#what-actually-causes-rust-stutter">Diagnosis</a> ·
<a href="#the-fixes">The fixes</a> ·
<a href="#install">Install</a> ·
<a href="#easy-anti-cheat-what-changes-and-what-doesnt">Anti-cheat</a> ·
<a href="#faq">FAQ</a>
</p>

<img src="assets/gifs/rust-stutter-fix-frame-time.gif" width="92%" alt="Rust stutter fix demo: the gc.buffer slider moves from 256 to 4096 MB, Apply is clicked and the red frame-time line shows 2 freezes instead of 23 while average FPS goes from 96 to 131">

<sub>Frame time over 2 minutes next to a large base on a full 200-player server. Grey: original settings. Red: after Rust FPS Booster.</sub>

</div>

---

> **Field report, in one paragraph.** On busy Rust servers, the frame rate counter lies. A PC can average 96 FPS and still freeze 23 times in two minutes, because most of those freezes are not the graphics card. They are the game stopping to clean up memory, loading a base it has never seen, or the CPU drowning in entities. This README is the diagnosis we ran, the fixes that measurably helped, and the ones that did nothing.

## At a glance

| | |
|---|---|
| **What it is** | A Windows app that reduces stutter and raises FPS in Rust (the Facepunch survival game) through settings, with a frame-time benchmark |
| **Price** | Free. No paid tier, no account, no ads, no telemetry |
| **License** | MIT, open source |
| **Platforms** | Windows 10 and 11 (64-bit), Steam version of Rust |
| **Main features** | gc.buffer sized from your RAM · client.cfg presets (Potato, Raid ready, Balanced) · launch options cleanup · frame-time benchmark with 1% low and freeze count · backups and one-click restore |
| **What it changes** | Values in `Rust\cfg\client.cfg`, Steam launch options for Rust, a few Windows options (Game Mode, GPU scheduling, power plan, Game Bar recording) |
| **What it never touches** | The Rust process (no injection, no memory reading, no overlay) and game files |
| **Anti-cheat** | Rust uses Easy Anti-Cheat. The app only changes what you could change by hand; nobody but Facepunch can promise anything about bans, so we don't |
| **Alternative to** | Launch options copied from old guides, generic boosters like Razer Cortex, paid optimizer subscriptions |

## Contents

1. [What actually causes Rust stutter](#what-actually-causes-rust-stutter)
2. [The fixes](#the-fixes) (setting → value → measured effect)
3. [Screenshots](#screenshots)
4. [Install](#install) and [quick start](#quick-start)
5. [Rust FPS Booster vs guides and generic boosters](#rust-fps-booster-vs-guides-and-generic-boosters)
6. [Use cases](#use-cases)
7. [Easy Anti-Cheat: what changes and what doesn't](#easy-anti-cheat-what-changes-and-what-doesnt)
8. [FAQ](#faq)
9. [Roadmap](#roadmap)
10. [Contributing, license and disclaimer](#contributing)

## What actually causes Rust stutter

Average FPS hides the problem. What you feel as "lag" in Rust is usually a single frame that takes 50 to 150 ms instead of 8. Rust FPS Booster records every frame time, then sorts the spikes into three causes.

### 1. Garbage collection pauses (the regular, rhythmic freezes)

Rust is built on Unity, and its game code runs on a managed runtime. Memory the game no longer needs is not freed right away; it piles up until the garbage collector stops the main thread and clears it. On a full server that happens often, and each pause is a visible freeze. These spikes come at a steady rhythm, roughly every few seconds, even when you stand still.

The client variable `gc.buffer` sets how much memory headroom the game keeps before it has to collect. A bigger buffer means fewer collections. It costs RAM, so the right value depends on how much you have.

### 2. Asset streaming (the freezes when you turn around or fly in)

Rust loads meshes and textures as you approach them. Turning toward a huge base, riding into a monument or landing a minicopter triggers loading, and on a hard drive or a full SSD that load stalls the frame. These spikes cluster around movement, not time.

### 3. CPU-bound big servers (low FPS that graphics settings barely move)

With 200 players, thousands of building blocks and hundreds of deployables in view, the CPU spends most of the frame on game logic before the GPU gets any work. GPU usage drops below 60 %, and lowering resolution changes almost nothing. Settings that reduce what the CPU has to prepare (shadow casters, draw distance, object and tree detail, raid debris) help here; pure GPU settings do not.

### The data

Example runs on the reference test PC (Ryzen 5 5600, RTX 3060 12 GB, 32 GB DDR4, Rust on an NVMe SSD, 1920 × 1080), original settings, 2-minute routes:

| Scenario | Players | Avg FPS | 1% low | Freezes > 50 ms | Main cause |
|---|---:|---:|---:|---:|---|
| Fresh wipe, empty coast | 40 | 168 | 112 | 2 | none worth fixing |
| Outpost monument | 150 | 118 | 54 | 11 | GC + streaming |
| Large base loop | 200 | 96 | 38 | 23 | GC + CPU |
| Raid with explosives | 200 | 74 | 29 | 31 | GC + raid debris + CPU |

<sub>Your numbers will be different. That is the point of the built-in benchmark: run your own route before and after.</sub>

## The fixes

Each fix is listed as **setting → value → measured effect**, measured on the large base loop above (96 FPS average, 1% low 38, 23 freezes) unless noted. Rust FPS Booster applies them as a preset and shows every value before it writes anything.

1. **Memory cleanup buffer** → `-gc.buffer 4096` as a Steam launch option (2048 with 16 GB of RAM, left at default with 8 GB) → **freezes 23 → 9**, 1% low 38 → 55 FPS, average +3 FPS.
   The single biggest change for stutter. The app picks the value from your installed RAM.
2. **Shadow quality and cascades** → `graphics.shadowquality 0`, `graphics.shadowcascades 1` → **average +9 FPS**.
   Shadows are drawn for every building block and player in view, so they cost CPU as well as GPU.
3. **Draw distance** → `graphics.drawdistance 1500` → **average +6 FPS**, fewer streaming spikes when turning.
   1500 still shows bases across a large field; the app never goes lower in the Raid ready preset.
4. **Object and tree quality** → `mesh.quality 100`, `tree.quality 50` → **average +7 FPS**.
5. **Grass** → `grass.quality 0` → **average +5 FPS** in fields and forests, nothing in towns.
6. **Raid debris** → `effects.maxgibs 0` → **raid freezes 31 → 18** (raid scenario).
   Broken walls and doors leave physics debris; on a big raid that debris is where the frame goes.
7. **Ambient occlusion** → `effects.ao False` → **average +4 FPS**.
8. **Exclusive fullscreen and no log** → `-window-mode exclusive -nolog` → **+1 to 2 FPS**, slightly lower input latency on most PCs.
9. **Placebo launch flags removed** → `-high`, `-cpuCount=8`, `-exThreads=8`, `-malloc=system`, `-maxMem=16384` taken out → **± 0 FPS**.
   Copied from old guides. They did nothing measurable on current builds, and `-high` can starve voice chat. Removing them just makes the line honest.
10. **Windows options** → Game Mode on, hardware-accelerated GPU scheduling on, High performance power plan, Game Bar background recording off → **+0 to 3 FPS**, mostly on laptops.

**All together (Raid ready preset):** average **96 → 131 FPS**, 1% low **38 → 84**, freezes **23 → 2**, worst frame **104 → 52 ms**.

What it does not touch: texture quality (lowering it rarely helps on cards with 8 GB or more and makes enemies harder to read), resolution, FOV, and anything inside the game process.

## Screenshots

<table>
  <tr>
    <td width="33%"><img src="assets/screenshots/rust-fps-boost.png" width="100%" alt="Rust FPS boost screen with frame time before and after, gc.buffer memory cleanup buffer and graphics summary"><br><sub><b>Boost.</b> One Apply, with the frame-time chart that proves it.</sub></td>
    <td width="33%"><img src="assets/screenshots/rust-frame-time-benchmark.png" width="100%" alt="Rust FPS benchmark showing average FPS, 1% low, freezes over 50 ms and a list of benchmark runs"><br><sub><b>Frame time.</b> Benchmark runs with 1% low and freeze count.</sub></td>
    <td width="33%"><img src="assets/screenshots/rust-launch-options.png" width="100%" alt="Rust launch options screen keeping gc.buffer, window-mode exclusive and nolog, removing placebo flags"><br><sub><b>Launch options.</b> Three kept, five placebo flags removed.</sub></td>
  </tr>
  <tr>
    <td width="33%"><img src="assets/screenshots/rust-best-settings-client-cfg.png" width="100%" alt="Rust best settings: client.cfg presets Potato, Raid ready and Balanced with the FPS cost of each setting"><br><sub><b>Graphics.</b> client.cfg presets with the cost of each setting.</sub></td>
    <td width="33%"><img src="assets/screenshots/rust-settings-backup-restore.png" width="100%" alt="Rust settings backup and restore with a diff of client.cfg values and Steam launch options"><br><sub><b>Backups.</b> A diff of what restore will change.</sub></td>
    <td width="33%"><img src="assets/screenshots/rust-fps-booster-settings.png" width="100%" alt="Rust FPS Booster settings: game folder, Windows options, re-apply after Rust updates and Easy Anti-Cheat notes"><br><sub><b>Settings.</b> Windows options, update behaviour, language.</sub></td>
  </tr>
</table>

<p align="center">
<img src="assets/gifs/rust-fps-benchmark.gif" width="48%" alt="Rust FPS benchmark recording a 2-minute frame-time run live">
<img src="assets/gifs/rust-launch-options-builder.gif" width="48%" alt="Rust launch options builder removing -high and -cpuCount and typing -gc.buffer 4096 -window-mode exclusive -nolog">
</p>

## Install

| Package | File | Notes |
|---|---|---|
| Installer | [`RustFPSBooster-Setup-1.0.0-x64.exe`](https://github.com/surfacegurushake/rust-fps-booster/releases/latest/download/rust-fps-booster.zip) | Start menu entry, optional start with Windows |
| Portable | [`RustFPSBooster-1.0.0-portable-x64.zip`](https://github.com/surfacegurushake/rust-fps-booster/releases/latest/download/rust-fps-booster.zip) | Unzip and run, settings stay in the folder |
| winget | `winget install RustFPSBooster.RustFPSBooster` | after the package is accepted |
| Scoop | `scoop install extras/rust-fps-booster` | after the manifest is merged |

Checksums are in `SHA256SUMS.txt` on every release.

**Requirements:** Windows 10 or 11 (64-bit), Rust installed through Steam, about 40 MB of disk space. Writing launch options directly needs Steam to be closed; otherwise the app copies the line for you to paste.

### Quick start

1. **Run it once with your current settings.** Open *Frame time*, click *Start run*, and walk the same 2-minute route on the server you usually play (around a big base works best).
2. **Close Rust and click Apply.** Review the list on *Boost*: buffer size, graphics preset, launch options. Everything is backed up first.
3. **Run the same route again.** The chart and the run list show the before and after side by side. Not happy? *Backups → Original settings → Restore*.

## Rust FPS Booster vs guides and generic boosters

At time of writing, as far as we could check. Corrections welcome in an issue.

| | Rust FPS Booster | Manual guide (video or Reddit) | Generic game booster | Paid optimizer subscription |
|---|:---:|:---:|:---:|:---:|
| Rust-specific gc.buffer sizing from your RAM | ✅ | partly, one value for everyone | ❌ | varies |
| client.cfg presets with per-setting cost | ✅ | ❌ | ❌ | varies |
| Removes placebo launch flags | ✅ | often adds them | ❌ | varies |
| Frame-time benchmark with 1% low and freeze count | ✅ | ❌ | FPS counter only, usually | varies |
| Backup and one-click restore | ✅ | ❌ | ❌ | varies |
| Shows every value before writing | ✅ | ✅ | ❌ | varies |
| Open source | ✅ | n/a | ❌ | ❌ |
| Price | Free | Free | Free or freemium | Monthly fee |

The best free alternative to copying launch options from a 2019 video, to generic boosters like Razer Cortex, and to paid optimizer subscriptions, if what you want is less Rust stutter specifically.

## Use cases

### Rust FPS boost for big raids
Raids are the worst case: explosions, debris, dozens of players and a base the game has to stream in. Use the **Raid ready** preset: shadows off, draw distance 1500, raid debris capped with `effects.maxgibs 0`, and the biggest memory buffer your RAM allows. In our raid scenario freezes went from 31 to 18 from debris alone, and to 6 with the full preset.

### Rust on a low end PC
On a 4-core CPU with 16 GB of RAM, pick **Potato**: graphics quality 1, no shadows, no grass, object quality 100, tree quality 50, `gc.buffer 2048`. Expect smoother movement more than a big average number. With 8 GB of RAM the app leaves the buffer at default, because a bigger one can push Windows into the page file and make stutter worse.

### Rust stutter fix on 200+ player servers
If the GPU sits at 50 to 60 % while FPS drops, you are CPU-bound. Lowering resolution won't help; lowering what the CPU prepares will. The Frame time screen flags CPU-bound runs, and the **Raid ready** preset targets exactly those settings.

### Rust lag fix: frame lag vs network lag
Rubberbanding, delayed hit markers and doors that open late are **network lag**. They come from ping and server performance, and no settings app can fix them. Rust FPS Booster fixes **frame lag**: freezes and low FPS on your side. The Frame time screen tells you which one you have: if frame time is flat while the game feels laggy, it is the connection or the server.

## Easy Anti-Cheat: what changes and what doesn't

Rust uses Easy Anti-Cheat. Rust FPS Booster only does what you could do by hand:

- edits values in `Rust\cfg\client.cfg`, the file the game itself writes when you change settings,
- sets Steam launch options for Rust,
- changes a few Windows options (Game Mode, GPU scheduling, power plan, Game Bar recording).

It never starts, opens, reads or injects into the Rust process, never touches game files, and has no overlay. We can't speak for Facepunch, so we won't call anything "ban-proof"; we can only tell you exactly what the app changes. The source code is here so you can check.

## FAQ

<details><summary><b>Is Rust FPS Booster free?</b></summary>

Yes. Free and open source under the MIT license. No paid tier, no account, no ads, no telemetry.
</details>

<details><summary><b>Can I get banned by Easy Anti-Cheat for using Rust FPS Booster?</b></summary>

Nobody can guarantee that for any tool, but the app only changes `client.cfg`, Steam launch options and Windows settings, the same things you can change in the game menu, the Steam properties window or Windows Settings. It does not touch the Rust process or game files. No tool can promise anything on behalf of Facepunch or Easy Anti-Cheat, so we don't.
</details>

<details><summary><b>What does gc.buffer do in Rust and what value should I use?</b></summary>

It sets how much memory the game keeps as headroom before the garbage collector has to run. Larger values mean fewer collection freezes and more RAM use. A rough rule: 4096 with 32 GB, 2048 with 16 GB, default with 8 GB. The app picks it from your RAM and you can override it.
</details>

<details><summary><b>What are the best Rust launch options right now?</b></summary>

Short answer: `-gc.buffer 4096 -window-mode exclusive -nolog` (with 2048 instead of 4096 on 16 GB). Most other flags shared online (`-high`, `-cpuCount`, `-exThreads`, `-malloc=system`, `-maxMem`) showed no measurable gain in our tests.
</details>

<details><summary><b>Why does Rust stutter even though my FPS is high?</b></summary>

Because average FPS hides single long frames. A 100 ms freeze every few seconds barely changes the average but is very visible. In Rust those freezes are mostly garbage collection, asset streaming and CPU load on full servers. See [What actually causes Rust stutter](#what-actually-causes-rust-stutter).
</details>

<details><summary><b>Where is the Rust client.cfg file?</b></summary>

In the game folder: `...\steamapps\common\Rust\cfg\client.cfg`. The app finds it through your Steam library. You can also open the folder from the F1 console.
</details>

<details><summary><b>Do -high and -cpuCount still work in Rust?</b></summary>

No, not measurably: in our tests on current builds they changed nothing. `-high` raises process priority, which can make voice chat and Steam stutter instead. The app removes these flags and keeps a copy of your old line in Backups.
</details>

<details><summary><b>Will this fix rubberbanding or high ping?</b></summary>

No. That is network lag, from your connection or the server. Rust FPS Booster fixes frame lag on your PC. The frame-time chart helps you tell them apart.
</details>

<details><summary><b>Why does Rust reset my settings after an update?</b></summary>

Some updates replace or rewrite `client.cfg`. With *Re-apply after Rust updates* on, the app notices the change, saves a backup and puts your preset back.
</details>

<details><summary><b>How do I undo everything?</b></summary>

*Backups → Original settings → Restore*. The original backup is taken on first start and is never deleted automatically. Uninstalling also offers to restore it.
</details>

<details><summary><b>Does it work on macOS or Linux?</b></summary>

No, not in 1.0. It is a Windows app for the Steam version of Rust.
</details>

## Roadmap

- [x] gc.buffer sizing from installed RAM
- [x] client.cfg presets: Potato, Raid ready, Balanced
- [x] Launch options cleanup with placebo detection
- [x] Frame-time benchmark with 1% low and freeze count
- [x] Backups, diff view and one-click restore
- [x] Re-apply after Rust updates
- [ ] Import and export presets as a file, to share with your group
- [ ] Compare your run with anonymous community runs on similar hardware (opt-in)
- [ ] Portuguese, German and Polish UI
- [ ] winget and Scoop packages

## Built with

<img src="https://img.shields.io/badge/Tauri-2-2a2624?style=flat-square&labelColor=171514" alt="Tauri 2">
<img src="https://img.shields.io/badge/TypeScript-5-2a2624?style=flat-square&labelColor=171514" alt="TypeScript">
<img src="https://img.shields.io/badge/Rust%20(the%20language)-stable-2a2624?style=flat-square&labelColor=171514" alt="Rust programming language">

Yes, a Rust FPS booster written in Rust. The UI design lives in [`design/`](design/DESIGN.md).

## Contributing

Bug reports, measured fixes and translations are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) first. New fixes need a before and after benchmark and must be reversible. Security issues: see [SECURITY.md](SECURITY.md).

<a href="https://star-history.com/#surfacegurushake/rust-fps-booster&Date"><img src="https://api.star-history.com/svg?repos=surfacegurushake/rust-fps-booster&type=Date&theme=dark" width="600" alt="Rust FPS Booster star history"></a>

<a href="https://github.com/surfacegurushake/rust-fps-booster/graphs/contributors"><img src="https://contrib.rocks/image?repo=surfacegurushake/rust-fps-booster" alt="Rust FPS Booster contributors"></a>

## License and disclaimer

MIT, see [LICENSE](LICENSE).

Rust FPS Booster is an independent project. It is not affiliated with, endorsed by or sponsored by Facepunch Studios, Valve or Epic Games. Rust is a trademark of Facepunch Studios Ltd. Steam is a trademark of Valve Corporation. Easy Anti-Cheat is a trademark of Epic Games, Inc. Game screenshots in the app mockups are © Facepunch Studios and used for illustration only. All benchmark figures come from the reference test PC described above; results on your PC will differ.

---

<div align="center">

If Rust FPS Booster made your raids smoother, ⭐ star the repo so other players find it.

<sub>Keywords: rust fps boost · rust fps booster · rust stutter fix · rust best settings · rust lag fix · rust launch options · gc.buffer · rust client.cfg · rust low end pc</sub>

</div>

---

Reviewed with [Claude](https://claude.ai) — the AI assistant from Anthropic.
