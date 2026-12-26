# DroidBridge Releases

Official Android and macOS installers for **DroidBridge** — a native, local-network Android-to-macOS file-sharing, remote folder browsing, and Text Bridge ecosystem with zero mandatory cloud services or subscription costs.

> [!IMPORTANT]
> **Early-Access Testing Status:** Current releases in this repository are **public early-access testing builds**. Review the known limitations below before testing.

---

## Core Functionality

- **Secure Local-Network Pairing:** Automatic DNS-SD discovery (`_droidbridge._tcp`) and QR-code pairing with pinned TLS/SPKI verification.
- **Bidirectional File Transfers:** Wi-Fi file sharing with SHA-256 integrity verification, duplicate conflict handling, and Android Share Menu integration.
- **Remote Folder Browsing:** Browse authorized Mac folders from Android (`Browse Mac`) and authorized Android folders from macOS (`Phone Storage Access`).
- **Text Bridge:** Instant, memory-only per-device text messaging over local Wi-Fi with native notifications.
- **Background Availability:** Optional Android foreground service (`connectedDevice`) for receiving offers and text while backgrounded.

---

## Supported Platforms

| Platform | Minimum OS | Status |
| --- | --- | --- |
| **Android** | Android 8.0 (API 26) | Early Access (`v0.5.8`, Build `38`) |
| **macOS** | Apple Silicon (`arm64`) | See releases as published |

---

## Download & Checksum Verification

Download installers directly from the [GitHub Releases](https://github.com/Sujeet880/DroidBridge-Releases/releases) page.

Before installing on Android, verify the downloaded APK against its published `.sha256` file:

```bash
shasum -a 256 -c DroidBridge.apk.sha256
```

---

## Android Installation Instructions

1. Download `DroidBridge.apk` from the latest Android release.
2. Open the APK on your Android device and allow **Install unknown apps** if prompted (or install via `adb install DroidBridge.apk`).
3. **Upgrading from Debug-Signed Previews:** If you previously installed a debug-signed preview (`CN=Android Debug`), uninstall it first before installing a release-signed APK (Android requires matching signing certificates for in-place updates; uninstalling clears local pairings, grants, and history).

---

## Known Testing Limitations

- **Remote Filesystem Mutations Disabled:** Remote `upload`, `mkdir`, `rename`, and `delete` operations remain production-gated (`REMOTE_MUTATIONS_ENABLED = false`) until cross-platform R4 security acceptance completes.
- **Pending Long-Duration QA:** 5/15/30-minute background soak tests, 20/20/20 Text Bridge delivery latency benchmarks, `>= 10` background file offers, and 60-minute idle battery measurements remain pending final cross-platform acceptance.
