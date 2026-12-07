# Halite app

> **Frozen reference (D55, 2026-12-01).** The owner replaced this single Slint app with a suite of native mobile apps on a shared Rust core (D49–D54): see [../mobile/](../mobile/). halite-app PRs #16, #13 and #15 merged on 2026-12-02, so this app is now frozen as a reference until the native apps reach parity, then removed. The repository was renamed `halite-core-mobile` the same day; PR numbers carry over. What follows documents the Slint app as built.

The suite's mobile app: Android and iOS, fully in Rust (repository `ensui-dev/halite-app`, private; renamed `ensui-dev/halite-mobile-core` on 2026-12-02 (renamed `halite-core-mobile` on 2026-12-07, D109)). **Phase 0 done; Slint chosen** (2026-11-29, decision D28) after measuring Slint, Dioxus and Tauri + Leptos on Android ([phase0-prototypes.md](phase0-prototypes.md)). **M1 in progress:** [04-roadmap-and-stories.md](04-roadmap-and-stories.md); design: [02-design.md](02-design.md); security model: [03-security-model.md](03-security-model.md). Decisions: [../suite/decisions.md](../suite/decisions.md), D19–D23.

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
- Whether to use the local Linux iOS build path (Apple SDK licence terms; the owner's call); this carries over to the native apps.
- *Settled 2026-12-01:* the order relative to the other apps (D52).
