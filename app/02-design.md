# Halite app: design

> **Frozen reference (D55, 2026-12-01).** The owner replaced this single Slint app with a suite of native mobile apps on a shared Rust core (D49–D54): see [../mobile/](../mobile/). After halite-app PRs #16, #13 and #15 merge, this app is frozen as a reference until the native apps reach parity, then removed. What follows documents the Slint app as built.

Status: started 2026-11-29, written as the app is built. UI stack: Slint (decision D28). Plan: [04-roadmap-and-stories.md](04-roadmap-and-stories.md).

## Repository layout
Repository `ensui-dev/halite-app` (private, on GitHub since 2026-11-29); the M1 stories are pull requests.

| Crate / folder | Purpose |
|---|---|
| `crates/halite-app-core` | shared logic: `otpauth://` import, accounts, codes (phase 0) |
| `crates/halite-app` | the app (Slint interface); app ID `dev.ensui.halite` (M1-S1) |
| `crates/halite-app-platform` | all JNI (clipboard, Keystore, BiometricPrompt, `FLAG_SECURE`), the only crate allowed `unsafe` (M1-S2) |
| `android/` | the Android packaging (Gradle project) |
| `prototypes/` | the phase 0 prototypes and their measurements |

## App skeleton (M1-S1)
Built in halite-app PR #1.
- **Runners:** desktop with winit and the femtovg renderer; Android through android-activity with Skia. Slint's `accessibility` feature is on for both.
- **Screen readers:** text inside buttons and code rows has the accessible role "none", so a screen reader reads the parent's label once. On the test device the empty screen exposes 12 accessibility nodes, each button once.
- **Slint pin:** `[patch.crates-io]` to `fidderr/slint@4cffa749` (the upstream accessibility series: the Android adapter and the focus indicator, Slint 1.20.0-dev), until a Slint release ships it (D28).
- **Clipboard:** the sensitive-clipboard JNI code stays in the app crate until M1-S2 moves it to `halite-app-platform`.

## Android packaging
- A Gradle project (Android Gradle Plugin 9.5.2, Gradle 9.9.2, Java only); `NativeActivity` loads `libhalite_app.so`; minimum API 30 (Android 11; D32, amended from 28; `build.sh` builds with `--platform 30`), target 36, arm64.
- **No Android backup:** `allowBackup="false"`, and data-extraction rules exclude every domain from both cloud backup and device-to-device transfer, so the vault never leaves the device that way; the encrypted export (M1-S7) is the only backup.
- `android/build.sh`: cargo-ndk builds the library, then Gradle builds the APK; release signing: see below. `ANDROID_JAR=android-36` is needed because Slint's build script can't parse newer platform names (e.g. `android-37.0`).
- **Release signing** (M1-S8, halite-app PR #9): `android/build.sh release` signs with the owner's key when `HALITE_RELEASE_KEYSTORE`, `HALITE_RELEASE_KEY_ALIAS` and `HALITE_RELEASE_KS_PASS` are set (a PKCS12 keystore, so one password covers the store and the key). `apksigner` reads the password from the environment, so it never appears on a command line or in output; the APK is named `halite-<version>.apk`. Without them the throwaway test keystore is used (`halite-TEST-signed.apk`); with no keystore at all, as in CI, the APK stays unsigned. Every signed APK must pass `apksigner verify --min-sdk-version 30`, or the build fails. Tried with a throwaway key: v3 signature, verified, no password in the log. **The owner hasn't made the real release key yet.**
- The APK is 16 MB because the Android Gradle Plugin stores the native library uncompressed (Google's default, which gives a smaller installed size).
- Possible simplification for M1-S2: Slint's Android backend compiles its own Java helper in its build script and loads it at runtime without Gradle; the BiometricPrompt callback class could ship the same way, and Gradle could go.

## Platform layer (M1-S2)
Built in halite-app PR #2. `halite-app-platform`:
- **Keystore key:** `create_key`, `key_exists`, `delete_key`: a hardware-backed AES-256-GCM key in the Android Keystore that needs the user's authentication **on every use**; accepted authentication is strong biometrics **or** the device PIN/pattern (D29). As built in S2 it fell back to strong biometrics only on Android 9–10, which can't bind a key to the device credential per use; since the minimum became Android 11 (D32, amended), those branches are gone (S4, halite-app PR #4: always `setUserAuthenticationParameters(0, BIOMETRIC_STRONG | DEVICE_CREDENTIAL)` and `setAllowedAuthenticators(…)`, no negative-button path). Invalidated when new biometrics are enrolled (D30). StrongBox when the device has it, otherwise the TEE.
- **`seal` / `open`:** encrypt or decrypt the vault's 32-byte data key behind `BiometricPrompt` with a `CryptoObject`; the result comes back on the UI thread through a callback; errors `Cancelled`, `KeyInvalidated`, `NoKey`, `NotSecure`, `Failed`.
- **`availability()`:** ready, no screen lock, or unavailable.
- **`copy_sensitive`** (marks the clipboard entry sensitive, `EXTRA_IS_SENSITIVE`) and **`set_secure`** (`FLAG_SECURE`: no screenshots, no preview in Recents).
- **The Android side:** JNI to a small Java class, `Bridge.java` (about 200 lines; it never sees the vault), loaded through the app's class loader; prompt results come back through a native method registered with `RegisterNatives`, matched to callbacks by request ID. `unsafe` is used only for the VM and activity pointers.
- **Desktop stand-in** for development and tests; it protects nothing.
- **In the app:** copying goes through the platform; screenshots are blocked from the start. (A temporary Settings → "Developer check" that sealed and opened a test secret was removed in S4.)
- **On the test device:** the window is secure (a screen capture returns 0 bytes, so UI state is read through the accessibility tree); the check says "Set a screen lock…" because the device only has a swipe lock, so the full seal/open flow waits for the owner to set a PIN. The M500 has a TEE keystore (KeyMint 2.0), no StrongBox and no biometric sensor, so only the PIN path can be tested on it.

## Vault (M1-S3)
Built in halite-app PR #3. `halite-app-core::vault`:
- **Data key:** 32 random bytes in zeroizing memory, redacted in debug output, never stored in the clear (the platform seals it).
- **File format:** magic `HALV`, version 1, a fresh random 96-bit nonce on every save, ChaCha20-Poly1305 with the 8-byte header as associated data.
- **Contents:** length-prefixed issuer, account and secret; at most 10,000 accounts, 1 KB per name, 256 bytes per secret; trailing bytes and duplicates refused.
- **Saving:** atomic replace (temporary file, fsync, rename, directory fsync). On disk: `vault.hal` (the encrypted accounts) and `vault.key` (the sealed data key) in a 0700 directory.
- **Memory:** account secrets are held in zeroizing memory.
- **Tests:** 10, including that every single-byte change is detected and that truncation at every offset is refused. **Fuzzing:** targets `vault_contents`, `vault_file` and `otpauth`; 60 s each locally, 1.9 / 2.9 / 9.1 million runs, no crashes.

## Unlock and lock (M1-S4)
Built in halite-app PR #4. **Passed on the device on 2026-12-01** once two bugs were fixed (a missing `USE_BIOMETRIC` permission and auto-lock never firing). See [04-roadmap-and-stories.md](04-roadmap-and-stories.md), "First device test".
- **`session.rs`** (independent of the interface, tested on the desktop), with three phases, `Setup`, `Locked` and `Unlocked`:
  - **Setup:** checks there's a screen lock, creates the Keystore key and the data key, seals the data key behind the system prompt, saves the sealed key and an empty vault, and unlocks.
  - **Unlock:** opens the sealed key behind the prompt, then decrypts the vault.
  - **Changes** are re-encrypted and saved at once, without a prompt; the data key is in memory only while unlocked.
  - **`lock()`** drops the key and the accounts (zeroized); **`start_over()`** deletes the files and the Keystore key; **`key_lost()`** is true when the key was invalidated or is missing.
- **Screens:** Setup, Locked, and "Key lost" (offering "Restore a backup", which comes in S7, and "Start over" behind a confirmation); a Lock button.
- **Prompts** open by themselves on a cold start and when returning to a locked app. Their answers come back through a mailbox and a `prompt-done` Slint callback, so interface state never crosses threads.
- **Auto-lock** 60 seconds after leaving the app (D31), from Android's pause and resume events (`slint::android::init_with_event_listener`); it locks even while the app stays in the background, so the codes leave memory. **Fixed after the device test** (halite-app PR #16): Android reports a resume at launch without a pause, which used to cancel the next absence, so auto-lock never fired. Now a pause starts a fresh absence and a resume counts only after a pause (`Lifecycle::due`).
- **Where the vault lives:** `internal_data_path()/vault` on Android; on the desktop `$HALITE_APP_DATA`, else `$XDG_DATA_HOME/halite-app-desktop`, else `~/.local/share/halite-app-desktop` (renamed from `~/.local/share/halite-app-dev` in M2-S3; an older development folder isn't moved), where the stand-in keeps its unprotected key in a development file and prints a warning.
- 12 tests pass; clippy clean on desktop and Android; cargo-deny clean.

## Accounts (M1-S5)
Built in halite-app PR #5. Adding by link and editing **passed on the device on 2026-12-01**; copying and search weren't reported.
- **Core:** `Accounts::edit` (names trimmed; the account name is required; length limits; an identical duplicate is refused; the secret never changes; errors `Gone`, `EmptyName`, `TooLong`, `Duplicate`) and `Accounts::matching` (case-insensitive search over issuer and account name).
- **Session:** editing, removing and adding from a link all go through one all-or-nothing `change()`: the change is made on a copy, which replaces the accounts only after the vault has been saved.
- **Platform:** `paste_text` (the Android side turns the primary clipboard item into text; `arboard` on the desktop), for an in-app Paste button, since Slint has no long-press paste menu.
- **Interface:** a search box ("No accounts match …" when a search finds nothing; the empty state only when there are no accounts at all); an Edit/Done toggle in the top bar, after which tapping an account opens its editor (screen readers say "Edit …"); the editor with service and account fields, Save, and Delete behind a confirmation; a Paste button on the Add page. Demo accounts can't be edited. Locking clears the search, the link field and the editor, so no account names stay on screen behind the lock.
- 14 tests pass; clippy clean on desktop and Android; cargo-deny clean. Interface tests with Slint's testing backend are deferred to S8 (prompt answers go through the event loop).

## Encrypted backup (M1-S7)
**Format** (halite-app PR #6, `halite-app-core::backup`):
- Header (36 bytes, all of it authenticated as associated data): magic `HALB`, version 1, 3 reserved bytes, the Argon2id parameters (memory in KiB, passes, lanes) and a random 16-byte salt. Then a random 96-bit nonce and the ChaCha20-Poly1305 ciphertext of the vault's own contents format (shared with the vault).
- Key: Argon2id from the passphrase, with 64 MiB, 3 passes, 1 lane (about a second on an entry-level phone).
- Restore refuses files asking for more than 256 MiB, 10 passes or 4 lanes, so a crafted file can't exhaust the phone. `parse_header` checks magic, version, reserved bytes, these limits and the nonce/body split before any key derivation, and is fuzzed (`backup_file`).
- Passphrases need at least 12 characters (counted as characters, not bytes).

**Saving, restoring and sharing** (D33; halite-app PR #6, which also holds the format; 18 tests; saving through the file picker **passed on the device on 2026-12-01**, while restore and Share aren't tested on it yet):
- **Android:** `HaliteActivity` (extends `NativeActivity`, launched by the manifest) hands activity results to the Java bridge. Saving uses `ACTION_CREATE_DOCUMENT` and writes through the content resolver; opening uses `ACTION_OPEN_DOCUMENT` and reads at most 16 MiB; sharing uses `ACTION_SEND` with a chooser, after deleting earlier shared files. `ShareProvider` is read-only, not exported, grants access per shared file only, and serves only plain file names from the cache's `share/` folder (no slashes, nothing starting with a dot). No storage permissions; no AndroidX.
- **Platform:** `save_document` and `open_document` (results matched by request ID) and `share_file`; the desktop stand-in uses a `backups/` folder next to its development key.
- **Session:** `begin_restore` creates a new vault starting with the restored accounts, behind the setup prompt, and counts as backed up. `backup_need` (none, first, or stale) comes from two markers in the vault folder, `.backup-pending` and `.backup-made`: every change sets "pending"; a saved backup clears it. Starting over removes the markers.
- **Screens:** the backup page (passphrase twice, then "Save to a file" or "Share…"; Argon2 runs on a background thread) appears **with no way out right after the first account is added**: that's how "setup requires the backup" (D30) is implemented, since a backup of an empty vault would be pointless. A banner on the codes screen when the backup is stale ("Some accounts aren't in your backup yet"), and "Back up now" in Settings. *Correction:* as merged in PR #6 the banner never appeared, because nothing set it; fixed in S8 (below). The restore page (choose the file, its header checked at once, then the passphrase; decryption off the UI thread) is reachable from setup and from the "key lost" screen, where it replaces the lost vault. Passphrases and the chosen file are cleared on lock. Files are named `halite-backup-YYYY-MM-DD.halb`.
- **Limit:** Share can't confirm the file actually reached a destination, so a backup counts as made once the share sheet opens.

## Continuous integration
GitHub Actions workflow (`.github/workflows/ci.yml`, halite-app PR #7; green since 2026-11-30), four jobs on every pull request:
- format, clippy and tests on the desktop;
- Android: clippy and the APK build (NDK r30 installed with `sdkmanager` on the runner);
- cargo-deny: licences, advisories, sources;
- the fuzz targets for the parsers (vault, backup, `otpauth`).

The private `halite-common` dependency is fetched with the `HALITE_COMMON_TOKEN` repository secret, a fine-grained read-only token for that repository only. Pull requests #1–#6 predate the workflow, so CI runs from #7 on.

## Hardening (M1-S8, halite-app PR #9; TalkBack pass still to come)
- The "200 demo accounts" switch in Settings exists only in debug and measurement builds (`DEV_TOOLS` = debug assertions or `START_WITH_DEMO`); release builds never show it.
- **Interface tests** on Slint's headless testing backend (`crates/halite-app/src/ui_tests.rs`, 5 tests). They drive the real window as a screen reader would: find a control by its accessible label, press it, fill in fields. Covered: first start with the required first backup (no Cancel; mismatched passphrases refused); lock and unlock (nothing about the accounts visible behind the lock; the vault reopened from disk after a restart); a lost key restored from the backup (wrong passphrase first, then the right one); search, editing and the stale-backup banner; and every button on the setup, codes and settings screens having a label. Supporting changes: Slint debug information in debug builds only (the testing interface needs it); the testing backend as a development dependency from the same pinned Slint revision; Argon2 and BLAKE2 optimised in development builds so real backups in tests are fast.
- **Bug found by these tests and fixed:** the stale-backup banner never appeared (nothing set it); it now follows the session's backup state.
- Not covered by these tests (left to the device test): auto-lock (real time and Android's pause and resume), copying to the clipboard, and Share.
- Still to come: the TalkBack pass on the device.

## QR scanning (M1-S6, halite-app PR #10; not yet tested on the device, which needs a QR code shown on another screen)
- **Decoder** (halite-app PR #10, with the scanner below): `halite_app_core::qr::find_otpauth` takes a camera frame's luminance (Y) plane, with width, height and row stride, and returns the first `otpauth://` link, in memory that's wiped after use; the link is then checked like a pasted one. Other codes (web links, Wi-Fi) are ignored, so the scanner keeps looking. Frames whose size doesn't match the buffer, or with a side over 4096 px, are refused before any pixel is read. Uses rqrr 0.11 (pure Rust); the `qrcode` crate only in tests. 5 tests and a `qr_frame` fuzz target (about 400,000 runs in 60 s, nothing found; CI runs every fuzz target).
- **Scanner screen:** `ScanActivity` (Java, not exported) uses Camera2 directly, without AndroidX: a preview plus a YUV image reader near 1280×720 that keeps only the newest frame. Each frame's Y plane goes to Rust (`Bridge.nativeFrame`), which runs the decoder. When a link is found, Rust hands it straight to the waiting request and tells Java to close the screen, so **the setup link never passes back through Java**. Back or Cancel ends the scan as cancelled; if the camera permission is refused, the message offers allowing it in Settings or pasting the link instead.
- **Protection:** the scanner window is `FLAG_SECURE`; the Java frame buffer is wiped on pause, and Rust's copy of each frame is held in memory that's wiped after decoding; a scanner recreated after the process died closes at once.
- **Permission:** `CAMERA` is asked for only when the scanner opens; the camera is declared optional (`required="false"`), so devices without one can still install the app.
- **App:** `Platform::has_camera()` and `scan_qr(done)` (the desktop stand-in has no camera); the "Scan a QR code" button appears only when there is a camera. Pasted and scanned links share one add path, the scanned link held in wiped memory. An interface-test check confirms the camera-less desktop shows no scan button.

## Sign-in through Halite ID (M2-S1, halite-app PR #11; not yet tested on a device or against the real Halite ID)
- **`halite-app-net`**, a new crate:
  - `http`: requests go through a `Transport` trait. The real one uses ureq 3.5 with rustls and the bundled Mozilla root certificates (webpki-roots). It allows only `https://` URLs, follows no redirects, times out after 20 s and limits bodies to 1 MiB. Debug output hides queries and bodies.
  - `jose`: checks JWTs against Halite ID's published keys (JWKS). It accepts only ES256, so a token can't choose its algorithm or use `none`.
  - `oidc`: the app is a public client (RFC 8252, no secret).
    - Discovery must name exactly the configured issuer, and every endpoint must be https.
    - The sign-in URL carries PKCE (S256), `state`, `nonce`, the scope `openid profile` and `resource=https://halite-cicd.ensui.dev` (RFC 8707, D39).
    - The callback checks `state` first (an answer to another request is never acted on), then a 10-minute limit, `iss` when present, and the code.
    - The ID token is checked for `iss`, `aud` and `azp`, `exp` and `iat` (with 5 minutes of clock skew), `nonce`, and a non-empty `sub`.
    - Refresh rotates tokens; `invalid_grant` on a refresh means "signed out".
    - Sign-out revokes the tokens through RFC 7009 when Halite ID publishes a revocation endpoint.
  - `fake`: an in-memory Halite ID for the tests and the desktop build, following the request and response shapes agreed for M2 (D39–D42). The plan's loopback stand-in for the desktop was replaced by this.
  - 18 tests.
- **App:** Settings has a "Halite ID" row with Sign in, Cancel sign-in and Sign out. It shows "Signed in as <name>", or the reason a sign-in failed. Discovery and the code exchange run on worker threads, off the UI.
- **Storage:** the sign-in is kept in `signin.hal`, sealed with ChaCha20-Poly1305 under the vault's data key, so it can only be read while the vault is unlocked. The file has its own magic, `HALS`, so a sign-in file and a vault file can't be swapped. It's never included in a backup, so a restored vault starts signed out. When the data key changes (a restore or starting over), the file is deleted, and a file that won't open is deleted too. Tokens in memory are wiped when dropped. A sign-in can't finish into a locked vault: locking cancels it, and an answer that arrives afterwards is revoked.
- **Android:** `Bridge.signIn` opens the browser. `SignInActivity` has an auto-verified App Link filter for `https://halite-id.ensui.dev/app/callback` (D41). It hands the URL to Rust and brings the app back; a link that arrives with no sign-in waiting is ignored. **Hardened in M2-S2** (halite-app PR #12), after a review of PR #11: `SignInActivity` hands a link to Rust only when its `state` matches the waiting sign-in's (`Platform::sign_in` now takes the expected state). Before, another app could fire a forged link that used up the waiting sign-in. It couldn't sign anyone in, because Rust checks `state` and PKCE, but the real attempt was lost. Now a mismatched link is ignored and the sign-in keeps waiting. The manifest adds `INTERNET` and sets `usesCleartextTraffic="false"`.
- **Interface tests** (Slint's testing backend), 3 new ones:
  - a sign-in stays encrypted across a restart, and signing out revokes at Halite ID;
  - a declined sign-in shows its message;
  - a restored vault starts signed out.
- **Checks:** Clippy is clean for the desktop and Android, and the release APK builds.

## The Suite page (M2-S2, halite-app PR #12; not yet tested on a device or against the real Halite CI/CD)
- **API client** (`halite-app-net::api`), for Halite CI/CD's `/api/v1` as agreed for M2 (story CICD-A):
  - `GET /servers`, `/projects` and `/jobs`, with a Bearer access token.
  - Each URL's last `ETag` is sent as `If-None-Match`, so polling an unchanged list gets a `304` with no body.
  - Errors are RFC 9457 problem documents with a `code` the app acts on. `invalid_token`, or a 401 whose `WWW-Authenticate` says `invalid_token`, means "renew".
  - Ids may be numbers or text.
- **Renewing the access token:**
  - It's renewed before use when it has less than 60 s left, and renewed once more if Halite CI/CD refuses it.
  - The rotated refresh token is saved, sealed again under the vault's key.
  - The app signs out and deletes `signin.hal` when renewal gets `invalid_grant`, or when Halite CI/CD refuses a token that was just renewed.
- **Interface:**
  - A bottom tab bar switches between **Codes** and **Suite**.
  - The Suite page has three sections:
    - Servers, e.g. "Online, halite-host 1.1.0" or "Offline, last seen 10 min ago";
    - Projects, e.g. "Version 1.4.2 on hetzner-vc, last deploy succeeded 1 h ago" or "Not deployed on ovh-1";
    - Latest jobs, e.g. "vclubroom: Rollback to 1.4.1", "Failed, by owner, yesterday".
  - Each line has a coloured dot (green good, amber in progress, red bad) and is a single screen-reader label, so the colour is never the only signal.
- **Refreshing:** the page reads every 5 seconds, only while it's on screen and the app is in front (D42; it pauses when Android pauses the app). A Refresh button reads at once. A failed read keeps the last lists and says why: "Couldn't update: … Showing the last update." Signed out, the page offers "Open Settings". Locking or signing out clears the lists.
- **Fake:** `FakeSuite` is now Halite ID plus Halite CI/CD's API. It checks the token's signature, audience, expiry and `iat`, and serves ETags.
- **Tests:**
  - 4 API tests;
  - a formatting test (`board.rs`);
  - 2 interface tests: the page with Refresh, plus locking clearing it; and an expired token being renewed, plus a revoked sign-in signing out.

## Project and job pages (M2-S3, halite-app PR #13; not yet tested on a device or against the real Halite CI/CD)
- **API client:** three more reads, with names and ids percent-encoded in the path:
  - `GET /projects/{name}`: the project with its versions (`version`, `published_at`, `major_from_current`) and its history (jobs);
  - `GET /jobs/{id}`: one job;
  - `GET /jobs/{id}/log?after=<bytes>`: the log from a byte offset, as `{offset, text, done}`.
- **Reading what's on screen:** `suite.rs` reads whatever the visible page needs: the dashboard, a project, or a job with its log offset. Each answer records which page it was for. An answer for a page that's no longer shown is dropped, and the current page is read at once. (The interface test found a bug here, the job page staying on "Loading…" after a stale answer, which is fixed.)
- **Interface:** the project and job lines on the Suite page are buttons.
  - **Project page:** a status line ("Version 1.4.2 on hetzner-vc, last deploy …"), then **Versions** ("2.0.0 / Published 10 min ago, a major update", "1.4.2 / …, running now"), then **History** (buttons for jobs).
  - **Job page:** a title ("halite-id: Deploy 0.3.0"), a status ("Running, started by owner just now" or "Succeeded, started …, ended …"), and the log in a monospace font, labelled "Log" for screen readers.
  - **Following the log:** while the page is on screen, the log is read from the last offset every 5 seconds until the server says the job is done (D42). The view stays at the end, and at most 64 KiB is kept: the end of the log, cut at a line break.
  - **Back** returns to the page the job was opened from, the project or the Suite page.
  - Locking or signing out clears these pages too.
- **Tests:**
  - 1 API test (project, job, and the log read in pieces);
  - 1 formatting test (versions);
  - 1 interface test: open a project, open its running job, follow the log to the end, and check that locking clears it.

## Deploy, roll back and abandon (M2-S4, halite-app PR #15; not yet tested on a device or against the real Halite CI/CD)
- **The device key (D40):** an Android Keystore key with the alias `halite-device-key`.
  - EC P-256 (secp256r1), used for signing only, with SHA256withECDSA.
  - It needs authentication on every use, by strong biometrics or the device PIN (`setUserAuthenticationParameters(0, …)`).
  - New biometrics invalidate it (`setInvalidatedByBiometricEnrollment(true)`), like the vault key. The app then says the key was invalidated.
  - It lives in StrongBox when the device has it, else in the TEE.
  - `Bridge.java` has `createDeviceKey`, `deviceKeyPublic` (SPKI DER), `deleteDeviceKey`, and `signWithDeviceKey`, which signs behind `BiometricPrompt` with a `CryptoObject` around the `Signature`.
  - The desktop stand-in keeps a ring key in `keystore.device-key`, unprotected, for development only.
- **Registering the key:** right after signing in, the app creates the key if needed and sends `POST /device-keys` with `{name: "Halite app", public_key: <base64url SPKI>, attestation: null}`. Halite CI/CD accepts this only if the sign-in is less than 5 minutes old (`auth_time`). The returned `key_id` is kept in the sealed sign-in (`Session.device_key_id`) and survives token refreshes. If registering fails, the person can still look but not deploy: the deploy buttons are hidden, and an attempt says "Sign out and in again".
- **A signed action:**
  1. The access token is renewed first if it's close to expiry.
  2. `POST /nonce` returns `{nonce, expires_at}`: single use, valid 60 seconds.
  3. The device key signs these lines, joined by `\n`:
     - `halite-signed-request-v1`
     - `POST`
     - the path as the server sees it (`/api/v1/…`)
     - base64url of the body's SHA-256
     - the nonce
     - the `key_id`
     - the access token's `jti`
  4. The request carries `Halite-Device-Key`, `Halite-Nonce`, `Halite-Signature` (base64url DER) and `Idempotency-Key` (a UUIDv4, reused if the request is retried).
  - The actions are `POST /projects/{name}/deploy` and `POST /projects/{name}/rollback`, both with `{version, confirm_major}`, and `POST /jobs/{id}/abandon`.
  - This is the format Halite CI/CD's story CICD-B checks.
- **Interface:**
  - When the phone can deploy, the project page's heading reads "Versions (tap one to deploy it)".
  - Tapping a version opens a panel: "Deploy 2.0.0 to vclubroom?", or "Roll vclubroom back to 1.4.1?" when it's older than the running version.
  - A change of major version shows a warning, and the Deploy button stays off until the "I understand" switch is on.
  - Android's prompt then reads "Deploy 2.0.0 to vclubroom / Confirm it's you". Afterwards the app opens the new job's page and follows it.
  - A running job has an Abandon button, confirmed with the key in the same way.
  - Problems reported by the server are shown in the panel or on the job page.
  - Back from a job now reopens its project, a bug found by the new interface test.
- **Signing out:** the app deletes the key at Halite CI/CD (`DELETE /device-keys/{id}`), then in the Keystore, then revokes the tokens.
- **Tests:**
  - 6 API tests against the fake;
  - interface tests for a major-version deploy with its confirmation, for abandon, and for rollback;
  - the sign-out test now also checks that the key is gone in both places.

## Licences (cargo-deny)
Slint's 12 crates are allowed only under `LicenseRef-Slint-Royalty-free-2.0`, never under GPL-3.0 (the royalty-free licence requires showing Slint's `AboutSlint` badge). BSL-1.0 is allowed (`clipboard-win` and `error-code`, through `arboard` on desktop); `fidderr/slint` is an allowed git source. CDLA-Permissive-2.0 is allowed only for `webpki-roots` (Mozilla's root certificate list, a data licence; M2-S1).

## Measured on the test device (M1-S1)
First frame about 173 ms; content on screen 368 ms (the prototype: 194 / 348 ms). Tests pass; clippy is clean on desktop and Android; cargo-deny is clean.
