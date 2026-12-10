[Back to README](../README.md) · [简体中文下载说明](../README.zh-CN.md)

# Zipp `v1.1.6` Download, Installation & SHA-256 Verification Guide

Official download center: [www.zippdesk.com/download](https://www.zippdesk.com/download)  
GitHub Releases mirror: [github.com/miounet11/zippdesk-remote-desktop/releases/tag/v1.1.6](https://github.com/miounet11/zippdesk-remote-desktop/releases/tag/v1.1.6)

---

## 1. Per-Platform Installation

### macOS (Apple Silicon — macOS 13.0+)

1. Download `Zipp_1.1.6_aarch64.dmg` (`25.9 MB`).
2. Double-click the `.dmg` and drag **Zipp** into your **Applications** folder.
3. Both the app and disk image are signed with an Apple Developer ID certificate and notarized by Apple, so Gatekeeper opens them smoothly without bypass steps.
4. On first launch, grant **Screen Recording** and **Accessibility** permissions in **System Settings → Privacy & Security** so remote viewing and mouse/keyboard control work properly. See [Fix macOS Remote Permissions](https://www.zippdesk.com/solutions/fix-macos-remote-permission).

### Windows (Windows 10 / 11 — 64-bit x64)

- **Standard Installer (`Zipp_1.1.6_x64-setup.exe`, `12.8 MB`)**: Recommended for daily use and unattended host setup. Run the installer and follow the on-screen wizard.
- **Portable Edition (`Zipp_1.1.6_x64-portable.exe`, `51.6 MB`)**: Zero installation required. Run directly from any folder or USB drive.

### Linux Desktop (`x86_64`)

- **Debian / Ubuntu (`Zipp_1.1.6_amd64.deb`, `13.5 MB`)**:
  ```bash
  sudo apt install ./Zipp_1.1.6_amd64.deb
  ```
- **Universal Tarball (`Zipp_1.1.6_linux_amd64.tar.gz`, `19.7 MB`)**:
  ```bash
  tar -xzf Zipp_1.1.6_linux_amd64.tar.gz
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

### Android (`ARM64` — `Zipp_1.1.6_arm64.apk`, `7.7 MB`)

1. Download `Zipp_1.1.6_arm64.apk`.
2. Allow installation from your browser or file manager if prompted by Android.
3. Sign in with your account or one-click Google Sign-In to view and control paired computers from your phone. `v1.1.6` includes expanded compatibility for older Android devices.

### iOS (`iOS 13.0+` — `Zipp_1.1.6_ios.ipa`, `4.1 MB`)

- Signed iOS `v1.1.6` build (`Apple ID: 6844408887`) distributed via TestFlight and official release channels.

---

## 2. Complete SHA-256 Checksums (`v1.1.6`)

Canonical manifest: [`../checksums/v1.1.6-SHA256SUMS.txt`](../checksums/v1.1.6-SHA256SUMS.txt)

| File | Bytes | SHA-256 |
| --- | ---: | --- |
| `Zipp_1.1.6_aarch64.dmg` | `27193666` | `399f197d1049f6a7496d6f4822dddeee4c50bb75d7c159b5c65eca1d55eb7573` |
| `Zipp_1.1.6_aarch64.app.tar.gz` | `24469288` | `a3af55458511fea62f51f88e9b18e788e6b185aa0bece30e13c54ffad8e7a20d` |
| `Zipp_1.1.6_x64-setup.exe` | `13415266` | `acc67ed5f89c616b212f26df3623b939db45416dd3ea09f1ca3edc6975328d5c` |
| `Zipp_1.1.6_x64-portable.exe` | `54120960` | `aef5ac90e235e7eb2bb2c5a16fc93ca44ab3aae98a66723bdbe42225a2babc76` |
| `Zipp_1.1.6_amd64.deb` | `14118844` | `21db8c9f5e729d1a75d5a7f6c99f039008e03b788d0cd4b1e34931dce14bde5a` |
| `Zipp_1.1.6_linux_amd64.tar.gz` | `20647966` | `f5fb04fc06781ba2f6008bb8adcf647bf68b58e361017b1be2b5c923d30a1127` |
| `zipp-agent-linux-x86_64` | `24473320` | `cec60d1ca3db7ad9bb29b9d9640e0a5f474931276529cf970dda64120338141f` |
| `zipp-agent-linux-aarch64` | `20282904` | `72ba8e2f739995526d3f066332749e039c5de3d38c958d2dca64d6f78dd1072f` |
| `install-linux.sh` | `5914` | `2d61436be9ab2ff530a308bf0326401273ae111764d44a39d7a7ae0d7795f087` |
| `Zipp_1.1.6_arm64.apk` | `8063573` | `48894e189a7808acefbbb8a1adb53582c0a4540d028b7bb81ea9acd5ca27e1ed` |
| `Zipp_1.1.6_ios.ipa` | `4318430` | `bc443140e4a90328b1e6b51006549fe4e96aaaa4aaaac28822945717ea3b66d3` |

### Verification Commands

- **macOS**: `shasum -a 256 Zipp_1.1.6_aarch64.dmg`
- **Linux**: `sha256sum -c v1.1.6-SHA256SUMS.txt --ignore-missing`
- **Windows (PowerShell)**: `Get-FileHash .\Zipp_1.1.6_x64-setup.exe -Algorithm SHA256`
