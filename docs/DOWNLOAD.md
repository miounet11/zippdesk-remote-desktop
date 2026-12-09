[Back to README](../README.md) · [简体中文下载说明](../README.zh-CN.md)

# Zipp `v1.1.4` Download, Installation & SHA-256 Verification Guide

Official download center: [www.zippdesk.com/download](https://www.zippdesk.com/download)  
GitHub Releases mirror: [github.com/miounet11/zippdesk-remote-desktop/releases/tag/v1.1.4](https://github.com/miounet11/zippdesk-remote-desktop/releases/tag/v1.1.4)

---

## 1. Per-Platform Installation

### macOS (Apple Silicon — macOS 13.0+)

1. Download `Zipp_1.1.4_aarch64.dmg` (`25.9 MB`).
2. Double-click the `.dmg` and drag **Zipp** into your **Applications** folder.
3. Both the app and disk image are signed with an Apple Developer ID certificate and notarized by Apple, so Gatekeeper opens them smoothly without bypass steps.
4. On first launch, grant **Screen Recording** and **Accessibility** permissions in **System Settings → Privacy & Security** so remote viewing and mouse/keyboard control work properly. See [Fix macOS Remote Permissions](https://www.zippdesk.com/solutions/fix-macos-remote-permission).

### Windows (Windows 10 / 11 — 64-bit x64)

- **Standard Installer (`Zipp_1.1.4_x64-setup.exe`, `12.8 MB`)**: Recommended for daily use and unattended host setup. Run the installer and follow the on-screen wizard.
- **Portable Edition (`Zipp_1.1.4_x64-portable.exe`, `51.5 MB`)**: Zero installation required. Run directly from any folder or USB drive.

### Linux Desktop (`x86_64`)

- **Debian / Ubuntu (`Zipp_1.1.4_amd64.deb`, `13.4 MB`)**:
  ```bash
  sudo apt install ./Zipp_1.1.4_amd64.deb
  ```
- **Universal Tarball (`Zipp_1.1.4_linux_amd64.tar.gz`, `19.6 MB`)**:
  ```bash
  tar -xzf Zipp_1.1.4_linux_amd64.tar.gz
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

### Android (`ARM64` — `Zipp_1.1.4_arm64.apk`, `7.7 MB`)

1. Download `Zipp_1.1.4_arm64.apk`.
2. Allow installation from your browser or file manager if prompted by Android.
3. Sign in with your account or one-click Google Sign-In to view and control paired computers from your phone. `v1.1.4` includes expanded compatibility for older Android devices.

### iOS (`iOS 13.0+` — `Zipp_1.1.4_ios.ipa`, `4.1 MB`)

- Signed iOS `v1.1.4` build (`Apple ID: 6844408887`) distributed via TestFlight and official release channels.

---

## 2. Complete SHA-256 Checksums (`v1.1.4`)

Canonical manifest: [`../checksums/v1.1.4-SHA256SUMS.txt`](../checksums/v1.1.4-SHA256SUMS.txt)

| File | Bytes | SHA-256 |
| --- | ---: | --- |
| `Zipp_1.1.4_aarch64.dmg` | `27156955` | `5f8517ee9319b840e1943bcce13e337446089a7504dccd71bc990823e7ac2476` |
| `Zipp_1.1.4_aarch64.app.tar.gz` | `24430963` | `889c96683c36043e58ba1c650abd86d7bf98d1ca0cab99a8db0064360360fb1c` |
| `Zipp_1.1.4_x64-setup.exe` | `13382657` | `5e8a6467dcd7c0b7725fb74869388bce62d141eb09601877324cbf84fa24000f` |
| `Zipp_1.1.4_x64-portable.exe` | `54005760` | `27dd4eed1418334b22e814f5daf2823220cd24eb697bc1e246fb17df568355d5` |
| `Zipp_1.1.4_amd64.deb` | `14084696` | `f7ca527f2853cee05b97c1830f34c61a7a6ab31392bbb23b1a24eeae8bcfd54c` |
| `Zipp_1.1.4_linux_amd64.tar.gz` | `20600529` | `808454f65a84193a3b7806c3a9884b8a2989713730bc4ed215ea65463adff8c3` |
| `zipp-agent-linux-x86_64` | `24473320` | `cec60d1ca3db7ad9bb29b9d9640e0a5f474931276529cf970dda64120338141f` |
| `zipp-agent-linux-aarch64` | `20282904` | `72ba8e2f739995526d3f066332749e039c5de3d38c958d2dca64d6f78dd1072f` |
| `install-linux.sh` | `5914` | `2d61436be9ab2ff530a308bf0326401273ae111764d44a39d7a7ae0d7795f087` |
| `Zipp_1.1.4_arm64.apk` | `8063573` | `3b436d304f7541c1fd87a829b8b9dd2ffcb42c738ba40ed0a52041f89da996b6` |
| `Zipp_1.1.4_ios.ipa` | `4315314` | `e579ef1985257c8ce7187486116475b6f4d37d3414efad15d33d001b2058249d` |

### Verification Commands

- **macOS**: `shasum -a 256 Zipp_1.1.4_aarch64.dmg`
- **Linux**: `sha256sum -c v1.1.4-SHA256SUMS.txt --ignore-missing`
- **Windows (PowerShell)**: `Get-FileHash .\Zipp_1.1.4_x64-setup.exe -Algorithm SHA256`
