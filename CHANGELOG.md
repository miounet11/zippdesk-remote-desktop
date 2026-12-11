# Zipp Release Notes

- **Latest Version:** `v1.1.12` (`2026-12-11`)
- **First Release:** `v0.1.0` (`2025-02-14`)
- **Total Releases:** 36 iterations across macOS, Windows, Linux, iOS, Android, and Web

---

## `v1.1.12` (2026-12-11) — Latest

- Fixed a black-screen startup issue when connecting from macOS to Windows desktops with modern GPUs so video renders immediately after handshake.
- Upgraded remote shutdown and restart: same-account online PCs now execute directly from desktop device cards, mobile device details, or inside active sessions without waiting for local confirmation.
- Improved automatic relay escalation during tough cross-network handshakes, mobile frame recovery, and added VIP redeem code support in the mobile billing page.

## `v1.1.11` (2026-12-11)

- Smoother remote desktop streaming and lower end-to-end latency on both direct and relay connections, with faster frame recovery and jitter-free adaptive tuning.
- Balanced 60fps default experience with a gentler initial bitrate ramp for faster, stutter-free session startup.
- Added the new **Clear 2M** fast-and-light quality preset (`2 Mbps`, long edge ≤ 1920) with full 5-language support for bandwidth-conscious workflows.

## `v1.1.10` (2026-12-10)

- Reorganized Live Workspace Hub tasks into collapsible project folders with AI tool badges, live status dots, expand/collapse all controls, and quick terminal takeover.
- Added customizable Sound Feedback for task prompts, completions, and activity updates with Chime, Soft Bell, and Pulse tone styles, trigger filters, volume control, and instant preview.
- Improved workspace task title cleanup so automated status summaries stay crisp and readable without stray metadata tags.

## `v1.1.9` (2026-12-10)

- Promoted Private Network to a dedicated top-level sidebar hub with live meshed-device counts, one-click setup for online devices, and quick member navigation.
- Added inline Private Network virtual IP badges directly in My Devices with one-click copy and a shortcut to your private LAN overview.
- Refined Live Workspace Hub task cards with cleaner task titles, highlighted project badges, and clickable project directory paths for instant copying.

## `v1.1.8` (2026-12-10)

- Introduced Private Networks in Network Center so you can group your devices into a private virtual LAN with automatic addresses and readable aliases.
- Added Quick CLI Access with scoped, time-limited temporary security keys across Read-only, Workspace, and Full Terminal permission tiers.
- Monitor active command-line and automation sessions in real time and revoke any temporary access key with a single click.

## `v1.1.7` (2026-12-10)

- Eliminated stuck modifier keys after local shortcuts or window switches so everyday PC text typing never triggers unintended key combinations.
- Improved custom shortcut recording and shortcut panels with explicit modifier opt-in, instant cancel protection, and guaranteed key release.
- Automatically clears active virtual modifier keys on mobile when switching back to text input or closing the soft keyboard.

## `v1.1.6` (2026-12-10)

- Introduced the Live Workspace Hub with real-time multi-display topology, active workspace overview, and live task status across your devices.
- Added instant sidebar badges and notification alerts when remote tasks finish or require your input.
- Faster sharpness refinement brings crisp text and UI clarity sooner after scrolling or moving windows, including over relay connections.

## `v1.1.5` (2026-12-10)

- Eliminated long-session video memory growth on macOS and iOS for consistently low memory footprint during extended remote desktop work.
- Smarter background resource management that immediately releases video and graphics memory when minimized, backgrounded, or switching sessions.
- Improved session reconnect, window switching, and cross-platform playback stability across macOS, Windows, Linux, Android, and iOS.

## `v1.1.4` (2026-12-09)

- Noticeably smoother remote desktop playback with faster crisp startup and higher frame fluidity across macOS and Windows.
- Snappier mouse and keyboard responsiveness with lower end-to-end control latency during rapid movement and everyday work.
- Continued cross-platform stability, compatibility, and connection resilience polish.

## `v1.1.3` (2026-12-08)

- Broader compatibility across older Android devices, Windows 10/11 PCs, and macOS releases.
- Cleaner instant exit and fewer reconnect prompts after a remote session ends.
- Smoother low-bandwidth playback and more reliable session diagnostics.
- Signed iOS TestFlight release readiness alongside high-capacity backend scaling and live daily operations analytics.

## `v1.1.2` (2026-12-08)

- Signed and notarized macOS installer for frictionless one-click installation and smoother updates.
- Improved connection resilience and automatic failover recovery during network disruptions.
- Clearer post-login account status, expiration overview, billing history, and instant invite share bar in User Console.
- Cross-platform reliability, security, and performance polish across Desktop, Mobile, and Web.

## `v1.1.1` (2026-12-07)

- Unified experience across macOS, Windows, Linux, iOS, Android, and the Web User Console.
- Full five-language support (`English`, `日本語`, `简体中文`, `繁體中文`, `한국어`) with automatic system language matching and instant switching.
- Clearer account status, membership expiration dates, and billing order history in User Console.
- General security, stability, and connection reliability polish.

## `v1.1.0` (2026-11-28)

- Added one-click Google Sign-In across Desktop, Mobile, and Web.
- Introduced the unified Invite & Earn hub: stack +30 bonus days per invited friend up to 360 days before January 1, 2027.
- Refreshed app icons and light/dark visual polish across all screens.

## `v1.0.5` (2026-11-12)

- Faster automatic reconnection when switching between Wi-Fi, Ethernet, and mobile networks.
- Smoother in-app update prompts and release notifications.

## `v1.0.4` (2026-10-25)

- Ultra-smooth 4K high-refresh-rate display streaming for design and coding workflows.
- Sharper pointer accuracy on high-DPI displays and lower idle bandwidth usage.

## `v1.0.3` (2026-10-08)

- Compact one-click macOS permission setup wizard for screen recording, accessibility, and input control.
- Cleaner settings dialogs and faster device roster actions.

## `v1.0.2` (2026-09-21)

- Faster cold startup across desktop clients.
- Reduced memory footprint during long multi-hour remote sessions and crisper text clarity.

## `v1.0.1` (2026-09-03)

- General availability stability improvements across all five platforms.
- More reliable clipboard copy/paste and tighter remote audio synchronization.

## `v1.0.0` (2026-08-18)

- Official global 1.0 launch across macOS, Windows, Linux, iOS, and Android.
- Automatic 90-day free Performance trial for new accounts with flexible USD Pro and Team plans.

## `0.9.5` (2026-07-29)

- Release-candidate polish across desktop and mobile apps.
- Consistent cross-platform keyboard shortcuts and remembered window layouts.

## `0.9.4` (2026-07-08)

- Added Privacy Screen blackout mode to shield the remote monitor during sensitive work.
- Clearer session approval prompts and per-device unattended access toggles.

## `0.9.3` (2026-06-16)

- Streamlined new-device verification codes for zero-knowledge session trust.
- Added two-factor account protection and one-click sign-out across all devices.

## `0.9.2` (2026-05-24)

- Refined iOS and Android touch gestures, trackpad precision, and external keyboard support.
- Improved tablet landscape layout and split-screen ergonomics.

## `0.9.1` (2026-05-02)

- Added Network Health Center with live latency, jitter, and bandwidth testing plus one-click quality tuning.

## `0.9.0` (2026-04-10)

- Launched the Web User Console (`user.zippdesk.com`) for managing devices, active sessions, security settings, and billing.

## `0.8.2` (2026-03-19)

- Added instant multi-monitor switching, display zoom controls, and secondary screen picture-in-picture view.

## `0.8.1` (2026-02-26)

- Introduced dual-pane file transfer with drag-and-drop, progress tracking, and safe resume after interruptions.

## `0.8.0` (2026-01-30)

- Added built-in remote terminal, on-demand session recording, and customizable toolbar shortcuts.

## `0.7.2` (2026-01-08)

- Improved unattended background reachability and remote wake-up for sleeping workstations.

## `0.7.1` (2025-12-12)

- Smarter adaptive picture quality for travel, hotel Wi-Fi, and mobile hotspots.

## `0.7.0` (2025-11-10)

- Expanded global edge network coverage for snappier cross-region connections and lower latency.

## `0.6.0` (2025-09-26)

- First iOS and Android preview release with virtual trackpad and quick keyboard toolbar.

## `0.5.0` (2025-08-14)

- Added Linux desktop client and headless server access with virtual display support.

## `0.4.0` (2025-06-22)

- Introduced quick one-time Remote Assist access codes, shared clipboard, and stereo remote audio.

## `0.2.0` (2025-04-18)

- Added Windows desktop support, automatic multi-display detection, and native light/dark themes.

## `0.1.0` (2025-02-14) — First Release

- Initial preview release of Zipp Remote Desktop — fast, end-to-end encrypted remote access for macOS.
