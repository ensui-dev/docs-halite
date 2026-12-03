# Halite app: roadmap and stories

> **Frozen reference (D55, 2026-12-01).** The owner replaced this single Slint app with a suite of native mobile apps on a shared Rust core (D49–D54): see [../mobile/](../mobile/). halite-app PRs #16, #13 and #15 merged on 2026-12-02, so this app is now frozen as a reference until the native apps reach parity, then removed. The repository was renamed `halite-mobile-core` the same day; PR numbers carry over. What follows documents the Slint app as built.

**M1 is in progress** (2026-11-29; S1 started), proposed by the app's developer; the owner answered four of its five open questions (D29–D32). UI stack: Slint (decision D28). Milestones: suite decision D19.

## Phase 0: UI prototypes (done)
Slint, Dioxus and Tauri + Leptos measured on Android; Slint chosen: [phase0-prototypes.md](phase0-prototypes.md).

## M1: encrypted authenticator with biometrics (draft)
| Story | Contents |
|---|---|
| **S1 App skeleton** (done 2026-11-29, halite-app PR #1; [02-design.md](02-design.md)) | Turn the prototype into `crates/halite-app` (Slint interface) on `halite-app-core`; Slint pinned to the revision of the open accessibility series (D28); fix duplicate labels in the accessibility tree. Packaging moves from cargo-apk2 to cargo-ndk plus a minimal Gradle project, because biometrics needs a small Java class (Android's `BiometricPrompt.AuthenticationCallback` is an abstract class, which Rust can't implement through JNI alone). |
| **S2 Platform crate** (`halite-app-platform`; done 2026-11-29, halite-app PR #2) | All JNI in one place, the only crate allowed `unsafe`: the sensitive clipboard (from phase 0), Keystore and `BiometricPrompt`, `FLAG_SECURE` (no screenshots, no preview in Recents), with desktop fakes so everything else is tested on Linux. |
| **S3 Vault** (done 2026-11-29, halite-app PR #3) | Accounts encrypted at rest: ChaCha20-Poly1305 (ring) under a random 256-bit data key; the data key wrapped by a hardware-backed Android Keystore AES-GCM key that requires user authentication; versioned format, atomic writes, secrets zeroized when locked; fuzz targets for the vault parser and the `otpauth://` parser. |
| **S4 Unlock and lock** (done 2026-11-29, halite-app PR #4; **passed on the device 2026-12-01** after two fixes, see below) | Unlock with biometrics or the device PIN/pattern (D29); lock 1 minute after leaving the app, configurable later (D31). |
| **S5 Accounts** (done 2026-11-29, halite-app PR #5; adding by link and editing **passed on the device 2026-12-01**) | Add by pasting or opening an `otpauth://` link; an in-app Paste button (Slint has no long-press paste menu); edit issuer and name; delete with confirmation; search. |
| **S6 QR scanning** (merged, halite-app PR #10; not yet tested on the device: the M500 has a camera, but the test needs a QR code shown on another screen) | Decoding with rqrr 0.11 (pure Rust, fuzzed); camera frames from Camera2 (no AndroidX), decoded in Rust; the `CAMERA` permission asked when scanning; the scan button only on devices with a camera. |
| **S7 Encrypted backup** | Export and import protected by a passphrase: Argon2id, then ChaCha20-Poly1305. Required at setup, because enrolling new biometrics invalidates the vault key (D30) and recovery is a restore from the backup. Destination (D33): the system file picker to save and restore, plus a Share option, through a small Java activity for the picker's results and a read-only content provider. *Done* (2026-11-29; not yet tested on the device); the required backup comes right after the first account is added, since an empty vault has nothing to back up. |
| **S8 Hardening** (*in progress*, 2026-11-30) | A TalkBack pass (the owner installs TalkBack); fuzzing in CI (*done*: halite-app PR #7, with checks, the Android build and cargo-deny); demo accounts only in debug and measurement builds, and interface tests on Slint's testing backend, which found and fixed the stale-backup banner never appearing, and release signing with the owner's key (the key itself not yet made) (*done*, halite-app PR #9, CI green). Minimum Android version API 30 (D32, amended; applied in S4). |

**Order:** S7 (encrypted backup) comes before S6 (QR scanning): backups are part of the security model, since a new fingerprint makes the vault key unusable (D30), and S6 needs a camera, which the test device may not have.

**Status of the code:** S1–S8 are merged (halite-app PRs #1–#7, #9 and #10), and so are M2-S1 to M2-S4 (#11, #12, #13, #15) and the device-test fixes (#16, all three merged on 2026-12-02). CI runs on every pull request since PR #7.

**First device test (2026-12-01)**, on the HiBy M500 (Android 14, API 34, with a secure PIN lock and a camera), with a release build signed with the test key. Results as reported by the app's developer:
- **Passed:**
  - setup (creating the vault behind the system prompt);
  - unlock and manual lock, with nothing about the accounts shown while locked;
  - adding an account by link, its code matching an independent RFC 6238 calculation;
  - the required first backup, saved through the system file picker to Downloads (104 bytes);
  - the stale-backup banner, shown before the backup and cleared after it;
  - editing an account;
  - the Codes and Suite tabs, the Suite page's signed-out state and Settings' Halite ID row;
  - the 1-minute auto-lock (after fix 2).
- **Two bugs found and fixed** (in halite-app PR #16):
  1. The manifest lacked `android.permission.USE_BIOMETRIC`, so `BiometricPrompt` threw `SecurityException` and **no vault could be created at all**. It's a normal permission, granted at install. **Until this fix is merged, main's Android build can't set up a vault.**
  2. Auto-lock never fired. Android reports a resume at launch with no pause before it, which left a "returned" flag set, and that cancelled the next absence on its first tick. Now a pause starts a fresh absence and a resume counts only after a pause (`Lifecycle::due`, unit-tested with fake times).
- **Not yet tested on the device:**
  - the QR scanner (it needs a QR code shown on another screen);
  - restore from a backup;
  - TalkBack;
  - real sign-in and the Suite page (they need ID-A and CICD-A);
  - the device key's prompt (M2-S4, which also needs CICD-B).

**Prerequisites:** iOS work waits until the owner's MacBook is available.

## Owner's answers (2026-11-29)
- Unlock with biometrics or the device PIN/pattern (D29).
- New biometric enrolment invalidates the vault key; setup requires the encrypted backup (D30).
- Lock 1 minute after leaving the app, configurable later (D31).
- Minimum Android 11, API 30 (D32, amended from Android 9 so that unlocking with the PIN works on every supported device).
- Backups go wherever the user picks through the system file picker, and can also be shared (D33).

## M2: sign-in through Halite ID and the suite dashboard (planned)
Plan of 2026-12-01 by the app's developer, with the owner's decisions D39–D42. Goal (D19): sign in through Halite ID; a dashboard of servers, projects and jobs; deploy and roll back with a biometric confirmation. Android now, iOS later.

**What exists today** (checked against the code): Halite ID has public clients with mandatory PKCE, the `authorization_code` and `refresh_token` grants, rotating 30-day refresh tokens (reuse revokes the family) and per-app roles in the ID token (D24). Its access token is opaque and only works on its own `/userinfo`: no introspection, no JWT access tokens, no revocation endpoint. Halite CI/CD has only HTML pages (htmx, server-sent events) with cookie sessions, and no JSON API. **So M2 needs server work in Halite ID and Halite CI/CD first.**

**Defaults chosen by the app's developer:** tokens kept in a file encrypted under the vault's data key, never in backups; TLS with rustls and bundled Mozilla roots; signing out discards the tokens and asks Halite ID to revoke them (an RFC 7009 endpoint).

**Server stories** (server side):
| Story | Scope |
|---|---|
| **ID-A** | The `halite-app` public client with the App Link redirect (D41); JWT access tokens per resource (audience, roles, 10 minutes; D39); the revocation endpoint; `assetlinks.json`; the callback fallback page. *Status (2026-12-02):* done, halite-id PR #16, released in v0.4.0, in production since 2026-12-02. |
| **CICD-A** | A JSON API v1 under `/api/v1` with Bearer JWTs and the same roles as the web pages: servers, projects (with versions), jobs (with log), deploy, rollback, abandon; audit entries marked "from the Halite app"; rate limits; idempotency keys on POSTs. |
| **CICD-B** | Device keys (register, list and revoke on the account page); deploy and rollback require a signature from a registered key over the request and a nonce (D40). |

**App stories** (the app):
| Story | Scope |
|---|---|
| **M2-S1 Network and sign-in** | A `halite-app-net` crate with rustls; OpenID Connect with discovery, PKCE, state, nonce and the ID-token check; refresh with rotation; encrypted token storage. On Android an App Link activity hands the URL to Rust; on the desktop a loopback stand-in tests against a fake Halite ID. *Status (2026-12-01):* code complete, in halite-app PR #11; the desktop uses an in-memory fake Halite ID instead of a loopback stand-in. 18 network tests and 3 interface tests. Not yet tested on a device or against the real Halite ID, which needs ID-A. Details: [02-design.md](02-design.md), "Sign-in through Halite ID". |
| **M2-S2 Dashboard** | A Suite tab beside Codes: servers, projects and recent jobs; pull to refresh and polling every 5 s (D42); offline and signed-out states. *Status (2026-12-01):* code complete, in halite-app PR #12. Polling with ETags, token renewal, Codes and Suite tabs; a Refresh button instead of pull to refresh. 4 API tests, 1 formatting test and 2 interface tests. Not yet tested on a device or against the real Halite CI/CD, which needs CICD-A. It also carries a hardening of M2-S1's App Link hand-over. Details: [02-design.md](02-design.md), "The Suite page". |
| **M2-S3 Project and job screens** | Versions, history, job state and the end of the log. *Status (2026-12-02):* merged, halite-app PR #13. Project page (versions, history) and job page with a live log (5 s, the last 64 KiB). 1 API test, 1 formatting test and 1 interface test. Not yet tested on a device or against the real Halite CI/CD (needs CICD-A). Details: [02-design.md](02-design.md), "Project and job pages". |
| **M2-S4 Device key, deploy and roll back** | A Keystore EC P-256 key with authentication per use (D40); pick a version, the major-version warning, a signed request, then follow the job. *Status (2026-12-02):* merged, halite-app PR #15. Device key, registration after sign-in, signed deploy, rollback and abandon, the major-version confirmation, removal at sign-out. 6 API tests and 3 new interface tests. Not yet tested on a device or against the real Halite CI/CD (needs CICD-B). Details: [02-design.md](02-design.md), "Deploy, roll back and abandon". |
| **M2-S5 Hardening** | Sign-out and revocation, disabled accounts, expired refresh, clock skew; fuzzing the API parsing; interface tests against a fake server; a device test. |

**Order:** ID-A and CICD-A first; M2-S1 can start meanwhile against a fake server.

## Later
M3 (push): suite decision D19. iOS VoiceOver: wiring `accesskit_ios` into Slint, an upstream contribution (D28).
