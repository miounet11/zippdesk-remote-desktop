[Back to README](../README.md) · [简体中文下载说明](../README.zh-CN.md)

# Zipp `v1.1.7` Download, Installation & SHA-256 Verification Guide

Official download center: [www.zippdesk.com/download](https://www.zippdesk.com/download)  
GitHub Releases mirror: [github.com/miounet11/zippdesk-remote-desktop/releases/tag/v1.1.7](https://github.com/miounet11/zippdesk-remote-desktop/releases/tag/v1.1.7)

---

## 1. Per-Platform Installation

### macOS (Apple Silicon — macOS 13.0+)

1. Download `Zipp_1.1.7_aarch64.dmg` (`25.9 MB`).
2. Double-click the `.dmg` and drag **Zipp** into your **Applications** folder.
3. Both the app and disk image are signed with an Apple Developer ID certificate and notarized by Apple, so Gatekeeper opens them smoothly without bypass steps.
4. On first launch, grant **Screen Recording** and **Accessibility** permissions in **System Settings → Privacy & Security** so remote viewing and mouse/keyboard control work properly. See [Fix macOS Remote Permissions](https://www.zippdesk.com/solutions/fix-macos-remote-permission).

### Windows (Windows 10 / 11 — 64-bit x64)

- **Standard Installer (`Zipp_1.1.7_x64-setup.exe`, `12.8 MB`)**: Recommended for daily use and unattended host setup. Run the installer and follow the on-screen wizard.
- **Portable Edition (`Zipp_1.1.7_x64-portable.exe`, `51.6 MB`)**: Zero installation required. Run directly from any folder or USB drive.

### Linux Desktop (`x86_64`)

- **Debian / Ubuntu (`Zipp_1.1.7_amd64.deb`, `13.5 MB`)**:
  ```bash
  sudo apt install ./Zipp_1.1.7_amd64.deb
  ```
- **Universal Tarball (`Zipp_1.1.7_linux_amd64.tar.gz`, `19.7 MB`)**:
  ```bash
  tar -xzf Zipp_1.1.7_linux_amd64.tar.gz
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

### Android (`ARM64` — `Zipp_1.1.7_arm64.apk`, `7.7 MB`)

1. Download `Zipp_1.1.7_arm64.apk`.
2. Allow installation from your browser or file manager if prompted by Android.
3. Sign in with your account or one-click Google Sign-In to view and control paired computers from your phone. `v1.1.7` includes expanded compatibility for older Android devices.

### iOS (`iOS 13.0+` — `Zipp_1.1.7_ios.ipa`, `4.1 MB`)

- Signed iOS `v1.1.7` build (`Apple ID: 6844408887`) distributed via TestFlight and official release channels.

---

## 2. Complete SHA-256 Checksums (`v1.1.7`)

Canonical manifest: [`../checksums/v1.1.7-SHA256SUMS.txt`](../checksums/v1.1.7-SHA256SUMS.txt)

| File | Bytes | SHA-256 |
| --- | ---: | --- |
| `Zipp_1.1.7_aarch64.dmg` | `27189265` | `fb30012bd850b6716e4d03592c189b7ac2ebca112d88cb1098a221790e6ba553` |
| `Zipp_1.1.7_aarch64.app.tar.gz` | `24463160` | `17055b3c19a757df22b48b6a6897d175bc21fae978732648d42c7ddf221f542f` |
| `Zipp_1.1.7_x64-setup.exe` | `13413844` | `f8b450b8d7ff9d1ffb0c630e3c9ae922fd161532b3951fe3925226f7d7f58889` |
| `Zipp_1.1.7_x64-portable.exe` | `54120960` | `01a61d76d9ab152f9e7fa69c6d0b1dc688d64e613158a2203d1b3dfd0b76851e` |
| `Zipp_1.1.7_amd64.deb` | `14118024` | `4350eaa3716bd24abab82f0b5f7d98b92207af1a1b49cc3f1ccec8c9398fc63b` |
| `Zipp_1.1.7_linux_amd64.tar.gz` | `20649078` | `0da8dce2b1fc1703aed8da257e6399d1e8528f9749ec03fe83e63a33ebe211ea` |
| `zipp-agent-linux-x86_64` | `24473320` | `cec60d1ca3db7ad9bb29b9d9640e0a5f474931276529cf970dda64120338141f` |
| `zipp-agent-linux-aarch64` | `20282904` | `72ba8e2f739995526d3f066332749e039c5de3d38c958d2dca64d6f78dd1072f` |
| `install-linux.sh` | `5914` | `2d61436be9ab2ff530a308bf0326401273ae111764d44a39d7a7ae0d7795f087` |
| `Zipp_1.1.7_arm64.apk` | `8063573` | `b5d8e70e3f4ddb81104253091aa1558bae4ab24a1e0f0e8a190924ef4aa160b9` |
| `Zipp_1.1.7_ios.ipa` | `4317230` | `6e9106f6dc9278ca7bf104eceb93acae6904ab881269550e464ecf47974fd74f` |

### Verification Commands

- **macOS**: `shasum -a 256 Zipp_1.1.7_aarch64.dmg`
- **Linux**: `sha256sum -c v1.1.7-SHA256SUMS.txt --ignore-missing`
- **Windows (PowerShell)**: `Get-FileHash .\Zipp_1.1.7_x64-setup.exe -Algorithm SHA256`
