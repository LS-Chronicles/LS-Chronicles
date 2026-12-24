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

- **Version:** 0.8.3 (`versionCode 106`)
- **Package:** `com.samp.mobile`
- **Supported ABIs:** `arm64-v8a`, `armeabi-v7a`
- **Minimum Android:** 8.0 (API 26)
- **Signing certificate SHA-256:** `60566ec9eba7a6b2388f64780614dfd3bef453f5ddf57241e4f7bc84132e9b74`

### v0.8.3 full APK

- Size: 786,647,192 bytes
- SHA-256: `c938abe875fb27fa02f201ae23a9eeb608b61ef15eeeb82e14c30166950dd120`

### v0.8.3 update APK

- Size: 58,709,790 bytes
- SHA-256: `aa9a8c30330df82ffe39814c0d11997049793a964c07f2c80eae205453ee81ea`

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

### Updating from v0.8.2.1 (versionCode 105)

Version 105 does not contain the mandatory updater. Install v0.8.3 **once manually**:

- The signing key is unchanged, so the APK installs over v0.8.2.1 and preserves existing data and cache.
- After v0.8.3 is installed, all future updates are automatic and mandatory.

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
- No analytics or crash reporting SDKs
- No microphone, contacts, SMS, location, or broad storage permissions
- HTTPS-only network traffic; cleartext HTTP is disabled

Read the [Privacy Policy](docs/privacy-policy.md) and [EULA](docs/eula.md).

## Project status

Active development. New fixes and improvements are published as mandatory launcher updates.

## License and trademarks

This project is provided for educational and research purposes only. Grand Theft Auto, Grand Theft Auto: San Andreas and SA-MP are trademarks of their respective owners. This project is not affiliated with or endorsed by Rockstar Games, Take-Two Interactive or the original SA-MP development team. Third-party open-source components remain under their respective licenses.
