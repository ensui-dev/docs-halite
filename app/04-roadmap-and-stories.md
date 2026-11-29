# Halite app: roadmap and stories

**M1 is a draft** (2026-11-29), proposed by halite-app-dev; the owner hasn't answered its open questions yet (below). UI stack: Slint (decision D28). Milestones: suite decision D19.

## Phase 0: UI prototypes (done)
Slint, Dioxus and Tauri + Leptos measured on Android; Slint chosen: [phase0-prototypes.md](phase0-prototypes.md).

## M1: encrypted authenticator with biometrics (draft)
| Story | Contents |
|---|---|
| **S1 App skeleton** | Turn the prototype into `crates/halite-app` (Slint interface) on `halite-app-core`; Slint pinned to the revision of the open accessibility series (D28); fix duplicate labels in the accessibility tree. Packaging moves from cargo-apk2 to cargo-ndk plus a minimal Gradle project, because biometrics needs a small Java class (Android's `BiometricPrompt.AuthenticationCallback` is an abstract class, which Rust can't implement through JNI alone). |
| **S2 Platform crate** (`halite-app-platform`) | All JNI in one place, the only crate allowed `unsafe`: the sensitive clipboard (from phase 0), Keystore and `BiometricPrompt`, `FLAG_SECURE` (no screenshots, no preview in Recents), with desktop fakes so everything else is tested on Linux. |
| **S3 Vault** | Accounts encrypted at rest: ChaCha20-Poly1305 (ring) under a random 256-bit data key; the data key wrapped by a hardware-backed Android Keystore AES-GCM key that requires user authentication; versioned format, atomic writes, secrets zeroized when locked; fuzz targets for the vault parser and the `otpauth://` parser. |
| **S4 Unlock and lock** | Biometric prompt when the app opens (a device-PIN fallback is the owner's decision); automatic lock after leaving the app. |
| **S5 Accounts** | Add by pasting or opening an `otpauth://` link; an in-app Paste button (Slint has no long-press paste menu); edit issuer and name; delete with confirmation; search. |
| **S6 QR scanning** | Decoding with rqrr 0.11 (pure Rust); camera frames either from the NDK camera (unsafe FFI) or from a small CameraX screen in Kotlin, decided in the story. |
| **S7 Encrypted backup** | Export and import protected by a passphrase: Argon2id, then ChaCha20-Poly1305. Needed because a Keystore key can be invalidated (for example when a new fingerprint is enrolled). |
| **S8 Hardening** | A TalkBack pass (the owner installs TalkBack); fuzzing in CI; minimum Android version API 28 (BiometricPrompt). |

**Prerequisites:** CI needs the `halite-app` repository on GitHub (the owner's OK, through halite-git). iOS work waits until the owner's MacBook is available.

## Open questions for the owner (M1)
- A device-PIN fallback when biometrics aren't available or fail?
- Should the vault become unreadable when new biometrics are enrolled (Keystore key invalidation), relying on the encrypted backup to recover?
- How soon after leaving the app should it lock?
- Where encrypted backups go.
- Minimum Android version API 28 (Android 9)?

## Later
M2 (dashboard through Halite ID) and M3 (push): suite decision D19. iOS VoiceOver: wiring `accesskit_ios` into Slint, an upstream contribution (D28).
