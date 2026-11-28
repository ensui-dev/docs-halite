# Halite app: phase 0, UI prototypes

Status: in progress, 2026-11-28. Owned by the **halite-app-dev** session (the app only; Halite ID, CI/CD and halite-common stay with halite-dev). Repository `~/halite/halite-app`, local only so far (`main` 232b181); not on GitHub yet.

## Goal
Decide the app's UI stack (suite decision D21) before milestone M1: build **the same small authenticator in Slint and in Dioxus**, measure both on Android (APK size, cold start, memory, scrolling smoothness), check what each needs for iOS, compare, and let the owner choose.

## Shared core (built)
`crates/halite-app-core`, used by both prototypes so they differ only in their UI code:
- **otpauth import:** parses `otpauth://totp/…` links: `issuer:account` labels with percent-decoding; the `issuer` parameter wins over the label; the base32 secret must be at least 80 bits.
- **Supported codes:** TOTP with SHA-1, 6 digits, 30-second period, which is what Halite ID's authenticator setup (halite-auth) issues and what nearly every service uses. HOTP, other algorithms, other digit counts or periods, bad secrets and malformed labels are each refused with their own message.
- **Accounts:** an in-memory list (add, duplicates refused, remove); codes shown as `123 456` with the seconds left; a 200-account demo set for scrolling tests; secrets never appear in debug output.
- **Tests:** 4, including the RFC 6238 SHA-1 test vectors.
- Workspace rules as in the other Halite repositories (unsafe code forbidden, clippy pedantic, cargo-deny copied from halite-cicd); halite-common pinned to abd47b5 (`v0.2.0`).

## The two prototypes (being built)
`prototypes/slint` and `prototypes/dioxus`, each its own workspace, with the same three screens:
- **Codes:** the list with one shared countdown bar.
- **Add:** paste an `otpauth://` link (QR scanning stubbed for now).
- **Settings:** theme, hide codes until tapped, load 200 demo accounts, About.

Colours come from halite-ui. Not committed yet; the first builds were running on 2026-11-28.

## Tooling and environment
| | |
|---|---|
| Android SDK | `~/Android/Sdk`: platform 36, build-tools 35 and 37, NDK r29 (adding r30, which Slint's prebuilt Skia needs). The owner accepted the Android SDK licence. |
| Slint builds | cargo-apk2 1.5.0 |
| Dioxus builds | `dx` 0.7.11 (prebuilt release binary, SHA-256 checked) |
| Test device | a HiBy M500 Android music player (DAP), not a phone |
| Emulator | can't run until VT-x is enabled in this laptop's BIOS (the owner's action) |
| iOS | to be checked for both stacks; builds planned on GitHub's macOS runners (suite decision D22) |

## Licences
From each project's own documentation, not legal advice; to be confirmed before the stack is chosen:
- **Slint:** GPLv3, the Slint Royalty-free License 2.0, or a commercial licence. The royalty-free licence covers closed-source mobile apps if the app shows the `AboutSlint` widget (or a badge on a public download page) and doesn't expose Slint's APIs. The Slint prototype shows `AboutSlint` in Settings.
- **Dioxus:** MIT or Apache-2.0.

## Measurements
To be filled in when both prototypes run on the device: APK size, cold start, memory, scrolling with 200 accounts, and iOS notes.
