[Back to README](../README.md) · [简体中文下载说明](../README.zh-CN.md)

# Zipp `v1.1.10` Download, Installation & SHA-256 Verification Guide

Official download center: [www.zippdesk.com/download](https://www.zippdesk.com/download)  
GitHub Releases mirror: [github.com/miounet11/zippdesk-remote-desktop/releases/tag/v1.1.10](https://github.com/miounet11/zippdesk-remote-desktop/releases/tag/v1.1.10)

---

## 1. Per-Platform Installation

### macOS (Apple Silicon — macOS 13.0+)

1. Download `Zipp_1.1.10_aarch64.dmg` (`26.0 MB`).
2. Double-click the `.dmg` and drag **Zipp** into your **Applications** folder.
3. Both the app and disk image are signed with an Apple Developer ID certificate and notarized by Apple, so Gatekeeper opens them smoothly without bypass steps.
4. On first launch, grant **Screen Recording** and **Accessibility** permissions in **System Settings → Privacy & Security** so remote viewing and mouse/keyboard control work properly. See [Fix macOS Remote Permissions](https://www.zippdesk.com/solutions/fix-macos-remote-permission).

### Windows (Windows 10 / 11 — 64-bit x64)

- **Standard Installer (`Zipp_1.1.10_x64-setup.exe`, `12.8 MB`)**: Recommended for daily use and unattended host setup. Run the installer and follow the on-screen wizard.
- **Portable Edition (`Zipp_1.1.10_x64-portable.exe`, `51.7 MB`)**: Zero installation required. Run directly from any folder or USB drive.

### Linux Desktop (`x86_64`)

- **Debian / Ubuntu (`Zipp_1.1.10_amd64.deb`, `13.5 MB`)**:
  ```bash
  sudo apt install ./Zipp_1.1.10_amd64.deb
  ```
- **Universal Tarball (`Zipp_1.1.10_linux_amd64.tar.gz`, `19.8 MB`)**:
  ```bash
  tar -xzf Zipp_1.1.10_linux_amd64.tar.gz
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

### Android (`ARM64` — `Zipp_1.1.10_arm64.apk`, `7.7 MB`)

1. Download `Zipp_1.1.10_arm64.apk`.
2. Allow installation from your browser or file manager if prompted by Android.
3. Sign in with your account or one-click Google Sign-In to view and control paired computers from your phone. `v1.1.10` includes expanded compatibility for older Android devices.

### iOS (`iOS 13.0+` — `Zipp_1.1.10_ios.ipa`, `4.1 MB`)

- Signed iOS `v1.1.10` build (`Apple ID: 6844408887`) distributed via TestFlight and official release channels.

---

## 2. Complete SHA-256 Checksums (`v1.1.10`)

Canonical manifest: [`../checksums/v1.1.10-SHA256SUMS.txt`](../checksums/v1.1.10-SHA256SUMS.txt)

| File | Bytes | SHA-256 |
| --- | ---: | --- |
| `Zipp_1.1.10_aarch64.dmg` | `27230847` | `6f1b95ea075adf20233aef055be8085f7e0a8879fd2f68cb11466199be7f8c79` |
| `Zipp_1.1.10_aarch64.app.tar.gz` | `24495681` | `e56d94891df5ad93e6e6e4671fbcce6a041afe6a016bb1b82003c3b7b4fc0974` |
| `Zipp_1.1.10_x64-setup.exe` | `13480929` | `e250c94c83fa117122eabb8a375de3033311354dcbacc23b69716babdf0572cd` |
| `Zipp_1.1.10_x64-portable.exe` | `54201344` | `935e83ad24517f2aacd8519dbf3d14140128a6e738285d03480d876075ea134a` |
| `Zipp_1.1.10_amd64.deb` | `14176368` | `58b249c655166b4c02c2bb45cf8e527bb529f0f238cd44ce5b494a31f729cf65` |
| `Zipp_1.1.10_linux_amd64.tar.gz` | `20733843` | `88678e1457f57bc703cefceaf53ba8165a1dd13fbcc5c42d83fbd1842aaa65a6` |
| `zipp-agent-linux-x86_64` | `24473320` | `cec60d1ca3db7ad9bb29b9d9640e0a5f474931276529cf970dda64120338141f` |
| `zipp-agent-linux-aarch64` | `20282904` | `72ba8e2f739995526d3f066332749e039c5de3d38c958d2dca64d6f78dd1072f` |
| `install-linux.sh` | `5914` | `2d61436be9ab2ff530a308bf0326401273ae111764d44a39d7a7ae0d7795f087` |
| `Zipp_1.1.10_arm64.apk` | `8063573` | `5927d83f9ad178337f9f10549f3ec0420cf7de2accc9a601cf569b32f6569435` |
| `Zipp_1.1.10_ios.ipa` | `4318770` | `fde7ab9aec1b9d7246386f91fbb4d44c6de1dd47b2f7fa2207e2b41c87eb91a8` |

### Verification Commands

- **macOS**: `shasum -a 256 Zipp_1.1.10_aarch64.dmg`
- **Linux**: `sha256sum -c v1.1.10-SHA256SUMS.txt --ignore-missing`
- **Windows (PowerShell)**: `Get-FileHash .\Zipp_1.1.10_x64-setup.exe -Algorithm SHA256`
