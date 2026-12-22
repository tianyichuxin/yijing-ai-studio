# Yijing AI Creative Studio

**[中文](README.md) | English**

**One director's pipeline that turns a novel into a deliverable short series**: story → script → storyboard → keyframes → video → voiceover → final cut, all running on your own machine; bring your own models (BYOK) and your work never leaves your disk.

> **V2 is out (2026-12-05)**: fully free, unlimited episodes, unlimited productions; a rebuilt prompt and art-style system, and long-running tasks moved off the main thread. See "V2: before and after" below.

<img src="v2-banner.png" alt="Yijing V2: fully free, unlimited runs" width="880" />

**[Download for Windows](https://yijing.mingxuan.tech/downloads/yijing-2.0.0-Windows-Setup.exe) ｜ [macOS](https://yijing.mingxuan.tech/downloads/yijing-2.0.0-Mac-Installer.dmg) ｜ [Linux](https://yijing.mingxuan.tech/downloads/yijing-2.0.0-Linux-amd64.deb)** · Latest version and release notes: see [Releases](../../releases)

## Three Steps

1. **Install**: pick your platform (169 / 218 / 176 MB); unsigned-build prompts are covered below. ffmpeg ships with the installer — no separate Python setup needed.
2. **Connect a model**: open "Models & Services → Providers" and enter your own vendor key (any OpenAI-compatible endpoint works). Text, image, video, voiceover, music and SFX can each use a different provider. For local image / video generation, point at ComfyUI (`http://127.0.0.1:8188`); for local text, Ollama (`http://localhost:11434`) — neither needs a key.
3. **Ship one episode**: create a project, import a novel or script → AI produces the story and storyboard → keyframes → video → voiceover → final cut. **The free tier allows unlimited episodes and unlimited 720P exports** (1080P: 10 episodes total, re-exporting the same episode is unlimited).

> The free tier opens every generation capability with no sign-up and no account; finished videos carry a brand watermark and are bound to the local machine. The commercial license adds no watermark, all resolutions, with export quota and concurrency set by tier, activated offline with no callbacks.

## Download

- **Official website (recommended)**: <https://yijing.mingxuan.tech>
- **GitHub Releases**: the [Releases](../../releases) tab on this page (mirror, may lag behind the official website; releases are the source of truth for versions and notes)

| Platform | Installer                    | Version | Size    |
| -------- | ---------------------------- | ------- | ------- |
| Windows  | `Setup.exe` (NSIS, x64)      | 2.0.0   | ~169 MB |
| macOS    | `DMG` (arm64, Apple Silicon) | 2.0.0   | ~218 MB |
| Linux    | `deb` (amd64)                | 2.0.0   | ~176 MB |

> The current build is not code-signed or notarized: on Windows, choose "More info → Run anyway" if SmartScreen prompts; on macOS, allow the app once under "System Settings → Privacy & Security". There is no auto-update — grab the new installer from the download page and install over the old one; existing projects are left untouched.

## V2: before and after

V2 is a whole-product upgrade, not a few new buttons: **story breakdown, storyboarding, keyframes, video and voiceover are all open, and finishing a whole series does not count against anything**. The art-style and prompt system was rebuilt, long tasks moved off the main thread, and every iteration can be reviewed, compared and adopted.

**Three things that changed most**

- **Unlimited generation**: full episodes and per-shot retries are not counted
- **All capabilities unlocked**: storyboard, keyframes, video and voiceover all open
- **No barrier to entry**: no account needed, install and go, bring your own model keys

**What changed, concretely**

| Area       | Before                                                  | V2                                                                                                                       |
| ---------- | ------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Episodes   | Free tier limited to one episode                        | Unlimited — finishing a whole series is not counted                                                                      |
| Export     | One episode, brand corner mark                          | Unlimited 720P, 10 episodes at 1080P; MP4 / MOV / WebM and downscaling                                                   |
| Art style  | Universally photorealistic                              | Content form × genre derives art direction; anime prompts switched to tags                                               |
| Long tasks | Compression and asset transfers blocked the main thread | Moved off the main thread; queueing, timing and cancellation unified                                                     |
| Iteration  | Re-assembly overwrote the previous build                | Keyframes / videos comparable with and adoptable from the previous version; both builds kept                             |
| Storyboard | Basic storyboarding                                     | Read-only screenwriters' room, revision diff, director guidance, create assets from selection, `@asset name`, QC patches |

Full release notes: [Releases](../../releases) and the [version page](https://yijing.mingxuan.tech/create.html#download).

## Features

- **End-to-end pipeline**: novel import → story structure → episode scripts → smart storyboarding → visual assets (characters / scenes / keyframes) → video generation → audio (voiceover / BGM / SFX) → QC review → final cut export
- **Local-first**: projects and assets stay on your machine, with no account and no cloud sync; [ComfyUI](https://github.com/comfyanonymous/ComfyUI) is supported for local image and video generation, alongside any OpenAI-compatible endpoint and major vendors
- **Swap models freely**: six capability types share one router — no lock-in to any single vendor
- **Workstation UI**: 6 application views plus an 11-stage project workspace, driven by navigation state; progress tracked per episode and per shot
- **Batch task queue**: full-episode generation, per-shot retry, pause / resume, automatic retry (up to 3 times), resumable runs, with traceable progress and artifacts
- **Consistency assurance**: character reference images (IPAdapter), style anchors, cross-shot and cross-episode QC reports
- **Offline licensing**: Free and Commercial tiers, Ed25519 signature with device binding, no account and no license server

## Sample Works

Every clip on the site comes out of the local pipeline: keyframe generation → video model per shot → ffmpeg assembly, playable right in the browser.

<img src="https://yijing.mingxuan.tech/media/frames/shanhai-1.jpg" alt="A keyframe produced by Yijing's local pipeline" width="880" />

- [山海经·弈](https://yijing.mingxuan.tech/work.html?id=shanhai-yi) (Shanhai Jing · Yi) — reimagined ancient mythology; character identity locked by asset ID, consistent across episodes
- [墨韵江湖](https://yijing.mingxuan.tech/work.html?id=moyun-jianghu) (Ink Realm) — ink-wash wuxia; the ink trail at every sword strike belongs to the same character as the first shot
- [赛博长安](https://yijing.mingxuan.tech/work.html?id=cyber-changan) (Cyber Chang'an) — sci-fi guofeng; IP references lock the art style and keep one scene continuous across two camera angles
- [星海拾遗](https://yijing.mingxuan.tech/work.html?id=xinghai-shiyi) (Gleanings of the Star Sea) — interstellar memory; even after completion you can resume and only fill missing clips

More in the [works library](https://yijing.mingxuan.tech/work.html).

## How It Relates to ComfyUI

ComfyUI is the executor: Yijing assembles each shot's prompt, character references, and parameters into a workflow, submits it, and writes the artifacts back into the storyboard and project. The real work sits before and after it — story breakdown, storyboard language, character and style consistency, retries and resumable runs, final assembly.

You can also skip ComfyUI entirely and run everything through cloud vendors; both can be mixed within a single episode.

## FAQ

**Do I need an NVIDIA GPU?**
For local image / video generation, yes — 12 GB VRAM minimum (a practical floor; local models nearly fill it, and 16 GB is more comfortable for daily use). If everything runs through cloud vendors, integrated graphics is enough — the app itself uses almost no VRAM.

**Does it require internet access?**
Cloud models do. With local ComfyUI, generation can run fully offline. License activation is offline too: no account, and your work is never uploaded.

**What does the free tier include?**
Every generation capability, with unlimited episodes. Limits apply only at delivery: unlimited 720P exports, 10 episodes at 1080P, concurrency of 1, a brand watermark (cannot be turned off) plus an AI-generated label (on by default, can be turned off), and videos bound to the local machine — after reinstalling or switching machines, no further export. No sign-up required.

**If a task is interrupted, is progress lost?**
No. Long tasks run in the background and retry automatically up to 3 times before pausing with the breakpoint preserved; closing the window doesn't lose progress — re-opening the project only fills in missing clips.

**How long does one shot take?**
A single shot is usually ready within a few minutes, depending on the model and queue; long tasks run in the background so you don't have to watch the window.

**Will my work or keys be collected?**
No. Project data stays in your own directory, with no account and no cloud sync; API keys are encrypted in the system key store and never reach the UI in plaintext. The current build has no telemetry: crash reports stay local and local logs are cleaned up after 7 days.

## System Requirements

| Item                | Minimum                                                       | Recommended                                         | Professional        |
| ------------------- | ------------------------------------------------------------- | --------------------------------------------------- | ------------------- |
| CPU                 | 12 cores (64-bit)                                             | 16+ cores                                           | 24+ cores           |
| Memory              | 16 GB                                                         | 32 GB                                               | 64 GB               |
| Display             | 1920×1080                                                     | 4K; system scaling 100–150%                         | Dual 4K             |
| VRAM (cloud models) | Not required (integrated graphics is enough)                  | —                                                   | —                   |
| VRAM (local gen)    | 12 GB (practical floor; local models nearly fill it)          | 16 GB                                               | 24 GB               |
| Disk                | 100 GB free space                                             | 500 GB+ SSD, growing with project assets and output | 1 TB+ NVMe          |
| OS                  | Windows 10 / macOS 12                                         | Windows 11 / macOS 15                               | Same as recommended |
| Network             | Internet access required for the model services you configure | —                                                   | —                   |

Platforms: Windows 10 / 11 (64-bit) `Setup.exe`; macOS 12+ (Apple Silicon) `DMG`; Linux Ubuntu 20.04+ (x64) `deb`. No domestic-OS builds, rpm, AppImage, mobile or web versions.

## About This Repository

This is Yijing's product home and download entry point, where installers, release notes, and support all live. Usage questions, suggestions, and feature requests go through Issues; pull requests are not accepted.

## Feedback & Support

- Bug reports, commercial licensing and partnership inquiries: <https://yijing.mingxuan.tech/about.html#contact>
- Usage questions, suggestions and feature requests: please use Issues. Requests are discussed first, and scheduling is not guaranteed.

## License

Free for personal, non-commercial use; commercial use requires a separate commercial license. See [LICENSE](LICENSE) for the full terms (an [English version](LICENSE.en) is also provided; the Chinese text prevails in case of conflict).

---

**[Download installers](https://yijing.mingxuan.tech/create.html#download) · [Versions & release notes](../../releases) · [Support](https://yijing.mingxuan.tech/about.html#contact)**

© 2026 Yijing AI Creative Studio
