[Back to README](../README.md) · [Security Policy](../SECURITY.md)

# Zipp Security & Release Integrity Overview

Official Security Portal: [www.zippdesk.com/security](https://www.zippdesk.com/security)

---

## 1. Zero-Knowledge End-to-End Encryption

- Remote desktop video, audio, clipboard, and input control are encrypted end-to-end between your authorized devices.
- Only your paired devices hold the keys needed to view your screen or send keyboard/mouse input.

## 2. Signed & Verified Releases

- **macOS**: Signed with an Apple Developer ID certificate and notarized by Apple.
- **Android**: Signed release APK with modern platform alignment.
- **iOS**: Signed iOS distribution build (`Apple ID: 6844408887`).
- **SHA-256 Checksums**: Every release publishes a canonical `SHA256SUMS.txt` manifest so users can verify download integrity before installation. See [`../checksums/v1.1.3-SHA256SUMS.txt`](../checksums/v1.1.3-SHA256SUMS.txt).

## 3. Safe Download Practices

1. Download Zipp only from [www.zippdesk.com/download](https://www.zippdesk.com/download) or [github.com/miounet11/zippdesk-remote-desktop/releases](https://github.com/miounet11/zippdesk-remote-desktop/releases).
2. Always verify the SHA-256 checksum on untrusted networks.
3. Never share one-time pairing codes or account credentials with untrusted parties.

## 4. Reporting a Security Issue

Please report suspected vulnerabilities privately to [`support@zippdesk.com`](mailto:support@zippdesk.com) rather than opening a public GitHub issue. See [`../SECURITY.md`](../SECURITY.md).
