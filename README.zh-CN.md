<div align="center">

<a href="https://github.com/surfacegurushake/rust-fps-booster/releases/latest">
  <img src="assets/banner.svg" width="100%" alt="Rust FPS Booster：免费的 Windows 版 Rust 提高 FPS 与卡顿修复工具，优化前后的帧时间对比">
</a>

<h1>Rust FPS Booster：免费的 Windows 版 Rust 提高 FPS 与卡顿修复工具</h1>

<p>
Rust FPS Booster 是一款免费开源的 Rust 帧数提升与卡顿修复工具，适用于 Windows 10 和 11：它会根据你的内存大小设置 gc.buffer 内存缓冲区，应用 client.cfg 画质预设，移除没有实际作用的 Steam 启动项，并测量优化前后的帧时间。<br>
它会找出 <b>Rust 在你电脑上卡顿的原因</b>，并修复设置层面能修复的部分：
<b>gc.buffer 内存回收缓冲区</b>、<code>client.cfg</code> 中的 <b>Rust 最佳设置</b>，以及至今仍然有效的 <b>Rust 启动项</b>。
你看到的是实测结果，而不是一份只能盲信的清单。MIT 许可证，无需账号，没有广告。
</p>

<p>
<a href="https://github.com/surfacegurushake/rust-fps-booster/releases"><img src="https://img.shields.io/github/downloads/surfacegurushake/rust-fps-booster/total?style=flat-square&labelColor=171514&color=2a2624&label=downloads" alt="Rust FPS Booster 下载量"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-2a2624?style=flat-square&labelColor=171514" alt="MIT 许可证"></a>
<img src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-2a2624?style=flat-square&labelColor=171514" alt="Windows 10 和 Windows 11">
</p>

<p>
</p>

<p>
<a href="README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.ar.md">العربية</a> · <a href="README.hi.md">हिन्दी</a> · <b>简体中文</b> · <a href="README.th.md">ไทย</a> &nbsp;|&nbsp;
<a href="https://github.com/surfacegurushake/rust-fps-booster/releases/latest">版本发布</a> ·
<a href="#what-actually-causes-rust-stutter">卡顿诊断</a> ·
<a href="#the-fixes">优化方案</a> ·
<a href="#install">安装</a> ·
<a href="#easy-anti-cheat-what-changes-and-what-doesnt">反作弊</a> ·
<a href="#faq">常见问题</a>
</p>

<img src="assets/gifs/rust-stutter-fix-frame-time.gif" width="92%" alt="Rust 卡顿修复演示：gc.buffer 滑块从 256 拖到 4096 MB，点击“应用”后，红色帧时间曲线上的卡顿从 23 次降到 2 次，平均 FPS 从 96 提升到 131">

<sub>在满员 200 人服务器上一座大型基地旁录制的 2 分钟帧时间。灰色：原始设置。红色：使用 Rust FPS Booster 之后。</sub>

</div>

---

> **一段话实测报告。** 在人多的 Rust 服务器上，帧数计数器会骗人。一台电脑可以平均跑到 96 FPS，却在两分钟内卡顿 23 次，因为大部分卡顿根本不是显卡的问题，而是游戏停下来回收内存、加载一座从没见过的基地，或者 CPU 被海量实体压垮。这份 README 记录了我们做过的诊断、确实有可测效果的优化，以及完全没用的那些。

## 概览

| | |
|---|---|
| **这是什么** | 一款 Windows 应用，通过调整设置来减少 Rust（Facepunch 出品的生存游戏）的卡顿、提高帧数，并自带帧时间测试 |
| **价格** | 免费。没有付费版，无需账号，没有广告，不收集遥测数据 |
| **许可证** | MIT，开源 |
| **平台** | Windows 10 和 11（64 位），Steam 版 Rust |
| **主要功能** | 根据内存设置 gc.buffer · client.cfg 预设（Potato、Raid ready、Balanced） · 启动项清理 · 带 1% low 和卡顿次数统计的帧时间测试 · 备份与一键还原 |
| **会修改什么** | `Rust\cfg\client.cfg` 中的数值、Rust 的 Steam 启动项，以及少量 Windows 选项（游戏模式、GPU 调度、电源计划、Game Bar 录制） |
| **绝不触碰什么** | Rust 进程（不注入、不读取内存、没有悬浮层）和游戏文件 |
| **反作弊** | Rust 使用 Easy Anti-Cheat。本应用只修改你手动也能修改的内容；关于封号，除了 Facepunch 没有人能做任何承诺，所以我们也不承诺 |
| **可替代** | 从老教程里抄来的启动项、Razer Cortex 之类的通用加速器、付费优化订阅 |

## 目录

1. [Rust 卡顿的真正原因](#what-actually-causes-rust-stutter)
2. [优化方案](#the-fixes)（设置 → 数值 → 实测效果）
3. [截图](#screenshots)
4. [安装](#install)与[快速上手](#quick-start)
5. [Rust FPS Booster 与教程、通用加速器对比](#rust-fps-booster-vs-guides-and-generic-boosters)
6. [使用场景](#use-cases)
7. [Easy Anti-Cheat：哪些会改变，哪些不会](#easy-anti-cheat-what-changes-and-what-doesnt)
8. [常见问题](#faq)
9. [路线图](#roadmap)
10. [参与贡献、许可证与免责声明](#contributing)

<a id="what-actually-causes-rust-stutter"></a>
## Rust 卡顿的真正原因

平均 FPS 会掩盖问题。你在 Rust 里感觉到的“卡”，通常是某一帧花了 50 到 150 ms，而不是正常的 8 ms。Rust FPS Booster 会记录每一帧的帧时间，再把这些尖峰按三种原因分类。

### 1. 垃圾回收停顿（有规律、有节奏的卡顿）

Rust 基于 Unity 开发，游戏代码运行在托管运行时上。游戏不再需要的内存不会立刻释放，而是不断堆积，直到垃圾回收器暂停主线程来清理。在满员服务器上这种情况很频繁，每次停顿都是一次肉眼可见的卡顿。这类尖峰节奏很稳定，大约每隔几秒出现一次，即使你站着不动也一样。

客户端变量 `gc.buffer` 决定游戏在必须回收之前保留多少内存余量。缓冲区越大，回收次数越少。它会占用内存，所以合适的数值取决于你有多少内存。

### 2. 资源流式加载（转身或飞进来时的卡顿）

Rust 会在你靠近时才加载模型和贴图。转身面向一座巨型基地、骑进一处遗迹或降落小飞机，都会触发加载；如果游戏装在机械硬盘或快满的 SSD 上，这次加载就会拖住当前帧。这类尖峰集中在移动时出现，而不是按时间出现。

### 3. 大服务器上的 CPU 瓶颈（画质设置几乎改变不了的低帧数）

当视野里有 200 名玩家、成千上万块建筑方块和数百个可放置物品时，CPU 在 GPU 拿到任务之前，就把一帧的大部分时间花在了游戏逻辑上。GPU 占用率会掉到 60 % 以下，降低分辨率几乎没有变化。这种情况下，减少 CPU 需要准备的内容的设置（投射阴影的物体、视距、物体和树木细节、抄家碎片）才有帮助；纯 GPU 设置没用。

### 数据

在参考测试电脑（Ryzen 5 5600、RTX 3060 12 GB、32 GB DDR4、Rust 装在 NVMe SSD 上、1920 × 1080）上使用原始设置、跑 2 分钟路线的示例结果：

| 场景 | 玩家数 | 平均 FPS | 1% low | 超过 50 ms 的卡顿 | 主要原因 |
|---|---:|---:|---:|---:|---|
| 刚擦服，空旷海岸 | 40 | 168 | 112 | 2 | 不值得修复 |
| 前哨站（Outpost）遗迹 | 150 | 118 | 54 | 11 | GC + 流式加载 |
| 绕大型基地一圈 | 200 | 96 | 38 | 23 | GC + CPU |
| 用炸药抄家 | 200 | 74 | 29 | 31 | GC + 抄家碎片 + CPU |

<sub>你的数据会不一样。这正是内置测试的意义：在优化前后跑一遍你自己的路线。</sub>

<a id="the-fixes"></a>
## 优化方案

每项优化都按 **设置 → 数值 → 实测效果** 列出，除特别说明外，均在上面的“绕大型基地一圈”场景（平均 96 FPS，1% low 38，23 次卡顿）中测得。Rust FPS Booster 会以预设的方式应用它们，并在写入任何内容之前展示每一个数值。

1. **内存回收缓冲区** → 在 Steam 启动项中加入 `-gc.buffer 4096`（16 GB 内存用 2048，8 GB 内存保持默认） → **卡顿 23 → 9 次**，1% low 38 → 55 FPS，平均 +3 FPS。
   这是对卡顿影响最大的单项改动。应用会根据你安装的内存自动选择数值。
2. **阴影质量与级联** → `graphics.shadowquality 0`、`graphics.shadowcascades 1` → **平均 +9 FPS**。
   视野中每一块建筑方块和每一名玩家都要绘制阴影，所以阴影既吃 GPU 也吃 CPU。
3. **视距** → `graphics.drawdistance 1500` → **平均 +6 FPS**，转身时的流式加载尖峰更少。
   1500 仍然能看到大片空地对面的基地；在 Raid ready 预设中，应用绝不会把它设得更低。
4. **物体与树木质量** → `mesh.quality 100`、`tree.quality 50` → **平均 +7 FPS**。
5. **草地** → `grass.quality 0` → 在草地和森林中 **平均 +5 FPS**，在城镇里没有变化。
6. **抄家碎片** → `effects.maxgibs 0` → **抄家时卡顿 31 → 18 次**（抄家场景）。
   被炸毁的墙和门会留下物理碎片；大规模抄家时，帧时间就耗在这些碎片上。
7. **环境光遮蔽** → `effects.ao False` → **平均 +4 FPS**。
8. **独占全屏并关闭日志** → `-window-mode exclusive -nolog` → **+1 到 2 FPS**，在大多数电脑上输入延迟略有降低。
9. **移除无效的启动参数** → 去掉 `-high`、`-cpuCount=8`、`-exThreads=8`、`-malloc=system`、`-maxMem=16384` → **± 0 FPS**。
   这些都是从老教程里抄来的。在当前版本上它们没有任何可测的效果，而且 `-high` 可能会让语音聊天卡顿。移除它们只是让启动项名副其实。
10. **Windows 选项** → 开启游戏模式、开启硬件加速 GPU 计划、使用“高性能”电源计划、关闭 Game Bar 后台录制 → **+0 到 3 FPS**，主要体现在笔记本上。

**全部叠加（Raid ready 预设）：** 平均 **96 → 131 FPS**，1% low **38 → 84**，卡顿 **23 → 2 次**，最差帧 **104 → 52 ms**。

不会改动的内容：贴图质量（在 8 GB 及以上显存的显卡上，降低它很少有帮助，反而让敌人更难看清）、分辨率、FOV，以及游戏进程内部的任何东西。

<a id="screenshots"></a>
## 截图

<table>
  <tr>
    <td width="33%"><img src="assets/screenshots/rust-fps-boost.png" width="100%" alt="Rust 提高 FPS 界面，显示优化前后的帧时间、gc.buffer 内存回收缓冲区和画质摘要"><br><sub><b>加速。</b>一键应用，附带证明效果的帧时间图表。</sub></td>
    <td width="33%"><img src="assets/screenshots/rust-frame-time-benchmark.png" width="100%" alt="Rust FPS 测试界面，显示平均 FPS、1% low、超过 50 ms 的卡顿次数以及测试记录列表"><br><sub><b>帧时间。</b>带 1% low 和卡顿次数的测试记录。</sub></td>
    <td width="33%"><img src="assets/screenshots/rust-launch-options.png" width="100%" alt="Rust 启动项界面，保留 gc.buffer、window-mode exclusive 和 nolog，移除无效参数"><br><sub><b>启动项。</b>保留三项，移除五个无效参数。</sub></td>
  </tr>
  <tr>
    <td width="33%"><img src="assets/screenshots/rust-best-settings-client-cfg.png" width="100%" alt="Rust 最佳设置：client.cfg 预设 Potato、Raid ready 和 Balanced，并标出每项设置的 FPS 开销"><br><sub><b>画质。</b>client.cfg 预设，标出每项设置的开销。</sub></td>
    <td width="33%"><img src="assets/screenshots/rust-settings-backup-restore.png" width="100%" alt="Rust 设置备份与还原，显示 client.cfg 数值和 Steam 启动项的差异对比"><br><sub><b>备份。</b>还原前显示将要改动内容的差异对比。</sub></td>
    <td width="33%"><img src="assets/screenshots/rust-fps-booster-settings.png" width="100%" alt="Rust FPS Booster 设置：游戏目录、Windows 选项、Rust 更新后重新应用以及 Easy Anti-Cheat 说明"><br><sub><b>设置。</b>Windows 选项、更新行为、界面语言。</sub></td>
  </tr>
</table>

<p align="center">
<img src="assets/gifs/rust-fps-benchmark.gif" width="48%" alt="Rust FPS 测试实时录制一段 2 分钟的帧时间">
<img src="assets/gifs/rust-launch-options-builder.gif" width="48%" alt="Rust 启动项生成器移除 -high 和 -cpuCount，并输入 -gc.buffer 4096 -window-mode exclusive -nolog">
</p>

<a id="install"></a>
## 安装

| 安装包 | 文件 | 说明 |
|---|---|---|
| 安装版 | [`RustFPSBooster-Setup-1.0.0-x64.exe`](https://github.com/surfacegurushake/rust-fps-booster/releases/latest/download/RustFPSBooster-Setup-1.0.0-x64.exe) | 添加开始菜单项，可选开机自启 |
| 便携版 | [`RustFPSBooster-1.0.0-portable-x64.zip`](https://github.com/surfacegurushake/rust-fps-booster/releases/latest/download/RustFPSBooster-1.0.0-portable-x64.zip) | 解压即用，设置保存在该文件夹内 |
| winget | `winget install RustFPSBooster.RustFPSBooster` | 软件包审核通过后可用 |
| Scoop | `scoop install extras/rust-fps-booster` | 清单合并后可用 |

每个版本都附带 `SHA256SUMS.txt` 校验文件。

**系统要求：** Windows 10 或 11（64 位），通过 Steam 安装的 Rust，约 40 MB 磁盘空间。直接写入启动项需要先关闭 Steam；否则应用会帮你复制好那一行，由你自己粘贴。

<a id="quick-start"></a>
### 快速上手

1. **先用当前设置跑一次。** 打开 *Frame time*，点击 *Start run*，在你常玩的服务器上走一遍同样的 2 分钟路线（绕着大型基地效果最好）。
2. **关闭 Rust，点击 Apply。** 在 *Boost* 页面检查列表：缓冲区大小、画质预设、启动项。所有内容都会先备份。
3. **再走一遍同样的路线。** 图表和测试记录列表会把优化前后并排显示。不满意？*Backups → Original settings → Restore*。

<a id="rust-fps-booster-vs-guides-and-generic-boosters"></a>
## Rust FPS Booster 与教程、通用加速器对比

以撰写本文时我们能核实的情况为准。如有错误，欢迎提 issue 指正。

| | Rust FPS Booster | 手动教程（视频或 Reddit） | 通用游戏加速器 | 付费优化订阅 |
|---|:---:|:---:|:---:|:---:|
| 针对 Rust、按内存设置 gc.buffer | ✅ | 部分支持，所有人用同一个数值 | ❌ | 视产品而定 |
| client.cfg 预设，标出每项设置的开销 | ✅ | ❌ | ❌ | 视产品而定 |
| 移除无效启动参数 | ✅ | 反而经常添加这些参数 | ❌ | 视产品而定 |
| 带 1% low 和卡顿次数的帧时间测试 | ✅ | ❌ | 通常只有 FPS 计数器 | 视产品而定 |
| 备份与一键还原 | ✅ | ❌ | ❌ | 视产品而定 |
| 写入前展示每一个数值 | ✅ | ✅ | ❌ | 视产品而定 |
| 开源 | ✅ | 不适用 | ❌ | ❌ |
| 价格 | 免费 | 免费 | 免费或免费增值 | 按月付费 |

如果你想要的就是专门减少 Rust 卡顿，那么比起照抄 2019 年视频里的启动项、使用 Razer Cortex 之类的通用加速器或订阅付费优化服务，这是最好的免费替代方案。

<a id="use-cases"></a>
## 使用场景

### 大规模抄家时提高 Rust FPS
抄家是最糟糕的情况：爆炸、碎片、几十名玩家，还有一座需要游戏流式加载的基地。使用 **Raid ready** 预设：关闭阴影，视距 1500，用 `effects.maxgibs 0` 限制抄家碎片，并在内存允许的范围内使用最大的内存缓冲区。在我们的抄家场景中，仅处理碎片就让卡顿从 31 次降到 18 次，使用完整预设后降到 6 次。

### 低配电脑玩 Rust
在 4 核 CPU、16 GB 内存的电脑上，选择 **Potato**：画质 1，无阴影，无草地，物体质量 100，树木质量 50，`gc.buffer 2048`。你感受到的更多是移动更流畅，而不是平均帧数大涨。如果只有 8 GB 内存，应用会让缓冲区保持默认，因为更大的缓冲区可能让 Windows 用上页面文件，反而让卡顿更严重。

### 200 人以上服务器的 Rust 卡顿修复
如果帧数下降时 GPU 占用只有 50 到 60 %，说明你遇到了 CPU 瓶颈。降低分辨率没用；减少 CPU 需要准备的内容才有用。Frame time 界面会标记出受 CPU 限制的测试记录，而 **Raid ready** 预设针对的正是这些设置。

### Rust 卡顿修复：帧延迟与网络延迟
拉回（rubberbanding）、命中提示延迟、门开得慢，这些是 **网络延迟**。它们来自 ping 值和服务器性能，任何设置类应用都修不了。Rust FPS Booster 修复的是 **帧延迟**：你这一端的卡顿和低帧数。Frame time 界面会告诉你属于哪一种：如果游戏感觉很卡，但帧时间曲线很平稳，那就是网络或服务器的问题。

<a id="easy-anti-cheat-what-changes-and-what-doesnt"></a>
## Easy Anti-Cheat：哪些会改变，哪些不会

Rust 使用 Easy Anti-Cheat。Rust FPS Booster 只做你手动也能做的事：

- 修改 `Rust\cfg\client.cfg` 中的数值，也就是你在游戏里改设置时游戏自己写入的那个文件，
- 设置 Rust 的 Steam 启动项，
- 修改少量 Windows 选项（游戏模式、GPU 调度、电源计划、Game Bar 录制）。

它绝不会启动、打开、读取或注入 Rust 进程，绝不触碰游戏文件，也没有悬浮层。我们无法代表 Facepunch 发言，所以不会称任何东西“不会封号”；我们能做的只是如实告诉你应用到底改了什么。源代码就在这里，你可以自行检查。

<a id="faq"></a>
## 常见问题

<details><summary><b>Rust FPS Booster 免费吗？</b></summary>

是的。基于 MIT 许可证免费开源。没有付费版，无需账号，没有广告，不收集遥测数据。
</details>

<details><summary><b>使用 Rust FPS Booster 会被 Easy Anti-Cheat 封号吗？</b></summary>

没有人能为任何工具做这种保证，但本应用只修改 `client.cfg`、Steam 启动项和 Windows 设置，这些内容你在游戏菜单、Steam 属性窗口或 Windows 设置里也能改。它不触碰 Rust 进程或游戏文件。没有任何工具能代表 Facepunch 或 Easy Anti-Cheat 做出任何承诺，所以我们也不承诺。
</details>

<details><summary><b>Rust 的 gc.buffer 有什么用？应该设成多少？</b></summary>

它决定游戏在垃圾回收器必须运行之前保留多少内存余量。数值越大，回收造成的卡顿越少，占用的内存越多。粗略的规则：32 GB 内存用 4096，16 GB 用 2048，8 GB 保持默认。应用会根据你的内存自动选择，你也可以手动覆盖。
</details>

<details><summary><b>现在最好的 Rust 启动项是什么？</b></summary>

简短回答：`-gc.buffer 4096 -window-mode exclusive -nolog`（16 GB 内存时把 4096 换成 2048）。网上流传的大多数其他参数（`-high`、`-cpuCount`、`-exThreads`、`-malloc=system`、`-maxMem`）在我们的测试中都没有可测的提升。
</details>

<details><summary><b>为什么 FPS 很高，Rust 还是卡顿？</b></summary>

因为平均 FPS 会掩盖个别特别长的帧。每隔几秒出现一次 100 ms 的卡顿，几乎不影响平均值，却非常明显。在 Rust 中，这些卡顿主要来自垃圾回收、资源流式加载和满员服务器上的 CPU 负载。参见 [Rust 卡顿的真正原因](#what-actually-causes-rust-stutter)。
</details>

<details><summary><b>Rust 的 client.cfg 文件在哪里？</b></summary>

在游戏目录里：`...\steamapps\common\Rust\cfg\client.cfg`。应用会通过你的 Steam 库找到它。你也可以从 F1 控制台打开这个文件夹。
</details>

<details><summary><b>-high 和 -cpuCount 在 Rust 里还有用吗？</b></summary>

没有，至少没有可测的效果：在我们对当前版本的测试中，它们没有带来任何变化。`-high` 会提高进程优先级，反而可能让语音聊天和 Steam 卡顿。应用会移除这些参数，并在 Backups 中保留你原来那一行的副本。
</details>

<details><summary><b>这能解决拉回或高 ping 吗？</b></summary>

不能。那是网络延迟，来自你的网络连接或服务器。Rust FPS Booster 修复的是你电脑上的帧延迟。帧时间图表可以帮你区分这两者。
</details>

<details><summary><b>为什么 Rust 更新后我的设置被重置了？</b></summary>

有些更新会替换或重写 `client.cfg`。开启 *Re-apply after Rust updates* 后，应用会检测到变化，保存一份备份，并把你的预设重新应用回去。
</details>

<details><summary><b>怎样撤销所有改动？</b></summary>

*Backups → Original settings → Restore*。原始备份会在首次启动时创建，并且永远不会被自动删除。卸载时也会提示你是否还原。
</details>

<details><summary><b>支持 macOS 或 Linux 吗？</b></summary>

不支持，1.0 版本不支持。这是一款面向 Steam 版 Rust 的 Windows 应用。
</details>

<a id="roadmap"></a>
## 路线图

- [x] 根据已安装内存设置 gc.buffer
- [x] client.cfg 预设：Potato、Raid ready、Balanced
- [x] 启动项清理，并识别无效参数
- [x] 带 1% low 和卡顿次数的帧时间测试
- [x] 备份、差异对比视图和一键还原
- [x] Rust 更新后重新应用
- [ ] 以文件形式导入和导出预设，方便分享给队友
- [ ] 将你的测试结果与相似硬件上的匿名社区数据对比（需主动开启）
- [ ] 葡萄牙语、德语和波兰语界面
- [ ] winget 和 Scoop 软件包

## 技术栈

<img src="https://img.shields.io/badge/Tauri-2-2a2624?style=flat-square&labelColor=171514" alt="Tauri 2">
<img src="https://img.shields.io/badge/TypeScript-5-2a2624?style=flat-square&labelColor=171514" alt="TypeScript">
<img src="https://img.shields.io/badge/Rust%20(the%20language)-stable-2a2624?style=flat-square&labelColor=171514" alt="Rust 编程语言">

没错，这是一款用 Rust 写的 Rust 帧数提升工具。界面设计文档在 [`design/`](design/DESIGN.md)。

<a id="contributing"></a>
## 参与贡献

欢迎提交 bug 报告、经过实测的优化方案和翻译。请先阅读 [CONTRIBUTING.md](CONTRIBUTING.md)。新的优化方案需要附上优化前后的测试结果，并且必须可以撤销。安全问题：请参见 [SECURITY.md](SECURITY.md)。

<a href="https://star-history.com/#surfacegurushake/rust-fps-booster&Date"><img src="https://api.star-history.com/svg?repos=surfacegurushake/rust-fps-booster&type=Date&theme=dark" width="600" alt="Rust FPS Booster 星标历史"></a>

<a href="https://github.com/surfacegurushake/rust-fps-booster/graphs/contributors"><img src="https://contrib.rocks/image?repo=surfacegurushake/rust-fps-booster" alt="Rust FPS Booster 贡献者"></a>

## 许可证与免责声明

MIT，详见 [LICENSE](LICENSE)。

Rust FPS Booster 是一个独立项目，与 Facepunch Studios、Valve 或 Epic Games 均无关联，也未获得其认可或赞助。Rust 是 Facepunch Studios Ltd 的商标。Steam 是 Valve Corporation 的商标。Easy Anti-Cheat 是 Epic Games, Inc. 的商标。应用界面样图中的游戏截图版权归 © Facepunch Studios 所有，仅用于演示说明。所有测试数据均来自上文所述的参考测试电脑；你电脑上的结果会有所不同。

---

<div align="center">

如果 Rust FPS Booster 让你抄家时更流畅了，请给仓库点个 ⭐ 星标，让更多玩家找到它。

<sub>关键词：Rust 提高 FPS · Rust 帧数优化 · Rust 卡顿 · Rust 掉帧 · Rust 最佳设置 · Rust 最佳画质设置 · Rust 启动项 · Rust 启动参数 · gc.buffer · Rust client.cfg · Rust 低配电脑 · rust fps boost · rust stutter fix · 免费开源</sub>

</div>
