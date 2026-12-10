[Back to README](../README.md) · [简体中文下载说明](../README.zh-CN.md)

# Zipp `v1.1.9` Download, Installation & SHA-256 Verification Guide

Official download center: [www.zippdesk.com/download](https://www.zippdesk.com/download)  
GitHub Releases mirror: [github.com/miounet11/zippdesk-remote-desktop/releases/tag/v1.1.9](https://github.com/miounet11/zippdesk-remote-desktop/releases/tag/v1.1.9)

---

## 1. Per-Platform Installation

### macOS (Apple Silicon — macOS 13.0+)

1. Download `Zipp_1.1.9_aarch64.dmg` (`26.0 MB`).
2. Double-click the `.dmg` and drag **Zipp** into your **Applications** folder.
3. Both the app and disk image are signed with an Apple Developer ID certificate and notarized by Apple, so Gatekeeper opens them smoothly without bypass steps.
4. On first launch, grant **Screen Recording** and **Accessibility** permissions in **System Settings → Privacy & Security** so remote viewing and mouse/keyboard control work properly. See [Fix macOS Remote Permissions](https://www.zippdesk.com/solutions/fix-macos-remote-permission).

### Windows (Windows 10 / 11 — 64-bit x64)

- **Standard Installer (`Zipp_1.1.9_x64-setup.exe`, `12.8 MB`)**: Recommended for daily use and unattended host setup. Run the installer and follow the on-screen wizard.
- **Portable Edition (`Zipp_1.1.9_x64-portable.exe`, `51.7 MB`)**: Zero installation required. Run directly from any folder or USB drive.

### Linux Desktop (`x86_64`)

- **Debian / Ubuntu (`Zipp_1.1.9_amd64.deb`, `13.5 MB`)**:
  ```bash
  sudo apt install ./Zipp_1.1.9_amd64.deb
  ```
- **Universal Tarball (`Zipp_1.1.9_linux_amd64.tar.gz`, `19.8 MB`)**:
  ```bash
  tar -xzf Zipp_1.1.9_linux_amd64.tar.gz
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

### Android (`ARM64` — `Zipp_1.1.9_arm64.apk`, `7.7 MB`)

1. Download `Zipp_1.1.9_arm64.apk`.
2. Allow installation from your browser or file manager if prompted by Android.
3. Sign in with your account or one-click Google Sign-In to view and control paired computers from your phone. `v1.1.9` includes expanded compatibility for older Android devices.

### iOS (`iOS 13.0+` — `Zipp_1.1.9_ios.ipa`, `4.1 MB`)

- Signed iOS `v1.1.9` build (`Apple ID: 6844408887`) distributed via TestFlight and official release channels.

---

## 2. Complete SHA-256 Checksums (`v1.1.9`)

Canonical manifest: [`../checksums/v1.1.9-SHA256SUMS.txt`](../checksums/v1.1.9-SHA256SUMS.txt)

| File | Bytes | SHA-256 |
| --- | ---: | --- |
| `Zipp_1.1.9_aarch64.dmg` | `27229772` | `101ecd102b914a1ce73849cce142346c4ba60e7b9fac4cc75b7539c0a8ff6bd8` |
| `Zipp_1.1.9_aarch64.app.tar.gz` | `24497745` | `88b9e1e62135200d6e30399c5515a7a3a16cd1a019ce1c4e08036111765a4076` |
| `Zipp_1.1.9_x64-setup.exe` | `13473327` | `863f5f58a0b76276e2cec3872077fc8f7ef66d1848d5242839286cd9b557e929` |
| `Zipp_1.1.9_x64-portable.exe` | `54197248` | `95403af258ce81b26ff770de5ba84fbf762032373a18681c813ca379edf0fdd3` |
| `Zipp_1.1.9_amd64.deb` | `14174516` | `1aecda543f5638bd97b1ca9468d49b1c61bcfdd8e02bd70d5e2b2681f71b45ac` |
| `Zipp_1.1.9_linux_amd64.tar.gz` | `20727337` | `ac86fb3c17fc7daa4294dfc1fc16f05942fd6bbe9d416d8c86cc3204f76d3b7f` |
| `zipp-agent-linux-x86_64` | `24473320` | `cec60d1ca3db7ad9bb29b9d9640e0a5f474931276529cf970dda64120338141f` |
| `zipp-agent-linux-aarch64` | `20282904` | `72ba8e2f739995526d3f066332749e039c5de3d38c958d2dca64d6f78dd1072f` |
| `install-linux.sh` | `5914` | `2d61436be9ab2ff530a308bf0326401273ae111764d44a39d7a7ae0d7795f087` |
| `Zipp_1.1.9_arm64.apk` | `8063573` | `ab62c35b86c533423a907c21795774c7070bea9744521096a5094290054a3b3c` |
| `Zipp_1.1.9_ios.ipa` | `4313975` | `75a355937cf443bc2ec19c2eaf3954e27fdfe3cd27c28c343a1e1296f5f103a3` |

### Verification Commands

- **macOS**: `shasum -a 256 Zipp_1.1.9_aarch64.dmg`
- **Linux**: `sha256sum -c v1.1.9-SHA256SUMS.txt --ignore-missing`
- **Windows (PowerShell)**: `Get-FileHash .\Zipp_1.1.9_x64-setup.exe -Algorithm SHA256`
