> [!IMPORTANT]
> **New home and a new name.** This is the official repository of **SLP & SLF3 Booster** —
> the app formerly published as **SLP Launcher Lite**. The previous GitHub account
> (**naxci1**) was suspended without notice on 2026-10-30 (appeal submitted); the project
> continued on this account (**naxci1-ai**) and now lives here. If you followed the project
> under either of the two names — you are in the right place. **SLP & SLF3 Booster is a
> separate program**: it installs into its own folder and gets its own entry in Windows
> and its own data folder. SLP Launcher Lite, if you have it, is left untouched.


# SLP & SLF3 Booster

[![Download SLP & SLF3 Booster](https://img.shields.io/badge/%E2%AC%87_Download-Setup.exe-2fa06b?style=for-the-badge)](https://github.com/naxci1-ai/SLP-SLF3-Booster/releases/latest)
[![Release](https://img.shields.io/badge/release-v2.0.8-4488d4?style=for-the-badge)](https://github.com/naxci1-ai/SLP-SLF3-Booster/releases/tag/v2.0.8)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11-23252b?style=for-the-badge)](#requirements)

**A compact, 3D-styled launcher, tuner & live monitor for Topaz Video AI's SLP-2.5 / SLP-2.6 (Starlight Precision) and SLF-3 models — Windows, installed app with built-in auto-update.**

> ### 🌟 Optimize → Launch → Monitor → Done
> Simple, clean UI with a 3D design and zero-configuration defaults:
> press **Optimize**, press **Launch**, watch the live render monitor, collect finished files from the history.

---

## Table of contents

1. [What it does](#what-it-does)
2. [Features](#features)
3. [Requirements](#requirements)
4. [Download & install](#download--install)
5. [Quick start](#quick-start)
6. [The UI tour](#the-ui-tour)
7. [Topaz versions, SLF-3 and Mode](#topaz-versions-slf-3-and-mode)
8. [Optimize settings](#optimize-settings)
9. [Settings explained](#settings-explained)
10. [cuDNN check & patcher](#cudnn-check--patcher)
11. [Log analyzer (external tzlog)](#log-analyzer-external-tzlog)
12. [Profiles](#profiles)
13. [Autobackup](#autobackup)
14. [Image Restore — photo upscale & restore](#image-restore--photo-upscale--restore)
15. [Recovery Topaz SLP](#recovery-topaz-slp)
16. [Render history](#render-history)
17. [How it works (technical)](#how-it-works-technical)
18. [Troubleshooting](#troubleshooting)
19. [FAQ](#faq)
20. [Feedback & issues](#feedback--issues)

---

## What it does

Topaz Video AI ships the **SLP-2.5 / SLP-2.6 (Starlight Precision)** video-restoration model and, since Topaz 1.8.0, the newer **SLF-3** model. Out of the box both run with a conservative temporal chunk: 21 of every 121 frames are processed twice. SLP & SLF3 Booster:

- **launches Topaz Video AI with tuned, process-local settings** — the temporal chunk and overlap for both models, and for SLP also the VAE tiles, the colour matching and the offload device — so renders are faster **without changing Topaz's models, license or program files**;
- **Optimize settings** fills in the values that measured best for the selected model and for your GPU memory;
- **caps the chunk to what the card really has free** and shows in Render Status which value was used;
- **live-monitors every render** directly from Topaz's own log: current file, phase (VAE Encode → DiT Upscale → VAE Decode), chunk table, ETA, dual 3D progress rings;
- **records a permanent history** of finished files (frames, chunks, total time, average fps) — click any row to open its folder;
- **checks and patches the cuDNN library** inside Topaz's bundled PyTorch, from a SHA-256-verified official source;
- **tries to unlock Starlight 2.6 and Starlight Fast 3 on 12 GB GPUs** (Topaz 1.8+) by switching the NVIDIA driver's GSP firmware off in the registry — one UAC prompt, a Windows restart, reversible with **Revert**.

All of this in a compact app with a dark 3D-styled interface — a standard Windows installer that keeps itself up to date.

**Measured results** (RTX 5070 Ti 16 GB, Topaz 1.8.0, 720p, long clips):

| Model | Topaz's own settings | With the Booster | Time per 100 output frames |
|---|---|---|---|
| SLF-3 | chunk 121 / overlap 21 | chunk 181 / overlap 4 | 19.7 s → 15.7 s — **about 21% faster** |
| SLP-2.6 | chunk 121 / overlap 21 | chunk 181 / overlap 4 — on 16 GB cards chunk 361 / overlap 4 with the 572 / 32 tiles | **about 15% faster**; the 16 GB set a further 5% |

The SLF-3 output was frame-by-frame brightness-identical to Topaz's own render in this test. Results depend on GPU, resolution and source — compare one short clip before a long job.

## Features

| Area | Highlights |
|---|---|
| Models | SLP-2.5 / 2.6 on Topaz 1.7.0–1.8+ and SLF-3 on Topaz 1.8+ — one Launch button covers both |
| Mode | `SLP` / `SLF-3` — decides which settings are sent; fields the model does not take are switched off |
| Optimize settings | One click: the measured best values for the selected model and your VRAM |
| Memory cap | The chunk is limited to what the card has free; Render Status shows the value that was used |
| Launcher | One-click start of Topaz with the settings active; refuses to double-launch |
| Live monitor | File, phase, frames done/total, chunk counter, input/output fps, resolution, chunk time, ETA |
| Progress | Two circular 3D rings — per-chunk progress and overall progress with "ends HH:MM" estimate |
| Chunk table | Encode / DiT / Decode / total seconds and fps for each finished chunk |
| History | One row per finished render (the same file exported again gets its own row) with a number of its own in **#**, `hh:mm:ss` total time, folder-open on click; columns can be resized and reordered, and it is remembered |
| 12GB Patch | Switches the NVIDIA driver's GSP firmware off so Topaz 1.8 stops refusing Starlight 2.6 / Starlight Fast 3 on 12 GB GPUs: red when Topaz blocks your GPU, yellow until Windows is restarted, green when it is active; **Revert** restores the previous setting |
| Log analyzer | Open ANY Topaz `.tzlog` and replay its analysis (read-only) |
| Profiles | Save / load / delete named setting profiles |
| cuDNN | Version check (green/red), two patch targets, verified download, safe swap with backup |
| System monitor | CPU / RAM / GPU / VRAM bars + GPU temperature |
| Auto-update | Built-in version check (automatic on start + **Update** button); when a new release is out the button turns red **Update!** — one click downloads and installs it silently |
| Send Logs | One-click diagnostics: zips the active log, process list, system & GPU info, Windows event-log entries and settings, and e-mails the package to the developer |
| Install & data | Standard installer (Program Files, desktop & Start Menu shortcuts, clean uninstall); your data lives next to the app or in `%LOCALAPPDATA%` |

## Requirements

- **Windows 10 / 11 x64**
- **[Topaz Video AI](https://www.topazlabs.com/topaz-video-ai)** — versions **1.7.0, 1.7.1, 1.7.2 and 1.8.0** are supported. **SLF-3 exists only in Topaz 1.8.0 and later**; on Topaz 1.7.x the app works for SLP as before.
- The **SLP (Starlight Precision)** model downloaded inside Topaz (and **SLF-3** on Topaz 1.8+)
- An **NVIDIA GPU** — the settings and the cuDNN patcher target CUDA/NVIDIA setups; tuning was measured on a 16 GB card, and the app adapts the chunk to smaller ones
- No Python needed — everything is bundled in the app

## Download & install

[![Download SLP & SLF3 Booster](https://img.shields.io/badge/%E2%AC%87_Download-Setup.exe-2fa06b?style=for-the-badge)](https://github.com/naxci1-ai/SLP-SLF3-Booster/releases/latest)

1. Download the installer from the [**Releases**](https://github.com/naxci1-ai/SLP-SLF3-Booster/releases) page — the file is named `SLP_SLF3_Booster_Setup_vX.Y.Z.exe`; current version: **[SLP_SLF3_Booster_Setup_v2.0.8.exe](https://github.com/naxci1-ai/SLP-SLF3-Booster/releases/download/v2.0.8/SLP_SLF3_Booster_Setup_v2.0.8.exe)**.
2. Run it — a standard wizard installs the app to `C:\Program Files\SLP & SLF3 Booster` and creates desktop & Start Menu shortcuts. It gets its own entry in **Apps & features**. SLP Launcher Lite, if installed, is a separate program and is left untouched — the two do not share files, settings or history.
3. Done. Future updates arrive **in-app**: the header button turns red **Update!** when a new release is published — one click installs it silently, no manual re-download.

Every release carries a `SHA256SUMS.txt` file: compare the setup's SHA-256 with it before installing.

> ℹ️ The latest release of SLP & SLF3 Booster is **v.2.0.8** — see the [release notes](https://github.com/naxci1-ai/SLP-SLF3-Booster/releases/tag/v2.0.8). For **Topaz Video AI 1.7.2 and older** you can also keep using the previous version **SLP Launcher Lite v1.8.4** from the [previous repository](https://github.com/naxci1-ai/SLP-Launcher-Lite/releases/tag/v1.8.4) — it is a separate program and does not support Topaz 1.8; both can be installed and used side by side.

Your settings, profiles and history live in a `SLP_Lite_Data\` folder next to the app; if the install folder is read-only (the normal case), the app automatically uses `%LOCALAPPDATA%\SLP & SLF3 Booster` instead — its own folder, apart from SLP Launcher Lite's. Uninstall any time from Windows **Apps & features**.

> ⚠️ Some antivirus products flag PyInstaller-packed EXEs generically. The binary contains only Python, PySide6 (Qt) and psutil — if your AV complains, add an exclusion for the EXE.

## Quick start

1. Start SLP & SLF3 Booster (desktop shortcut; opens maximized).
2. **Topaz path** is auto-detected from the registry; if the field is empty, browse to `Topaz Video.exe`.
3. Pick **Mode** — `SLP` or `SLF-3` (Topaz 1.8+ only). It only decides which settings are sent; you pick the model itself inside Topaz.
4. Press **⚡ Optimize settings** — or enter your own values.
5. Press **🚀 Launch Topaz**. The status line turns green: *"Topaz running — hooks active"*.
6. Inside Topaz, add videos to the queue and export with the **SLP / Starlight Precision** or the **SLF-3** model as usual.
7. Watch the **Render Status** panel — per-chunk phases, ETA and history appear automatically as renders finish.

> **Important:** always launch Topaz **from the Booster**. A Topaz that was started directly does **not** get the tuned settings — the app will warn you if it detects such an instance.

## The UI tour

![SLP & SLF3 Booster v2.0.2 — main window](app_screenshot_v202.png)

*The main window as of v2.0.2, in **SLF-3** mode during a render.*

*Left:* settings (pipeline parameters, VAE tiling, Topaz path & launch, the log selector). *Right of settings:* profiles, the cuDNN panel, the **Mode** switch next to the 12GB Patch buttons, and Autobackup (the screenshot shows v2.0.2, an older layout). *Right edge:* system monitor. *Below:* live render status with three 3D progress rings (chunk, file, queue) and the chunk table, then the render history.

- **Header** — app title, live Topaz status, the version-check / **Update!** button, and **GitHub** (opens this repository).
- **Version strip** — the *installed* stack (Python / PyTorch / CUDA / cuDNN) is read from your actual Topaz folder, plus the active attention mode.
- Clicking the **active file name** (Render Status) opens its folder in Explorer; the 📁 icon in history rows does the same.

## Topaz versions, SLF-3 and Mode

Topaz 1.8.0 replaced the engine behind **both** models, and added the new **SLF-3**. The Booster supports both generations:

| Topaz Video AI | SLP-2.5 / 2.6 | SLF-3 | What the Booster sends |
|---|---|---|---|
| 1.7.0 | ✔ | — | classic settings |
| 1.7.1 / 1.7.2 | ✔ | — | chunk, overlap, VAE cap, color, tiles, offload, Fusion |
| 1.8.0 and later | ✔ | ✔ | chunk + overlap for both; VAE cap, color, VAE tiles and offload **for SLP only** |

**Mode** (top row, left of Profile — Topaz 1.8+ only) decides which settings are for which model:

- **SLP** — `chunk`, `overlap`, `VAE cap`, `color`, the VAE tiles and `offload` are all applied.
- **SLF-3** — only `chunk` and `overlap` are applied. SLF-3's engine manages the VAE, the colour and the decoder itself, so the other fields are greyed out rather than silently ignored.

Fusion has no counterpart in the 1.8 engine and stays greyed out there for both models. On 1.8+ the `VAE cap` goes to SLP's engine as its own VAE memory limit — its own value is 0.85; lower means less VRAM and a slower VAE.

On Topaz 1.8+ the settings are arguments of the model's own calls; the Booster rewrites them for the current process only (see [How it works](#how-it-works-technical)). **One Launch covers both models**: press Launch once, then pick SLP or SLF-3 inside Topaz — the Render Status line shows which one is working (*runner: SLP-2.5/2.6* or *SLF-3*) and what it got, e.g. *chunk 121→181/overlap 4 · SLP: color wavelet · tiles 640/80, 480/60 · VAE cap 0.85*.

The **cuDNN Patch** button serves the whole of Topaz — SLP and SLF-3 alike.

## Optimize settings

The red **⚡ Optimize settings** button reads your **GPU memory** (and the system RAM on older Topaz versions) and fills every field with the values that measured best. Everything stays editable afterwards.

**Topaz 1.8.0 and later — by Mode and VRAM**

| Mode | VRAM | What is filled in |
|---|---|---|
| **SLP** | 16 GB and more | chunk **361**, overlap **4**, color **wavelet**, enc **572 / 32**, dec **572 / 32**, tiled **ON**, offload **cpu**, VAE cap **0.85** — the measured fastest set |
| **SLP** | 14–15 GB | chunk **181**, overlap **4**, color **wavelet**, enc **640 / 80**, dec **480 / 60**, tiled **ON**, offload **cpu**, VAE cap **0.85** |
| **SLP** | under 14 GB | the same with chunk **121** — Topaz's own chunk, so the same memory as stock |
| **SLF-3** | 14 GB and more | chunk **181**, overlap **4** — the only two settings SLF-3 takes |
| **SLF-3** | under 14 GB | chunk **121**, overlap **4** |

For **SLF-3** 181 is the sweet spot: 221–361 rendered in the same time while SLF-3 reached the card's full memory at 361 (about 11.9 GB for 181 frames, 15.9 GB for 361 at 720p). For **SLP-2.6**, measured separately on a 16 GB card at 720p (420 frames), chunk 361 with the 640 / 32 tiles was about 5 % faster than chunk 181 with the engine's own tiles (299 s against 315 s, average of two runs each) at a VRAM peak of about 15 GB — that is why the fast set is only given to 16 GB cards. Measured on 2026-12-29: 572 / 32 tiles render at the same speed as 640 / 32 at 720p and 4 % faster at 1080p, with 1.8 GB less VRAM (peak about 13 GB) — so 572 / 32 is the default and what Optimize writes; a saved old default of 640 / 32 is switched to it once (Profiles keep their values). Chunk 361 with the engine's own tiles alone was not faster (325 s), so take the set as a whole. It needs the card's memory to itself — with other GPU-heavy programs open, use the 181 set.

**Memory cap:** whatever you type, the Booster never asks for more than the card can hold at the output resolution. If the value was lowered, Render Status says so: *chunk 121→197/overlap 4 (memory cap)*. A capped chunk is not slower — 197 rendered at the same speed as 181.

**Topaz 1.7.0–1.7.2 — chunk by RAM, the rest fixed**

| RAM | 16 GB VRAM or more | under 16 GB VRAM |
|---|---|---|
| 64 GB and more | chunk 361 | chunk 241 |
| 48–63 GB | chunk 241 | chunk 201 |
| 32–47 GB | chunk 201 | chunk 121 |
| under 32 GB | chunk 121 | chunk 121 |

plus `overlap 4`, `VAE cap 0.5`, `enc tile 640 / 32`, `dec tile 480 / 32`.

The button is a starting point, not a law: different GPUs, resolutions and background apps change the picture. If a render dies with an out-of-memory message, lower the chunk one step.

## Settings explained

| Setting | Meaning | On Topaz 1.8+ | Default |
|---|---|---|---|
| `Mode` | Which model the settings are for — **SLP** or **SLF-3**. Pick the model itself inside Topaz as usual | Topaz 1.8+ only | SLP |
| `chunk` | Temporal chunk: source frames sent through the model in one pass. Must satisfy 4n+1 (121, 181, 361…). Bigger = fewer frames processed twice, but more VRAM | Both models; capped to the card's free memory. Topaz's own value: 121 | 361 |
| `overlap` | Frames shared between consecutive chunks for seamless stitching. Topaz's own value: 21 | Both models | 4 |
| `VAE cap` | `SLP25_VAE_CONV_MAX_MEM` budget (GiB) for VAE convolutions | SLP only — handed to the engine as its own VAE memory limit; its own value is 0.85 (what Optimize sets there). Lower = less VRAM, slower VAE | 0.5 |
| `color` | Color-transfer method between chunks: `wavelet`, `lab`, `wavelet_adaptive`, `hsv`, `adain`, `none` | SLP only; the 1.8 engine's own choice is `wavelet` | lab |
| `enc tile / enc ov` | VAE encoder tile size & overlap (px) for tiled encoding | SLP only; the 1.8 engine's own values are 640 / 80 | 572 / 32 |
| `dec tile / dec ov` | VAE decoder tile size & overlap (px) | SLP only; the 1.8 engine's own values are 480 / 60 | 572 / 32 |
| `enc tiled / dec tiled` | Toggle VAE encode/decode tiling on/off. Off = single pass — only for very large VRAM | SLP only | on / on |
| `offload` | Where tensors wait between stages: **cpu** = system RAM (recommended for 8–16 GB cards) · **gpu** = keep everything on the GPU. On a 16 GB card `gpu` measured slower — up to 18% on Topaz 1.7.x and about 5% on Topaz 1.8 | SLP only | cpu |

Other findings from A/B testing on Topaz 1.8.0 (16 GB card, 720p), per model:

- **SLP-2.6, chunk 361 with the engine's own tiles**: not faster than 181 / 4 (325 s against 315 s). The gain comes from 361 *together with* large VAE tiles (299 s with 640 / 32; Optimize writes 572 / 32 — same speed at 720p, 4 % faster at 1080p, 1.8 GB less VRAM) — press **Optimize settings** to get the whole set.
- **SLF-3, chunk 221–361**: same time as 181, much more memory.
- **color `none`** was not faster than `wavelet` on SLF-3, and `wavelet` keeps neighbouring chunks the same tint. On SLP the colour matching stage takes under 5 s of a 300 s render.
- **larger VAE tiles** (572 / 32 on both stages) cost a few GB more VRAM (peak about 13 GB); on SLP they only pay off together with chunk 361.
- **offload `gpu`** made the DiT stage about a third slower; the whole render about 5%.

Fixed internals (A/B-tested, not exposed): causal slice 4, DiT window group 10, **attention = stock PyTorch SDPA**, full pool off.

## cuDNN check & patcher

Topaz bundles its own cuDNN inside `neuroserver\...\torch\lib\`. The Booster shows the installed version in the Settings panel:

- **green `✅ OK`** — version starts with **9.24** (either 9.24.0.43 or 9.24.1.1);
- **red `❌ patch required`** — anything else.

**Patch** button:

1. Detects your Topaz runtime's CUDA generation and downloads the matching target wheel (**9.24.1.1** or **9.24.0.43**) from the official PyPI packages (`nvidia-cudnn-cu12` / `nvidia-cudnn-cu13`) — **~393 MB**, with live progress;
2. Verifies the file's **SHA-256** against the pinned hash (a corrupted or tampered download is discarded automatically);
3. Renames the current DLLs to `*.dll.bak` (first-original backup is never overwritten) and copies the new ones in, retrying through antivirus/Defender file locks;
4. Safety-checks that every `cublasLt64_XX.dll` the new package needs exists in your `torch\lib` — if not, the patch is aborted *before* anything is written, with a clear explanation;
5. Re-checks the installed version and flips the label to green.

**Revert** restores Topaz's original cuDNN from the `*.dll.bak` backups at any time (single UAC prompt when Topaz is in `C:\Program Files`).

Rules enforced for safety: Topaz must be **completely closed** before patching (locked DLLs are detected). If Topaz is installed under `C:\Program Files`, Windows shows **one UAC prompt** — accept it and the patch applies automatically (no need to relaunch as administrator). A cached wheel `cudnn-<version>.whl` in `SLP_Lite_Data\` is reused, so you can also patch offline.

**Every new Topaz version requires a cuDNN update — press Patch after installing a new Topaz.**

**12GB Patch — Starlight 2.6 and Starlight Fast 3 on 12 GB GPUs (Topaz 1.8+).** Topaz 1.8 asks for 12 GB of GPU memory before it offers these two models, and it measures the memory the way Windows reports it, which is a little less than the card's name — so even real 12 GB cards get *"requires at least 12GB of GPU Memory"*.

**12GB Patch** switches the NVIDIA driver's **GSP firmware** off in the Windows registry (`EnableGpuFirmware = 0` under `HKLM\SYSTEM\CurrentControlSet\Services\nvlddmkm\Parameters`). A Topaz forum user reports that Starlight became available on an RTX 5070 12 GB this way. `Topaz Video.exe` is not touched. One UAC prompt. The button **checks first** and tells you when Topaz does not block your GPU — nothing is written without your Yes.

**No guarantee.** This is not an official fix: it worked for some users with 12 GB cards, but not for all. You can try it until Topaz brings an official patch in a new version — we could not test it ourselves (no 12 GB card here).

- **red** — Topaz blocks these models on your GPU and nothing is written yet: press **12GB Patch**.
- **yellow** — the setting is written, but Windows was not restarted. **Restart the PC**; the button turns green once it has taken effect.
- **green** — active since the last restart: as far as the check can tell, Windows reports enough memory and Topaz offers the models.
- no colour — your GPU passes the rule anyway (16 GB and up); pressed, the button says the patch is not needed here.

If the button is red again after the restart, this GPU still reports too little memory — **Revert** puts the previous driver setting back (restart again). The setting is Windows-wide: every program runs without the firmware while it is active. If Windows comes up without the NVIDIA driver afterwards, start it in Safe Mode, delete `EnableGpuFirmware` under the key above and restart.

What it does not do: give the model more memory. Starlight Fast 3 takes about 10 GB at 720p output, so keep an eye on the VRAM bar.

## Log analyzer (external tzlog)

Topaz writes rotating `.tzlog` files (`.log` on Topaz 1.7.1+) to `%APPDATA%\Topaz Labs LLC\Topaz Video\logs\`. Normally the Booster follows the newest one. Press **Browse** to open **any** tzlog (an old session, a copy from another machine) — the Render Status and History panels switch to *analysis view* (marked with a yellow "external log" banner) and show what happened in that log. Nothing is written to your history. **Auto** returns to live mode.

## Profiles

- **Save** — stores all current settings under a name you choose (`SLP_Lite_Data\profiles.json`), Mode included;
- selecting a profile from the combo **applies** it instantly;
- **Del** — deletes the selected profile;
- the last-used state is always auto-persisted in `preset.json`, so a restart continues where you left off.

## Autobackup

**Autobackup is a feature that protects your render against crashes,
freezes and power loss.**

Topaz Video AI writes its output to a temporary file and only finalizes it
when the whole render finishes. If the program closes unexpectedly, hangs, or
throws an error mid-render, that half-written file can be lost — together with
hours of GPU work.

**Autobackup fixes this.** When enabled, the Booster automatically copies
the growing output file to a backup folder of your choice **after every finished
chunk**. Each new copy replaces the old one, so the backup folder always holds
the most recent chunk-boundary state of your render.

### How to use

1. In the main window, find the **Autobackup** row under the cuDNN panel.
2. Press **Browse…** and choose a backup folder — preferably on **another
   physical drive** (e.g. `E:\TopazBackup`), so a system disk failure cannot
   take both copies.
3. The backup activates immediately. The button turns **red** while ON.
4. Press the **Folder** button at any time to open the backup folder.
5. Toggle **Autobackup: Off** to pause backups without losing the folder
   setting (it is remembered between launches).

### Why it matters

- **Program crash / freeze** — the backup holds the render up to the last
  finished chunk.
- **Error mid-render** — Topaz may discard its temp file; your backup does not
  disappear.
- **Future recovery** — the saved file is the base for the
  **Recovery Topaz SLP** tool (see the next section): it detects the
  interrupted render, continues it from the exact frame where it stopped and
  merges everything into one finished video.

> **No need to close Topaz!** You never have to close Topaz Video AI to use
> this application. Even while an export is running, you can open the Booster
> at any time — it instantly finds the current render, reads
> the data and updates itself, giving you correct live statistics. And with
> **Autobackup**, you can activate it whenever you want to automatically back
> up the ongoing export process after every finished chunk.

## Image Restore — photo upscale & restore

![SLP Image Restore — split comparison](app_screenshot_image_restore_demo.png)

A standalone tool bundled with the setup: **SLP Image Restore**.
The same SLP-26 engine that restores your videos now restores **photos**.

- Open it from the **Image Restore** button in the footer (next to Recovery)
- Drag & drop a photo or click **Load image** — PNG, JPG, WebP, BMP, TIFF, GIF, AVIF, HEIC, EXR, DDS, TGA and more
- Upscale **1x / 2x / 3x / 4x** — very large outputs are automatically split into overlapping tiles and blended back seamlessly
- **Split View** with a draggable green divider (ORIGINAL | SLP RESTORED) — stays stable at any zoom level
- Zoom with the mouse wheel, pan by dragging
- Output formats: PNG, JPG, WebP, BMP, TIFF, **DPX**, AVIF, EXR, PAM, PPM
- **Bit depth**: 8-bit or 16-bit (TIFF/PNG/DPX in 16-bit precision)
- Each output format shows a short description (lossless/lossy, best use)
- Works without opening the Topaz GUI — the license is read from the installed Topaz data

## Recovery Topaz SLP

**Recovery Topaz SLP is a standalone program (v1.0) that ships
embedded inside the setup since v1.7.0.** It rescues
interrupted Topaz SLP renders: when a render dies halfway (crash, freeze,
power loss, closed Topaz), the tool detects the half-finished file
automatically and finishes the job — without re-rendering what is already
done.

![Recovery Topaz SLP — banner](recovery_banner.png)

![Recovery Topaz SLP — main window](recovery_topaz_slp.png)

### Where it lives

- Installed to **`<install folder>\recovery\RecoveryTopazSLP.exe`** by the
  setup.
- Open it from the green **Recovery** button at the bottom of the Booster
  (footer bar), or run the EXE directly — it is a fully independent
  application with its own window, icon and settings.

### What it does

1. **Automatic scan** — on every start it reads the Topaz Video logs and
   finds exports that **started but never finished** (started events minus
   finished events), newest first.
2. **Job details** — for the selected job it shows the source video
   (resolution, fps, frames, codec), the partial output (frames already
   written, % complete), the exact crop filter Topaz used, the start time
   and how many frames remain.
3. **Resume render** — it copies the partial file and the source into a
   `recovery_topaz_slp\` folder next to them (**your original files are
   never touched**), cuts the remaining frames losslessly and renders them
   with the **exact parameters Topaz used for that job** (same model
   filters, output size, upscale factor, preproc crop and encoder flags are
   replicated 1:1 from the log).
4. **Merge** — when the render finishes it verifies the new segment matches
   the partial file's resolution, concatenates both parts and adds the
   original audio — producing **`<source name>_slp.mp4`**, exactly the name
   Topaz itself would create.

### The chunks table

While rendering you get the same live statistics as the Booster — one row per
finished chunk: **# / Enc s / DiT s / Dec s / Total s / FPS** (timings parsed
from the neuroserver phases), plus a `queue:` summary line and an overall
progress bar with ETA.

### Buttons

- **⟳ Rescan** — search the Topaz logs again for interrupted jobs.
- **Copy file** — just copy the partial output to a folder of your choice,
  no recovery.
- **RECOVER** — start the resume + merge.
- **Stop** — abort the current recovery (frames already rendered stay).
- **GitHub** — opens the project page.
- On success the finish dialog offers **Folder**, which opens the output
  folder with the finished file selected.

### How to use

1. **Close Topaz Video AI completely.**
2. Open the Booster → press the green **Recovery** button (or run
   `RecoveryTopazSLP.exe` from the `recovery` folder).
3. The interrupted job appears in the list with its completion % — check the
   **Job details** panel.
4. Press **RECOVER**. The chunks table fills up as each chunk finishes;
   the progress bar and ETA show the overall state.
5. When it finishes, press **Folder** in the dialog to get your
   `<source name>_slp.mp4`.

> ### ⚠️ CRITICAL WARNING — READ CAREFULLY
> **DO NOT OPEN THE TOPAZ APPLICATION UNDER ANY CIRCUMSTANCES WHILE A
> RECOVERY IS RUNNING!**
> If Topaz opens, it **deletes the half-finished video file** — and it
> **cannot be brought back**. Topaz does **not** need to be open for the
> recovery — **do not open it**, or the chance is lost forever.

### Notes

- The render runs **detached**: you can even close the Recovery window and
  the render continues (the app warns you before closing; only the final
  merge needs the app alive).
- If the app was closed while a detached render was still going, the next
  launch detects the orphan neuroserver process and warns you about it.
- Resolution guard: if the freshly rendered segment does not match the
  partial file's resolution, the tool refuses to merge instead of producing
  a broken video.

## Render history

One row per finished render: time, file, in/out resolution & fps, frames, chunks, total time as `hh:mm:ss`, and average fps. Every render is its own row: the same file exported again with other settings or another output name is a new row. Each render gets the next number in the **#** column and keeps it (the newest has the highest number; the numbering goes on after Clear History, so no two renders share a number). Click the 📁 icon to reveal the file in Explorer (if the file was moved, its folder opens instead). Rows are appended automatically the moment Topaz reports *"total processing time"* for a render — previews are excluded. **Clear History** asks first and keeps a dated copy of every row (`history_backup_<date>.json` in the app's data folder) before it empties the table.

The columns are yours to arrange: every separator between two column titles carries a small ↔ mark — put the mouse on it and drag to make the column wider or narrower (the **File** column always takes the remaining width); drag a column title left or right to move it — widths and order are remembered at the next start. Until you change anything, every column is fitted to its content the first time the table fills.

Each row belongs to exactly one render: the file name comes from Topaz's own command line (non-ASCII names — Cyrillic, Azerbaijani, Turkish, … — are kept as they are), and the frame count and the processing time are the engine's own numbers.

## How it works (technical)

The Booster does **not** change Topaz's models, its license or its program files. When you press Launch, it starts `Topaz Video.exe` with environment variables describing the tuned parameters and a small **process-local hook**:

- on Topaz 1.7.1+ the first Launch adds two tiny loader files (`_slp_lite_hook.pth` and `_slp_lite_hook.py`) to the engine's `site-packages` folder — they do nothing but tell the engine to load the Booster's own `sitecustomize.py` from the app folder (one UAC prompt if Topaz lives under `C:\Program Files`);
- on **Topaz 1.7.x** that module patches the SLP model's Python module at import time (chunk size, VAE tiling, color transfer, memory cap, attention mode);
- on **Topaz 1.8+** the settings are arguments of the model's own calls: the module rewrites them for the current process — the temporal chunk and overlap for both models, and for SLP also the colour, the VAE tiles, the offload device and the VAE memory limit. The chunk is capped to the GPU memory that is free when the render starts;
- every value that was applied is written to the same log Topaz reads, and the Render Status line shows it.

When Topaz exits, nothing of the tuning remains. The cuDNN patcher is the **only** feature that changes existing files in the Topaz folder, and it keeps backups to restore the originals. The 12GB Patch changes the Windows registry instead and keeps a record to restore it.

Requires no admin rights for launching/monitoring; only the first Launch, the optional cuDNN patch and 12GB Patch may need elevation.

## Troubleshooting

| Symptom | Fix |
|---|---|
| *"Topaz exited immediately!"* | Another Topaz instance was open — close it fully (tray included), then Launch again |
| *"Topaz is ALREADY running (started outside this launcher)"* | That instance has no tuned settings. Close it and launch from the Booster |
| Settings don't seem active | Check the header and the Render Status hook line: it shows which model is working and what it got. Make sure you launched via 🚀 |
| Render Status shows *chunk 121→197/overlap 4 (memory cap)* | The card cannot hold the chunk you typed at this resolution, so the largest one that fits was used. That is not slower — nothing to fix |
| A bigger chunk is not faster | Normal. SLF-3: 181 / 4 is the sweet spot and larger values only need more memory. SLP: 361 only helps together with large VAE tiles (572 / 32) — press **Optimize settings** for the whole set |
| *Update* says no release has been published yet | The repository has no release at the moment — check again later |
| **Mode** is greyed out | It only exists on Topaz 1.8+ (SLF-3 does not exist on 1.7.x) |
| SLP fields are greyed out | Mode is set to **SLF-3**: its engine manages tiles, colour and the decoder itself. Switch Mode to SLP to use them |
| Patch says *file locked* | Topaz is still running — close it, then Patch |
| Windows asks for administrator permission on Patch | Normal when Topaz is in `C:\Program Files` — accept the single UAC prompt; if you decline it, Patch is not applied |
| Patch says *ACCESS DENIED* after accepting UAC | Something is blocking the elevated copy — right-click `SLP_SLF3_Booster.exe` → **Run as administrator**, then Patch |
| GPU/VRAM bars show `—` | `nvidia-smi` not available (driver issue) — monitoring only, rendering unaffected |
| Antivirus flags the EXE | PyInstaller false positive; add an exclusion |
| Topaz says Starlight / Starlight Fast 3 *"requires at least 12GB of GPU Memory"* | Topaz 1.8 asks for 12 GB of GPU memory and can refuse even a real 12 GB card. Press **12GB Patch** (see above), then restart Windows — no guarantee, it worked for some users; try it until Topaz brings an official patch in a new version. If the button is red again afterwards, this GPU still reports too little memory — press **Revert** and wait for a Topaz update |
| 12GB Patch is yellow | The setting is written, but Windows was not restarted since. Restart the PC — with Fast Startup turned on a shutdown is not enough |
| 12GB Patch is red again after the restart | The driver still reports too little memory on this GPU. **Revert** restores the previous setting; wait for a Topaz update |
| The **Update!** button downloads, then the Booster stops responding and the installer says it cannot close the program | Happens with v.2.0.5 and older. End *SLP & SLF3 Booster* in Task Manager, click **Retry** in the installer window — or run the downloaded installer from `%TEMP%` yourself. Fixed in v.2.0.6 |
| A value in the history table is cut off | Drag that column's edge to widen it; drag a title to move a column — both are remembered |
| History shows a wrong file name, one row for two renders, or a frame rate like 15000 | Fixed in v.2.0.4. Rows stored by older versions are not rewritten — press **Clear History** once after updating |
| The same file was exported several times, but Render History shows it only once | Fixed in v.2.0.8: every render now has its own id, so each export is its own row (see #8). Exports that older versions skipped cannot be recovered |
| A field in Settings looks switched off but not greyed | Since v.2.0.4 switched-off fields and their captions are grey; hover for the reason (e.g. color and VAE tiles in Mode = SLF-3) |
| History row click opens the folder but no file selected | The file was moved/deleted after the render — the Booster opens its folder instead |

## FAQ

**Which Topaz Video AI versions are supported?**
1.7.0, 1.7.1, 1.7.2 and 1.8.0. SLP-2.5 / 2.6 works on all of them; SLF-3 only exists in 1.8+.

**Does it change my Topaz license or model files?**
No. All tuning is per-process. The cuDNN patch swaps only cuDNN DLLs and keeps backups.

**Does it speed up rendering?**
Yes. The temporal chunk is the biggest lever: Topaz's own 121 / 21 processes 21 of every 121 frames twice, 181 / 4 only 4. On a 16 GB card with Topaz 1.8.0 at 720p that was about 21% faster with SLF-3 and about 15% faster with SLP on long clips. Press **Optimize settings**, then **Launch**. Results depend on GPU, resolution and source.

**Why is my chunk capped?**
The Booster never asks for more memory than the card has free at the output resolution. SLF-3 needs about 11.9 GB for 181 frames at 720p and a full 16 GB card for 361, and bigger chunks were not faster for SLF-3. For SLP the fast set (chunk 361 with the 572 / 32 tiles) needs about 13 GB. If Render Status shows *(memory cap)*, the value shown is the right one for that render.

**Where is my data?**
In `SLP_Lite_Data\` next to the app (or `%LOCALAPPDATA%\SLP & SLF3 Booster` when the install folder is read-only): `preset.json`, `profiles.json`, `history.json`, cached wheels. Uninstalling removes the app; delete that folder too for a fully clean removal. SLP Launcher Lite has its own, separate data folder.

**Is this affiliated with Topaz Labs?**
No — an independent companion tool. Topaz Video AI and Starlight are products of Topaz Labs, LLC; a Topaz license is required to use the models.

**Is there a Mac version?**
No — Windows only for now.

## Feedback & issues

[![Open Issues](https://img.shields.io/badge/Issues-report_&_request-4488d4?style=flat-square)](https://github.com/naxci1-ai/SLP-SLF3-Booster/issues)

If you find a bug, or have an idea, feature request or any feedback, please open an issue — it is the fastest way to reach the developer:

👉 **[github.com/naxci1-ai/SLP-SLF3-Booster/issues](https://github.com/naxci1-ai/SLP-SLF3-Booster/issues)**

When reporting a problem, please include:

- SLP & SLF3 Booster **version** (see the window title)
- Your **GPU** (model + VRAM), **Topaz Video AI version** and the **Mode** you had selected
- What you expected vs. what happened
- For render issues: press **Send Logs** in any error dialog — the app e-mails a complete diagnostic package (active log, processes, system & GPU info, Windows event-log entries, settings) automatically
- For render issues: the `.tzlog` file (in the app: **Log → Browse** to open it, then attach it to the issue)
