# Privacy Policy — Los Santos: Chronicles

Last updated: December 24, 2026

Los Santos: Chronicles is a multiplayer game client based on SA-MP for Android. This policy explains what data the application processes.

## Data processed

- **Game connection data:** server IP address, port, nickname, and game data are sent to the game server selected by the player to enable gameplay.
- **Local device data:** launcher settings, nickname, favorite server list, game cache, and custom models are stored in the application's storage on the device.
- **Update checks:** the application contacts GitHub Releases to fetch information about the latest version. These requests include the device's IP address and user agent as part of a normal HTTPS request.
- **Crash reports (automatic, only after a crash):** if the app crashes, a diagnostic report is saved locally and uploaded on the next launch to the Los Santos: Chronicles crash relay (`https://ls-chronicles.xyz/api/crash-report`) and forwarded to the project's private Discord channel. Reports contain app version, device model/manufacturer, Android version, ABI, RAM/storage figures, crash message, native registers/stack candidates or Java stack trace, and the last app stage. They do not contain nicknames, passwords, contacts, or account data. If the app never crashes, no crash report is sent. Third-party crash reporting SDKs (such as Firebase Crashlytics) and analytics SDKs are not included.

## What the application does not do

- No ads, advertising SDKs, or sale of user data.
- No access to contacts, SMS, call logs, or the microphone.
- No location collection.

## Third parties

- **GitHub** (GitHub, Inc.) hosts the update manifest and update files. These requests are subject to GitHub's privacy policy.
- **Discord Inc.** receives crash reports forwarded by our relay so the development team can diagnose crashes. Discord's privacy policy applies to that processing.
- **Game servers** operated by third parties selected by the player process game data according to their own policies.

## Security

All update downloads must use HTTPS and are verified with SHA-256 and the official signing certificate before installation.

## Contact

Questions about this policy can be sent through the official website at https://ls-chronicles.xyz.
