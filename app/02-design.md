# Halite app: design

Status: started 2026-11-29, written as the app is built. UI stack: Slint (decision D28). Plan: [04-roadmap-and-stories.md](04-roadmap-and-stories.md).

## Repository layout
| Crate / folder | Purpose |
|---|---|
| `crates/halite-app-core` | shared logic: `otpauth://` import, accounts, codes (phase 0) |
| `crates/halite-app` | the app (Slint interface); app ID `dev.ensui.halite` (M1-S1) |
| `crates/halite-app-platform` | all JNI (clipboard, Keystore, BiometricPrompt, `FLAG_SECURE`), the only crate allowed `unsafe` (M1-S2, planned) |
| `android/` | the Android packaging (Gradle project) |
| `prototypes/` | the phase 0 prototypes and their measurements |

## App skeleton (M1-S1)
Built on halite-app commit 30062a0 (local; the repository isn't on GitHub yet).
- **Runners:** desktop with winit and the femtovg renderer; Android through android-activity with Skia. Slint's `accessibility` feature is on for both.
- **Screen readers:** text inside buttons and code rows has the accessible role "none", so a screen reader reads the parent's label once. On the test device the empty screen exposes 12 accessibility nodes, each button once.
- **Slint pin:** `[patch.crates-io]` to `fidderr/slint@4cffa749` (the upstream accessibility series: the Android adapter and the focus indicator, Slint 1.20.0-dev), until a Slint release ships it (D28).
- **Clipboard:** the sensitive-clipboard JNI code stays in the app crate until M1-S2 moves it to `halite-app-platform`.

## Android packaging
- A Gradle project (Android Gradle Plugin 9.5.2, Gradle 9.9.2, Java only); `NativeActivity` loads `libhalite_app.so`; minimum API 28 (D32), target 36, arm64.
- **No Android backup:** `allowBackup="false"`, and data-extraction rules exclude every domain from both cloud backup and device-to-device transfer, so the vault never leaves the device that way; the encrypted export (M1-S7) is the only backup.
- `android/build.sh`: cargo-ndk builds the library, then Gradle builds the APK; release APKs are signed with a test key for now. `ANDROID_JAR=android-36` is needed because Slint's build script can't parse newer platform names (e.g. `android-37.0`).
- The APK is 16 MB because the Android Gradle Plugin stores the native library uncompressed (Google's default, which gives a smaller installed size).
- Possible simplification for M1-S2: Slint's Android backend compiles its own Java helper in its build script and loads it at runtime without Gradle; the BiometricPrompt callback class could ship the same way, and Gradle could go.

## Licences (cargo-deny)
Slint's 12 crates are allowed only under `LicenseRef-Slint-Royalty-free-2.0`, never under GPL-3.0 (the royalty-free licence requires showing Slint's `AboutSlint` badge). BSL-1.0 is allowed (`clipboard-win` and `error-code`, through `arboard` on desktop); `fidderr/slint` is an allowed git source.

## Measured on the test device (M1-S1)
First frame about 173 ms; content on screen 368 ms (the prototype: 194 / 348 ms). Tests pass; clippy is clean on desktop and Android; cargo-deny is clean.
