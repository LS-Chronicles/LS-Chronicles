# Mandatory Update System — Los Santos: Chronicles

This document explains how the updater works, how to publish a new release, and which Android limitations cannot be bypassed from app code.

## Flow overview

1. `SplashActivity` always checks the update manifest first:
   `https://github.com/LS-Chronicles/LS-Chronicles/releases/latest/download/update.json`
2. If the app's `versionCode` is lower than the manifest, the player must go through `UpdateActivity`. There is no skip button. If the check fails or the device is offline, the game cannot start.
3. The update APK is downloaded automatically by `DownloadService` (foreground service) using HTTP Range + ETag resume.
4. Before installation, the file is verified for size, SHA-256, package name, `versionCode`, and the official signing certificate fingerprint.
5. Installation uses `PackageInstaller` (`MODE_FULL_INSTALL`). Android shows **one system confirmation** (Update / Install). A non-root app cannot remove this confirmation without Google Play, Device Owner, or root.
6. After the update is installed, existing data (nickname, `settings.ini`, game cache, custom models) is preserved. Reopen the app; the Splash gate accepts the new version.

## Two APK variants

| Variant | Contents | Usage |
|---|---|---|
| `full` | App + `assets/gta_cache.zip` | First download from the website/GitHub (`LS-Chronicles-<version>-full.apk`) |
| `lite` | App without cache | Automatic launcher update (`LS-Chronicles-<version>-update.apk`) |

Both use the same `applicationId`, `versionCode`, and signing key. `update.json` always points to the `lite` APK.
If the `lite` APK is installed on a clean device, Splash downloads `gta_cache.zip` from the `cache-v1` release, verifies its SHA-256, and extracts it. On mobile data, the 728 MB cache download waits for player confirmation; on Wi-Fi it starts automatically.

## Signing

- The official signing key is stored in `../keys/new.jks` (outside the repository). Credentials are read from `keystore.properties`, which is gitignored; never commit that file.
- The pinned signing certificate fingerprint (SHA-256) is:
  `60566ec9eba7a6b2388f64780614dfd3bef453f5ddf57241e4f7bc84132e9b74`
- **Never lose or change this key.** Future updates can only install over an existing app if the package name and certificate match. Back up the keystore in two secure locations.
- The `debug` build uses a separate debug key and must never be published.

## Releasing a new version

One-time prerequisite: install GitHub CLI (`gh`) and run `gh auth login`.

1. Increase `versionCode` (must increase) and update `versionName` in `app/build.gradle`.
2. Run:

```powershell
powershell -ExecutionPolicy Bypass -File scripts\build-release.ps1 -Changelog "Changes in this version."
```

The script builds `fullRelease` + `liteRelease`, signs them, computes SHA-256, and creates `dist/update.json`,
`dist/SHA256SUMS.txt`, `dist/LS-Chronicles-<version>-full.apk`, and `dist/LS-Chronicles-<version>-update.apk`.
It also verifies both APKs with `apksigner` and `aapt2` against the pinned certificate and version metadata.

3. To publish to GitHub Releases:

```powershell
powershell -ExecutionPolicy Bypass -File scripts\build-release.ps1 -SkipBuild -Publish -Changelog "Changes in this version."
```

If the contents of `gta_cache.zip` change, publish with a new cache tag, for example `-CacheReleaseTag cache-v2`. Do not overwrite assets in the old cache tag because existing manifests still reference it.

Publish order used by the script:

1. Create the **pre-release** `cache-v1` containing `gta_cache.zip` (only once; pre-releases do not move `/releases/latest`).
2. Create the version release as a **draft**, then upload the update APK, full APK, `update.json`, and `SHA256SUMS.txt`.
3. Publish the draft only after every asset has been uploaded.

This ensures `update.json` never points to a file that is not available yet. If something goes wrong after a release is published, do not lower `versionCode`; fix it and publish the next version (`versionCode + 1`). The app intentionally stores the highest manifest version it has ever seen to prevent rollback attacks.

## Migration from version 0.8.2.1 (versionCode 105)

Version 105 does not have the update gate. Therefore:

1. Install version 106 (`full` or `update`) **once manually** over the old version (same key, data preserved).
2. Once version 106 is installed, every following release is detected and installed automatically through the mandatory launcher update.

## Android security limitations

- The "Install unknown apps" prompt can only be eliminated by distributing through an official store such as Google Play. This is a modified SA-MP/GTA client, so passing Play Store policy is not realistic.
- Play Protect or OEM scanners may still warn about sideloaded APKs. Do not use accessibility/auto-click tricks or ask users to disable Play Protect.
- Mitigations already implemented: minimized permissions, blocked cleartext HTTP, removed upstream Firebase/tracker dependencies, pinned and verified signing certificate, and mandatory SHA-256 + certificate verification for updates.
