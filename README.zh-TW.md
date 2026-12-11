[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

<p align="center">
  <img src="assets/icon-192.png" alt="Zipp 遠端桌面圖示" width="84" />
</p>

<h1 align="center">Zipp (ZippDesk) — 4K 超低延遲遠端桌面與端對端加密遠端連線</h1>

<p align="center">
  <strong>20ms 以內超低延遲 4K 遠端桌面 · 零知識端對端加密 · 免費體驗 3 個月</strong><br />
  支援 Windows、macOS、Linux、Android 與 iOS 跨平台遠端控制、手機控制電腦與無人值守遠端辦公，純淨無廣告。
</p>

<p align="center">
  <a href="https://www.zippdesk.com/zh-tw/">繁體中文官網</a> •
  <a href="https://www.zippdesk.com/zh-tw/download">下載中心</a> •
  <a href="https://user.zippdesk.com/?lang=zh-tw">使用者控制台</a> •
  <a href="https://www.zippdesk.com/pricing">方案價格（3 個月免費）</a> •
  <a href="https://www.zippdesk.com/invite">邀請好友（+30 天）</a> •
  <a href="https://www.zippdesk.com/docs">技術文件</a>
</p>

<p align="center">
  <img src="assets/og-cover.png" alt="Zipp 4K 遠端桌面" width="880" />
</p>

> [!NOTE]
> **官方下載與文件倉庫**：本倉庫提供 **Zipp (ZippDesk)** 官方簽章安裝檔下載、SHA-256 校驗清單與多語言文件，不含原始碼。所有檔案均與官網 [www.zippdesk.com/zh-tw/download](https://www.zippdesk.com/zh-tw/download) 一致。

---

## Zipp `v1.1.11` 官方下載（2026-12-11）

| 平台 | 安裝檔格式 | 檔案大小 | GitHub 鏡像 | 官方 CDN | 備註 |
| --- | --- | ---: | --- | --- | --- |
| **macOS** | Apple Silicon 安裝檔 (`.dmg`) | `26.0 MB` | [下載 DMG](https://github.com/miounet11/zippdesk-remote-desktop/releases/download/v1.1.11/Zipp_1.1.11_aarch64.dmg) | [官方下載](https://downapp.zippdesk.com/releases/Zipp_1.1.11_aarch64.dmg) | macOS 13.0+，已完成 Developer ID 簽章與 Apple 公證 |
| **macOS** | 應用程式封裝 (`.app.tar.gz`) | `23.4 MB` | [下載封裝檔](https://github.com/miounet11/zippdesk-remote-desktop/releases/download/v1.1.11/Zipp_1.1.11_aarch64.app.tar.gz) | [官方下載](https://downapp.zippdesk.com/releases/Zipp_1.1.11_aarch64.app.tar.gz) | Apple Silicon 獨立 `.app` |
| **Windows** | 64 位元安裝版 (`-setup.exe`) | `12.8 MB` | [下載安裝版](https://github.com/miounet11/zippdesk-remote-desktop/releases/download/v1.1.11/Zipp_1.1.11_x64-setup.exe) | [官方下載](https://downapp.zippdesk.com/releases/Zipp_1.1.11_x64-setup.exe) | Windows 10 / 11 (x64) |
| **Windows** | 64 位元免安裝版 (`-portable.exe`) | `51.7 MB` | [下載免安裝版](https://github.com/miounet11/zippdesk-remote-desktop/releases/download/v1.1.11/Zipp_1.1.11_x64-portable.exe) | [官方下載](https://downapp.zippdesk.com/releases/Zipp_1.1.11_x64-portable.exe) | 免安裝單檔執行，隨身碟即可使用 |
| **Linux** | Ubuntu / Debian (`amd64.deb`) | `13.5 MB` | [下載 DEB](https://github.com/miounet11/zippdesk-remote-desktop/releases/download/v1.1.11/Zipp_1.1.11_amd64.deb) | [官方下載](https://downapp.zippdesk.com/releases/Zipp_1.1.11_amd64.deb) | Linux 桌面用戶端 |
| **Linux** | 桌面版壓縮檔 (`linux_amd64.tar.gz`) | `19.8 MB` | [下載 TAR.GZ](https://github.com/miounet11/zippdesk-remote-desktop/releases/download/v1.1.11/Zipp_1.1.11_linux_amd64.tar.gz) | [官方下載](https://downapp.zippdesk.com/releases/Zipp_1.1.11_linux_amd64.tar.gz) | 通用 x86_64 執行檔 |
| **Linux 伺服器** | 無頭端代理 (`x86_64` / `aarch64`) | `23.3 MB` / `19.3 MB` | [x86_64](https://github.com/miounet11/zippdesk-remote-desktop/releases/download/v1.1.11/zipp-agent-linux-x86_64) · [ARM64](https://github.com/miounet11/zippdesk-remote-desktop/releases/download/v1.1.11/zipp-agent-linux-aarch64) | [x86_64](https://downapp.zippdesk.com/releases/zipp-agent-linux-x86_64) · [ARM64](https://downapp.zippdesk.com/releases/zipp-agent-linux-aarch64) | 無顯示器伺服器無人值守常駐服務 |
| **Linux 伺服器** | 一鍵安裝腳本 (`install-linux.sh`) | `5.8 KB` | [下載腳本](https://github.com/miounet11/zippdesk-remote-desktop/releases/download/v1.1.11/install-linux.sh) | [官方下載](https://downapp.zippdesk.com/releases/install-linux.sh) | 自動設定 systemd 服務 |
| **Android** | ARM64 安裝套件 (`arm64.apk`) | `7.7 MB` | [下載 APK](https://github.com/miounet11/zippdesk-remote-desktop/releases/download/v1.1.11/Zipp_1.1.11_arm64.apk) | [官方下載](https://downapp.zippdesk.com/releases/Zipp_1.1.11_arm64.apk) | 強化相容舊版 Android 裝置 |
| **iOS** | 簽章封裝檔 (`ios.ipa`) | `4.1 MB` | [下載 IPA](https://github.com/miounet11/zippdesk-remote-desktop/releases/download/v1.1.11/Zipp_1.1.11_ios.ipa) | [官方下載](https://downapp.zippdesk.com/releases/Zipp_1.1.11_ios.ipa) | iOS 13.0+（TestFlight Apple ID `6844408887`） |

---

## 核心特色與常見應用

- **超低延遲 4K 遠端桌面**：流暢支援遠距工作、程式開發、設計剪輯與遠端遊戲串流。
- **零知識端對端加密**：僅配對裝置可解密存取畫面與操作訊號，詳見 [`docs/SECURITY.md`](docs/SECURITY.md)。
- **跨平台互控與手機控制電腦**：支援 Mac 連 Windows、Windows 連 Mac、手機遠端操控電腦、Linux 無頭伺服器與多螢幕切換。
- **替代方案參考**：如果您正在尋找 TeamViewer、AnyDesk、RustDesk、Parsec 或 Chrome 遠端桌面的輕量無廣告替代方案，請參閱 [`docs/ALTERNATIVES.md`](docs/ALTERNATIVES.md)。
- **免費體驗與邀請獎勵**：新帳號享有 **3 個月免費**，透過 [邀請好友](https://www.zippdesk.com/invite) 每位可獲 `+30 天`（2027 年 1 月 1 日前最高 360 天）。

- 完整安裝與 SHA-256 驗證說明：[`docs/DOWNLOAD.md`](docs/DOWNLOAD.md)
- 常見問題與排解：[`docs/FAQ.md`](docs/FAQ.md) · [`support@zippdesk.com`](mailto:support@zippdesk.com)
