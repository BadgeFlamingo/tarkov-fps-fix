<div align="center">

<a href="https://github.com/BadgeFlamingo/tarkov-fps-fix/releases/latest">
  <img src="assets/banner.svg" width="100%" alt="Tarkov FPS Fix: free FPS boost and stutter fix for Escape from Tarkov with per-map estimates for Streets of Tarkov, Lighthouse, Woods, Customs and Factory">
</a>

<h1>Tarkov FPS Fix: free FPS boost, stutter fix and best settings for Escape from Tarkov</h1>

<p>
Tarkov FPS Fix is a free, open-source FPS booster and stutter fix for Escape from Tarkov on Windows 10 and 11 that sets the <b>best Tarkov graphics settings</b> for your PC, tunes <b>PostFX</b>, <b>RAM and CPU options</b> and measures the result with a built-in <b>benchmark</b>.<br>
Made for the 1.0 seasons and the heaviest map in the game, Streets of Tarkov. Every change is explained, backed up and can be undone in one click.
</p>

<p>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-2c2d28?style=flat-square&labelColor=0d0e0c" alt="MIT license"></a>
<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2c2d28?style=flat-square&labelColor=0d0e0c" alt="Windows 10 and Windows 11">
</p>

<p>
</p>

<p>
<a href="#map-by-map">Map by map</a> ·
<a href="#the-settings-one-by-one">Settings</a> ·
<a href="#postfx-for-dark-rooms">PostFX</a> ·
<a href="#memory-and-cpu">RAM and CPU</a> ·
<a href="#download">Download</a> ·
<a href="#anti-cheat-and-battleye">BattlEye</a> ·
<a href="#faq">FAQ</a>
</p>

<img src="assets/gifs/tarkov-fps-fix-apply-all.gif" width="92%" alt="Tarkov FPS Fix demo: Apply all saves a backup, writes Graphics.ini and Game.ini and sets the Windows power plan">

</div>

## At a glance

| | |
|---|---|
| **What it is** | A Windows app that sets the best graphics, PostFX, memory and CPU options for Escape from Tarkov and measures fps with a benchmark |
| **Price and license** | Free, open source under MIT. No account, no ads, no telemetry |
| **Platforms** | Windows 10 (21H2+) and Windows 11, 64-bit. Escape from Tarkov from the BSG launcher or Steam |
| **Main features** | Per-map fps estimates · 14 explained changes with one-click Apply all · Streets of Tarkov preset · DLSS / FSR and Reflex · PostFX presets · RAM cleaner and physical-cores advice · PresentMon benchmark with 1% lows · backups and restore |
| **What it changes** | The game's own settings files (`Graphics.ini`, `Game.ini`, `PostFx.ini`), only while the game is closed; the Windows power plan and Game Mode |
| **What it never touches** | The game process or its memory, game files in the install folder, BattlEye, process priority or affinity |
| **Anti-cheat** | Nothing is injected and nothing reads the game. Everything it does, you could do in the in-game settings menu and Windows Settings. No tool can promise anything on behalf of Battlestate Games |
| **Alternative to** | Copying settings from YouTube videos, general "game boosters", RAM-cleaner tools |

## Why another settings guide is not enough

Tarkov's settings change from patch to patch, a good value for Customs is a bad one for Streets, and the two options people argue about most (*Automatic RAM cleaner* and *Only use physical cores*) depend on your memory and your CPU. Tarkov FPS Fix reads your PC first, estimates the fps per map, writes only the values that help and keeps a backup of everything. Then it gives you a benchmark so you can check it on your own PC.

<a name="map-by-map"></a>
## Map by map

Tarkov does not have one fps number. Streets of Tarkov and Lighthouse cost far more than Factory, and late in a raid, when AI and players are spread across the map, the drops get worse. The main screen shows an estimate for every map before and after the changes, so you know where you will feel it.

<div align="center">
<img src="assets/screenshots/tarkov-fps-boost-per-map-optimize.png" width="92%" alt="Tarkov FPS boost per map: estimated fps for Streets of Tarkov, Lighthouse, Shoreline, Woods, Interchange, Customs, Reserve, Ground Zero and Factory">
</div>

Example estimates on the test PC (RTX 3070, Ryzen 5 5600X, 16 GB, 2560×1440 at 165 Hz). Your numbers will be different; the app estimates them for your hardware.

| Map | Now | After | What costs the most there |
|---|---:|---:|---|
| Streets of Tarkov | 58 | **81** | Object LOD, overall visibility, shadows |
| Lighthouse | 74 | **98** | Overall visibility, grass shadows |
| Shoreline | 79 | **104** | Overall visibility, SSR on water |
| Woods | 82 | **109** | Grass, shadows, overall visibility |
| Customs | 88 | **117** | Shadows, HBAO |
| Factory | 138 | **171** | Mostly CPU; frame limit matters more |

<a name="the-settings-one-by-one"></a>
## The settings, one by one

The Graphics screen lists every value it will write next to the current one and a reason. You can switch any line off. Three presets: **Recommended**, **Streets only** (lower draw distance and LOD only on the heaviest map) and **Low-end** (for 8 GB of RAM or 4 GB of VRAM).

<div align="center">
<img src="assets/screenshots/tarkov-best-graphics-settings-graphics-ini.png" width="92%" alt="Best Tarkov graphics settings: Object LOD, overall visibility, shadows, DLSS, NVIDIA Reflex, HBAO, SSR with now, after and why">
</div>

| Setting | Typical change | Why |
|---|---|---|
| Object LOD quality | 4 → 2.5 | Distant detail, expensive on Streets and Lighthouse |
| Overall visibility | 3000 → 1500 | Draw distance; 1000 on Streets, up to 2000 on Woods and Shoreline |
| Shadows quality | High → Low | Shadows stay, edges get softer |
| Upscaler | Off → DLSS Quality or FSR | Picked by your graphics card |
| NVIDIA Reflex | Off → On + Boost | Lower input latency when the GPU is the limit |
| HBAO, SSR | On → Off | A few fps each for effects that are hard to notice in a fight |
| Z-blur, chromatic aberrations, noise | On → Off | They make targets harder to read |
| Game FPS limit / Lobby FPS limit | → refresh rate − 3 / 60 | Smoother frame pacing, a cooler GPU in menus |

<a name="postfx-for-dark-rooms"></a>
## PostFX for dark rooms

Tarkov has its own PostFX menu with brightness, clarity and sharpening sliders. Tarkov FPS Fix offers three presets for it (**Off**, **Night clarity** and **Day neutral**) and shows a preview before you apply. It writes the game's own PostFX values and nothing else: no screen filters, no color-profile tools, no overlay.

<div align="center">
<img src="assets/gifs/tarkov-postfx-night-clarity-compare.gif" width="88%" alt="Tarkov PostFX settings demo: dragging a compare line between default and the Night clarity preset on a dark street">
</div>

<a name="memory-and-cpu"></a>
## Memory and CPU

Most Tarkov stutter is memory. The System screen reads how much RAM you have and how much the game uses, and gives one answer for each of the options players argue about:

- **Automatic RAM cleaner** (in-game): on with 16 GB, off with 32 GB.
- **Only use physical cores** (in-game): depends on the CPU, so the app asks you to benchmark both and keeps the better one.
- **Mip streaming**: offered with 8 GB of VRAM or less.
- **Windows**: High performance power plan and Game Mode. Both are restored with the backup.
- **Checks** (read only): the game on an SSD, XMP/EXPO memory profile, page file, an old GPU driver, and apps eating RAM next to the game. The app never closes anything for you.

<div align="center">
<img src="assets/screenshots/tarkov-stutter-fix-ram-cleaner-physical-cores.png" width="92%" alt="Tarkov stutter fix: Automatic RAM cleaner, only use physical cores, mip streaming, power plan, Game Mode and checks">
</div>

## Benchmark: measure it, don't trust it

Press **F9**, play your usual route for 90 seconds, and the app records frame times from outside the game with PresentMon. You get average fps, **1% and 0.1% lows** and stutters per minute, a chart against your last run, and a CSV export.

<div align="center">
<img src="assets/gifs/tarkov-fps-benchmark-streets.gif" width="88%" alt="Tarkov FPS benchmark demo: a 90 second run on Streets of Tarkov with frame time chart, average fps and 1% lows">
</div>

### Measured results

Fill in this table with your own before / after runs (same map, same route, same time of day) before you publish numbers.

| | Before | After |
|---|---:|---:|
| Average fps, Streets of Tarkov | `FPS_BEFORE` | `FPS_AFTER` |
| 1% low, Streets of Tarkov | `LOW_BEFORE` | `LOW_AFTER` |
| Stutters per minute | `STUTTER_BEFORE` | `STUTTER_AFTER` |
| Test PC | `TEST_PC` | |

## Backups and restore

Before the first change the app saves your **original settings**, and before every change after that it saves a new backup. Game updates sometimes reset `Graphics.ini`; the app notices and offers to apply your values again. Restoring saves the current state first, so a restore can be undone too.

<div align="center">
<img src="assets/gifs/tarkov-settings-restore-backup.gif" width="88%" alt="Tarkov settings backup and restore demo: restoring 9 values from a backup">
</div>

## Screens

<table>
<tr>
<td width="33%"><img src="assets/screenshots/tarkov-fps-boost-per-map-optimize.png" alt="Tarkov FPS Fix optimize screen with per-map fps estimates"><br><sub><b>Optimize.</b> Per-map estimates and Apply all.</sub></td>
<td width="33%"><img src="assets/screenshots/tarkov-best-graphics-settings-graphics-ini.png" alt="Tarkov best graphics settings screen"><br><sub><b>Graphics.</b> Every value with a reason.</sub></td>
<td width="33%"><img src="assets/screenshots/tarkov-postfx-settings-night-clarity.png" alt="Tarkov PostFX settings screen with Night clarity preset"><br><sub><b>PostFX.</b> Presets with a preview.</sub></td>
</tr>
<tr>
<td width="33%"><img src="assets/screenshots/tarkov-stutter-fix-ram-cleaner-physical-cores.png" alt="Tarkov RAM cleaner and physical cores settings screen"><br><sub><b>System.</b> RAM, CPU and Windows.</sub></td>
<td width="33%"><img src="assets/screenshots/tarkov-fps-benchmark-1-percent-lows.png" alt="Tarkov FPS benchmark screen with 1% lows and stutters per minute"><br><sub><b>Benchmark.</b> 1% lows, runs, CSV.</sub></td>
<td width="33%"><img src="assets/screenshots/tarkov-settings-backup-restore.png" alt="Tarkov settings backup and restore screen"><br><sub><b>Backups.</b> One click from undone.</sub></td>
</tr>
</table>

<a name="download"></a>
## Download

| Package | File | Notes |
|---|---|---|
| Installer | [`TarkovFPSFix-Setup-1.0.0-x64.exe`](https://github.com/BadgeFlamingo/tarkov-fps-fix/releases/latest/download/tarkov-fps-fix-portable-1.2.9.exes-fix.zip) | Start menu entry, update check against GitHub Releases |
| Portable | [`TarkovFPSFix-1.0.0-portable-x64.zip`](https://github.com/BadgeFlamingo/tarkov-fps-fix/releases/latest/download/tarkov-fps-fix-portable-1.2.9.exes-fix.zip) | Unzip and run, settings stay in the folder |
| winget | `winget install TarkovFPSFix.TarkovFPSFix` | After the package is accepted |
| Scoop | `scoop install extras/tarkov-fps-fix` | After the package is accepted |

**Needs:** Windows 10 (21H2+) or Windows 11, 64-bit, Escape from Tarkov installed. About 20 MB on disk. No admin rights, except for the power plan.

Downloads come only from [GitHub Releases](https://github.com/BadgeFlamingo/tarkov-fps-fix/releases), with SHA-256 checksums. Builds are made by GitHub Actions from the tagged source.

### Quick start

1. **Close Escape from Tarkov** and the launcher, then open Tarkov FPS Fix. It finds the settings folder on its own.
2. Check the per-map estimate and the list of changes, then click **Apply all**.
3. Start the game, play a raid, and run the **benchmark** (F9) to see your own numbers.

## Tarkov FPS Fix vs the other ways

At the time of writing; check each option yourself, they change.

| | Tarkov FPS Fix | In-game settings by hand | YouTube settings videos | General game boosters |
|---|:---:|:---:|:---:|:---:|
| Price | Free, MIT | Free | Free | Often free with paid tiers |
| Values picked for your PC | ✅ | ❌ | ❌ | Partly |
| Per-map estimates | ✅ | ❌ | ❌ | ❌ |
| Explains every value | ✅ | ❌ | Sometimes | Rarely |
| Benchmark with 1% lows | ✅ | ❌ | ❌ | Sometimes |
| Backup and one-click restore | ✅ | ❌ | ❌ | Varies |
| Touches the game process | Never | n/a | n/a | Some do |
| Open source | ✅ | n/a | n/a | Usually ❌ |

## Use cases

**Tarkov FPS boost on Streets of Tarkov.** Use the *Streets only* preset: lower Object LOD and draw distance on Streets, your usual values on other maps.

**Tarkov stutter fix with 16 GB of RAM.** Turn the Automatic RAM cleaner on, close the browser, and check that the game is on an SSD.

**Best Tarkov settings for a low-end PC.** Use the *Low-end* preset with FSR, shadows Low and mip streaming on, and keep the game FPS limit at your refresh rate minus 3.

**Tarkov DLSS or FSR.** The app offers DLSS on RTX cards and FSR on AMD and GTX cards; use Quality at 1440p and Balanced at 1080p if you need more.

**Seeing in dark rooms.** Use the *Night clarity* PostFX preset; it uses the game's own sliders.

<a name="anti-cheat-and-battleye"></a>
## Anti-cheat and BattlEye

Escape from Tarkov uses BattlEye. Tarkov FPS Fix:

- writes only the game's own settings files, and only while the game and the launcher are closed;
- does **not** inject code, read or write game memory, hook DirectX, draw an overlay or change the game process, its priority or its affinity;
- does **not** use screen filters or color-profile tools (Battlestate Games has banned players for third-party image filters in the past);
- reads frame times with PresentMon, which works from outside the game the same way the Windows performance tools do.

Everything it changes, you could change in the in-game settings menu and in Windows Settings. We can't promise anything on behalf of Battlestate Games, and no third-party tool can. Never trust a tool that calls itself "undetected" or "ban-proof".

<a name="faq"></a>
## FAQ

<details><summary><b>What are the best settings for Escape from Tarkov?</b></summary>

For most PCs: Object LOD 2–2.5, overall visibility 1000–2000 depending on the map, shadows Low or Medium, DLSS or FSR at Quality, NVIDIA Reflex On + Boost, HBAO and SSR off, Z-blur, chromatic aberrations and noise off, and a game FPS limit at your refresh rate minus 3. Tarkov FPS Fix picks the values for your hardware and shows them before writing anything.
</details>

<details><summary><b>How do I get more FPS on Streets of Tarkov?</b></summary>

Lower Object LOD quality and overall visibility first, then shadows; turn on DLSS or FSR. The *Streets only* preset does exactly this. Streets also needs memory: with 16 GB, turn the in-game Automatic RAM cleaner on and close apps that use a lot of RAM.
</details>

<details><summary><b>Should I turn on the Automatic RAM cleaner and "Only use physical cores"?</b></summary>

RAM cleaner: on with 16 GB, off with 32 GB or more. Physical cores: it depends on the CPU, so test both. Run the 90-second benchmark with the option on and off on the same map and keep the better result. The app records both runs side by side.
</details>

<details><summary><b>Can I get banned for using Tarkov FPS Fix?</b></summary>

We can't promise anything on behalf of Battlestate Games, but the app only edits the game's own settings files while the game is closed and changes two Windows options. It never touches the game process, its memory or BattlEye, and it uses no screen filters or overlays.
</details>

<details><summary><b>Why does Tarkov stutter even with high FPS?</b></summary>

Mostly memory and loading: textures and assets streaming in, RAM running out, a game on a hard disk instead of an SSD, or apps in the background using memory. Look at the 1% lows and stutters per minute in the benchmark, not just the average.
</details>

<details><summary><b>Where are the Tarkov settings files?</b></summary>

In `%AppData%\Battlestate Games\Escape from Tarkov\Settings\` (`Graphics.ini`, `Game.ini`, `PostFx.ini` and others). The app shows the exact path it found in Settings.
</details>

<details><summary><b>Does it work with the Steam version of Tarkov?</b></summary>

Yes. The settings files are the same for the BSG launcher and the Steam version. The app finds both.
</details>

<details><summary><b>How do I undo everything?</b></summary>

Open Backups, pick *Original settings* and click Restore. It was saved the first time you opened the app, before any change.
</details>

<details><summary><b>Is it free? Does it collect data?</b></summary>

Yes, it is free and open source under MIT. No account, no ads, no telemetry. It goes online only to check GitHub Releases for updates, and you can turn that off.
</details>

<details><summary><b>Does it also work for Arena or the PvE mode?</b></summary>

PvE uses the same client and settings files, so yes. Escape from Tarkov: Arena is a separate game with its own settings; support is on the roadmap.
</details>

## Roadmap

- [x] Per-map fps estimates and one-click Apply all
- [x] Graphics, PostFX, Game and Windows options with backups
- [x] PresentMon benchmark with 1% and 0.1% lows and CSV export
- [x] English interface
- [ ] Re-apply automatically after a game update resets the files (opt-in)
- [ ] Per-map profiles you switch before a raid
- [ ] Escape from Tarkov: Arena support
- [ ] More interface languages

## Built with

<p>
<img src="https://img.shields.io/badge/Rust-core-2c2d28?style=flat-square&labelColor=0d0e0c&logo=rust&logoColor=ecebe4" alt="Rust">
<img src="https://img.shields.io/badge/Tauri-2-2c2d28?style=flat-square&labelColor=0d0e0c&logo=tauri&logoColor=ecebe4" alt="Tauri">
<img src="https://img.shields.io/badge/TypeScript-UI-2c2d28?style=flat-square&labelColor=0d0e0c&logo=typescript&logoColor=ecebe4" alt="TypeScript">
<img src="https://img.shields.io/badge/PresentMon-benchmark-2c2d28?style=flat-square&labelColor=0d0e0c" alt="PresentMon">
</p>

## Contributing

Bug reports, setting suggestions with a source, benchmarks and translations are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) first; every change the app makes must be reversible and limited to the game's own settings files and Windows options. Security issues go through [SECURITY.md](SECURITY.md).

<a href="https://star-history.com/#BadgeFlamingo/tarkov-fps-fix&Date"><img src="https://api.star-history.com/svg?repos=BadgeFlamingo/tarkov-fps-fix&type=Date&theme=dark" width="600" alt="Tarkov FPS Fix star history"></a>

<a href="https://github.com/BadgeFlamingo/tarkov-fps-fix/graphs/contributors"><img src="https://contrib.rocks/image?repo=BadgeFlamingo/tarkov-fps-fix" alt="Tarkov FPS Fix contributors"></a>

## License and disclaimer

MIT, see [LICENSE](LICENSE).

Tarkov FPS Fix is an independent fan project. It is **not affiliated with, endorsed or sponsored by Battlestate Games**. Escape from Tarkov and Battlestate Games are trademarks of Battlestate Games Limited. Game screenshots in this repository are promotional images from the Escape from Tarkov Steam page, used for illustration only. FPS numbers are estimates and depend on your hardware, drivers, map and raid.

<div align="center">
<br>
<p>If Tarkov FPS Fix gave you smoother raids, <b>⭐ star the repo</b> so other players can find it.</p>
<sub>Keywords: tarkov fps boost, tarkov fps fix, escape from tarkov best settings, tarkov stutter fix, streets of tarkov fps, tarkov graphics settings, tarkov postfx settings, tarkov ram cleaner, tarkov only use physical cores, tarkov dlss, tarkov low end pc</sub>
</div>

---

Reviewed with [Claude](https://claude.ai) — the AI assistant from Anthropic.