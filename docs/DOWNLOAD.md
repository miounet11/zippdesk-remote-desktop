[Back to README](../README.md) · [简体中文下载说明](../README.zh-CN.md)

# Zipp `v1.1.8` Download, Installation & SHA-256 Verification Guide

Official download center: [www.zippdesk.com/download](https://www.zippdesk.com/download)  
GitHub Releases mirror: [github.com/miounet11/zippdesk-remote-desktop/releases/tag/v1.1.8](https://github.com/miounet11/zippdesk-remote-desktop/releases/tag/v1.1.8)

---

## 1. Per-Platform Installation

### macOS (Apple Silicon — macOS 13.0+)

1. Download `Zipp_1.1.8_aarch64.dmg` (`26.0 MB`).
2. Double-click the `.dmg` and drag **Zipp** into your **Applications** folder.
3. Both the app and disk image are signed with an Apple Developer ID certificate and notarized by Apple, so Gatekeeper opens them smoothly without bypass steps.
4. On first launch, grant **Screen Recording** and **Accessibility** permissions in **System Settings → Privacy & Security** so remote viewing and mouse/keyboard control work properly. See [Fix macOS Remote Permissions](https://www.zippdesk.com/solutions/fix-macos-remote-permission).

### Windows (Windows 10 / 11 — 64-bit x64)

- **Standard Installer (`Zipp_1.1.8_x64-setup.exe`, `12.8 MB`)**: Recommended for daily use and unattended host setup. Run the installer and follow the on-screen wizard.
- **Portable Edition (`Zipp_1.1.8_x64-portable.exe`, `51.7 MB`)**: Zero installation required. Run directly from any folder or USB drive.

### Linux Desktop (`x86_64`)

- **Debian / Ubuntu (`Zipp_1.1.8_amd64.deb`, `13.5 MB`)**:
  ```bash
  sudo apt install ./Zipp_1.1.8_amd64.deb
  ```
- **Universal Tarball (`Zipp_1.1.8_linux_amd64.tar.gz`, `19.8 MB`)**:
  ```bash
  tar -xzf Zipp_1.1.8_linux_amd64.tar.gz
  chmod +x Zipp
  ./Zipp
  ```

### Linux Headless Server Agent (`x86_64` & `aarch64`)

For cloud VMs, headless workstations, and ARM64 boards:

```bash
curl -fsSL https://downapp.zippdesk.com/releases/install-linux.sh | bash -s -- --name "my-server"
```

Useful installer flags (check `--help` after downloading `install-linux.sh`):
- `--name <name>`: Device display name
- `--no-service`: Skip systemd service installation
- `--dry-run`: Preview steps without modifying system files

### Android (`ARM64` — `Zipp_1.1.8_arm64.apk`, `7.7 MB`)

1. Download `Zipp_1.1.8_arm64.apk`.
2. Allow installation from your browser or file manager if prompted by Android.
3. Sign in with your account or one-click Google Sign-In to view and control paired computers from your phone. `v1.1.8` includes expanded compatibility for older Android devices.

### iOS (`iOS 13.0+` — `Zipp_1.1.8_ios.ipa`, `4.1 MB`)

- Signed iOS `v1.1.8` build (`Apple ID: 6844408887`) distributed via TestFlight and official release channels.

---

## 2. Complete SHA-256 Checksums (`v1.1.8`)

Canonical manifest: [`../checksums/v1.1.8-SHA256SUMS.txt`](../checksums/v1.1.8-SHA256SUMS.txt)

| File | Bytes | SHA-256 |
| --- | ---: | --- |
| `Zipp_1.1.8_aarch64.dmg` | `27217475` | `2645f03c5aa66b968027d3f1e85b87e73f26edb67713f8214e9bfb333451dd4a` |
| `Zipp_1.1.8_aarch64.app.tar.gz` | `24489767` | `c688d83722a8754ff2fbbf6aa6ea6e882c8f47180bd6b030f32441bdc2e23a88` |
| `Zipp_1.1.8_x64-setup.exe` | `13468641` | `810573c25c9ca7a1cdc57fe0fe6258693e825a5b22105b3631eb17d5269b4841` |
| `Zipp_1.1.8_x64-portable.exe` | `54172672` | `0e5b25da089948605e39e7c6536aa66fe06b8d734525f8af3fed6d4a47bafcb8` |
| `Zipp_1.1.8_amd64.deb` | `14168520` | `836185ccb55225fe5f2802beea517e79e2b87a3118a4f2a5fa71007e16e24328` |
| `Zipp_1.1.8_linux_amd64.tar.gz` | `20719849` | `20d057b01da70e73a4b87c2e9862a768305820b886c9e9e94552330786eac497` |
| `zipp-agent-linux-x86_64` | `24473320` | `cec60d1ca3db7ad9bb29b9d9640e0a5f474931276529cf970dda64120338141f` |
| `zipp-agent-linux-aarch64` | `20282904` | `72ba8e2f739995526d3f066332749e039c5de3d38c958d2dca64d6f78dd1072f` |
| `install-linux.sh` | `5914` | `2d61436be9ab2ff530a308bf0326401273ae111764d44a39d7a7ae0d7795f087` |
| `Zipp_1.1.8_arm64.apk` | `8063573` | `ce76662f2d722ca38d9f985ff0775b092c6d7a985ec48e5ea8f3091ae2dede1f` |
| `Zipp_1.1.8_ios.ipa` | `4318071` | `21e07afb33e935ba2018c04aa73e66a93128868e18ab7dbe2117261135c12d82` |

### Verification Commands

- **macOS**: `shasum -a 256 Zipp_1.1.8_aarch64.dmg`
- **Linux**: `sha256sum -c v1.1.8-SHA256SUMS.txt --ignore-missing`
- **Windows (PowerShell)**: `Get-FileHash .\Zipp_1.1.8_x64-setup.exe -Algorithm SHA256`
