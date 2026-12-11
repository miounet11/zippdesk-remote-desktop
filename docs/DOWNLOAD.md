[Back to README](../README.md) · [简体中文下载说明](../README.zh-CN.md)

# Zipp `v1.1.11` Download, Installation & SHA-256 Verification Guide

Official download center: [www.zippdesk.com/download](https://www.zippdesk.com/download)  
GitHub Releases mirror: [github.com/miounet11/zippdesk-remote-desktop/releases/tag/v1.1.11](https://github.com/miounet11/zippdesk-remote-desktop/releases/tag/v1.1.11)

---

## 1. Per-Platform Installation

### macOS (Apple Silicon — macOS 13.0+)

1. Download `Zipp_1.1.11_aarch64.dmg` (`26.0 MB`).
2. Double-click the `.dmg` and drag **Zipp** into your **Applications** folder.
3. Both the app and disk image are signed with an Apple Developer ID certificate and notarized by Apple, so Gatekeeper opens them smoothly without bypass steps.
4. On first launch, grant **Screen Recording** and **Accessibility** permissions in **System Settings → Privacy & Security** so remote viewing and mouse/keyboard control work properly. See [Fix macOS Remote Permissions](https://www.zippdesk.com/solutions/fix-macos-remote-permission).

### Windows (Windows 10 / 11 — 64-bit x64)

- **Standard Installer (`Zipp_1.1.11_x64-setup.exe`, `12.8 MB`)**: Recommended for daily use and unattended host setup. Run the installer and follow the on-screen wizard.
- **Portable Edition (`Zipp_1.1.11_x64-portable.exe`, `51.7 MB`)**: Zero installation required. Run directly from any folder or USB drive.

### Linux Desktop (`x86_64`)

- **Debian / Ubuntu (`Zipp_1.1.11_amd64.deb`, `13.5 MB`)**:
  ```bash
  sudo apt install ./Zipp_1.1.11_amd64.deb
  ```
- **Universal Tarball (`Zipp_1.1.11_linux_amd64.tar.gz`, `19.8 MB`)**:
  ```bash
  tar -xzf Zipp_1.1.11_linux_amd64.tar.gz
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

### Android (`ARM64` — `Zipp_1.1.11_arm64.apk`, `7.7 MB`)

1. Download `Zipp_1.1.11_arm64.apk`.
2. Allow installation from your browser or file manager if prompted by Android.
3. Sign in with your account or one-click Google Sign-In to view and control paired computers from your phone. `v1.1.11` includes expanded compatibility for older Android devices.

### iOS (`iOS 13.0+` — `Zipp_1.1.11_ios.ipa`, `4.1 MB`)

- Signed iOS `v1.1.11` build (`Apple ID: 6844408887`) distributed via TestFlight and official release channels.

---

## 2. Complete SHA-256 Checksums (`v1.1.11`)

Canonical manifest: [`../checksums/v1.1.11-SHA256SUMS.txt`](../checksums/v1.1.11-SHA256SUMS.txt)

| File | Bytes | SHA-256 |
| --- | ---: | --- |
| `Zipp_1.1.11_aarch64.dmg` | `27226751` | `db33cdf2fe77dc950dfbdc684b580be1570f22895bad22525ca6ffe4ea2fe5af` |
| `Zipp_1.1.11_aarch64.app.tar.gz` | `24494722` | `f1972ee231e8791b8c739a4816bddf89bc46afe2f2f244c7c98a63faaa6c0e77` |
| `Zipp_1.1.11_x64-setup.exe` | `13458138` | `4245575aace3a6805cbda7f8928cf83359c096097a27c8b15ba971eb225ce593` |
| `Zipp_1.1.11_x64-portable.exe` | `54197760` | `173731774f7ab8828751737b45dc5b0f0b938a9bf356d847a46721112e37ee89` |
| `Zipp_1.1.11_amd64.deb` | `14171032` | `2306e3e8a52470637c038c6652f6eafd735bce47e7b1cf7ce834f7c5c37b29e6` |
| `Zipp_1.1.11_linux_amd64.tar.gz` | `20736370` | `8bf55aa5bc119b90eb316b9c8e3e88a534d92529177838974b97057818f2be23` |
| `zipp-agent-linux-x86_64` | `24473320` | `cec60d1ca3db7ad9bb29b9d9640e0a5f474931276529cf970dda64120338141f` |
| `zipp-agent-linux-aarch64` | `20282904` | `72ba8e2f739995526d3f066332749e039c5de3d38c958d2dca64d6f78dd1072f` |
| `install-linux.sh` | `5914` | `2d61436be9ab2ff530a308bf0326401273ae111764d44a39d7a7ae0d7795f087` |
| `Zipp_1.1.11_arm64.apk` | `8063573` | `3df406a3ea01c5708b17b735f0d8f29403371acaa747e4218c9466d5fae535c5` |
| `Zipp_1.1.11_arm64.aab` | `5812410` | `852e6836f341701571bc6e4e3a1ec370e26e2b7ec29e3d41234581a9ae7e4909` |
| `Zipp_1.1.11_ios.ipa` | `4316999` | `fec523cccb97ca523ab49f7b9c275d1757c392a589d05c834aee44eb9143a816` |

### Verification Commands

- **macOS**: `shasum -a 256 Zipp_1.1.11_aarch64.dmg`
- **Linux**: `sha256sum -c v1.1.11-SHA256SUMS.txt --ignore-missing`
- **Windows (PowerShell)**: `Get-FileHash .\Zipp_1.1.11_x64-setup.exe -Algorithm SHA256`
