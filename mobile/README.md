# Halite mobile apps

A suite of native mobile apps, one for each Halite web app, decided by the owner on 2026-12-01 (D49–D55 in [../suite/decisions.md](../suite/decisions.md)). It replaces the single, all-Rust Halite app, whose Slint version is kept as a frozen reference in [../app/](../app/) (D55). **N0, the shared core, is merged** (halite-core-mobile PR #17, 2026-12-03): [01-core-plan.md](01-core-plan.md). N1, Halite Vault for Android, is merged (halite-vault-mobile PR #1, 2026-12-03): [vault/](vault/).

## How they're built (D49, D50)
- **Native interface:**
  - Android: Kotlin with Jetpack Compose. AndroidX is allowed: androidx.biometric, CameraX, Custom Tabs, Credential Manager.
  - iOS: Swift with SwiftUI.
- **Shared Rust core, exported through UniFFI:** vault, backup, `otpauth`, QR decoding, OpenID Connect with PKCE, the API clients and request signing. Much of it already exists in the Slint app's crates ([../app/02-design.md](../app/02-design.md)).
- **Native code owns** the interface, the Keystore and Keychain, biometrics, the camera, the browser and notifications.

## The apps (D51, D52)
| Order | App | Repository (approved 2026-12-01; created 2026-12-02, D53) | What it is |
|---|---|---|---|
| 1 | **Halite Vault** (formerly Halite Authenticator, D62) | `halite-vault` (D62) | A standalone authenticator with no server and its own vault: the old app's M1. Accounts move between apps through the encrypted backup file. |
| 2 | **Halite ID mobile** | `halite-id-mobile` | Approving sign-ins by push, passkeys, recovery codes, sessions. |
| 3 | **Halite Deploy mobile** (formerly Halite CI/CD mobile, D70) | `halite-deploy-mobile` (created as `halite-cicd-mobile`, renamed on 2026-12-03) | Deploys, job alerts and widgets: the old app's M2 (sign-in, dashboard, device key, deploy). |
| later | Projects, Watch, Forge and Docs mobile | — | Each follows its web app. |
| to plan | **Halite Dash mobile** | — | The dashboard and control panel (D56), with web parity plus phone features (D51). |

Each app does everything its web app can, plus what a phone does well: push notifications and alerts, biometric confirmation, widgets, the camera, passkeys, being always at hand. Each needs a JSON API from its web app.

**Shared code (D53):** `ensui-dev/halite-app` was renamed `ensui-dev/halite-mobile-core` on 2026-12-02 (renamed `halite-core-mobile` on 2026-12-07, D109), after halite-app PRs #16, #13 and #15 merged; GitHub redirects the old name. Pull request numbers carry over, so "halite-app PR #17" in older text is halite-core-mobile PR #17. It holds the Rust core, the shared Android library, the Swift package and the design system, released by tag.

## Still in force
- **Behaviour from M1:** D29–D33, covering unlock, a new fingerprint invalidating the key, auto-lock, Android 11+ and backups.
- **Behaviour from M2:** D39–D42, covering JWT access tokens, the device-bound deploy key, the verified App Link and 5-second polling.
- **Push:** D20; payloads carry no secrets.
- **iOS builds:** D22.
- **iOS equivalents** (as the app's developer reported the owner's decisions):
  - for D30: a Keychain item protected by a Secure Enclave key, which needs biometrics or the passcode and is invalidated when biometrics change;
  - for D41: Universal Links, with `apple-app-site-association` served by Halite ID.

## Signing in (D54)
- **By default** each app signs in through the system browser: Custom Tabs on Android, `ASWebAuthenticationSession` on iOS.
- **Optional enforcement:** an admin setting in Halite ID, global with a per-app override, can require the Halite ID app as the authentication broker. Then:
  - the ID app approves with its hardware-bound key;
  - Halite ID issues codes only for requests signed by the broker;
  - browser sign-ins from mobile clients are refused, even with a web session.
- Web sign-ins are unaffected.
- *Server work still to plan.*
