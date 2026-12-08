[Back to README](../README.md) · [简体中文下载说明](../README.zh-CN.md)

# Zipp `v1.1.3` Download, Installation & SHA-256 Verification Guide

Official download center: [www.zippdesk.com/download](https://www.zippdesk.com/download)  
GitHub Releases mirror: [github.com/miounet11/zippdesk-remote-desktop/releases/tag/v1.1.3](https://github.com/miounet11/zippdesk-remote-desktop/releases/tag/v1.1.3)

---

## 1. Per-Platform Installation

### macOS (Apple Silicon — macOS 13.0+)

1. Download `Zipp_1.1.3_aarch64.dmg` (`25.9 MB`).
2. Double-click the `.dmg` and drag **Zipp** into your **Applications** folder.
3. Both the app and disk image are signed with an Apple Developer ID certificate and notarized by Apple, so Gatekeeper opens them smoothly without bypass steps.
4. On first launch, grant **Screen Recording** and **Accessibility** permissions in **System Settings → Privacy & Security** so remote viewing and mouse/keyboard control work properly. See [Fix macOS Remote Permissions](https://www.zippdesk.com/solutions/fix-macos-remote-permission).

### Windows (Windows 10 / 11 — 64-bit x64)

- **Standard Installer (`Zipp_1.1.3_x64-setup.exe`, `12.7 MB`)**: Recommended for daily use and unattended host setup. Run the installer and follow the on-screen wizard.
- **Portable Edition (`Zipp_1.1.3_x64-portable.exe`, `51.4 MB`)**: Zero installation required. Run directly from any folder or USB drive.

### Linux Desktop (`x86_64`)

- **Debian / Ubuntu (`Zipp_1.1.3_amd64.deb`, `13.4 MB`)**:
  ```bash
  sudo apt install ./Zipp_1.1.3_amd64.deb
  ```
- **Universal Tarball (`Zipp_1.1.3_linux_amd64.tar.gz`, `19.6 MB`)**:
  ```bash
  tar -xzf Zipp_1.1.3_linux_amd64.tar.gz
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

### Android (`ARM64` — `Zipp_1.1.3_arm64.apk`, `7.7 MB`)

1. Download `Zipp_1.1.3_arm64.apk`.
2. Allow installation from your browser or file manager if prompted by Android.
3. Sign in with your account or one-click Google Sign-In to view and control paired computers from your phone. `v1.1.3` includes expanded compatibility for older Android devices.

### iOS (`iOS 13.0+` — `Zipp_1.1.3_ios.ipa`, `4.1 MB`)

- Signed iOS `v1.1.3` build (`Apple ID: 6844408887`) distributed via TestFlight and official release channels.

---

## 2. Complete SHA-256 Checksums (`v1.1.3`)

Canonical manifest: [`../checksums/v1.1.3-SHA256SUMS.txt`](../checksums/v1.1.3-SHA256SUMS.txt)

| File | Bytes | SHA-256 |
| --- | ---: | --- |
| `Zipp_1.1.3_aarch64.dmg` | `27138406` | `fc91d52e9a7359e56195d5e74ac5163ea4e83c43e1afc1fa0596b81db7539361` |
| `Zipp_1.1.3_aarch64.app.tar.gz` | `24415615` | `784de9d7855c306df1b60811fb5a37a52f8f9bc596b195c31ba3092d60311c9b` |
| `Zipp_1.1.3_x64-setup.exe` | `13356741` | `47be42d4ed749ad507d97915499c942e5aaa7aaa594c7f4c9d688cc574964277` |
| `Zipp_1.1.3_x64-portable.exe` | `53867008` | `11fbb26584b7dc2b2b36ebb77cce10ed7df13ccf8f8ae26f81b65908c17cca2c` |
| `Zipp_1.1.3_amd64.deb` | `14078848` | `a537214aed6f49b40aa2f4f758883fba21daaa64e3c1a1850023d26f271136b5` |
| `Zipp_1.1.3_linux_amd64.tar.gz` | `20593745` | `46952798ba00743359cfb162b7e4df615357ed1a72ecf192ccf6bd51c4ddaaad` |
| `zipp-agent-linux-x86_64` | `24473320` | `cec60d1ca3db7ad9bb29b9d9640e0a5f474931276529cf970dda64120338141f` |
| `zipp-agent-linux-aarch64` | `20282904` | `72ba8e2f739995526d3f066332749e039c5de3d38c958d2dca64d6f78dd1072f` |
| `install-linux.sh` | `6014` | `27cbdc276668149a0742cf3eafb19bd7765248bca8afd7eb935752592592683f` |
| `Zipp_1.1.3_arm64.apk` | `8059477` | `98501bcd6c7d5e6b111270d35e0f8b2b6ade9f6bfc66bd61e7b4936884eebe4b` |
| `Zipp_1.1.3_ios.ipa` | `4318986` | `b9995ada29a4b401491a5600baf9ad6258dfd41d5b86fa84a0900cd0cc516141` |

### Verification Commands

- **macOS**: `shasum -a 256 Zipp_1.1.3_aarch64.dmg`
- **Linux**: `sha256sum -c v1.1.3-SHA256SUMS.txt --ignore-missing`
- **Windows (PowerShell)**: `Get-FileHash .\Zipp_1.1.3_x64-setup.exe -Algorithm SHA256`
