# Los Santos: Chronicles — SA-MP 0.3.DL (Android)

Public release repository for **Los Santos: Chronicles**, a modified SA-MP 0.3.DL Android client.

> Only compiled APKs and documentation are distributed in the public repository. No game server files or full source code are included.

## Download

Get the latest release from the [Releases](https://github.com/LS-Chronicles/LS-Chronicles/releases/latest) page.

| File | Size | Purpose |
|---|---|---|
| `LS-Chronicles-<version>-full.apk` | ~750 MiB | First-time installation. Includes the game cache. |
| `LS-Chronicles-<version>-update.apk` | ~56 MiB | Automatic launcher update. Does not include `gta_cache.zip`. |

SHA-256 checksums are published in `SHA256SUMS.txt` in every release. Older releases (v0.8.2.1) used the single generic name `LS-Chronicles.apk`.

## Current version

- **Version:** 0.8.7 (`versionCode 110`)
- **Package:** `com.samp.mobile`
- **Supported ABIs:** `arm64-v8a`, `armeabi-v7a`
- **Minimum Android:** 8.0 (API 26)
- **Signing certificate SHA-256:** `60566ec9eba7a6b2388f64780614dfd3bef453f5ddf57241e4f7bc84132e9b74`

### v0.8.7 full APK

- Size: 786,696,344 bytes
- SHA-256: `f6c1db5f641c3a2a7090adb56be78ac66a1321747dbd7bb530c82f7b3254a048`

### v0.8.7 update APK

- Size: 58,758,942 bytes
- SHA-256: `7d6a654471c75874c66bf16711928c2b03951b9b25cc127f7b77149796b8019f`

### Game cache archive

- File: `gta_cache.zip` (asset of the `cache-v1` pre-release)
- Size: 727,937,284 bytes
- SHA-256: `05e71aaee8ac7058a741871d512f6237434a8e6e9f6b480a3339cb1bd532c40f`

## Installation

### New players

1. Download `LS-Chronicles-<version>-full.apk` from the latest release.
2. Allow installation from unknown sources if Android asks. Installing apps outside Google Play can trigger an "unknown source" or Play Protect notice; this is normal for sideloaded APKs.
3. Install and launch the game. The launcher checks for updates, prepares game data, and opens the nickname screen.

An internet connection is required on first launch to verify the latest version.

### Updating from v0.8.2.1 (versionCode 105) or older

Version 105 does not contain the mandatory updater. Install the latest APK **once manually**:

- The signing key is unchanged, so the APK installs over v0.8.2.1 and preserves existing data and cache.
- Devices on v0.8.3 (versionCode 106) or newer receive new releases automatically through the mandatory launcher update (v0.8.4, v0.8.5, v0.8.6, and v0.8.7 are delivered this way).

### Mandatory launcher updates

Starting with v0.8.3:

1. The launcher checks the update manifest before the game can start.
2. If an update is available, the download starts automatically with resume support.
3. Before installation, the launcher verifies file size, SHA-256, package name, `versionCode`, and the official signing certificate.
4. Android shows one system confirmation (Update / Install). Non-root apps cannot skip this confirmation.
5. When the update is installed, existing data is preserved. Reopen the app to continue.
6. If the update check fails (offline or server unavailable), the game cannot start until the check succeeds.

The lightweight update APK does not embed the game cache. If the cache is missing (for example, after installing the update APK on a clean device), the launcher downloads and verifies `gta_cache.zip` automatically. On mobile data, the large cache download requires confirmation first.

See [`UPDATE-SYSTEM.md`](UPDATE-SYSTEM.md) for architecture, limitations, and release instructions.
Crash reports go through the first-party relay at `https://ls-chronicles.xyz/api/crash-report`; the Discord webhook is stored only on the server.

## Features

- ARM32 (`armeabi-v7a`) and ARM64 (`arm64-v8a`) support
- ShadowHook integration
- PC-style circular radar in the bottom-left corner
- Clean top-right HUD (server clock, money, health, weapon icon)
- PC-style chat and dialog font sizes
- Persistent 0.3.DL custom model downloads with per-file failure reasons
- Custom skin/model texture color fixes
- Automatic collision generation for custom DFF objects
- Mandatory in-app updates with integrity and signature verification

## Permissions and privacy

The launcher requests only permissions needed for online play and self-updates: network access, network/wifi state, wake lock, vibration, foreground download service, and `REQUEST_INSTALL_PACKAGES` (required by Android to open the update installer).

- No ads or advertising SDKs
- No third-party analytics or crash-reporting SDKs; crash diagnostics are collected by the app itself and uploaded only after a crash
- No microphone, contacts, SMS, location, or broad storage permissions
- HTTPS-only network traffic; cleartext HTTP is disabled

Read the [Privacy Policy](docs/privacy-policy.md) and [EULA](docs/eula.md).

## Project status

Active development. New fixes and improvements are published as mandatory launcher updates.

## License and trademarks

This project is provided for educational and research purposes only. Grand Theft Auto, Grand Theft Auto: San Andreas and SA-MP are trademarks of their respective owners. This project is not affiliated with or endorsed by Rockstar Games, Take-Two Interactive or the original SA-MP development team. Third-party open-source components remain under their respective licenses.
