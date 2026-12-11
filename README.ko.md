[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

<p align="center">
  <img src="assets/icon-192.png" alt="Zipp 원격 데스크톱 로고" width="84" />
</p>

<h1 align="center">Zipp (ZippDesk) — 4K 초저지연 원격 데스크톱 &amp; 종단간 암호화 원격 제어</h1>

<p align="center">
  <strong>20ms 미만 4K 원격 데스크톱 · 영지식 종단간 암호화(E2E) · 3개월 무료 체험</strong><br />
  Windows, macOS, Linux, Android, iOS를 지원하는 광고 없는 크로스 플랫폼 원격 제어 솔루션.
</p>

<p align="center">
  <a href="https://www.zippdesk.com/ko/">한국어 공식 사이트</a> •
  <a href="https://www.zippdesk.com/ko/download">다운로드 센터</a> •
  <a href="https://user.zippdesk.com/?lang=ko">사용자 포털</a> •
  <a href="https://www.zippdesk.com/pricing">요금제 (3개월 무료)</a> •
  <a href="https://www.zippdesk.com/invite">친구 초대 (+30일)</a> •
  <a href="https://www.zippdesk.com/docs">공식 문서</a>
</p>

<p align="center">
  <img src="assets/og-cover.png" alt="Zipp 4K 원격 데스크톱" width="880" />
</p>

> [!NOTE]
> **공식 배포 저장소**: 이 저장소는 **Zipp Labs Inc.**의 **Zipp (ZippDesk)** 공식 설치 파일 다운로드, SHA-256 체크섬 및 다국어 가이드를 제공합니다(소스 코드는 포함되지 않습니다).

---

## Zipp `v1.1.11` 공식 다운로드 (2026-12-11)

| 플랫폼 | 패키지 형식 | 크기 | GitHub 미러 | 공식 CDN | 비고 |
| --- | --- | ---: | --- | --- | --- |
| **macOS** | Apple Silicon 설치 파일 (`.dmg`) | `26.0 MB` | [DMG 다운로드](https://github.com/miounet11/zippdesk-remote-desktop/releases/download/v1.1.11/Zipp_1.1.11_aarch64.dmg) | [공식 CDN](https://downapp.zippdesk.com/releases/Zipp_1.1.11_aarch64.dmg) | macOS 13.0+, Developer ID 서명 및 Apple 공증 완료 |
| **macOS** | 앱 번들 아카이브 (`.app.tar.gz`) | `23.4 MB` | [아카이브 다운로드](https://github.com/miounet11/zippdesk-remote-desktop/releases/download/v1.1.11/Zipp_1.1.11_aarch64.app.tar.gz) | [공식 CDN](https://downapp.zippdesk.com/releases/Zipp_1.1.11_aarch64.app.tar.gz) | Apple Silicon 독립 실행 `.app` |
| **Windows** | 64비트 설치 버전 (`-setup.exe`) | `12.8 MB` | [설치 파일 다운로드](https://github.com/miounet11/zippdesk-remote-desktop/releases/download/v1.1.11/Zipp_1.1.11_x64-setup.exe) | [공식 CDN](https://downapp.zippdesk.com/releases/Zipp_1.1.11_x64-setup.exe) | Windows 10 / 11 (x64) |
| **Windows** | 64비트 무설치 포터블 (`-portable.exe`) | `51.7 MB` | [포터블 다운로드](https://github.com/miounet11/zippdesk-remote-desktop/releases/download/v1.1.11/Zipp_1.1.11_x64-portable.exe) | [공식 CDN](https://downapp.zippdesk.com/releases/Zipp_1.1.11_x64-portable.exe) | 설치 없이 바로 실행 |
| **Linux** | Ubuntu / Debian (`amd64.deb`) | `13.5 MB` | [DEB 다운로드](https://github.com/miounet11/zippdesk-remote-desktop/releases/download/v1.1.11/Zipp_1.1.11_amd64.deb) | [공식 CDN](https://downapp.zippdesk.com/releases/Zipp_1.1.11_amd64.deb) | 데스크톱 클라이언트 |
| **Linux** | 데스크톱 압축 파일 (`linux_amd64.tar.gz`) | `19.8 MB` | [TAR.GZ 다운로드](https://github.com/miounet11/zippdesk-remote-desktop/releases/download/v1.1.11/Zipp_1.1.11_linux_amd64.tar.gz) | [공식 CDN](https://downapp.zippdesk.com/releases/Zipp_1.1.11_linux_amd64.tar.gz) | 범용 x86_64 바이너리 |
| **Linux 서버** | 헤드리스 에이전트 (`x86_64` / `aarch64`) | `23.3 MB` / `19.3 MB` | [x86_64](https://github.com/miounet11/zippdesk-remote-desktop/releases/download/v1.1.11/zipp-agent-linux-x86_64) · [ARM64](https://github.com/miounet11/zippdesk-remote-desktop/releases/download/v1.1.11/zipp-agent-linux-aarch64) | [x86_64](https://downapp.zippdesk.com/releases/zipp-agent-linux-x86_64) · [ARM64](https://downapp.zippdesk.com/releases/zipp-agent-linux-aarch64) | 무인 리눅스 서버 백그라운드 데몬 |
| **Linux 서버** | 원클릭 설치 스크립트 (`install-linux.sh`) | `5.8 KB` | [스크립트 다운로드](https://github.com/miounet11/zippdesk-remote-desktop/releases/download/v1.1.11/install-linux.sh) | [공식 CDN](https://downapp.zippdesk.com/releases/install-linux.sh) | systemd 서비스 자동 구성 |
| **Android** | ARM64 APK (`arm64.apk`) | `7.7 MB` | [APK 다운로드](https://github.com/miounet11/zippdesk-remote-desktop/releases/download/v1.1.11/Zipp_1.1.11_arm64.apk) | [공식 CDN](https://downapp.zippdesk.com/releases/Zipp_1.1.11_arm64.apk) | 구형 Android 기기 호환성 개선 |
| **iOS** | 서명된 IPA (`ios.ipa`) | `4.1 MB` | [IPA 다운로드](https://github.com/miounet11/zippdesk-remote-desktop/releases/download/v1.1.11/Zipp_1.1.11_ios.ipa) | [공식 CDN](https://downapp.zippdesk.com/releases/Zipp_1.1.11_ios.ipa) | iOS 13.0+ (TestFlight Apple ID `6844408887`) |

---

## 주요 기능 및 활용 사례

- **4K 초저지연 원격 데스크톱**: 재택근무, 개발 워크스테이션, 4K 디자인 작업 및 원격 게임 스트리밍에 최적화되어 있습니다.
- **영지식 종단간 암호화**: 페어링된 기기 간에만 화면과 제어 신호를 복호화할 수 있습니다([`docs/SECURITY.md`](docs/SECURITY.md)).
- **스마트폰 PC 제어 · Mac ↔ Windows 교차 접속 · 무인 원격 접속**: 언제 어디서나 안전하게 내 컴퓨터에 접속하세요.
- **TeamViewer / AnyDesk / RustDesk / Parsec 대안**: [`docs/ALTERNATIVES.md`](docs/ALTERNATIVES.md) 및 [비교 가이드](https://www.zippdesk.com/compare)에서 자세히 확인하세요.
- **3개월 무료 + 친구 초대 리워드**: [초대 페이지](https://www.zippdesk.com/invite)에서 친구 초대 시 1인당 `+30일` 추가 (2027년 1월 1일 전 최대 360일).

- 설치 및 SHA-256 검증 가이드: [`docs/DOWNLOAD.md`](docs/DOWNLOAD.md)
- 문의 및 지원: [`support@zippdesk.com`](mailto:support@zippdesk.com) · [FAQ](https://www.zippdesk.com/faq)
