# Suite decisions

Decisions that apply to every Halite app. Numbers are shared with the per-app decision files (Halite CI/CD's are in [../cicd/05-decisions.md](../cicd/05-decisions.md)), so a number means the same decision everywhere.

## Made (2026-11-28)

| # | Decision | Why |
|---|---|---|
| D3a | Personal project | owner's choice |
| D5 | Licence: MIT, for every Halite repository | owner's choice |
| D6 | Repositories live as **private repositories on the owner's personal GitHub** until Halite Forge exists, then move | owner's choice; documentation lives in its own repository, **docs-halite** (decided 2026-11-28) |
| D9 | Halite is a **suite** of separate Rust apps: CI/CD, Forge, Projects, Docs, Watch, plus Halite ID; see [vision.md](vision.md) (Watch added 2026-11-28) | one coherent replacement for Forgejo, project tools and docs, with lower resource use and tight integration |
| D10 | **One repository per app plus `halite-common`** for the shared crates (ui, auth, audit, events, core); apps depend on halite-common by git tag. Local layout `~/halite/<repo>`; this repo is `halite-cicd`, its control-plane binary `halite-cicd`, its protocol crate `halite-cicd-proto`, the agent stays `halite-agent` | owner's choice (clean boundaries; shared changes are released from halite-common and picked up per app) Note (2026-11-28): halite-auth and the dashboard components started inside halite-cicd while being built, and moved to halite-common (halite-auth, halite-ui) when Halite ID started, the same day (halite-common PR #2, merged); the audit log followed as halite-audit (PR #3, merged). Both are released as halite-common `v0.2.0`. |
| D11 | Sign-in across the suite through **Halite ID**, an OpenID Connect provider built in phase 2, before the second app | one sign-in and 2FA for everything; apps stay independent |
| D12 | Order: CI/CD deploys → Halite ID → Projects → Watch → CI/CD pipelines → Forge → Docs (Watch placed after Projects on 2026-11-28); Forgejo runs meanwhile and the old repos are rescued first | owner's choice |
| D13 | While halite-common is private, apps' CI fetches it with a **fine-grained, read-only GitHub token for halite-common only**, stored as the `HALITE_COMMON_TOKEN` secret; no expiration (owner's choice) | keeps halite-common private; the token can read one repository and nothing else |
| D15 | **Halite ID v1 scope:** single sign-on for Halite apps and for Forgejo (through Forgejo's built-in OpenID Connect sign-in); not yet a general provider for arbitrary apps | owner's decision on 2026-11-28, relayed by halite-dev |
| D16 | **Halite ID hosting:** on the same OVH VPS as the CI/CD control plane, as its own service and system user, published as `halite-id.ensui.dev` through the same Cloudflare Tunnel; its own SQLite database, backed up like halite-cicd | owner's decision on 2026-11-28, relayed by halite-dev |
| D17 | **Halite CI/CD keeps one local admin sign-in** (password and authenticator code) that works when Halite ID is down; every other user signs in through Halite ID | owner's decision on 2026-11-28, relayed by halite-dev; already anticipated in CI/CD story E3-S4 |
| D18 | **Halite ID factors in v1:** authenticator codes (TOTP), passkeys and security keys (WebAuthn), recovery codes | owner's decision on 2026-11-28, relayed by halite-dev |
| D19 | **New app: the Halite app** (repository `halite-app`; Android and iOS, fully in Rust): an authenticator, a dashboard and a management tool for the whole suite, designed for mobile. Milestones: **M1** authenticator (encrypted TOTP vault in the Keychain / Keystore, biometric unlock, add codes by QR code or `otpauth://` link, works offline); **M2** sign-in through Halite ID and a suite dashboard (servers, projects, jobs; deploy and roll back with biometric confirmation), which needs a JSON API in halite-cicd; **M3** push (approving sign-ins, job and Watch notifications) | owner's decision on 2026-11-28, relayed by halite-dev |
| D20 | **Push notifications** through APNs and FCM; payloads carry no secrets, only a prompt to open the app | owner's decision on 2026-11-28, relayed by halite-dev |
| D21 | **The app's UI stack is chosen by comparison:** prototype it in Slint and in Dioxus on both platforms, compare, then pick | owner's decision on 2026-11-28, relayed by halite-dev; the choice itself is open |
| D22 | **iOS builds:** release and TestFlight builds on GitHub's macOS runners, with the owner's Apple certificates as secrets; optionally a local Linux path for quick installs on a device (extracting the SDK and signing, as tools like xtool do) | owner's decision on 2026-11-28, relayed by halite-dev; whether to use the local path (Apple SDK licence terms) is the owner's open question |
| D23 | **Order after CI/CD:** Halite ID first, then the Halite app (prototypes → M1 → M2 → M3) | owner's decision on 2026-11-28, relayed by halite-dev; the app's position relative to Projects and Watch is to be confirmed |
| D24 | **App access through Halite ID:** signing in to an app through Halite ID creates the person's account there automatically by default; an admin can set, per app and per role, whether access is granted automatically or needs an admin to approve it | owner's decision on 2026-11-28, relayed by halite-dev; implemented centrally in Halite ID (per-app roles sent as a `roles` claim), replacing the earlier plan of mapping groups to roles in each app's config |
| D25 | **Forgejo (`tickets.ensui.dev`) signs in through Halite ID for the team only:** a "Sign in with Halite ID" button; existing accounts linked by login, never by email; only people with a role for the Forgejo app get in through it, others keep their Forgejo passwords. Applying this to production needs the owner's OK at that point | owner's decision on 2026-11-28, relayed by halite-dev |
| D27 | **Adding a passkey in Halite ID asks for the current password and a code**, like changing the password and making new recovery codes (security review finding 6) | owner's decision on 2026-11-29, relayed by halite-dev; built (halite-id PR #9) |
| D28 | **The Halite app's UI stack is Slint.** Android accessibility comes from upstream Slint's open AccessKit series; the app pins that branch until a Slint release ships it. iOS VoiceOver (wiring `accesskit_ios` into Slint) is a later upstream contribution from this project | owner's decision on 2026-11-29, relayed by halite-app-dev; chosen after the phase 0 comparison ([../app/phase0-prototypes.md](../app/phase0-prototypes.md)). Licence: Slint's royalty-free licence requires showing its `AboutSlint` badge in the app (as the prototype does; confirm the terms before release) |
| D29 | **Halite app unlock:** biometrics **or** the device PIN/pattern (`BIOMETRIC_STRONG` or `DEVICE_CREDENTIAL`) | owner's decision on 2026-11-29, relayed by halite-app-dev |
| D30 | **Enrolling new biometrics invalidates the vault key** (`setInvalidatedByBiometricEnrollment`); so setting up the app requires creating the encrypted backup, and recovery is a restore from it | owner's decision on 2026-11-29, relayed by halite-app-dev |
| D31 | **The Halite app locks 1 minute after you leave it** (configurable later) | owner's decision on 2026-11-29, relayed by halite-app-dev |
| D32 | **Minimum Android version: API 28 (Android 9)**, for `BiometricPrompt` | owner's decision on 2026-11-29, relayed by halite-app-dev |

## Open
| # | Question | Notes |
|---|---|---|
| — | Use a local Linux build path for iOS? | depends on the Apple SDK licence terms (D22) |
| — | The Halite app's position relative to Projects and Watch | D23 only fixes "ID first, then the app" |
| — | Halite ID: let an app require PKCE even as a confidential client? | review finding 5; design choice, low severity |
