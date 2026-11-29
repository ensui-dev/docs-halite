# Halite app

The suite's mobile app: Android and iOS, fully in Rust (repository `halite-app`, local only so far). **Phase 0 done; Slint chosen** (2026-11-29, decision D28) after measuring Slint, Dioxus and Tauri + Leptos on Android ([phase0-prototypes.md](phase0-prototypes.md)). **M1 planned (draft):** [04-roadmap-and-stories.md](04-roadmap-and-stories.md). Decisions: [../suite/decisions.md](../suite/decisions.md), D19–D23.

## What it is (D19)
An authenticator, a dashboard and a management tool for the whole suite, designed for mobile.

| Milestone | Contents |
|---|---|
| **M1** authenticator | encrypted TOTP vault in the iOS Keychain / Android Keystore, unlocked with biometrics; add codes from a QR code or an `otpauth://` link; works offline |
| **M2** dashboard | sign in through Halite ID; servers, projects and jobs across the suite; deploy and roll back with biometric confirmation. Needs a JSON API in Halite CI/CD |
| **M3** push | approve sign-ins; job and Watch notifications |

## Decided so far
- **Push (D20):** through APNs and FCM; payloads carry no secrets, only a prompt to open the app.
- **UI stack (D21):** prototype in Slint and in Dioxus on both platforms, compare, then choose.
- **Builds (D22):** Android locally; iOS release and TestFlight builds on GitHub's macOS runners with the owner's Apple certificates as secrets, plus optionally a local Linux path for quick device installs.
- **Order (D23):** after Halite ID: prototypes → M1 → M2 → M3.

## Open
- M1's open questions: PIN fallback, behaviour when new biometrics are enrolled, auto-lock timing, backup destination, minimum Android version ([04-roadmap-and-stories.md](04-roadmap-and-stories.md)).
- Whether to use the local Linux iOS build path (Apple SDK licence terms; the owner's call).
- The app's position relative to Halite Projects and Halite Watch.
