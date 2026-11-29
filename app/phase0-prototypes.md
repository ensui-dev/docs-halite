# Halite app: phase 0, UI prototypes

Status: done, 2026-11-29. **Slint chosen** (decision D28). Owned by the **halite-app-dev** session (the app only; Halite ID, CI/CD and halite-common stay with halite-dev). Repository `~/halite/halite-app`, local only so far (`main` 3c4ef13); not on GitHub yet. Full write-up with method: `prototypes/RESULTS.md` in that repository; raw measurements in `prototypes/results/`.

## Goal
Decide the app's UI stack (suite decision D21) before milestone M1: build **the same small authenticator in Slint, in Dioxus, and (added at the owner's request) in Tauri 2.13 with a Leptos 0.8.23 WebAssembly interface** (the native Rust core sits behind IPC; the page only ever receives codes, never secrets), measure both on Android (APK size, cold start, memory, scrolling smoothness), check what each needs for iOS, compare, and let the owner choose.

## Shared core (built)
`crates/halite-app-core`, used by both prototypes so they differ only in their UI code:
- **otpauth import:** parses `otpauth://totp/…` links: `issuer:account` labels with percent-decoding; the `issuer` parameter wins over the label; the base32 secret must be at least 80 bits.
- **Supported codes:** TOTP with SHA-1, 6 digits, 30-second period, which is what Halite ID's authenticator setup (halite-auth) issues and what nearly every service uses. HOTP, other algorithms, other digit counts or periods, bad secrets and malformed labels are each refused with their own message.
- **Accounts:** an in-memory list (add, duplicates refused, remove); codes shown as `123 456` with the seconds left; a 200-account demo set for scrolling tests; secrets never appear in debug output.
- **Tests:** 4, including the RFC 6238 SHA-1 test vectors.
- Workspace rules as in the other Halite repositories (unsafe code forbidden, clippy pedantic, cargo-deny copied from halite-cicd); halite-common pinned to abd47b5 (`v0.2.0`).

## The three prototypes
`prototypes/slint`, `prototypes/dioxus` and `prototypes/tauri` (its generated Android project committed), each its own workspace, with the same three screens:
- **Codes:** the list with one shared countdown bar.
- **Add:** paste an `otpauth://` link (QR scanning stubbed for now).
- **Settings:** theme, hide codes until tapped, load 200 demo accounts, About.

Colours come from halite-ui.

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
On the test device: HiBy M500, Android 14, SM6225 (Snapdragon 680 class), 3.7 GB RAM, 720×1280 at 60 Hz, system WebView 113 (from 2023, not updated through Play), Japanese locale, Gboard. arm64 release builds. As measured by halite-app-dev; the documentation session checked the figures against `prototypes/RESULTS.md`.

| | Slint | Dioxus | Tauri + Leptos |
|---|---|---|---|
| APK size | 6.94 MB | **3.38 MB** | 6.02 MB |
| **Content on screen** (screen recording, median of 5) | **348 ms** | 840 ms | 820 ms |
| Android "first frame" (`am start -W`, median of 7; flatters WebView apps) | 194 ms | 371 ms | 242 ms |
| First launch after install | 1.5 s | 3.1 s | not measured separately |
| **Memory**, total PSS incl. the WebView renderer (isolated, median of 3 rounds) | **59 MB** | 209 MB | 216 MB |
| Scrolling 200 accounts (10 drags): median fps | 60 | 60 | 60 |
| … janky frames (> 1.5 vsync) | 1.9% | 1.5% | 1.4% |
| … p99 frame time | 33 ms | 83 ms | 33 ms |
| … dropped frames | 18 | 37 | 31 |

With another WebView app running, the WebView apps' memory reads about 150 MB, because shared pages are split between them.

## Findings on the device
- **Codes:** correct in all three, checked against the laptop across 30-second boundaries. (The Tauri prototype first showed stale codes because a Leptos effect on a derived value didn't re-run; fixed by refreshing from the clock timer.)
- **Dark mode:** Slint and Tauri follow the system out of the box; Dioxus needed a theme setting (dx's default Android theme is light only).
- **Status bar:** Tauri's template turns on edge-to-edge, but WebView 113 gives the page no safe-area insets, so it was turned off. Android 15 and later force edge-to-edge, so M1 needs the insets from the native side.
- **Copying a code as sensitive** (Android 13+ hides it in the clipboard preview): Slint through its own JNI code (about 45 lines with two `unsafe` calls); Tauri through the clipboard plugin's `write_secret`; Dioxus not tested on the device.
- **Japanese Gboard** turns a typed `otpauth://` into kana in all three apps; pasting through Gboard's clipboard chip works. Slint has no long-press paste menu; the WebView's long-press menu still needs a hands-on check.
- **Accessibility:** **released Slint (1.19.1) has no screen-reader support on Android** (no accessibility bridge in its Android backend), but an upstream series adds it (see the update below). The WebView stacks use HTML and ARIA; a hands-on TalkBack check is still to do.
- **iOS:** from Linux, not even `cargo check` works for any stack, because ring (used through halite-auth) needs the iOS SDK. The owner's MacBook Pro 2018 (Intel) runs up to macOS Sequoia and Xcode 26 (later Xcode versions may need macOS Tahoe, which it can't run); its simulator target is `x86_64-apple-ios`. Release builds stay planned on GitHub's macOS runners (D22); a local Linux SDK path is the owner's licence decision.
- **Build friction:** Slint's cargo-apk2 needed an activity declared by hand; Dioxus's `dx bundle` makes an AAB, so the release APK comes from Gradle, and its asset pipeline pulls in image codecs it doesn't need; Tauri's WebAssembly can't be fully stripped, and its native core has to be stripped by hand (7.6 → 4.2 MB). Build times are in `RESULTS.md`.

## Recommendation (halite-app-dev) and the decision
**Recommended: Tauri + Leptos.** It's the only one of the three that's accessible on both platforms today; its official plugins cover most of M1 (biometric prompt, barcode scanner, sensitive clipboard, local notifications); secrets stay in the native core behind capabilities; both halves are Rust. The cost on this low-end device: about 0.8 s to content and about 210 MB, against Slint's 0.35 s and 59 MB. Slint is the faster engine and would be the pick if accessibility weren't required.

## Update (2026-11-29): Slint's Android accessibility series works
Upstream Slint has an open seven-part series (by fidderr) adding Android accessibility through AccessKit (`accesskit_android`): #15055 (part 1, merged 2026-11-19); #15056–#15058 and #14977 (scrolling, popups, modal dialogs, ids), #14976 (part 6, the Android adapter) and #15059 (part 7, the focus indicator), open. halite-app-dev built the Slint prototype against #15059's head (`fidderr/slint@4cffa749`, Slint 1.20.0-dev) with the `accessibility` feature, on the test device:
- Android's accessibility tree (`uiautomator`) now shows 49 labelled elements instead of the window alone: the top-bar buttons, the countdown as a progress bar, and each account row as one focusable button with its full label.
- The APK grows by about 330 KB (7.27 MB).
- Not tested yet: TalkBack itself (not installed on the device) and the behaviour of parts 2–5.
- **iOS:** AccessKit has a young iOS adapter (`accesskit_ios` 0.2), but Slint doesn't use it yet (Slint runs on iOS through winit, and the series covers Android only). Connecting them would be an upstream contribution from this project, testable only on macOS.

So Slint's accessibility gap on Android is closing upstream, which reopens the comparison: Slint's speed and memory advantage, against depending on an unreleased upstream series for Android and contributing the iOS side.

**Decided: Slint** (D28, 2026-11-29). The owner first said "go with Tauri", then asked whether screen-reader support could be built for Slint, and after this test chose Slint. Next: [04-roadmap-and-stories.md](04-roadmap-and-stories.md).
