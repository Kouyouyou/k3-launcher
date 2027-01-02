<div align="center">

<img src="assets/app.png" alt="K3 Launcher logo" width="88" height="88" />

# K3 Launcher

**Multi-account Roblox launcher for Windows built for 24/7 AFK Simulator farming.**

[![Version](https://img.shields.io/badge/Version-v1.1.5-0057e7?style=flat-square)](https://k3launcher.com/download)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20x64-0f1b33?style=flat-square)](https://k3launcher.com/download)
[![Size](https://img.shields.io/badge/Installer-17.3%20MB-334563?style=flat-square)](https://k3launcher.com/dl/K3Launcher-Setup-1.1.5.exe)
[![Languages](https://img.shields.io/badge/Languages-23-0057e7?style=flat-square)](https://k3launcher.com/)
[![Discord](https://img.shields.io/badge/Discord-Join%20Community-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.gg/UMWckf6YMG)

[**Download v1.1.5**](https://k3launcher.com/dl/K3Launcher-Setup-1.1.5.exe) · [**Official Website**](https://k3launcher.com/) · [**Patch Notes**](https://k3launcher.com/changelog) · [**Discord**](https://discord.gg/UMWckf6YMG)

<br />

<img src="assets/banner.png" alt="K3 Launcher v1.1.5 showcase — Invisible Mode Preview, 4 Themes, K3 Remote" width="100%" />

</div>

---

> **Note:** This repository is the **public showcase, documentation, and issue hub** for K3 Launcher. The desktop software is proprietary and closed-source — you can download the official installer directly from [k3launcher.com](https://k3launcher.com/download) and verify its integrity using the SHA-256 checksum below.

## Official Roblox Client vs K3 Launcher

| Capability | Official Roblox Client | K3 Launcher |
| --- | --- | --- |
| Multiple accounts at once | 1 account per PC | **Up to 3 on Free · Unlimited with Pro** |
| Hidden 0-window farming | Visible windows only | **Invisible Mode** (hidden & muted, up to 3.7x lighter) |
| Inactivity kick protection | Kicks you when idle | **Built-in Anti-Kick** |
| Crash & disconnect recovery | Manual relaunch | **Automatic Auto-Rejoin** |
| Built-in Auto Clicker | Not included | **Up to 30 CPS** with Roblox-only safety pause |
| Empty low-ping servers & regroup | Manual server scrolling | **Empty server finder**, encrypted private links & **1-click Auto-Regroup** |
| Per-account FPS, CPU & RAM caps | Global graphics slider only | **Per-account FPS, graphics, CPU, RAM & window size** |
| Control alts from phone | PC screen required | **K3 Remote** mobile app (Launch, Instances, Live Preview, Events) |
| Languages & themes | Standard client UI | **23 languages** (app & website) and **4 built-in themes** |

## Features

### Core Features (Free Beta — No Card Required)
- **Multi-Instance:** Launch and manage up to 3 Roblox accounts at the same time (Free plan; unlimited with Pro) from one clean window, with drag-and-drop reordering and editable presets.
- **Built-in Auto Clicker:** Up to 30 CPS (33 ms minimum interval), quick presets (Fast, Natural, Hold, Slow), random timing variation, single/double/hold clicks, fixed `(X, Y)` coordinate picking, Roblox-only safety auto-pause, and a customizable global hotkey (including Mouse4/Mouse5).
- **Fast Server Finder, Server Hop & Full Server Queue:** Filter low-ping empty servers, hop active accounts to a fresh open server in 1 click, queue full public servers to auto-join when slots open, open encrypted private server links, and regroup all alts into one server in 1 click (**Auto-Regroup**).
- **Windowed Performance Controls:** Per-account FPS cap (up to 240 FPS), graphics level, window size, and audio controls (mute / 0–10 / Main only).
- **Statistics, Robux, Streamer Mode & Social:** Statistics Dashboard (playtime, AFK time, top games), live Robux & session health overview, Discord-style **Streamer Mode**, live friends list, auto-add alts, clickable profile badges, upcoming **Event countdowns**, and in-app **Friends Chat**.
- **Themes & Languages:** 4 built-in themes (*Default*, *Linear Dark*, *Hum*, *Matcha Paper*) and **23 languages** with right-to-left support for Arabic.
- **Discord Rich Presence:** Show live K3 status & version with clickable Discord and Website buttons (can be turned off in Settings).

### Pro Automation (Launching Soon)
- **Invisible Mode (Headless):** Run Roblox alts hidden and muted off-screen with `0.1s` LIVE snapshots inside K3 — measured up to **3.7x lighter** on CPU and RAM than visible Roblox windows (4 sessions capped at 30 FPS; savings vary by game and PC).
- **Anti-Kick, Auto-Rejoin & Periodic Auto-Restart:** Stops inactivity kicks, automatically reconnects instances after a crash or disconnect, and optionally restarts long AFK sessions every 4–24 hours.
- **Processor Saver (CPU) & Smart Invisible RAM Limit:** Per-account CPU limits and unified smart RAM auto-trim for Invisible Mode.
- **Smart Alerts:** Automated alerts for repeated disconnects, expired sessions, or high PC RAM.
- **Community Explorer:** Auto-join game groups and auto-like games across accounts.
- **K3 Remote Mobile App:** Control your PC from iOS or Android (1-tap Launch, Instances, 5s Live Headless Preview, Smart Alerts, and Event Alerts).

## Download & Verify (v1.1.5)

| File | Version | Platform | Size |
| --- | --- | --- | --- |
| [`K3Launcher-Setup-1.1.5.exe`](https://k3launcher.com/dl/K3Launcher-Setup-1.1.5.exe) | `v1.1.5` (`2026-12-31`) | Windows 10 / 11 (64-bit) | `17.3 MB` (no admin required) |

**SHA-256 Checksum:**
```text
537cb46d622303a351bfcfc3c42d83d111530cd0a75afec62abf0fb7c4bcd01d
```

Verify the downloaded installer in PowerShell:
```powershell
(Get-FileHash "$env:USERPROFILE\Downloads\K3Launcher-Setup-1.1.5.exe" -Algorithm SHA256).Hash.ToLower()
```

> **Windows SmartScreen notice:** Beta installers are not yet commercially code-signed, so Windows may display a SmartScreen prompt. Confirm the SHA-256 hash matches above, then click **More info → Run anyway**.

## Security & Privacy

- **Local-first vault:** Account sessions (`.ROBLOSECURITY` cookies), credentials, and private server links stay strictly on your PC, encrypted with **Windows DPAPI** and an optional 4–8 digit PIN lock.
- **No injection:** Uses the official Roblox client directly — never injects code, reads game memory, or modifies Roblox client files.
- **No ads, no telemetry:** Free local usage sends no personal data to our servers (only anonymous update checks).
- **Verified updates:** Built-in 1-click auto-updater checks every release with SHA-256 verification.

Full details: [Privacy Policy](https://k3launcher.com/privacy) · [Terms of Service](https://k3launcher.com/terms) · [Security Policy](SECURITY.md)

## Latest Release — v1.1.5 (`2026-12-31`)

- **Server Hop & Full Server Queue** — Hop active accounts into a fresh open server in 1 click, or queue full public servers to auto-join when slots open.
- **Periodic Auto-Restart & Smart Alerts** — Auto-restart AFK accounts every 4–24h, plus alerts for repeated disconnects, expired sessions, or high RAM.
- **Statistics, Robux & Session Health** — New Stats Dashboard with playtime & top games, live Robux overview, and account health checks.
- **Streamer Mode** — Clean privacy redaction with granular switches and one-click sound & notification mute in Settings.
- **240 FPS Cap & Smart RAM Limit** — Windowed FPS cap extended to 240 FPS, unified smart RAM auto-trim for Invisible Mode, and stricter Free 3-account limit.
- **Sleek Auto-Updater & Discord Version** — Dark K3 update progress bar with automatic startup updates, plus your K3 version on Discord status.

See the full release history in [CHANGELOG.md](CHANGELOG.md) or on [k3launcher.com/changelog](https://k3launcher.com/changelog).

## Supported Languages (23)

English · Français · Português · Español · Deutsch · Italiano · Nederlands · Polski · Русский · Türkçe · 简体中文 · 粵語 · 日本語 · 한국어 · Bahasa Indonesia · Tiếng Việt · ไทย · ភាສາខ្មែរ · ລາວ · Bahasa Melayu · မြန်မာ · Tagalog · العربية (RTL)

## FAQ

<details>
<summary><b>Is K3 Launcher free?</b></summary>

Yes. Core multi-account launching, the built-in Auto Clicker, server finder, Friends Chat, themes, and windowed performance controls are free today with no card required. Pro automation features (Invisible Mode, Anti-Kick, Auto-Rejoin, Community Explorer, K3 Remote) will be offered via a Pro subscription launching soon.
</details>

<details>
<summary><b>Do you collect or see my Roblox cookies or passwords?</b></summary>

No. All saved Roblox sessions, credentials, and private server links are stored locally on your PC and encrypted with Windows DPAPI. They are never uploaded to our servers.
</details>

<details>
<summary><b>Does K3 Launcher require administrator rights to install?</b></summary>

No. Starting with v1.0.4, the Windows installer runs directly without admin elevation.
</details>

<details>
<summary><b>Where can I report a bug or request a feature?</b></summary>

Open an issue on this repository using the [Issue Templates](.github/ISSUE_TEMPLATE/) or join our [Official Discord Server](https://discord.gg/UMWckf6YMG) for fast community and AI-assisted support (`K3 Assistant`). **Never post cookies, passwords, or license keys publicly.**
</details>

## Links & Legal

- Website: [https://k3launcher.com](https://k3launcher.com/) ([Français](https://k3launcher.com/fr/))
- Multi-Instance Guide: [EN](https://k3launcher.com/multi-instance-roblox) · [FR](https://k3launcher.com/fr/multi-instance-roblox) · [ES](https://k3launcher.com/es/multi-instance-roblox) · [PT-BR](https://k3launcher.com/pt/multi-instance-roblox)
- Download Page: [https://k3launcher.com/download](https://k3launcher.com/download)
- Patch Notes: [https://k3launcher.com/changelog](https://k3launcher.com/changelog)
- Community & Support: [Official Discord Server](https://discord.gg/UMWckf6YMG)
- Legal: [Privacy Policy](https://k3launcher.com/privacy) · [Terms of Service](https://k3launcher.com/terms) · [License Notice](LICENSE)

---

<div align="center">
<sub>K3 Launcher is an independent desktop application made in France. Not affiliated with, endorsed by, or sponsored by Roblox Corporation or Discord Inc.</sub>
</div>
