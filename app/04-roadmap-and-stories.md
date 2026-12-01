# Halite app: roadmap and stories

**M1 is in progress** (2026-11-29; S1 started), proposed by halite-app-dev; the owner answered four of its five open questions (D29–D32). UI stack: Slint (decision D28). Milestones: suite decision D19.

## Phase 0: UI prototypes (done)
Slint, Dioxus and Tauri + Leptos measured on Android; Slint chosen: [phase0-prototypes.md](phase0-prototypes.md).

## M1: encrypted authenticator with biometrics (draft)
| Story | Contents |
|---|---|
| **S1 App skeleton** (done 2026-11-29, halite-app PR #1; [02-design.md](02-design.md)) | Turn the prototype into `crates/halite-app` (Slint interface) on `halite-app-core`; Slint pinned to the revision of the open accessibility series (D28); fix duplicate labels in the accessibility tree. Packaging moves from cargo-apk2 to cargo-ndk plus a minimal Gradle project, because biometrics needs a small Java class (Android's `BiometricPrompt.AuthenticationCallback` is an abstract class, which Rust can't implement through JNI alone). |
| **S2 Platform crate** (`halite-app-platform`; done 2026-11-29, halite-app PR #2) | All JNI in one place, the only crate allowed `unsafe`: the sensitive clipboard (from phase 0), Keystore and `BiometricPrompt`, `FLAG_SECURE` (no screenshots, no preview in Recents), with desktop fakes so everything else is tested on Linux. |
| **S3 Vault** (done 2026-11-29, halite-app PR #3) | Accounts encrypted at rest: ChaCha20-Poly1305 (ring) under a random 256-bit data key; the data key wrapped by a hardware-backed Android Keystore AES-GCM key that requires user authentication; versioned format, atomic writes, secrets zeroized when locked; fuzz targets for the vault parser and the `otpauth://` parser. |
| **S4 Unlock and lock** (done 2026-11-29, halite-app PR #4; not yet tested on the device) | Unlock with biometrics or the device PIN/pattern (D29); lock 1 minute after leaving the app, configurable later (D31). |
| **S5 Accounts** (done 2026-11-29, halite-app PR #5; not yet tested on the device) | Add by pasting or opening an `otpauth://` link; an in-app Paste button (Slint has no long-press paste menu); edit issuer and name; delete with confirmation; search. |
| **S6 QR scanning** (code complete 2026-12-01, halite-app PR #10; not yet tested on a device with a camera) | Decoding with rqrr 0.11 (pure Rust, fuzzed); camera frames from Camera2 (no AndroidX), decoded in Rust; the `CAMERA` permission asked when scanning; the scan button only on devices with a camera. |
| **S7 Encrypted backup** | Export and import protected by a passphrase: Argon2id, then ChaCha20-Poly1305. Required at setup, because enrolling new biometrics invalidates the vault key (D30) and recovery is a restore from the backup. Destination (D33): the system file picker to save and restore, plus a Share option, through a small Java activity for the picker's results and a read-only content provider. *Done* (2026-11-29; not yet tested on the device); the required backup comes right after the first account is added, since an empty vault has nothing to back up. |
| **S8 Hardening** (*in progress*, 2026-11-30) | A TalkBack pass (the owner installs TalkBack); fuzzing in CI (*done*: halite-app PR #7, with checks, the Android build and cargo-deny); demo accounts only in debug and measurement builds, and interface tests on Slint's testing backend, which found and fixed the stale-backup banner never appearing, and release signing with the owner's key (the key itself not yet made) (*done*, halite-app PR #9, CI green). Minimum Android version API 30 (D32, amended; applied in S4). |

**Order:** S7 (encrypted backup) comes before S6 (QR scanning): backups are part of the security model, since a new fingerprint makes the vault key unusable (D30), and S6 needs a camera, which the test device may not have.

**Status of the code:** S1–S5 and S7 are merged (halite-app PRs #1–#6), and CI runs on every pull request since PR #7 (merged). All of S2, S4, S5 and S7 still await testing on the device (the M500 needs a screen lock first), as does the TalkBack pass.

**Prerequisites:** iOS work waits until the owner's MacBook is available.

## Owner's answers (2026-11-29)
- Unlock with biometrics or the device PIN/pattern (D29).
- New biometric enrolment invalidates the vault key; setup requires the encrypted backup (D30).
- Lock 1 minute after leaving the app, configurable later (D31).
- Minimum Android 11, API 30 (D32, amended from Android 9 so that unlocking with the PIN works on every supported device).
- Backups go wherever the user picks through the system file picker, and can also be shared (D33).

## Later
M2 (dashboard through Halite ID) and M3 (push): suite decision D19. iOS VoiceOver: wiring `accesskit_ios` into Slint, an upstream contribution (D28).
