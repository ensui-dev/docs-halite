# Halite Vault

**Planned (2026-12-07; D108 to D110; nothing built yet):** a web version of Halite Vault in a new `halite-vault` repository, after E8-S2, with the phone apps' repository renamed (first `halite-mobile-vault`, then `halite-vault-mobile`, D109); optional end-to-end sync through a Halite account. *Security and process points to settle before it's built:*
- a website is only as trustworthy as what the server sends each time: CSP and SRI don't protect against the origin itself serving changed code, and checking updates against signed builds works only where the browser allows (an installed PWA, or an extension); hence the page's note that the phone apps are safest;
- in a browser there's no Secure Enclave or Android Keystore: how the web app keeps its vault key at rest (for example a non-extractable WebCrypto key, or a passkey's PRF output) and what unlocks it needs deciding, and D30 as amended (the key bound to the device's screen lock) has no direct web equivalent;
- sync puts the same vault key on several devices, so a lost or stolen device needs a way to be removed and the key rotated, and the device-approval step needs the same care as Halite ID's phone approvals;
- the repository was renamed `halite-mobile-vault` (checked), then on 2026-12-07 `halite-vault-mobile` (D109 as changed; checked); pull requests cited below under either earlier name are the same repository's, and the old links redirect. GitHub redirects the old name until a new repository takes it, so creating the new `halite-vault` ends the redirect; other remotes, CI settings and links are being checked first (the `HALITE_PACKAGES_TOKEN` secret moved with the repository).

The first three points go into the developer's sync protocol design, and each goes to the owner.

**How it's built (from 2026-12-07, at the owner's request):** two developers, one for Android and one for iOS, each in its own worktree; the app's developer coordinates them, keeps the core, and passes their commits to the repository workflow.

**Renamed from Halite Authenticator on 2026-12-01** (D62, DS13). The code is renamed too, in a local commit ("Rename to Halite Vault"): the package and application ID are `dev.ensui.halite.vault`, the local repository is `~/halite/halite-vault`, and the Keystore alias is `halite-vault-key`. The iOS bundle ID will be `dev.ensui.halite.vault`. **Changing (D101, 2026-12-07):** the application ID, packages and iOS bundle ID become `sh.halite.vault`. The Android side is merged on 2026-12-07 as halite-vault-mobile PR #15, e89d4b0, tree-equal to b700df4; checked: `applicationId` and `namespace` are `sh.halite.vault` and the app's own packages move, still on core 0.2.0, whose coordinates change with 0.3.0; a device test now scrolls to "Delete all accounts and start over…", which PR #13 pushed below the fold. The app's text follows the glossary (DS11), for example "Halite Vault is locked", "Set up Halite Vault" and "Unlock Halite Vault". The internal type names `VaultStore` and `Vault` in the core aren't shown to anyone.

**Android moves to core 0.3.0** (merged on 2026-12-07 as halite-vault-mobile PR #25, 2f6eaab, the same change as 59c1fa4; CI passed, first in run 47749913958, Vault's first green run; checked against the commit): the `sh.halite` coordinates, plugin and imports at 0.3.0, and `AccountInfo`'s website fields; CI reads the core with the `HALITE_PACKAGES_TOKEN` secret instead of `GITHUB_TOKEN`, and drops `packages: read` (D104). CI ran the tests, lint and the release build against the published 0.3.0 through the secret.

**Android catches up, and D30 as amended** (merged on 2026-12-07 as halite-vault-mobile PR #38, 33d8607 (from 661f959 to 3728c07, nine commits); checked against the commits):
- the swipe Edit has the pencil with its word; Edit has the optional Website field (DM26); the scanner uses the core's `scanFrame` and says "That QR code isn't a two-factor setup code." after a few seconds;
- Edit shows the code with Copy code, Save at the bottom, a guard when leaving with changes, and Delete; with Hide codes on, its big code has Show like the rows;
- Restore shows the chosen file's name and date, the passphrase with show/hide, and the damaged-copy line;
- Settings has Back up now ("Last backup…") and an About section;
- **D30 as amended (DM29):** the vault key is made with `setInvalidatedByBiometricEnrollment(false)`, still needing a fingerprint, face or the screen lock for each use, so removing the screen lock still loses it. A change is noticed with a "canary": a second key that guards nothing and *is* invalidated by an enrolment change, checked before the prompt. After a change the unlock takes the screen lock only, then the one-time banner shows; a cancelled unlock keeps the change pending. A vault from before the canary gets one, with nothing counted as changed. All of DM29's copy is in;
- Start over goes straight to setup without a stale error; dates are in English with the phone's region (with the mobile design for review);
- checked by the owner on the Android test phone (as reported): the camera scanner adds a real setup code and shows the notice for other QR codes, and the "Backup saved" warning screen is right. *The fingerprint-change path can't be tried there:* that phone has no biometric hardware. It is covered by unit tests only, and the owner merged it without a device check.

**Android: core 0.3.1 and Check backup file** (merged on 2026-12-07 as halite-vault-mobile PR #41, e3a18ee (from 136c071 and b893d7b); checked against main): `coreVersion` 0.3.1; the top bar uses the core's `MagnifyingGlass` and `DotsThreeVertical` icons, and the app's own copies are deleted; the Gradle project is renamed `halite-mobile-vault`, with the Keystore key alias unchanged so existing vaults still open. **Check backup file**, as on iOS (`vault.md` §7a): a Settings row under the screen-lock note; Restore's file line, passphrase with show/hide, error sentences and damaged-copy hint; the core opens the backup read-only and compares it with the phone by setup key (`openBackup`, `Vault.checkBackup`); the result says the passphrase works, then how the accounts compare, with [Back up now] when some are missing. Nothing on the phone changes: a check doesn't count as a backup for the reminder, and the passphrase bytes are wiped.

**Android: the empty-backup line and the scanner's torch** (merged on 2026-12-07 as halite-vault-mobile PR #46, be53954 (from bf5fd95 and 45529d1)): an empty backup names what it lacks, as on iOS (`vault.md` §7a); the scanner gets a torch toggle, with a stand-in icon until a core release carries the Flashlight icon (halite-core-mobile #45, merged).

**Android: quick actions, and rows at large text** (merged on 2026-12-07 as halite-vault-mobile PR #50, e9b0487, from 4cfb504 and 3078647): long-pressing the icon offers "Scan a QR code" (only with a camera) and "Search accounts", as on iOS (#49), both behind the lock; with no vault to open, the app just opens there. They're published as dynamic shortcuts, so Scan can depend on the camera. Along the way, where to go after unlocking is one shared state, so a backup reminder tapped while the app is open now acts at once. At large text, the code, its next code and Show move under the names when they don't fit on one line (mirrored right to left); rows stay at least 72 dp tall, and Show/Hide gets a 48 dp target.

**Android on core 0.3.3** (merged on 2026-12-07 as halite-vault-mobile PR #51, 74647f6, from 1c8d415, after PR #50; checked: `coreVersion` 0.3.3, and `AppIcons.kt` is gone from main): the torch uses the core's Flashlight icons, and the app's own `AppIcons.kt` is deleted; core 0.3.3's parser limits now apply, so a setup link with an issuer or account over 1024 bytes, or a secret over 256 bytes, is refused when it's read. CI passed on PR #50.

**Android on core 0.3.4, and the new names** (merged on 2026-12-07 as halite-vault-mobile PR #55, 91141bd, from 9f6d05c and 3a124c0; CI passed on its second attempt (run 47817619147); the first failed because Gradle couldn't resolve the Compose compiler plugin `org.jetbrains.kotlin.plugin.compose` 2.4.21 (checked in the run log); halite-vault-mobile PR #57 (merged on 2026-12-07 as 735fbd1) makes CI keep Gradle's downloads between runs, to stop those failures; checked: `coreVersion` 0.3.4, the core's packages fetched from `ensui-dev/halite-core-mobile`, and `rootProject.name` "halite-vault-mobile"): the first commit (9f6d05c) moves to core 0.3.4 and gives the Scan and Search quick actions their own icons; the second (3a124c0) follows the two repository renames (D109 as changed) in the build files, CI and the README.

**Android: one version from a root `VERSION` file, and the core's version in About** (D116 and D117; merged on 2026-12-07 as halite-vault-mobile PR #56, 6cb3468, from 88ecdb8 (first 6a9c238); checked: `VERSION` holds `MARKETING_VERSION = 0.2.0` and `CURRENT_PROJECT_VERSION = 2` in Xcode's xcconfig syntax, so iOS can read the same file; Gradle sets `versionName` and `versionCode` from it and stops the build if either is malformed): Settings → About shows "Halite Vault 0.2.0 (2)" with "Core 0.3.4" below, and a long press copies both. The device tests passed, 17 of 17, as reported by the app's developer. *Still to check:* that wording against the mobile design's copy (D117), and iOS reading the same file.

**Android at 200 % text, and Add account and the scanner** (merged on 2026-12-07 as halite-vault-mobile PR #62, 7f7eb2e, and PR #63, a2df4ca, which was stacked on it): every screen scrolls at 200 % text, so no button is cut off; Add account and the scanner follow the Android layout in the design's `vault.md` §4.

**Android: the last fixes from the design audit** (merged on 2026-12-07 as halite-vault-mobile PR #66, f613bd2, from 14bc2f3; as described in the pull request): deleting a single account uses the design's wording for one; no countdown when there are no accounts; an invalid secret key's error sits under its field; the Settings rows follow the design's order. The device tests passed 20 of 20 on the M500, as reported by the app's developer. With #62, #63 and core PR #54, it closes the 12 items an audit against the design's `vault.md` found, as reported by the app's developer.

**Android: the release build crashed at launch** (fixed, merged on 2026-12-07 as halite-vault-mobile PR #67, 3ce456b, from a8a22d9; as described by the app's developer): in minified release builds, R8 dropped Room's `WorkDatabase` constructor, so the app crashed when it started; a keep rule fixes it. Debug builds and the device tests didn't show it, so the app's developer plans a black-box test of the release build on the device before each release. Also planned at the time: `singleTop`, so shortcuts and the backup reminder don't open a second copy of the app; and core 0.3.5.

**Android: one app instance** (merged on 2026-12-07 as halite-vault-mobile PR #69, 4af3461, from 6bc6b4a; as described in the pull request): tapping a launcher shortcut or the backup reminder while Vault was open could start a second copy of the screen, each with its own auto-lock observer. `MainActivity` is now `singleTop`, so the shortcut or reminder reaches the open app through `onNewIntent`, and the auto-lock observer is removed in `onDestroy`, so none outlives its screen. A new device test, `SingleInstanceTest`, fails without the fix; as reported, the device tests pass 21 of 21 on the M500, and the shortcuts and reminder were tried by hand from the background and from a cold start.

**Android on core 0.3.5** (merged on 2026-12-07 as halite-vault-mobile PR #70, 87f831e, from fb4a26c; checked: the default `coreVersion` and the licences plugin move from 0.3.4 to 0.3.5): brings the design's wording for link errors and licence notices that list only the crates the app ships.

**Android scanner: a dismissed camera dialog** (fixed, merged on 2026-12-07 as halite-vault-mobile PR #71, 4e57b92, from 630229d; as described in the pull request): dismissing Android's camera permission dialog with Back was treated as a refusal, so the scanner could stop offering "Allow camera". `CameraAccess.kt` now tells a dismissed dialog from a refusal, and a first refusal from a permanent one (refused twice), when the way forward is Settings; four new unit tests.

**iOS: quick-action glyphs, banners at accessibility sizes, core 0.3.5** (merged on 2026-12-07 as halite-vault-mobile PR #72, 6e6096d, from 11d8d0d; as described in the pull request): the Home Screen quick actions Scan and Search use the design's glyphs, generated as SVG from HaliteUI's paths by `ios/scripts/quick-action-icons.py`; the banners on Accounts stack vertically at the largest accessibility text sizes, after the AX5 screenshot test caught them breaking words, with a new UI test for that layout. `ios/CORE_VERSION` moves to 0.3.5 (checked) and `ios/CORE_SHA256SUMS` is pinned from the v0.3.5 release's digests. With PR #70, both apps are on core 0.3.5. As reported: `swift test` passes (56 tests), and the simulator build and both UI tests pass.

**Android: a release check before each release** (merged on 2026-12-07 as halite-vault-mobile PR #73, 0e870cc, from 4be37e6; as described in the pull request): the check that would have caught #67's crash. A `minified` build type uses the release build's R8 pass and keep rules, signed with the debug key and not debuggable, and installs as `sh.halite.vault.minified`, beside any real Vault; `scripts/release-check.sh` refuses to run if that app is already installed. A separate test APK drives it with UI Automator through setup, the vault and the main screens; the person running it answers the phone's confirm-it's-you prompts with the phone's PIN, so no PIN is in the repository. It needs a real phone, so it is run by hand before each release, not in CI.

**iOS: fixes from the audit against the design** (merged on 2026-12-07 as halite-vault-mobile PR #74, 03ca390, from d65b9c4; as described in the pull request): the lock screens, the empty Accounts screen and the Accounts details; details in Add, Back up, Restore and Settings (an invalid key's error under its field, Try again after any failure, Choose another file, the merge result announced politely to VoiceOver, Delete all for a one-account vault); and the mobile design's answers from the audit (mobile 26ee67c, checked): **Paste only fills the field**, so the person sees the link before tapping Add, where it used to add the account at once; editing with unsaved changes shows Cancel, which asks before discarding, and so does VoiceOver's escape gesture; Delete is a plain button and only its confirmation looks dangerous; the header no longer overlaps at the largest text size; and the AutoFill sheet gains its locked, empty and key-lost states.

**iOS: actions that reach a locked vault** (merged on 2026-12-07 as halite-vault-mobile PR #75, a53074f, from e03ebec; as described in the pull request): per the design, Vault never shows a "Halite Vault is locked." message. If the vault locks underneath an action, for example by auto-lock with a sheet open, the action is dropped without a message, since the lock screen is already up; the person repeats it after unlocking. With the lock screen up, the UI can't reach these guards, so there is no device check.

**Both platforms now have** the amended D30 key rule (DM29), Check backup file, the camera scanner and core 0.3.1, and the repository has the MIT licence (halite-vault-mobile PR #37, 67a30e8). Main is e3a18ee.

**Android rows, top bar and buttons** (merged on 2026-12-07 as halite-vault-mobile PR #33, 71ca9fe, replacing PR #27, which the owner closed: the same changes, with the core's `sh.halite` imports; checked against the commits):
- the locked screen uses pattern 17's wording, with "Locked after 1 minute away.";
- a secondary button (a `borderStrong` outline and an `actionPrimary` label) replaces Material's defaults, which were dim on dark; a device test checks 4.5:1 for the label and 3:1 for the outline;
- rows get a long-press menu (Copy code, Show code, Edit, Delete…), a swipe that reveals Edit and stays, `vault.md` §5's delete confirmation, and TalkBack custom actions; the Edit/Done mode is gone;
- the top bar's Search turns it into the search field, and Back closes and clears it; the "More options" menu has Lock now and Settings (the two icons are the app's own until it takes core PR #43);
- with Hide codes on, a tap copies without showing, and Show reveals one code for 10 seconds;
- *next for Android:* core 0.3.0's pencil icon, the website field, the scanner messages, and Edit, Restore and Settings.

**Android screens and copy** (merged on 2026-12-07 as halite-vault-mobile PR #23, 3684579, from 4503db5 to 6a7f77c; checked against the commits):
- the welcome copy (`vault.md` §1), with [Get started] / [Restore from backup file] and "Waiting for you to confirm…";
- pattern 17: no screen lock, where [Open settings] opens the security settings and the screen clears by itself on return once a lock is set; and key lost, "Halite Vault can't open your accounts", with [Restore from backup file] as the main action;
- the backup banner, the Settings backup row and the reminder notification share one sentence with the count ("2 accounts aren't…", "1 account isn't…", "Recent changes aren't in your backup yet.");
- no search results says "No accounts match “x”." with [Clear search];
- copying a code shows "Copied" with a check in the row for 2 seconds, in place of the account line, with the code still visible (pattern 11), instead of a snackbar; with a haptic, and TalkBack announces it once;
- *not yet:* Restore, with `vault.md` §7's second-failure detail line, in both apps.

A standalone authenticator for Android (iOS later): no server, no network, its own encrypted vault (D51, D52). It's the first native mobile app, N1, matching the Slint app's M1 ([../../app/](../../app/)), on the shared Rust core ([../01-core-plan.md](../01-core-plan.md)).

**Status (2026-12-03): merged, halite-vault-mobile PR #1 (b29c994 on main); the device UI tests passed on the phone.** The GitHub repository `ensui-dev/halite-vault` (D62) was created on 2026-12-02, private and squash-only. Its `main` was seeded with the first N1 commit, bc736bc (the owner's choice; it still carries the old name, Halite Authenticator), and PR #1 (12 commits) added the rest, including the rename to Halite Vault and pointing the core package URL at `halite-core-mobile`. The commits cited below were on that pull request's branch. **Next:** the approved step 8 screens (DS30), below.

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
- **Not yet tested:** (*deferred on 2026-12-07:* the owner put off the TalkBack and VoiceOver passes and the Android test of a fingerprint change until later; they stay open but don't block releases; as reported by the app's developer; confirmed by the owner to the repository workflow directly)
  - a TalkBack pass, and a VoiceOver pass on iOS;
  - sharing a backup through the share sheet;
  - starting over;
  - a new biometric enrolment invalidating the key (the "key lost" screen). The M500 has no fingerprint sensor ([../../app/03-security-model.md](../../app/03-security-model.md)), so this needs another phone. Removing the screen lock should also lead there: Android documents that keys requiring user authentication are irreversibly invalidated when the secure lock screen is disabled (`KeyGenParameterSpec.Builder.setUserAuthenticationRequired`). The app then gets `KeyPermanentlyInvalidatedException` or finds no key, and both show the "can't be opened" screen. *Documented by Android, not yet tested on the device:* testing it would also invalidate other apps' protected keys on that phone, so it's the owner's call.

## Build
- A native Jetpack Compose app, package `dev.ensui.halite.vault`, minSdk 30 (D32), targetSdk 36.
- It depends on `halite-core-android` 0.1.0-dev, built locally into `~/.m2`. The core's first release, v0.1.0, came out on 2026-12-03 on GitHub Packages (D58). The switch to it merged on 2026-12-06 as halite-vault-mobile PR #2 (47060c3): the default core version is 0.1.0, and `-PcoreVersion` still overrides it. The app's developer reports that the unit tests, lint and the build pass.
- The suite's Compose theme, `HaliteTheme(HaliteApp.VAULT)` from `halite-ui-android` ([../01-core-plan.md](../01-core-plan.md)), generated from the approved design tokens (DS21, [../../suite/design-system.md](../../suite/design-system.md)). Code rows use the type role for codes (monospace, tabular digits).

## Accessibility
The accessibility rules (DS20), committed in the local repository (b6e942f):
- each code row reads as one sentence, with the digits spelled out and "changes in N seconds";
- "Copy code" and "Show code" as custom accessibility actions;
- "Copied" is announced, with a confirm haptic;
- screen titles are headings; status text is a polite live region; the countdown bar stays silent;
- after an auto-lock the app says "Locked after 1 minute away.";
- Compose UI tests with Android's accessibility checks, run on the device against the real core.

**Second device test (2026-12-02),** on the HiBy M500 (Android 14), as reported by the app's developer:
- Both Compose UI tests pass on the phone: the required first backup, and search, edit, lock and unlock with the accessibility checks. The fix needed was in the tests only (18de2d6).
- The launcher icon, the light and dark splash screens and the backup reminder (status bar and notification shade) look as designed.
- The white frame around the icon on the M500 comes from that launcher's own icon theme; the adaptive icon itself is correct (the mobile design's check).
- *Not checked:* themed icons, because this phone's launcher themes only the home screen. That's left for a Pixel-style launcher or the iPhone.
- A screen-reader pass by a person (TalkBack) is still to do; the automated checks don't replace it.

## Backup reminder (mobile design decision DM9)
- A local notification (Halite Vault has no server), on by default, at most once a month, and only when accounts changed since the last backup and that backup is over 30 days old: "Back up Halite Vault" / "2 accounts aren't in your backup yet." It never names accounts.
- A daily WorkManager check runs while the vault is locked, so the app keeps a small state outside the vault: when the last backup was saved, which account IDs it held (numbers, never names or secrets), and how many aren't in it. It lives in private preferences, outside Android's backups.
- Saving or restoring a backup resets it. Notification permission is asked when the first backup is saved, not at first launch. Tapping the reminder opens the backup screen after unlocking. Settings has a "Backup reminders" switch.
- **Asking for notifications, once** (the design's `vault.md` §9; merged on 2026-12-06 as halite-vault-mobile PR #5, 1f66fb4): after the first backup is saved, while reminders are on and notifications aren't allowed (Android 13 and later), Vault shows a sentence before the system prompt: "Get a reminder when accounts aren't in your backup?" / "Halite Vault reminds you at most once a month." with [Turn on reminders] and [Not now]. Only [Turn on reminders] opens the system prompt, and the screen closes only once the prompt is answered (before, the screen closed while the prompt was still open, a risk the documentation review raised). It's asked once, whatever the answer. When reminders are on but notifications are off for the app, Settings shows "Notifications are off for Halite Vault." with [Open settings], checked again each time the screen comes back. The app's developer reports 16 of 16 unit tests (with the new `remindersAreOfferedOnceAndOnlyWhenNeeded`), lint and the build passing against core 0.1.0. Checked by hand on the M500 on 2026-12-06, on a fresh install of PR #5's debug build: the sentence appeared after the first backup, word for word; [Turn on reminders] opened the system prompt, and allowing it went on to Accounts; with the permission taken away, Settings showed the line about notifications being off; a second backup didn't ask again.
- Merged in halite-vault-mobile PR #1 (b29c994; first committed as 7d9ac7f, with the settings hint from the design review in f247ed4), with unit tests for the rules and the text.

## Icons and splash
- The app icon, adaptive icon and notification icon come from the working "va" monogram on a flat tile (DS25; b866aaa, from the mark sources in the mobile core, halite-core-mobile PR #17).
- The splash screen uses the page surface colour, and the reminder icon is tinted with the tile colour (42ca2f6).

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
  - empty (no accounts yet): one primary action, "Add an account"; the floating add button appears only once the first account exists, so the screen doesn't offer the same action twice (DS22 pattern 1, DS23 pattern 9; Android's accessibility checks had flagged the duplicate label; 39f91c4, its UI test passing on the M500);
  - add: paste, or scan with CameraX at about 1280×720;
  - edit and delete;
  - backup: through the system file picker (D33), or shared through a `FileProvider` (not exported; temporary grants only);
  - settings.
  - Predictive back is on.

## Step 8 screens (merged on 2026-12-06, halite-vault-mobile PRs #3 to #5)
Approved by the owner on 2026-12-03 (DS29, DS30; the mobile design's DM10–DM15). Branch `feat/vault-dm10-15`, rebased onto main 47060c3 (halite-vault-mobile PR #2, core 0.1.0 from GitHub Packages, merged on 2026-12-06), with `feat/vault-restore-merge` and `feat/vault-reminder-ask` stacked on it. All three ran on the M500 (Android 14) on 2026-12-06 and merged that day as PR #3 (`feat/vault-dm10-15`, merge fd4c0af), PR #4 (`feat/vault-restore-merge`, 1c65524) and PR #5 (`feat/vault-reminder-ask`, 1f66fb4); main's content equals the tested top branch, 2b40ad0; the commits below are the rebased ones. As reported by the app's developer:
- **015c5f5:**
  - codes in the default font, semibold, with tabular figures (DS29);
  - the next code shown in the last 5 seconds (DM10);
  - letter tiles for accounts (DM11);
  - "Delete <service> instead", for example "Delete GitHub instead" (DM12; the wording changed in 1ba90f9, because Vault entries are deleted and the button names the service, DS11);
  - typing "delete" to delete all accounts, from a new Settings row and on the key-lost screen (DM14);
  - the "Accounts" layout, with an extended "Add account" button and the new empty state (DM15);
  - a new "Enter a setup key" screen, which builds an `otpauth` link and adds it through the same checked path as a scanned or pasted link.
- **b2cad8d:** the icons, generated again from the new working marks (DS27's marks, design commit c142739).
- **6901c19, found on the M500:** the extended "Add account" button had no accessible name on the device, because the icon-and-text version of the button hides its text inside an expand animation, so TalkBack and the interface tests found no name. It now uses the version that takes its content directly, so the icon and label are always there.
- **Tests:** on the top branch, 16 of 16 unit tests, lint, the build, and the 4 interface tests on the M500 pass; the lower branches also passed on the device before the rebase. The system file picker can't be driven by the tests, so the app's developer checked saving through it by hand on the M500 on 2026-12-06 (twice, both saved). A person still owes the TalkBack pass.
- **The passphrase acknowledgement** (the design's `vault.md` §6, step 3; merged on 2026-12-06 as halite-vault-mobile PR #7, ff87f7b): the backup screen shows "Halite Vault can't recover this passphrase. Keep it somewhere safe." with an "I've saved it" checkbox row (one toggleable row, announced as a checkbox). [Save to a file] and [Share…] turn on only once it's ticked, and changing either passphrase field unticks it (the app's developer's choice, confirmed by the mobile design and added to `vault.md` §6 on its mobile branch). So the warning isn't said twice, the intro now ends "You'll need it to restore." The hand check on the M500 found this row missing. The app's developer reports 16 of 16 unit tests, lint, the build and the 4 interface tests on the M500 passing.
- **The rest of the backup screen** (`vault.md` §6; merged on 2026-12-06 as halite-vault-mobile PR #8, 0b5cabe). It closes the gaps the documentation review found in steps 1 and 2:
  - step 1: "Saves an encrypted copy of your accounts. Keep it somewhere other than this phone.", and on the first backup "This is needed once, now: …";
  - step 2: "Passphrase" and "Passphrase again", each with show/hide; a live "8 of 12 characters" while the passphrase is short; "The two passphrases don't match." under the second field once it's as long as the first;
  - step 4: [Save to a file] and [Share…] turn on only when the passphrase is long enough, both match and the box is ticked;
  - outcomes: "Backup saved" / "<the file's name>, 3 accounts." [Done]; "Backup handed to Share" / "Check it arrived where you sent it: Halite Vault can't tell." [Done]; a failed write says "Couldn't save the backup: the place you chose didn't accept the file." and the button reads [Try again];
  - the reminders offer now shows over the outcome screen; on the required first backup, Back says "Your first backup is needed before you go on." [Back up now];
  - the app's developer reports 17 of 17 unit tests, lint, the build and the 4 interface tests on the M500 passing, and a hand check on a fresh install through the real file picker.
- **1ba90f9:** the DM12 wording above.
- **b458007, dfc6463, 3d7e3ac and 7df1bbd** (halite-vault-mobile PR #4): restoring from Settings adds a backup's new accounts (DM13).
  - Settings gets the row "Restore from backup file", "Adds the accounts from a backup file."
  - The restore screen reads the backup, then calls the core's `mergeBackup` (core v0.1.0; halite-core-mobile PR #23, see [../01-core-plan.md](../01-core-plan.md)). An account with the same setup key is skipped, whatever its names. The screen then says what happened, with "Done": "Added 2 accounts. 1 was already here.", "Added 1 account.", "That account was already here." or "All 4 accounts were already here."
  - A backup with no accounts (possible, for example one saved after deleting every account) says "This backup has no accounts." (dfc6463, with a test; it first read "All 0 accounts were already here.", a gap the documentation review found).
  - **Confirmed by the mobile design**, with two changes (3d7e3ac): "Done" goes to Accounts, where the accounts just added are highlighted (pattern 14, as changed by the mobile design in 7df1bbd: an `accent.subtle` tint that fades out over 2 s from the start, with decelerating easing, and over 100 ms with animations off; first built as `primaryContainer`, held 1.5 s then faded over 1 s). The mobile design kept this 2 s tween, because the highlight is a timed fade rather than a state change (`motion.state` is a spring with no duration). It proposed a shared token, which the design workspace adopted as `motion.transition.highlight` (2000 ms, decelerating `cubic-bezier(0, 0, 0, 1)`; with reduced motion the highlight stays 2 s, then goes in a 100 ms colour change). Vault now follows it (27ed68c, on `feat/vault-restore-merge`): the token's curve instead of (0, 0, 0.2, 1), and with animations off it holds full colour for 2 s, then clears in 100 ms. The app's developer reports 15 of 15 unit tests, lint and the build passing against core 0.1.0. It switches to the core's `HaliteMotion.highlight` once a core release includes it ([../01-core-plan.md](../01-core-plan.md)). When nothing is new, Accounts looks as it was. The intro reads "Choose a backup file, then enter its passphrase. Accounts already on this phone aren't added twice." The same highlight marks an account just added by a setup link or QR code (the mobile design's "just added"). The unit test `restoringFromSettingsAddsWhatIsNew` checks which accounts are highlighted.
  - A failed merge keeps the read backup, so the person can try again (the core's fix 68a316f).
  - Tests: 2 new unit tests (`restoringFromSettingsAddsWhatIsNew`, `mergeSentences`); lint, the build and the interface tests' compile pass against core 0.1.0 from GitHub Packages (reported by the app's developer).
- **Not yet:** more options on "Enter a setup key" (8 digits, 60 seconds, SHA-256/SHA-512) and a countdown per row for 60-second codes need the core's code settings (merged on 2026-12-06 as halite-core-mobile PR #24, f5f18f2; Vault can use it once a core release includes it).

## On core v0.2.0 (merged on 2026-12-07 as halite-vault-mobile PRs #9 to #13)
A stack of pull requests on core v0.2.0 (released 2026-12-07), merged in order; main (a7a4cd2) has exactly the top pull request's content. Each commit was checked, and the screens against the design. Vault's CI can't read the core's packages until the owner grants halite-vault read access to them (see CI below):
- **Settings → Licences** (halite-vault-mobile PR #9, e2ba927, which also moves Vault to core 0.2.0): a row "Licences", "The open-source software in Halite Vault.", opens the core's shared list (halite-core-mobile PR #28): Icons (Phosphor · MIT), then the Rust libraries, then the Android libraries from the core's Gradle plugin `dev.ensui.halite.licences`, which Vault now applies. A row opens its text; Back goes up one level (text → list → Settings → Accounts), checked by hand on the M500.
- **Phosphor icons** (same commit): ArrowLeft, Lock (32 dp on the lock screen), GearSix, Plus, and Eye/EyeSlash from `HaliteIcons` (PR #29) replace `material-icons-extended`, which is gone; the release APK is 6.8 MB. This closes DS19's Phosphor gap for Vault ([../01-core-plan.md](../01-core-plan.md)).
- **CI** (PR #10, 1cc79b2): unit tests, lint, and the debug and release builds on pull requests and on main. It read the core's packages with `GITHUB_TOKEN`, which can't work: Maven packages on GitHub can't grant another repository access. From the pull request moving to `sh.halite` 0.3.0 it uses the repository secret `HALITE_PACKAGES_TOKEN` instead (D104 as amended). **CI's first run, on main after the stack merged, failed:** it couldn't resolve the core's Gradle plugin `dev.ensui.halite.licences` 0.2.0 from GitHub Packages, most likely because the owner hasn't yet granted halite-vault read access to the core's packages (and the same grant will be needed on the new `sh.halite` packages from core 0.3.0, D101). None of the five pull requests was checked by CI. **D104 (2026-12-07, amended):** Vault's CI uses only the `sh.halite` packages from core 0.3.0, never the old `dev.ensui` ones, read with the `HALITE_PACKAGES_TOKEN` secret (added on 2026-12-07); its first chance to pass is the pull request moving to `sh.halite` 0.3.0. Vault's open pull requests stay red until then.
- **The just-added highlight** (PR #11, 805c2a8) uses the core's `HaliteMotion.highlight` token; the behaviour is unchanged.
- **More options and 60-second countdowns** (PR #12, d14ecdf; checked against the design's `vault.md` §2 and §3, mobile branch): "Enter a setup key" has "More options", collapsed with a summary like "6 digits, every 30 s, SHA-1"; opened, it shows segmented choices for Digits (6 or 8), Changes every (30 or 60 seconds) and Algorithm (SHA-1, SHA-256, SHA-512), and only values other than the defaults go into the setup link. Under the title, "Codes change in 12 s" (in `warning` for the last 5 s) follows the period most accounts use, a tie going to 30 s; rows on another period show their own "Changes in 47 s", and each row's spoken sentence gives its own time. Checked on the M500 with a 60-second, 8-digit account next to a 30-second one; 2 new unit test classes (as reported by the app's developer). This closes the "Not yet" above once merged.
- **Settings: Appearance, Hide codes and Auto-lock** (PR #13, 1b4f088 and 6c1af03; uses halite-core-mobile PR #33, in v0.2.0; checked against the design's `vault.md` §8 and §10, mobile branch): Appearance (System, Light, Dark), applied at once; Hide codes, "Shows codes only when you ask. Useful when others can see your screen.", where the whole row is the switch and turns on the hidden-codes list that already existed; Auto-lock, "Locks after 1 minute away.", as information (suite D31). Both settings are kept on the phone. "Codes change in 5 seconds" is announced once per cycle (§10). The device tests' accessibility check found that announcement's live region had an empty label outside the last 5 seconds; 6c1af03 makes it exist only during them, and all 4 device tests pass against the published core 0.2.0. The top of the stack builds against core 0.2.0, and the release APK carries all three notices files (as reported). Checked on the M500: Dark survives a restart, and Hide codes hides every row (as reported by the app's developer).
- **The release build uses the core fix in halite-core-mobile PR #32** (in v0.2.0, [../01-core-plan.md](../01-core-plan.md)): R8 failed on JNA's AWT helpers, with core 0.1.0 too.

## Security choices
- **Screenshots and the Recents preview are blocked** (`FLAG_SECURE`).
- **No `INTERNET` permission:** Halite Vault never goes online.
- **Nothing leaves through Android's backups or device transfer** (`allowBackup="false"` and `data_extraction_rules`). The encrypted export is the only backup.
- **Permissions:** `USE_BIOMETRIC` is declared (the Slint app's first device test found it missing, halite-app PR #16). `CAMERA` is asked for only when the scanner opens, and the camera is optional.
- **The core's limits apply:** see [../01-core-plan.md](../01-core-plan.md), "The data key outside Rust".
