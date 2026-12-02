# Halite Vault

**Renamed from Halite Authenticator on 2026-12-01** (D62, DS13). The code is renamed too, in a local commit ("Rename to Halite Vault"): the package and application ID are `dev.ensui.halite.vault`, the local repository is `~/halite/halite-vault`, and the Keystore alias is `halite-vault-key`. The iOS bundle ID will be `dev.ensui.halite.vault`. The app's text follows the glossary (DS11), for example "Halite Vault is locked", "Set up Halite Vault" and "Unlock Halite Vault". The internal type names `VaultStore` and `Vault` in the core aren't shown to anyone.

A standalone authenticator for Android (iOS later): no server, no network, its own encrypted vault (D51, D52). It's the first native mobile app, N1, matching the Slint app's M1 ([../../app/](../../app/)), on the shared Rust core ([../01-core-plan.md](../01-core-plan.md)).

**Status (2026-12-01): first device test passed.** The code is in a local repository, `~/halite/halite-vault`. The GitHub repository `ensui-dev/halite-vault` (D62) is created after halite-app PRs #16, #13 and #15 merge (D53), so there's no pull request yet. 4 unit tests.

**First device test (2026-12-01)**, on the HiBy M500 (Android 14, with a PIN lock). Results as reported by the app's developer:
- **Passed:**
  - setup behind the system prompt;
  - adding an account by link, its code matching an independent RFC 6238 calculation;
  - the required first backup through the system file picker (104 bytes);
  - lock and unlock;
  - the 1-minute auto-lock (65 seconds in the background, then the prompt on return);
  - the QR scanner, reading a code shown on another screen through CameraX with the frames decoded in Rust; that account's code was checked too, and the stale-backup banner appeared;
  - editing;
  - restoring from the backup: a wrong passphrase gave "Wrong passphrase, or the backup file is damaged.", then the right one restored behind a new prompt.
- **One fix from the test:** a new restore attempt now clears the previous error (local commit "a new restore attempt clears the previous error").
- **Testing note:** during long scripted runs, the phone's charging screen took over input. `svc power stayon usb` was set over adb for the test, with the owner's OK, and reverted afterwards.
- **Not yet tested:**
  - a TalkBack pass;
  - sharing a backup through the share sheet;
  - starting over;
  - a new biometric enrolment invalidating the key (the "key lost" screen). The M500 has no fingerprint sensor ([../../app/03-security-model.md](../../app/03-security-model.md)), so this needs another phone. Removing the screen lock should also lead there: Android documents that keys requiring user authentication are irreversibly invalidated when the secure lock screen is disabled (`KeyGenParameterSpec.Builder.setUserAuthenticationRequired`). The app then gets `KeyPermanentlyInvalidatedException` or finds no key, and both show the "can't be opened" screen. *Documented by Android, not yet tested on the device:* testing it would also invalidate other apps' protected keys on that phone, so it's the owner's call.

## Build
- A native Jetpack Compose app, package `dev.ensui.halite.vault`, minSdk 30 (D32), targetSdk 36.
- It depends on `halite-core-android` 0.1.0-dev, built locally into `~/.m2` until the core's first release tag (then from GitHub Packages, D58).
- The suite's Compose theme, `HaliteTheme(HaliteApp.VAULT)` from `halite-ui-android` ([../01-core-plan.md](../01-core-plan.md)), generated from the approved design tokens (DS21, [../../suite/design-system.md](../../suite/design-system.md)). *Built locally and not yet committed:* it's committed after its on-device UI test.

## Accessibility (built locally, not yet committed)
The accessibility rules (DS20), as reported by the app's developer. This work is committed after its on-device UI test runs, so none of it is tested yet:
- each code row reads as one sentence, with the digits spelled out and "changes in N seconds";
- "Copy code" and "Show code" as custom accessibility actions;
- "Copied" is announced, with a confirm haptic;
- screen titles are headings; status text is a polite live region; the countdown bar stays silent;
- after an auto-lock the app says "Locked after 1 minute away.";
- Compose UI tests with Android's accessibility checks, run on the device against the real core.

## Design
- **`KeyGuard`:** the vault key is in the Android Keystore under the alias `halite-vault-key`.
  - It's AES-256-GCM and needs authentication on every use, by strong biometrics or the device PIN (D29).
  - New biometrics invalidate it (D30). It lives in StrongBox when the device has it, else in the TEE.
  - The wrapped data key is stored as a 12-byte nonce, then the ciphertext and tag.
- **`Prompter`:** androidx.biometric's `BiometricPrompt` with a `CryptoObject` around the `Cipher`.
- **`AppModel`:** no interface code, unit-tested with fakes.
  - **Phases:** setup, locked, key lost and unlocked, plus restore and start over.
  - **Adding accounts:** from a pasted link, passed as bytes and wiped afterwards, or from camera frames, decoded in Rust so the link never reaches Kotlin. Editing and deleting.
  - **Backups:** the required first backup (D30) and the stale-backup banner.
  - **Auto-lock** 60 seconds after the whole app goes to the background (`ProcessLifecycleOwner`, D31).
  - **The data key:** the unwrapped data key is copied out of an array the app allocates, and both are wiped.
- **Screens:**
  - setup;
  - locked (asks at once);
  - key lost (restore or start over);
  - restore;
  - codes: search, copying marked sensitive, a 30-second countdown, and an edit mode;
  - add: paste, or scan with CameraX at about 1280×720;
  - edit and delete;
  - backup: through the system file picker (D33), or shared through a `FileProvider` (not exported; temporary grants only);
  - settings.
  - Predictive back is on.

## Security choices
- **Screenshots and the Recents preview are blocked** (`FLAG_SECURE`).
- **No `INTERNET` permission:** Halite Vault never goes online.
- **Nothing leaves through Android's backups or device transfer** (`allowBackup="false"` and `data_extraction_rules`). The encrypted export is the only backup.
- **Permissions:** `USE_BIOMETRIC` is declared (the Slint app's first device test found it missing, halite-app PR #16). `CAMERA` is asked for only when the scanner opens, and the camera is optional.
- **The core's limits apply:** see [../01-core-plan.md](../01-core-plan.md), "The data key outside Rust".
