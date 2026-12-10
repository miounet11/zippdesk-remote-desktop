[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

<p align="center">
  <img src="assets/icon-192.png" alt="Zipp Remote Desktop Logo" width="84" />
</p>

<h1 align="center">Zipp (ZippDesk) — Fast 4K Remote Desktop &amp; Encrypted Remote Access</h1>

<p align="center">
  <strong>Sub-20ms 4K Remote Desktop. Zero-Knowledge E2E Encrypted. 3 Months Free.</strong><br />
  Cross-platform remote control &amp; screen sharing for Windows, macOS, Linux, Android, and iOS — no ads, no clutter.
</p>

<p align="center">
  <a href="https://github.com/miounet11/zippdesk-remote-desktop/releases/tag/v1.1.10"><img src="https://img.shields.io/badge/release-v1.1.10-111827?style=flat-square" alt="Latest Release v1.1.10" /></a>
  <img src="https://img.shields.io/badge/platforms-macOS%20%7C%20Windows%20%7C%20Linux%20%7C%20Android%20%7C%20iOS-2563eb?style=flat-square" alt="Platforms" />
  <img src="https://img.shields.io/badge/security-Zero--Knowledge%20E2E-059669?style=flat-square" alt="Zero-Knowledge E2E Encryption" />
  <img src="https://img.shields.io/badge/languages-EN%20%C2%B7%20JA%20%C2%B7%20ZH%20%C2%B7%20KO-7c3aed?style=flat-square" alt="5 Languages" />
  <a href="https://www.zippdesk.com"><img src="https://img.shields.io/badge/website-zippdesk.com-0f172a?style=flat-square" alt="Official Website" /></a>
</p>

<p align="center">
  <a href="https://www.zippdesk.com">Official Website</a> •
  <a href="https://www.zippdesk.com/download">Download Center</a> •
  <a href="https://user.zippdesk.com">User Portal</a> •
  <a href="https://www.zippdesk.com/pricing">Pricing (3 Months Free)</a> •
  <a href="https://www.zippdesk.com/invite">Invite &amp; Earn (+30d)</a> •
  <a href="https://www.zippdesk.com/docs">Documentation</a> •
  <a href="https://www.zippdesk.com/status">System Status</a>
</p>

<p align="center">
  <img src="assets/og-cover.png" alt="Zipp — Sub-20ms 4K Remote Desktop with Zero-Knowledge End-to-End Encryption" width="880" />
</p>

> [!NOTE]
> **Official Distribution Repository**: This repository serves as the public download hub, release archive, SHA-256 verification center, and multilingual documentation mirror for **Zipp (ZippDesk)** by **Zipp Labs Inc.** Zipp is proprietary software; all official binaries are digitally signed and published here alongside [www.zippdesk.com/download](https://www.zippdesk.com/download).

---

## Download Zipp `v1.1.10` (2026-12-10)

Choose either **GitHub Releases** or the **Official CDN** (`zippdesk.com`). Every file is identical and can be verified against [`checksums/v1.1.10-SHA256SUMS.txt`](checksums/v1.1.10-SHA256SUMS.txt).

| Platform | Package / Architecture | Size | GitHub Mirror | Official CDN | Notes |
| --- | --- | ---: | --- | --- | --- |
| **macOS** | Apple Silicon Installer (`.dmg`) | `26.0 MB` | [Download DMG](https://github.com/miounet11/zippdesk-remote-desktop/releases/download/v1.1.10/Zipp_1.1.10_aarch64.dmg) | [Official CDN](https://downapp.zippdesk.com/releases/Zipp_1.1.10_aarch64.dmg) | macOS 13.0+, Developer ID signed &amp; Apple notarized |
| **macOS** | App Bundle Archive (`.app.tar.gz`) | `23.4 MB` | [Download Archive](https://github.com/miounet11/zippdesk-remote-desktop/releases/download/v1.1.10/Zipp_1.1.10_aarch64.app.tar.gz) | [Official CDN](https://downapp.zippdesk.com/releases/Zipp_1.1.10_aarch64.app.tar.gz) | Standalone Apple Silicon `.app` bundle |
| **Windows** | 64-bit Installer (`-setup.exe`) | `12.8 MB` | [Download Setup](https://github.com/miounet11/zippdesk-remote-desktop/releases/download/v1.1.10/Zipp_1.1.10_x64-setup.exe) | [Official CDN](https://downapp.zippdesk.com/releases/Zipp_1.1.10_x64-setup.exe) | Windows 10 / 11 (x64) standard installer |
| **Windows** | 64-bit Portable (`-portable.exe`) | `51.7 MB` | [Download Portable](https://github.com/miounet11/zippdesk-remote-desktop/releases/download/v1.1.10/Zipp_1.1.10_x64-portable.exe) | [Official CDN](https://downapp.zippdesk.com/releases/Zipp_1.1.10_x64-portable.exe) | Zero-install portable executable for USB or locked PCs |
| **Linux** | Debian / Ubuntu (`amd64.deb`) | `13.5 MB` | [Download DEB](https://github.com/miounet11/zippdesk-remote-desktop/releases/download/v1.1.10/Zipp_1.1.10_amd64.deb) | [Official CDN](https://downapp.zippdesk.com/releases/Zipp_1.1.10_amd64.deb) | Desktop app with app-menu launcher |
| **Linux** | Desktop Tarball (`linux_amd64.tar.gz`) | `19.8 MB` | [Download TAR.GZ](https://github.com/miounet11/zippdesk-remote-desktop/releases/download/v1.1.10/Zipp_1.1.10_linux_amd64.tar.gz) | [Official CDN](https://downapp.zippdesk.com/releases/Zipp_1.1.10_linux_amd64.tar.gz) | Universal Linux x86_64 desktop binary |
| **Linux Server** | Headless Agent (`x86_64`) | `23.3 MB` | [Download x86_64](https://github.com/miounet11/zippdesk-remote-desktop/releases/download/v1.1.10/zipp-agent-linux-x86_64) | [Official CDN](https://downapp.zippdesk.com/releases/zipp-agent-linux-x86_64) | Unattended headless server daemon |
| **Linux Server** | Headless Agent (`aarch64`) | `19.3 MB` | [Download ARM64](https://github.com/miounet11/zippdesk-remote-desktop/releases/download/v1.1.10/zipp-agent-linux-aarch64) | [Official CDN](https://downapp.zippdesk.com/releases/zipp-agent-linux-aarch64) | ARM64 cloud VMs, SBCs &amp; edge nodes |
| **Linux Server** | One-Click Install Script (`.sh`) | `5.8 KB` | [Download Script](https://github.com/miounet11/zippdesk-remote-desktop/releases/download/v1.1.10/install-linux.sh) | [Official CDN](https://downapp.zippdesk.com/releases/install-linux.sh) | Automated systemd service setup |
| **Android** | ARM64 Package (`arm64.apk`) | `7.7 MB` | [Download APK](https://github.com/miounet11/zippdesk-remote-desktop/releases/download/v1.1.10/Zipp_1.1.10_arm64.apk) | [Official CDN](https://downapp.zippdesk.com/releases/Zipp_1.1.10_arm64.apk) | Broad compatibility including older Android devices |
| **iOS** | Signed Package (`ios.ipa`) | `4.1 MB` | [Download IPA](https://github.com/miounet11/zippdesk-remote-desktop/releases/download/v1.1.10/Zipp_1.1.10_ios.ipa) | [Official CDN](https://downapp.zippdesk.com/releases/Zipp_1.1.10_ios.ipa) | Signed iOS 13.0+ package (TestFlight Apple ID `6844408887`) |

- Full checksum manifest: [`checksums/v1.1.10-SHA256SUMS.txt`](checksums/v1.1.10-SHA256SUMS.txt)
- Step-by-step installation &amp; checksum verification guide: [`docs/DOWNLOAD.md`](docs/DOWNLOAD.md)

---

## What's New in `v1.1.10`

- **Project-Grouped Collapsible Live Workspace**: Reorganized AI & IDE tasks into collapsible project folders with AI tool badges, live status dots, expand/collapse all controls, and quick terminal takeover.
- **Customizable Sound Feedback**: Added Chime, Soft Bell, and Pulse tone styles for task prompts, completions, and activity updates with trigger filters, volume control, and instant preview.
- **Cleaner Workspace Task Titles**: Filtered stray metadata tags so automated task summaries stay crisp and readable.

See [`CHANGELOG.md`](CHANGELOG.md) or [www.zippdesk.com/changelog](https://www.zippdesk.com/changelog) for all 34 iterations since `v0.1.0` (`2025-02-14`).

---

## Interface Preview

| Device List &amp; Unattended Hosts | Adaptive Network Diagnostics | Multi-Language Dark Theme |
| :---: | :---: | :---: |
| <img src="assets/app-devices-light-en.webp" alt="Zipp Device List" width="280" /> | <img src="assets/app-network-light-en.webp" alt="Zipp Network View" width="280" /> | <img src="assets/app-network-dark-ja.webp" alt="Zipp Dark Mode" width="280" /> |

---

## Why Zipp? Key Capabilities

- **Sub-20ms 4K High-Refresh-Rate Streaming**: Crisp text clarity for coding, 3D/creative workflows, and responsive remote gaming.
- **Zero-Knowledge End-to-End Encryption**: Session content is encrypted end-to-end so only your paired devices can view and control the screen. See [`docs/SECURITY.md`](docs/SECURITY.md).
- **True Cross-Platform Remote Control**: Control Windows from Mac, Mac from Windows, headless Linux servers from any desktop, or control your PC from your iPhone/Android phone.
- **Unattended Remote Access**: Keep office workstations, home desktops, and headless servers accessible 24/7 with Wake-on-LAN support.
- **One-Click Google Sign-In &amp; 5 Languages**: Instant onboarding in `English`, `日本語`, `简体中文`, `繁體中文`, and `한국어`.
- **Clean &amp; Ad-Free**: Launch with **3 months free**, plus **Invite &amp; Earn** (`+30 bonus days` per invited friend, up to `360 days` before January 1, 2027) at [www.zippdesk.com/invite](https://www.zippdesk.com/invite).

---

## Popular Workflows &amp; Solutions

Explore full setup guides on [www.zippdesk.com/solutions](https://www.zippdesk.com/solutions) and [`docs/USE-CASES.md`](docs/USE-CASES.md):

| Use Case | Direct Guide | Use Case | Direct Guide |
| --- | --- | --- | --- |
| **Phone Control PC (Android / iOS)** | [Phone Control PC](https://www.zippdesk.com/solutions/phone-control-pc) | **Developer Remote Workstation** | [Developer Workstation](https://www.zippdesk.com/solutions/developer-remote-workstation) |
| **Mac Control Windows** | [Mac to Windows](https://www.zippdesk.com/solutions/mac-control-windows) | **IT Support &amp; Remote Assist** | [IT Remote Assist](https://www.zippdesk.com/solutions/it-support-remote-assist) |
| **Windows Control Mac** | [Windows to Mac](https://www.zippdesk.com/solutions/windows-control-mac) | **Multi-Monitor Remote Work** | [Multi-Monitor](https://www.zippdesk.com/solutions/multi-monitor-remote-work) |
| **Unattended Remote Access** | [Unattended Access](https://www.zippdesk.com/solutions/unattended-remote-access) | **Wake-on-LAN Remote Boot** | [Wake-on-LAN](https://www.zippdesk.com/solutions/wake-on-lan-remote-boot) |
| **4K 120fps Creative Remote** | [4K Creative Remote](https://www.zippdesk.com/solutions/4k-120fps-creative-remote) | **File Transfer &amp; Terminal** | [File Transfer](https://www.zippdesk.com/solutions/remote-file-transfer-terminal) |
| **Remote Gaming Desktop** | [Remote Gaming](https://www.zippdesk.com/solutions/remote-gaming-desktop) | **Low-Bandwidth Remote Desktop** | [Low-Bandwidth](https://www.zippdesk.com/solutions/low-bandwidth-remote-desktop) |
| **Linux Headless Server Access** | [Linux Headless](https://www.zippdesk.com/solutions/linux-headless-server-access) | **Fix Remote Black Screen** | [Fix Black Screen](https://www.zippdesk.com/solutions/fix-remote-black-screen) |
| **Free, No-Ads Remote Desktop** | [No-Ads Remote](https://www.zippdesk.com/solutions/free-no-ads-remote-desktop) | **Fix macOS Remote Permissions** | [macOS Permissions](https://www.zippdesk.com/solutions/fix-macos-remote-permission) |

---

## Remote Desktop Alternatives &amp; Comparisons

Looking for a lightweight, ad-free alternative to traditional remote desktop tools? Compare Zipp side-by-side at [www.zippdesk.com/compare](https://www.zippdesk.com/compare) or read [`docs/ALTERNATIVES.md`](docs/ALTERNATIVES.md):

- [Zipp vs TeamViewer](https://www.zippdesk.com/compare/zipp-vs-teamviewer)
- [Zipp vs AnyDesk](https://www.zippdesk.com/compare/zipp-vs-anydesk)
- [Zipp vs RustDesk](https://www.zippdesk.com/compare/zipp-vs-rustdesk)
- [Zipp vs Parsec](https://www.zippdesk.com/compare/zipp-vs-parsec)
- [Zipp vs Chrome Remote Desktop](https://www.zippdesk.com/compare/zipp-vs-chrome-remote-desktop)
- [Zipp vs Splashtop](https://www.zippdesk.com/compare/zipp-vs-splashtop)
- [Zipp vs Microsoft RDP](https://www.zippdesk.com/compare/zipp-vs-rdp)
- [Zipp vs VNC &amp; Tailscale](https://www.zippdesk.com/compare/zipp-vs-vnc-tailscale)

---

## Quick Install &amp; SHA-256 Verification

### Linux Headless Server (One-Line Install)

```bash
curl -fsSL https://downapp.zippdesk.com/releases/install-linux.sh | bash -s -- --name "my-server"
```

### Verify Downloaded Installers

**macOS / Linux:**

```bash
curl -fsSLO https://github.com/miounet11/zippdesk-remote-desktop/releases/download/v1.1.10/SHA256SUMS.txt
sha256sum -c SHA256SUMS.txt --ignore-missing
# Or on macOS:
shasum -a 256 Zipp_1.1.10_aarch64.dmg
```

**Windows (PowerShell):**

```powershell
Get-FileHash .\Zipp_1.1.10_x64-setup.exe -Algorithm SHA256
```

---

## System Requirements

| Platform | Minimum Requirement |
| --- | --- |
| **macOS** | macOS 13.0 or later (Apple Silicon) |
| **Windows** | Windows 10 / Windows 11 (64-bit x64) |
| **Linux** | Ubuntu / Debian (`.deb`) or x86_64 / ARM64 Linux |
| **Android** | Android ARM64 devices (including older Android WebView builds) |
| **iOS** | iOS 13.0 or later |

---

## Frequently Asked Questions

**Is Zipp open source?**
No. Zipp is closed-source proprietary software by Zipp Labs Inc. This public repository provides verified binary downloads, checksums, and documentation.

**Is Zipp free to use?**
Zipp offers **3 months free** for new accounts, plus an **Invite &amp; Earn** program (`+30 bonus days` per invited friend, up to `360 days` before January 1, 2027). See [www.zippdesk.com/pricing](https://www.zippdesk.com/pricing) for current plan details.

**Can I use Zipp without installing anything on Windows?**
Yes. Download `Zipp_1.1.10_x64-portable.exe` and run it directly with zero installation.

Read all Q&amp;As in [`docs/FAQ.md`](docs/FAQ.md) or [www.zippdesk.com/faq](https://www.zippdesk.com/faq).

---

## Support, Security &amp; Legal

- **Support**: [`SUPPORT.md`](SUPPORT.md) · [`support@zippdesk.com`](mailto:support@zippdesk.com) · [www.zippdesk.com/support](https://www.zippdesk.com/support)
- **Security**: [`SECURITY.md`](SECURITY.md) · [`docs/SECURITY.md`](docs/SECURITY.md) · [www.zippdesk.com/security](https://www.zippdesk.com/security)
- **Legal**: [`LICENSE`](LICENSE) · [Privacy Policy](https://www.zippdesk.com/privacy) · [Terms of Service](https://www.zippdesk.com/terms)
