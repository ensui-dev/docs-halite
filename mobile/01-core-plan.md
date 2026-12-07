# N0: the shared mobile core (plan)

Status: **built** on 2026-12-01 and **merged on 2026-12-03** (halite-mobile-core PR #17; **v0.1.0 tagged on 2026-12-03** on fdcda0e, and **v0.2.0 tagged on 2026-12-07** on dc55b7f with PRs #24 to #30, #32 and #33, released the same day (the release workflow passed): the AARs and the Gradle plugin on GitHub Packages, and as release assets `HaliteCore.swift`, `HaliteCoreFFI.xcframework.zip` with its checksum, and `licences-rust.json`; Halite Vault moves to it in halite-vault PRs #9 to #13, after PRs #22 and #23 merged and main's CI passed, Apple job included (D71); released the same day: `halite-core-android` and `halite-ui-android` 0.1.0 on GitHub Packages (the app's developer checked that both download and that Halite Vault builds against them), and the GitHub release with `HaliteCoreFFI.xcframework.zip`, its SHA-256 checksum and `HaliteCore.swift` (D58); see "As built" below), from the plan by the app's developer that followed D49–D55. Distribution (point 5) was decided by the owner on 2026-12-01 (D58). It lives in `halite-mobile-core`, the `halite-app` repository renamed on 2026-12-02 (D53).

## 1. Who does what
- **Native side:** the biometric prompt and the Keystore or Keychain.
- **Rust:** the cryptography and the accounts.
- **Unlocking:** the native side unwraps the vault's data key behind the prompt and passes it to Rust. Rust opens the vault and keeps the accounts in memory that's wiped on lock. Rust never calls back into the interface.
- **Trade-off:** the data key passes briefly through Kotlin or Swift memory, and the native code wipes it at once. On Android, `Cipher` returns it there anyway.

## 2. Workspace
- `halite-mobile` (from `halite-app-core`): the core. The vault, store, session, `otpauth`, backup and QR decoding, with the vault store and session logic moving in from the Slint app, free of any interface code.
- `halite-mobile-net` (from `halite-app-net`): sign-in, the API clients and request signing; exported later for the ID and CI/CD apps.
- `halite-mobile-ffi` (new): the UniFFI exports (uniffi 0.33, proc-macros, library mode).

The names match the `halite-mobile-core` repository and avoid halite-common's `halite-core`.
- The Slint app moves to `legacy/`, outside the build (D55).

## 3. Exported API (Halite Vault's scope)
- **`VaultStore`:** whether a vault exists, reading and saving the wrapped key, making a new data key, `open(data key)`.
- **`Vault`** (unlocked):
  - the accounts, with search and the current codes;
  - add by link, edit, delete;
  - whether a backup is needed, create a backup, mark the backup done;
  - lock, which wipes the key.
  - Creating a backup runs Argon2id; the native side calls it off the UI thread.
- **Restore** a backup into a new vault.
- **`find_otpauth`** on a camera frame.
- **Auto-lock timing stays native:** `ProcessLifecycleOwner` on Android, `scenePhase` on iOS. D31's 1 minute still applies.

## 4. Shared native libraries
- **Android:**
  - `halite-core-android`, an AAR with the Kotlin bindings and the `.so` files for `arm64-v8a` and `x86_64`;
  - `halite-ui-android`, a Compose theme with the suite's colours and type.
- **iOS:**
  - `HaliteCore`, a Swift package around an XCFramework for `aarch64-apple-ios`, `aarch64-apple-ios-sim` and `x86_64-apple-ios-sim` (the last for the owner's Intel Mac);
  - `HaliteUI`, SwiftUI design tokens.
  - **Started on 2026-12-07** (as reported by the app's developer; the commit checked):
    - **The development Mac:** an Intel Mac (macOS 15.7.7, Xcode 26.3, iOS 26.2 SDK), reached over Tailscale because the local network blocks traffic between devices. The core's `build-apple.sh` passed there at f9bf46a, with the 2 Swift tests.
    - **`HaliteUI`** (merged on 2026-12-07 as halite-mobile-core PR #34, 4e04c2a; not yet in a release), in the Swift package, with no dependency on the core:
      - generated from the same design files as Android: `HaliteColors` by iOS role name for all 7 apps in 4 themes (Fleet's sets carry exactly Deploy's values, D33, which a test checks; the other 24 differ); `HaliteType` as Dynamic Type text styles with the tokens' weights and tabular digits; `HaliteRadius`; `HaliteMotion` springs (mass 1, the tokens' stiffness and damping ratio) and the highlight as a timed curve;
      - the same Phosphor icons as Android, generated as path commands (arcs converted to cubic curves by `scripts/svgpath.py`; each renders pixel-identical to its SVG at 256 px, as reported); `HaliteIconView` is 24 pt, scales with Dynamic Type, mirrors only Back for right-to-left, and is hidden from VoiceOver unless labelled;
      - `haliteTheme(_:dark:)` follows the system or the app's Appearance setting, plus Increase Contrast for the high-contrast themes;
      - `Notices`, `LicencesList` and `LicenceTextView` mirror the Android Licences screens, and the icons' notice ships in `HaliteUI`;
      - 11 Swift tests; it builds for iOS devices and the simulator; CI's regeneration check now covers the Swift files.
    - **Halite Vault for iOS has started** (in review as halite-vault PR #16, 7b02100 and 7dfd19c, on main a7a4cd2 and independent of PR #15; not yet merged; no iOS CI yet, D59; checked against the commit): `halite-vault/ios/` holds a small Xcode project on a synchronised folder (bundle ID `sh.halite.vault`, iOS 26, iPhone, with the camera and Face ID sentences from `vault.md`) and `VaultModel`, a Swift package for the logic (the setup key with More options, the countdown) tested with `swift test`: 7 tests, one against the real core. The Welcome screen uses `vault.md`'s iOS wording and `HaliteUI`.
    - **The app's model** (in review as halite-vault PR #17, 1e2d7e6, stacked on PR #16; not yet merged; checked against the commit): `VaultModel` ports Android's `AppModel` with the same rules: the phases, setup and unlocking through a key guard, codes with the next code in the last 5 seconds (DM10), search, adding, editing and removing, the first backup's way out (DM12), backup, restore and merging (DM13), the reminder state (DM9), and the 1-minute auto-lock (D31). `KeyGuard` is a protocol: wrapping needs no authentication, and unwrapping asks for Face ID, Touch ID or the passcode every time; the Secure Enclave implementation comes next, with the screens. 19 of 19 tests pass on the Mac against the real core, with a fake key guard (as reported). *Security note:* on iOS the key and passphrase bytes are reset after use only as best effort, because Swift's `Data` may have copied them; Android wipes its byte arrays (see "The data key outside Rust").
    - **The Secure Enclave key and the first screens** (in review as halite-vault PR #18, c54cf77 and 32985a2, stacked on PR #17; not yet merged; checked against the commit):
      - `SecureEnclaveKeyGuard`: a Secure Enclave P-256 key with `privateKeyUsage` and `biometryCurrentSet` or `devicePasscode`, accessible `WhenPasscodeSetThisDeviceOnly`; the data key is wrapped with ECIES (`eciesEncryptionCofactorX963SHA256AESGCM`). Unwrapping first asks with the system prompt (`deviceOwnerAuthentication`), then hands that context to the key;
      - **D30 on iOS:** because the passcode is an alternative, iOS alone would keep the key working after a Face ID change. So the app records the biometry state hash when it makes the key, and any change deletes the key: the key is lost and recovery is a restore from the backup, as on Android (`setInvalidatedByBiometricEnrollment`). Removing the passcode deletes the key by itself. The recorded state was first kept in `UserDefaults`; after the documentation review asked, 32985a2 keeps it in a keychain item with the key's own scope (`WhenPasscodeSetThisDeviceOnly`, never in backups, deleted with the key). The app's developer judged the first version not exploitable: an old state can't match the state after a Face ID change, and planting the current one would need the passcode, which opens the key anyway;
      - the simulator has no Secure Enclave, so it uses a software key there, for development only (compiled only for the simulator); the explicit prompt makes the simulator ask too;
      - the screens follow the phase: Welcome, Locked (the prompt opens on arrival; "It locked after a minute away."), Key lost (`vault.md`'s iOS sentence), and a first codes list;
      - a UI test (`HaliteVaultUITests`, run by `ios/scripts/ui-test.sh`) sets up, locks and unlocks with Face ID in the simulator, enrolling Face ID with `notifyutil` and matching it from a marker the test puts on the simulator's pasteboard; it passes (as reported);
      - **Apple setup (the owner's side):** the App ID `sh.halite.vault` is registered as "Halite Vault", and an App Store Connect API key is kept on the Mac, outside the repository (file mode 600); the team and key IDs stay out of repository files (checked: none in the commit).
    - **How iOS apps get the core (departs from D58):** D58 has SwiftPM fetch the XCFramework from a release by URL and checksum, but the core's repository is private and SwiftPM can't download private release assets. Instead, `ios/scripts/fetch-core.sh` shallow-clones the core at the version in `ios/CORE_VERSION`, downloads the release's XCFramework, `HaliteCore.swift` and `licences-rust.json` with `gh`, checks all three against SHA-256 sums pinned in the committed `ios/CORE_SHA256SUMS` (`shasum -c --strict`; on a mismatch it names the file and deletes the download), and puts them in `ios/.core/` (ignored by git). `HALITE_CORE_DIR` points it at a local core instead, which is needed until core 0.3.0 because `HaliteUI` isn't in 0.2.0. *Open:* the owner hasn't accepted this as D58's route for iOS. The first version checked only the XCFramework; the documentation review flagged that, and commit 7dfd19c pins all three files (tested on the Mac with the real v0.2.0 files and with a tampered sum, as reported). A local core skips the check by design and is documented as not for release builds.
    - **AutoFill, iOS only** (the mobile design's DM26, approved by the owner on 2026-12-07, "M-V-1 a: AutoFill for codes, iOS only.", relayed through the design; mobile branch 52840e2; `vault.md` §9a): a Credential Provider extension offers codes in the system's AutoFill, and every fill asks for Face ID, Touch ID or the passcode (the 1-minute window isn't reused); codes are suggested only where an account's optional Website (edited on both platforms, kept in backups) matches the domain or one of its subdomains, otherwise the person chooses and may remember the choice; iOS is told only the website and the service name. Android gets no autofill service; tap-to-copy with the sensitive clipboard stays. The Website field goes into halite-mobile-core (the app's developer has started it; not built yet).

## 5. How the app repositories get the core (**decided, D58**)
- **Chosen for now:**
  - the AAR from a private GitHub Packages Maven feed;
  - the XCFramework as a release asset that SwiftPM fetches by checksum;
  - each app repository reads them with its own read-only token.
- **Later:** Halite Forge's own package registry replaces GitHub Packages once Forge exists.
- *Not chosen:* a git submodule of the core in each app repository.

## 6. Tests and CI
- The Rust tests and fuzz targets carry over.
- Kotlin binding tests run on Linux (JNA with the host library). Swift tests run on macOS: GitHub's runners and the owner's Mac.
- CI builds the AAR and the XCFramework, and publishes them on a version tag.

## 7. Not in N0
- **No app screens.**
- **N1** is Halite Vault (formerly Halite Authenticator, D62) for Android (repository `halite-vault`, D62), matching the Slint app's M1. The owner approved creating that repository (D53, D62); it was created on 2026-12-02.

## As built (2026-12-01, halite-mobile-core PR #17)
- **Crates:**
  - `halite-mobile`: the vault, store, `OpenVault` session, accounts, `otpauth`, backups, QR decoding;
  - `halite-mobile-net`: sign-in, the Halite Deploy client, the fake suite;
  - `halite-mobile-ffi`: the UniFFI 0.33 exports, plus the `uniffi-bindgen` binary.
  - The Slint app and the phase 0 prototypes are in `legacy/`, not built (D55).
- **Exported API:**
  - `VaultStore`: `exists`, `wrapped_key`, `create`, `create_restored`, `open`, `delete`.
  - `Vault`: `accounts`, `codes`, `add_link`, `add_from_frame`, `edit`, `remove`, `backup_need`, `backup`, `backup_done`, `lock`, `is_locked`.
  - `BackupContents` (`count`), `new_data_key` and `open_backup`.
  - **Secrets cross as bytes, not strings:** `add_link`, `backup` and `open_backup` take UTF-8 bytes (`ByteArray` in Kotlin, `Data` in Swift), so the native side can wipe its copy, and Rust moves them into wiped memory at once.
  - **Scanning adds in Rust:** `add_from_frame(luma, width, height, row_stride)` gives a camera frame to the unlocked vault, which decodes the QR code and adds the account, so the scanned link never reaches Kotlin or Swift. That's the same guarantee as the Slint app. It replaced an earlier `find_otpauth`, after the documentation review.
  - Errors are one `CoreError`; in Kotlin and Swift each case is its own exception type, whose message is the text to show.
  - Every call is synchronous. `backup` and `open_backup` run Argon2id for about a second, so they're called off the UI thread.
  - The Kotlin package is `dev.ensui.halite.core`; the Swift module is `HaliteCore`, over the FFI module `HaliteCoreFFI`.
- **Android:** the AAR `halite-core-android` (minSdk 30), with `.so` files for `arm64-v8a` and `x86_64`, JNA, and consumer ProGuard rules. It's published to GitHub Packages as `dev.ensui.halite:halite-core-android` (D58). **Changing in core 0.3.0 (D101):** the Maven group, the Kotlin packages and the Gradle plugin id move to `sh.halite.*` (merged on 2026-12-07 as halite-mobile-core PR #35, e10a131, "sh.halite everywhere"; not yet in a release; checked: the Kotlin packages become `sh.halite.core`, `sh.halite.ui` and `sh.halite.licences`, the Maven group `sh.halite`, and the plugin id `sh.halite.licences`); 0.2.0 stays published under the old names. The app's developer confirmed it builds, #33's theme compiles under `sh.halite.ui`, and the regeneration check is clean. The `sh.halite` artifacts will be new GitHub packages, so the owner's grant of read access for halite-vault's Actions is needed on them too. Kotlin JVM tests run the bindings against the desktop build of the library. The release AAR is 820 KB.
- **iOS:** `scripts/build-apple.sh` builds `HaliteCoreFFI.xcframework`, with slices for `ios-arm64`, `ios-arm64_x86_64-simulator` and `macos-arm64_x86_64` (macOS only for `swift test`). `apple/` is the Swift package, with XCTest tests. It was built and tested on the development Mac (Intel, Xcode 26.3): 2 Swift tests pass, with no linker warnings. The minimum is **iOS 26** (D63), set in `Package.swift` and `scripts/build-apple.sh` (part of halite-app PR #17), and checked on the Mac: the 2 Swift tests pass with no linker warnings.
- **CI:**
  - An Android job: Clippy for Android, the Kotlin tests and the AAR.
  - A macOS job: the XCFramework and the Swift tests. It runs only on pushes to main and by hand, not on pull requests, because macOS minutes are billed (D59).
  - On a `v*` tag, the release workflow publishes the AAR to GitHub Packages and attaches the zipped XCFramework, its SwiftPM checksum and the Swift bindings to the release (D58).
- **The Compose theme, `halite-ui-android`** (part of halite-mobile-core PR #17):
  - `design/tokens/` is a copy of the approved design tokens (DS21), and `design/tokens/SOURCE` names the design commit it came from. The copy matches that design commit file for file.
  - `scripts/gen-ui-tokens.py` resolves every app and theme (light, dark and both high-contrast modes) and writes `HaliteColorTokens.kt`. That's a Material 3 `ColorScheme` for each app and theme with every slot filled: `primary` is the shared action ink, `secondary` and `tertiary` the app's accent, `inversePrimary` from the opposite theme. It also has `HaliteColors`, with every colour role by its iOS name.
  - `HaliteTheme(app)` takes light or dark from the system and high contrast from Android 14's contrast setting (high only; medium stays standard). It never uses dynamic colour (a mobile design decision). It needs material3 1.4.
  - 4 unit tests: the generator fills every slot, the schemes differ from Material's baseline, all apps share one action ink, and each app has its own accent.
  - CI regenerates the theme and fails if the generated code differs from the committed code. The release publishes it to GitHub Packages as `dev.ensui.halite:halite-ui-android`, next to the core (D58).
  - The iOS counterpart, `HaliteUI`, isn't built yet.
- **Type, shapes and motion in the Compose theme** (merged on 2026-12-03: halite-mobile-core PR #19):
  - The token copy is updated to the design commit b346ded, which adds the type role `code.row` (20/28, weight 500, monospace, tabular figures) for a Halite Vault code in a list row. *Changed by DS29 (the owner, 2026-12-03):* Vault codes (`code.display`, `code.row`) move to the body font, semibold, with tabular figures, and the app context becomes `deploy` with the namespace `sh.halite` (DS27, DS28). **Done in the core** (halite-mobile-core PR #22, merged on 2026-12-03 as 59c18cc; built as 9e658d5, first made as fcf76e6): the tokens from design commit 8b700bd and the marks from c142739; `HaliteApp.DEPLOY`; the namespace `sh.halite`; `code.row` and `code.display` in the default font, semibold, with tabular figures; the generator keeps the code roles out of Material 3's type slots. The app's developer reports that `cargo test`, clippy and the Gradle interface tests pass. Halite Vault keeps its own `codeRow()` until it uses a core release with `Halite.type`.
  - `scripts/gen-ui-tokens.py` also writes `HaliteShapeTypeMotionTokens.kt`:
    - **Type (DS15):** the system font. Each role takes its Material 3 slot's size, with the tokens' Android family and weight; the monospace roles (`mono`, `codeDisplay`, `codeRow`) get tabular figures (`tnum`). The default-family roles fill 9 Material 3 type slots and the rest keep Material's defaults. The monospace roles are only in `Halite.type`, so `titleLarge` stays the section title.
    - **Shapes (DS17):** `radius.inner`, `control`, `container`, `dialog` and `sheet` become Material 3's `extraSmall` to `extraLarge`; `HaliteRadius` has all 7 radii.
    - **Motion (DS18):** `HaliteMotion` has springs for `feedback`, `state`, `enter`, `exit`, `layout` and `celebrate`; `REDUCED_MS` (100 ms) is the cross-fade used under reduced motion.
    - **The highlight, and Halite Fleet** (merged on 2026-12-06 as halite-mobile-core PR #25, fead7ea; in v0.2.0 (released on 2026-12-07)):
      - `HaliteMotion.highlight` comes from the design token `motion.transition.highlight` (2000 ms, `cubic-bezier(0, 0, 0, 1)`; in the design workspace's main since 69d0d2e). Its description: the highlight on a row or cell that changed fades over 2 s; with reduced motion it stays 2 s, then goes with a 100 ms colour change. The generator now resolves aliases and turns timed curves into a `HaliteTween`; a delay is refused (af1ed8b).
      - The token copy moves to the design commit e5e59cf, which adds `HaliteApp.FLEET` with Halite Deploy's teal (DS33). Vault's accent (DS34) was already current (81216d1).
      - The app's developer reports that `cargo test`, clippy and the Android UI tests (11 of 11) pass.
  - `HaliteTheme` passes the typography and shapes to Material and provides `Halite.type`.
  - The package URLs and the Cargo `repository` field point at `halite-mobile-core`.
  - Tests, as reported by the app's developer: 5 new Gradle tests pass, and `cargo test` and clippy are clean.
  - Halite Vault keeps its own `codeRow()` style until a core release includes `Halite.type`, then switches to it.
- **App icons from the working marks** (part of halite-mobile-core PR #17): `design/marks/` is a copy of the working monograms (DS25) for Halite, Halite ID, Halite Deploy and Halite Vault, and `design/marks/SOURCE` names the design commit. `scripts/gen-marks.py` writes an app's Android adaptive icon (accent tile, mark, themed monochrome layer) and its 24 dp notification icon as vector drawables. It's generic, so the designer's final marks can replace the SVGs with nothing else changing.
- **Licences:** `deny.toml` allows MPL-2.0 for UniFFI's crates only, which are used unmodified (accepted by the owner, D59).
- **The CI/CD client follows the real CICD-A and CICD-B API** as agreed for M2:
  - versions carry a `v` prefix and no publish date;
  - `Job.message` and `phase()`, `rollback_target()`, and `can_abandon(admin)` for lost jobs;
  - `prepare_again` for retries (the same idempotency key, a fresh nonce);
  - paging with `?before=`.
- **Tests:** 22 in the core, 3 FFI, 30 network, 2 Kotlin and 2 Swift, plus a real QR frame scanned into a vault (Rust).
- **A camera frame that crashed the QR decoder** (found by fuzzing in CI; fix d71c53f, part of PR #17):
  - **Found:** some frames make rqrr 0.11 panic in its perspective maths (an assertion in `geometry.rs`).
  - **Why it mattered:** release builds aborted on a panic, so a crafted QR code held up to the camera would have closed the app.
  - **Fix:** `find_otpauth` catches the panic and returns "no code". The release profile now unwinds instead of aborting (`panic = "unwind"`); with abort, the catch did nothing, and UniFFI can only turn a panic into a Kotlin or Swift exception when it unwinds.
  - **Tests:** the crash input is a regression test (`testdata/qr-frame-rqrr-overflow.bin`), bringing the core to 23 tests. The `qr_frame` fuzz target drops libFuzzer's abort-on-any-panic hook, so only a panic that escapes `find_otpauth` counts as a crash.
  - **Scope** (the app's developer, 2026-12-03): Halite Vault has no QR decoder of its own. It sends camera frames to the core (`Vault.addFromFrame` over UniFFI), and its Rust is the core's Android library, built with the core's release profile. So Vault gets the fix with the first core release that includes d71c53f. The frozen Slint app (`legacy/halite-app`) keeps the unguarded call and `panic = "abort"`, but it no longer builds (it points at the removed `halite-app-core`) and ships nothing.
- **Still open:**
  - how the app repositories consume the XCFramework (a `Package.swift` with URL and checksum), settled at N3;
  - *Decided:* the minimum iOS version, iOS 26 (D63); the cost of GitHub's macOS runners (D59). The owner approved renaming the repository to `halite-mobile-core` and creating `halite-vault`, `halite-id-mobile` and `halite-cicd-mobile` (D53); done on 2026-12-02, after halite-app PRs #16, #13 and #15 merged.

- **A clean-checkout fix for the Apple build** (halite-mobile-core PR #21, merged on 2026-12-03): `scripts/build-apple.sh` creates `apple/Sources/HaliteCore/`, which holds only the generated, ignored `HaliteCore.swift`, so CI and the release job no longer fail on a fresh checkout.

- **Merging a backup, and unsupported code settings in plain words** (halite-mobile-core PR #23, merged on 2026-12-03 as fdcda0e; commits b407edb and the fix 68a316f; in v0.1.0, D71):
  - `Vault::merge_backup(BackupContents)` returns `MergeResult { added, already_here }`, for restoring from Settings without replacing what's there (the mobile design's DM13). Duplicates are matched by setup key, whatever their names; added accounts get new IDs; nothing is written when nothing is new; a `BackupContents` can be used only once.
  - A failed merge or restore keeps the opened backup (fix 68a316f): `merge_backup` and `create_restored` use the backup up only once the write has succeeded, so a locked vault or a failed save can be retried instead of answering "already restored". Test: `a_merge_that_fails_leaves_the_backup_for_a_retry`.
  - An `otpauth` link with settings the core can't use gets a plain sentence (DS11), for example "This account uses 8-digit codes, which Halite Vault can't make yet.", "…codes that change every 60 seconds…" or "…the SHA-512 algorithm, which Halite Vault can't make codes with yet.". Anything else: "This account uses code settings Halite Vault can't make yet."
  - In v0.1.0 the core makes only 6-digit, 30-second, SHA-1 codes. *Lifted by the next item* (8 digits, 60 seconds and SHA-256/SHA-512, halite-mobile-core PR #24).
  - Tests, as reported by the app's developer: `cargo test` (3 new tests), clippy and the Android Kotlin tests pass.
- **8-digit, 60-second and SHA-256/SHA-512 codes** (merged on 2026-12-06 as halite-mobile-core PR #24, f5f18f2; in v0.2.0 (released on 2026-12-07)):
  - Setup links with `algorithm` SHA1, SHA256 or SHA512, `digits` 6 or 8 and `period` 30 or 60 are accepted, and their codes follow RFC 6238. All three hashes are tested against its appendix B vectors. Other values are still refused in plain words, for example "This account uses 7-digit codes, which Halite Vault can't make yet."
  - Each account stores its settings. The vault (`HALV`) and backup (`HALB`) formats go to **version 2**, which adds 3 bytes per account (algorithm, digits, period). Version 1 files still open, as SHA-1, 6 digits and 30 seconds. An older app given a version 2 file says it was made by a newer version of Halite and to update the app.
  - The format version is in each file's header, which the encryption authenticates (ChaCha20-Poly1305 with the header as associated data, checked in the code), so a changed version byte fails to open instead of being read in the old format.
  - **Format changes are forward-only:** an older build, core v0.1.0 included (checked in its code), refuses a newer vault or backup, saying "This vault was written by a newer version of Halite (format 2); update the app.", and changes nothing. Going back to an older build is unlikely anyway: Android won't install a lower `versionCode` over a newer one (only by uninstalling, which deletes the vault and its key, or with the developer-only `adb install -d`), and the App Store behaves the same (the app's developer, 2026-12-03).
  - The FFI's `CodeInfo` gains `period` (30 or 60), so a row on another period than most can show its own countdown. 8-digit codes show as "1234 5678".
  - For Halite Vault: the "More options" fields on "Enter a setup key" and the mixed-period countdown come once it moves to a core release with this.
- **Open-source notices: `halite-licences`, the core's own tool** (D95; merged on 2026-12-06 as halite-mobile-core PR #26, efef90a, with a formatting fix (364597e) after CI's `cargo fmt` check; in v0.2.0 (released on 2026-12-07); README section "Open-source notices"):
  - **What it lists:** only the crates compiled into `halite-mobile-ffi` for the apps' platforms. It reads `cargo metadata` and checks it against `cargo tree`, so features resolve as the build resolves them; UniFFI's bindings generator, which is in the dependency graph but never built into the library, is left out. Procedural macros are included; dev, build and test dependencies and Halite's own crates aren't.
  - **Policy:** every licence is checked against `deny.toml`, the file `cargo deny` uses.
  - **Texts:** each crate's own licence and NOTICE files, plus those of code it bundles (`third_party/`, `vendor/`; for example ring's BoringSSL notices). A crate that publishes no text for its licence gets the standard SPDX text (copies in `licences/texts/`) with its authors on the copyright line, and a note saying so (for example UniFFI's MPL-2.0).
  - **Failures stop the build** and list every problem: no licence, an invalid licence expression, a licence the policy doesn't allow, or no text.
  - **Output:** deterministic JSON, format 1: `{format, kind: "rust", groups: [{name, licence, url, packages: [{name, version, licence, source}], texts, notes}], texts: {id: body}}`. Crates are grouped by project, and each text is stored once, keyed by a SHA-256 prefix.
  - **Where it goes:** on Android, into the core AAR as `assets/halite/licences-rust.json`, which merges into every app; `build-android.sh` checks the AAR contains it. On Apple, `apple/build/licences-rust.json`, attached to the release.
  - **Today** (as reported by the app's developer): 72 crates in 50 groups, 59 texts.
- **Open-source notices for the apps' Java and Kotlin libraries: the Gradle plugin `dev.ensui.halite.licences`** (D95; merged on 2026-12-06 as halite-mobile-core PR #27, 268318f (4c3684d and 3f2450d); in v0.2.0 (released on 2026-12-07)):
  - **What it writes:** for each variant of an Android app, `assets/halite/licences-android.json` from the runtime classpath (what the APK ships), in the same format 1 as the Rust tool, with `kind: "android"` and packages named `group:artifact`.
  - **Policy:** by default the suite's allow-list, which a test keeps equal to `deny.toml`. An app can name a licence for a library whose POM is vague (`licence("g:a", "SPDX")`) and allow more licences for one library (`exception("g:a", …)`). An app can't replace the allow-list: the documentation review found that it could, and the fix (3f2450d, part of PR #27) removes the setting, so a build that tries `allow.set(…)` no longer compiles, which a test checks.
  - **How it reads licences:** licences inherited from parent POMs (and noted as such); POMs parsed with no DTDs or external entities; whole AARs and JARs scanned for licence files (AndroidX keeps them under `META-INF/androidx/<group>/<name>/`). Several licences in one POM are read as AND, which can't understate what's owed (camera-core: Apache-2.0 AND BSD-3-Clause, for its bundled libyuv). Dual-licensed exceptions are built in (JNA: LGPL-2.1-or-later OR Apache-2.0, per its README). Links to bundled code name that code's licence and copyright holders.
  - **Failures stop the build** with the exact line to add: a vague name ("BSD"), a name and link that disagree, a missing POM or licence, or a file dependency. Texts that differ only in layout are stored once. It works with Gradle's configuration cache.
  - **Seven more standard texts** in `licences/texts` (LGPL-2.1, GPL-2.0, EPL-1.0, EPL-2.0, CDDL-1.0, CDDL-1.1, Classpath-exception-2.0), so the tools can name them; none is on the allow-list. `licences/README.md` explains the folder. CI runs the plugin's 26 tests, and the release publishes the plugin.
  - **A trial on Vault's release build** (as reported by the app's developer, done locally; Vault doesn't use the plugin yet): 128 libraries, 9 groups, 5 texts, no problems.
- **R8 and JNA** (merged on 2026-12-07 as halite-mobile-core PR #32, f9bf46a; in v0.2.0 (released on 2026-12-07)): Halite Vault's minified release build failed in R8 on JNA's AWT helpers, with core 0.1.0 too; the core's consumer rules now include `-dontwarn java.awt.**`, so apps don't need their own rule.
- **The app's Appearance choice** (merged on 2026-12-07 as halite-mobile-core PR #33, dc55b7f; in v0.2.0 (released on 2026-12-07)): `HaliteTheme(app, dark = isSystemInDarkTheme())` takes an optional `dark`, so an app can apply System, Light or Dark (Halite Vault's Settings, the design's `vault.md` §8); existing calls don't change.
- **A website per account, for AutoFill** (DM26's data side; in review as halite-mobile-core PR #36, 12f16a2 and 41866aa, for core 0.3.0; not yet merged; checked against the commits):
  - `website.rs`: `normalise()` lowercases and drops the scheme, path, query, port, user info and a leading `www.` ("https://www.GitHub.com/login" becomes "github.com"; empty means none), and refuses what isn't a domain: no dot, an IP address, bad labels, or over 253 bytes, with "Enter a website like github.com."; websites in any script go through IDNA (UTS 46, the `idna` crate 1.1): the ASCII form (`xn--…`) is stored and matched, and `AccountInfo.websiteDisplay` and `displayWebsite()` give the Unicode form for display ("xn--bcher-kva.example" shows as "bücher.example"); the only matching rule is `matches()`: the same domain or a subdomain of it, so github.com covers gist.github.com but not notgithub.com or github.com.evil.example;
  - matches the mobile design (`vault.md` §5 and §9a, mobile branch be5f995): the leading `www.` is dropped; non-ASCII websites are accepted (the first commit refused them, and 41866aa follows the design's review); restoring follows DM13 unchanged, so an account already on the phone is skipped whole and keeps its own website (or none) (the first commit filled in an empty one);
  - accounts gain `set_website()` and `for_host()`; merging a backup skips an account already here whole (DM13), so the merge result is unchanged;
  - **format 3** for both `HALV` and `HALB`: after each account's code settings, a website with a 16-bit length (at most 253 bytes, already in stored form, otherwise the file is refused as malformed). Formats 1 and 2 still open, with no websites, and saving writes format 3; older apps refuse format 3 as "written by a newer version". Tests cover opening format 2 vaults and backups, round trips and hostile websites, and the fuzz target covers formats 1 to 3;
  - over FFI: `AccountInfo.website` and `websiteDisplay`, `Vault.setWebsite()`, `Vault.accountsForHost()`, `normaliseWebsite()` and `displayWebsite()`; new dependencies: `idna` (MIT or Apache-2.0) and ICU4X crates (Unicode-3.0), accepted by `cargo deny` (as reported);
  - 112 Rust tests pass, and on the Mac the core's 13 Swift tests and VaultModel's 19 (as reported).
  - **Apple setup (the owner's choice):** Xcode's automatic signing registers the extension's App ID (`sh.halite.vault.autofill`), the App Group (`group.sh.halite.vault`) and the AutoFill Credential Provider capability through the API key, at the first signed extension build, after the owner's one-time Xcode run on the Mac.
- **The shared Licences screens in `halite-ui-android`** (D95; merged on 2026-12-07 as halite-mobile-core PR #28, c42b7e8; in v0.2.0 (released on 2026-12-07)), following the design's `vault.md`, Settings → About:
  - a plain list grouped by kind (Icons, Rust libraries, Android libraries, Swift packages), each row "name · licence"; tapping a row opens its texts;
  - `HaliteLicences.load(context)` reads every `assets/halite/licences-*.json` and merges texts the files share; a file in any format other than 1 throws, rather than quietly showing fewer notices;
  - `LicencesList(notices, onOpen)` and `LicenceText(group, notices)` are content only: each app supplies its own Scaffold, top bar ("Licences", or the group's name) and Back, so the library needs no icon dependency;
  - the text view lists the packages with their versions (a package's own licence when it differs from its group's), the source link (selectable), how each text was found, then the texts in paragraphs; section titles are headings for screen readers;
  - a small JSON reader of the library's own, so no new dependency; 5 unit tests, lint clean (as reported by the app's developer).
  - **Design gap:** DS19 says Phosphor's MIT text ships in each app's notices, but no Android code vendors Phosphor yet: Halite Vault uses `material-icons-extended` (Apache-2.0, already listed among its Android libraries). When Phosphor is vendored into `halite-ui-android`, it ships a `licences-icons.json`, and the "Icons" section appears; the screen already supports it. **The design's view** (2026-12-06): DS19 stands, so Vault switches to Phosphor once `halite-ui-android` vendors it, and until then its notices must list Material Icons (Apache-2.0), which is what actually ships. Vault shows no notices yet (it doesn't use the plugin or the screens), and its build lists `material-icons-*`, so nothing names Phosphor before it ships. **Phosphor in `halite-ui-android`** (merged on 2026-12-07 as halite-mobile-core PR #29, c244a4e; in v0.2.0 (released on 2026-12-07)):
    - `design/icons/phosphor/`: the vendored SVGs from `@phosphor-icons/core` 2.1.1 (npm), copied as published, with its `LICENSE` (MIT, "Copyright (c) 2023 Phosphor Icons") and a `SOURCE` file;
    - `scripts/gen-icons.py`, the core's own generator, writes `HaliteIcons.kt` (Compose ImageVectors, 24 dp on Phosphor's 256 grid, each built once on first use) and `assets/halite/licences-icons.json` (kind `icons`, group "Phosphor Icons", MIT, the npm package and version, the text, and a note listing the icons that ship), in format 1 with the same text ids as the other two tools;
    - only listed icons ship, so no icon library: the first set is Vault's (the mobile design's `components.md` §10): arrow-left (mirrored for right-to-left), eye, eye-slash, gear-six, lock and plus;
    - CI runs the generator again and fails on any difference; `build-android.sh` checks the theme AAR carries `licences-icons.json`; 3 new unit tests (as reported by the app's developer);
    - **The status set** (merged on 2026-12-07 as halite-mobile-core PR #30, 21a7f3d; in v0.2.0 (released on 2026-12-07); checked against the design's `foundations/icons.md`, ux/web 6d454ea): check-circle, x-diamond, question, warning, clock, circle-half, minus-square, circle (offline) and info, each in Regular and Fill, plus circle in Bold, so `HaliteIcons` has 25 icons, each with a comment naming the status and weight it shows.
      - Weights: Fill for outcomes, Regular for ongoing or neutral states; "running" uses circle-half's Fill drawing everywhere, because Regular's hatching turns grey at 16 px. Android notification small icons use Fill, except offline, which keeps the ring in Bold.
      - **x-diamond**, drawn for Halite (the design's option B): Phosphor's diamond with x-circle's own cross, unscaled, as one outline, so the Fill twin knocks the cross out with even-odd filling. `gen-icons.py` draws it and writes `design/icons/halite/{regular,fill}/x-diamond*.svg` for review and later iOS use; `licences-icons.json` notes it as drawn for Halite from Phosphor's shapes, under the same MIT licence.
      - 3 more unit tests, one checking the Fill twin's even-odd filling and x-circle's cross (as reported by the app's developer).
      - *Not built yet, planned:* the rotating arc over "running" isn't an icon file. It comes with a shared `StatusGlyph(status)` composable in `halite-ui-android`, holding each status's colour, weight and label, which draws circle-half's Fill and adds the arc only when the system allows animations (with animations off, the still glyph, as `icons.md` and DS18 say). It arrives with the first screen that shows a job or agent status (Halite Deploy or Fleet); Vault shows no status glyphs.
    - *next* (planned): Vault switches from `material-icons` to `HaliteIcons` in the same core release as the Licences screens. iOS's HaliteUI gets the same set when the iOS work starts.
  - **Next** (planned): Halite Vault's Settings → About → Licences, which needs a core release with PR #26, PR #27 and this branch.

## Why a sign-in ended (merged on 2026-12-03)
For D65 and the design's security states (DS22, pattern 17). This is groundwork in the core for the Halite ID and CI/CD apps, done during N1; Halite Vault doesn't use it, so it has no N label. halite-mobile-core PR #18 (5 commits, the last 5c1173f), merged on 2026-12-03; the app's developer reports that `cargo test` passes and clippy is clean:
- In `halite-mobile-net`, `OidcError::SignedOut` carries a `SignOutReason`: `PasswordChanged`, `AuthenticatorChanged`, `SignedOutElsewhere`, `AccountReset`, `AccountDisabled`, `SessionExpired`, `RevokedByApp`, or `Unknown` for a missing or unrecognised reason.
- It's read from the `reason` field of a refused refresh (`invalid_grant`). Halite ID sends that field only after M2, so until then every sign-out is `Unknown` and the apps show the generic text.
- Device keys stay registered across a sign-out (D65): a test checks that the stored key still signs after a password change and a new sign-in.
- **Checking the device key:** `Api::device_key` reads `GET /api/v1/device-keys/{key_id}` and returns the key's name, when it was created and when it last signed an action, or nothing on a 404 (the key was removed, or isn't this person's). The apps call it after every sign-in and whenever they come to the front, so a removed key is set up again while the sign-in is still fresh, and the "removed" state shows before any biometric prompt (the mobile design's decision). `Api::device_keys` reads `GET /api/v1/device-keys`, newest first, for "Review phones that can deploy". On the server, both reads are merged (halite-deploy PR #43, 2026-12-03; not yet released).
- **One App Link per phone app** (matching halite-id PR #20): `Config::suite` (the client `halite-app` at `/app/callback`) is replaced by `Config::for_app(client_id, path, resource)`, which builds `https://halite-id.ensui.dev/app/<path>/callback`, and `Config::cicd_android()` for the client `halite-cicd-android` at `/app/cicd/callback`. There's no shared default any more.
- **Halite Deploy on `halite.sh`** (D69, D70; commit 5c1173f, part of PR #18): `SUITE_ISSUER` is `https://id.halite.sh`, and `Config::deploy_android()` replaces `cicd_android()`: client `halite-deploy-android`, App Link `https://id.halite.sh/app/deploy/callback`, resource `https://deploy.halite.sh`. The fake server and doc comments say Halite Deploy. The app's developer reports that `cargo test` passes and clippy is clean. Sign-in from the phone works only once Halite ID runs on `id.halite.sh` and the client is registered there; both are true since 2026-12-03 (the client `halite-deploy-android` and its App Link are configured in production; [../id/deployments/production.md](../id/deployments/production.md)). A sign-in from a phone hasn't been reported yet. The phone app will be `dev.ensui.halite.deploy` in `ensui-dev/halite-deploy-mobile` (to become `sh.halite.deploy` under D101). *Not renamed yet:* the design tokens' `cicd` app key (`HaliteApp.CICD`), which comes from the design workspace and is regenerated once the design renames it.

## The data key outside Rust (a known limit)
N0 keeps the copies of the data key outside Rust few and short-lived:
- **Android:** the key is unwrapped with `Cipher.doFinal` into an output array the app allocates. That array goes to Rust in one call and is filled with zeros right after.
- **Rust** takes the key as a `Vec<u8>` and moves it at once into a zeroizing `DataKey`, so UniFFI's buffer copy is wiped when dropped.
- **Generating a key:** Rust makes the data key and returns it once, for the native side to wrap; the native side wipes its own array.

**What can't be wiped:**
- The key returned by `new_data_key`: for a moment it exists unwiped in Rust's freed buffer (UniFFI frees its buffer without wiping it, and wrapping the key in a zeroizing type doesn't help once it's handed over) and in the JVM or Swift copy.
- A link pasted from the clipboard, or a passphrase typed into a text field, exists as a platform string before the app converts it to bytes. Those strings can't be wiped. Scanned links never leave Rust.
- On the JVM, UniFFI copies the bytes into a direct (off-heap) buffer. The garbage collector doesn't move it, but it can't be wiped, and the garbage collector may have copied the original `byte[]`.
- On iOS, `SecKeyCreateDecryptedData` returns `CFData`, which can't be reliably wiped.

These copies stay inside the app's own process. It's a small widening of the Slint app, where the key lived only in Rust's wiped memory.

**Alternative considered:** unwrapping into Rust-owned memory. That needs JNI calls from Rust again, which the native split (D49, D50) exists to remove, so it was rejected (the app's developer's call, 2026-12-01).

## Notes from the documentation review
- *Resolved:* the first draft named the core crate `halite-core`, clashing with halite-common's crate of that name. It's now `halite-mobile` (section 2).
- *Recorded:* the copies of the data key outside Rust are now a known limit, with what N0 does about them (above). It goes into the security model when N0 is built.
