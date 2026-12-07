# CMSSO Mobile App (`com.chuongminh.sso`)

The official **CMSSO Mobile App** is built with **Flutter** and ships signed Android App Bundles (`.aab`) engineered for modern Android security and performance standards.

---

## Release Highlights (`v1.5.0+16`)

- **Instant PC QR Sign-In:** Live camera scanning (Google Play Services unbundled ML Kit), photo-gallery QR scanning, and manual 32-character hex session entry with strict trusted-host verification (`oauth2.chuongminh.com`, `sso.chgm.in`, `api.l.lc`).
- **Hardware-Backed Biometric Login:** Generates device-bound `ECDSA secp256r1` keys directly inside **Android Keystore** (`BIOMETRIC_STRONG`, invalidated automatically on new biometric enrollment). Private keys never leave the secure hardware enclave.
- **Encrypted Session Vault:** Stores active JWT sessions encrypted with **AES-256-GCM** using an Android Keystore master key (`android:allowBackup="false"`, `android:usesCleartextTraffic="false"`).
- **Real-Time Security Activity:** Paginated login audit log with device/IP/location search, authentication method badges (`2FA TOTP`, `PC QR`, `Passkey`, `Biometric`, `SSO`, `Password`), and single-entry or full history cleanup.
- **Connected Apps Hub:** View authorized apps, inspect details, unlink connected services reliably, and manage existing app credentials with confirmation safeguards.
- **Security Alerts Center:** Filter between **All** and **Unread** notifications, mark all read, delete individual items, and configure Email / Push / Critical Security alert preferences.
- **6-Language Localization with Native RTL:** Full 100% key parity across `vi`, `en`, `zh`, `ja`, `ko`, and `ar` (RTL layout, native month names, language switcher directly on Onboarding & Auth screens).

---

## Android Build & Compliance Specifications

| Specification | Configuration |
| :--- | :--- |
| **Application ID** | `com.chuongminh.sso` |
| **Target / Compile SDK** | Android API 36 (minSdk 23) |
| **ABIs** | `arm64-v8a`, `x86_64` (64-bit Google Play standard) |
| **16 KB Memory Page Size** | **Verified 100%** (`PT_LOAD` aligned to 16 KB / 64 KB on all 64-bit `.so` binaries) |
| **Code Hardening** | R8 full minification & resource shrinking + Dart `--obfuscate --split-debug-info` |
| **Backup & Transport Policy** | `allowBackup="false"`, `usesCleartextTraffic="false"` |
