[Back to README](../README.md) · [简体中文下载说明](../README.zh-CN.md)

# Zipp `v1.1.5` Download, Installation & SHA-256 Verification Guide

Official download center: [www.zippdesk.com/download](https://www.zippdesk.com/download)  
GitHub Releases mirror: [github.com/miounet11/zippdesk-remote-desktop/releases/tag/v1.1.5](https://github.com/miounet11/zippdesk-remote-desktop/releases/tag/v1.1.5)

---

## 1. Per-Platform Installation

### macOS (Apple Silicon — macOS 13.0+)

1. Download `Zipp_1.1.5_aarch64.dmg` (`25.9 MB`).
2. Double-click the `.dmg` and drag **Zipp** into your **Applications** folder.
3. Both the app and disk image are signed with an Apple Developer ID certificate and notarized by Apple, so Gatekeeper opens them smoothly without bypass steps.
4. On first launch, grant **Screen Recording** and **Accessibility** permissions in **System Settings → Privacy & Security** so remote viewing and mouse/keyboard control work properly. See [Fix macOS Remote Permissions](https://www.zippdesk.com/solutions/fix-macos-remote-permission).

### Windows (Windows 10 / 11 — 64-bit x64)

- **Standard Installer (`Zipp_1.1.5_x64-setup.exe`, `12.8 MB`)**: Recommended for daily use and unattended host setup. Run the installer and follow the on-screen wizard.
- **Portable Edition (`Zipp_1.1.5_x64-portable.exe`, `51.5 MB`)**: Zero installation required. Run directly from any folder or USB drive.

### Linux Desktop (`x86_64`)

- **Debian / Ubuntu (`Zipp_1.1.5_amd64.deb`, `13.4 MB`)**:
  ```bash
  sudo apt install ./Zipp_1.1.5_amd64.deb
  ```
- **Universal Tarball (`Zipp_1.1.5_linux_amd64.tar.gz`, `19.7 MB`)**:
  ```bash
  tar -xzf Zipp_1.1.5_linux_amd64.tar.gz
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

### Android (`ARM64` — `Zipp_1.1.5_arm64.apk`, `7.7 MB`)

1. Download `Zipp_1.1.5_arm64.apk`.
2. Allow installation from your browser or file manager if prompted by Android.
3. Sign in with your account or one-click Google Sign-In to view and control paired computers from your phone. `v1.1.5` includes expanded compatibility for older Android devices.

### iOS (`iOS 13.0+` — `Zipp_1.1.5_ios.ipa`, `4.1 MB`)

- Signed iOS `v1.1.5` build (`Apple ID: 6844408887`) distributed via TestFlight and official release channels.

---

## 2. Complete SHA-256 Checksums (`v1.1.5`)

Canonical manifest: [`../checksums/v1.1.5-SHA256SUMS.txt`](../checksums/v1.1.5-SHA256SUMS.txt)

| File | Bytes | SHA-256 |
| --- | ---: | --- |
| `Zipp_1.1.5_aarch64.dmg` | `27155864` | `07b123444c6f22859c6bf290bf8ff09d7e84381e69cf8f55d26d04b74a7f2428` |
| `Zipp_1.1.5_aarch64.app.tar.gz` | `24431758` | `90023f6e5188d8d57cd517116bcd1cb6580e85651e0723a9d9826da4716056a2` |
| `Zipp_1.1.5_x64-setup.exe` | `13383032` | `d984312a6ffa7e88de4df93d3db2e67056f6fe86984f90bf3c373f16908a4382` |
| `Zipp_1.1.5_x64-portable.exe` | `54007296` | `f2b92afe71c4c02e7d2a995f6dbc68c8f831d8ee5c9c942962e47b4516cdb0c2` |
| `Zipp_1.1.5_amd64.deb` | `14086888` | `323d82edd19dfbd51e0042b3a7f00a9578bf84f33c198ed22bd6d29a107f9d53` |
| `Zipp_1.1.5_linux_amd64.tar.gz` | `20611949` | `fd121488fcaf339d1a4cd5bc92696077721d4ed71f92b93488a2a10a09a22423` |
| `zipp-agent-linux-x86_64` | `24473320` | `cec60d1ca3db7ad9bb29b9d9640e0a5f474931276529cf970dda64120338141f` |
| `zipp-agent-linux-aarch64` | `20282904` | `72ba8e2f739995526d3f066332749e039c5de3d38c958d2dca64d6f78dd1072f` |
| `install-linux.sh` | `5914` | `2d61436be9ab2ff530a308bf0326401273ae111764d44a39d7a7ae0d7795f087` |
| `Zipp_1.1.5_arm64.apk` | `8059477` | `258c55b60082610df937a35c0d08d1163173990ce020f60f1fd13131cba23bba` |
| `Zipp_1.1.5_ios.ipa` | `4320255` | `8c8d440681e53c3023f6a77fc25525ba9196420d45ff3d9d4bd4a6290b857412` |

### Verification Commands

- **macOS**: `shasum -a 256 Zipp_1.1.5_aarch64.dmg`
- **Linux**: `sha256sum -c v1.1.5-SHA256SUMS.txt --ignore-missing`
- **Windows (PowerShell)**: `Get-FileHash .\Zipp_1.1.5_x64-setup.exe -Algorithm SHA256`
