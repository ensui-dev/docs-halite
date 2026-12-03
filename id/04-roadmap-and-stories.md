# Halite ID: roadmap and stories

**Draft, 2026-11-28:** proposed by the developer, not yet confirmed story by story with the owner. Scope, hosting and factors follow suite decisions D15–D18 ([../suite/decisions.md](../suite/decisions.md)). Story IDs follow `E<epic>-S<story>`, per app.

| Epic | Goal |
|---|---|
| **E1 Foundation** | the `halite-id` repository, and the shared code moved out of halite-cicd into halite-common |
| **E2 Accounts** | users, groups, passwords and authenticator codes, recovery codes, sessions, account and admin pages, audit |
| **E3 OpenID Connect provider** | the endpoints, tokens and client registration Halite apps and Forgejo sign in with |
| **E4 Passkeys** | WebAuthn as a second factor |
| **E5 Integrations** | Halite Deploy and Forgejo signing in through Halite ID; production deployment |
| **E6 Hardening** | security review, backups, runbook |

## E1 Foundation
- **Repository `halite-id`:** Rust 1.100.1, edition 2024, and the same lints, cargo-deny rules and CI as halite-cicd.
  *Status (2026-11-28, story E1-S2):* on GitHub's `main` (a135d8b; the private repository `ensui-dev/halite-id` was created on 2026-11-28). Config in `/etc/halite-id/config.toml` by default: `data_dir` (default `/var/lib/halite-id`); `[web]` `listen`, `public_url` (also the OpenID Connect issuer; https, or `http://localhost`; no trailing slash) and `client_ip_header`; unknown keys refused. SQLite in `<data_dir>/halite.db` with the same file modes as halite-cicd. Server with halite-ui's hardening, a placeholder home page and `/healthz`; command line `--version`, `check`, `serve`; CI with fmt, clippy, tests and cargo-deny.
- **Move the shared code into halite-common:** halite-auth (passwords, TOTP, tokens, lockout), the audit log module, and the UI kit (components, assets, streaming) from halite-cicd become halite-common crates, as suite decision D10's note foresaw. Tag a halite-common release; halite-cicd switches to it with no change in behaviour.
  *Status (2026-11-28, story E1-S1):* halite-auth and the full halite-ui moved (halite-common PR #2, merged); halite-cicd switched (halite-cicd PR #28), and is pinned to the `v0.2.0` tag by halite-cicd PR #33. The audit log followed in E2 (halite-common PR #3).

## E2 Accounts
**First story: the shared audit log** (halite-common PR #3, merged; released in `v0.2.0`). A new halite-common crate `halite-audit` (not a copy for Halite ID): `record()` with the folding of repeated refusals, the `Event`, `Outcome` and `Entry` types, `search()` with its `Filter`, `cli_actor()`, and the table schema with its append-only triggers as a SQL constant. Each app keeps its own migration file (sqlx embeds migrations per app), with a test checking that it matches the shared schema. halite-cicd switches to it with no change in behaviour.

*Status (2026-11-28):* E2 complete, merged in halite-id PR #1: E2-S2 users, groups and the admin command line; E2-S3 sign-in, setup links, sessions; E2-S4 recovery codes; E2-S5 account, user and group pages; 30 tests. halite-cicd hasn't switched to halite-audit yet. See [02-design.md](02-design.md).

Users (login, display name, email: Forgejo needs an email claim), groups, password (Argon2id) and authenticator codes, recovery codes (10 one-time codes, stored hashed), sessions, lockouts (per login and client address, as in Halite Deploy since its security review), the account pages (moved from Halite Deploy), admin pages for users and groups, and the append-only audit log.

## E3 OpenID Connect provider
- **Endpoints:** `/.well-known/openid-configuration`; JWKS with ES256 signing keys and rotation (old keys kept for verification); the authorization code flow with PKCE (S256, required for public clients); the token endpoint (`client_secret_basic` for confidential clients such as Forgejo, PKCE for public clients such as the Halite app); rotating refresh tokens; userinfo; RP-initiated logout.
- **ID token claims:** `sub` (a stable identifier), `preferred_username`, `name`, `email`, `email_verified`, `groups`.
- **Clients** are registered from the command line; first-party clients skip the consent screen.
- All Halite web conventions apply (CSP, CSRF tokens, Origin check).

*Status (2026-11-28):* E3 complete, merged in halite-id PR #2: keys and discovery, clients, authorization, tokens and userinfo, and RP-initiated logout (56 tests). See [02-design.md](02-design.md) and [03-security-model.md](03-security-model.md).

## E4 Passkeys
WebAuthn as a second factor, registered and managed on the account page. Passwordless sign-in: to be decided later.

*Status (2026-11-28):* merged in halite-id PR #3 (verification, account page, sign-in; 65 tests, also checked in headless Chromium). **Difference:** verification is Halite ID's own code on ring, not webauthn-rs (which needs OpenSSL); its parsers are fuzzed in CI (four targets, halite-id PR #3). See [02-design.md](02-design.md) and [03-security-model.md](03-security-model.md).

## E5 Integrations
Decisions D24 (app access) and D25 (Forgejo) apply.
- **E5-S1 App access** — per-app roles granted by groups, with `auto` or `admin` approval, the `roles` claim, the "Waiting for approval" / "No access" pages, command line. *Status:* merged (halite-id PR #4). See [02-design.md](02-design.md).
- **E5-S2 Admin pages** — app roles per app, and a queue of access requests to approve or deny; later perhaps a push notification to the Halite app (its M3). *Status:* merged (halite-id PR #4; 71 tests).
- **E5-S3 OpenID Connect client** in halite-common: discovery, PKCE, `state` and `nonce`, code exchange, ID-token verification against the JWKS (ES256). *Status:* merged as the `halite-oidc` crate (halite-common PR #4), released in `v0.3.0` (see [../common/README.md](../common/README.md)).
- **E5-S4 Halite Deploy signs in through Halite ID** — accounts linked by `sub` and created automatically, the CI/CD role taken from the `roles` claim at each sign-in; one local admin sign-in kept (D17); CI/CD requires that the Halite ID sign-in used a second factor, via the `amr` claim. *Status:* Halite ID's side (the `amr` claim) is merged (halite-id PR #6); Halite Deploy's side is merged (halite-cicd PR #34) and released in halite-cicd v0.2.0, see [../deploy/02-design.md](../deploy/02-design.md). Linking existing accounts by login: decision D26.
- **E5-S5 Forgejo as a client** — "Sign in with Halite ID" for the team, accounts linked by login, never by email, only people with a Forgejo role; setup documentation. Going live needs the owner's OK (D25). *Status (2026-11-29):* plan prepared with the owner's approval, not applied: [forgejo.md](forgejo.md).
- **E5-S6 Production** — on the OVH VPS (D16): systemd unit and user, installer, backup timer, the `halite-id.ensui.dev` tunnel route (added by the owner in Cloudflare). *Status (2026-11-29):* packaging merged (halite-id PR #7); going live needs the owner: tag a release, install and set `public_url`, add the tunnel route, connect Halite Deploy ([install.md](install.md)). **Live since 2026-11-29** (v0.1.0 on the OVH VPS at `https://halite-id.ensui.dev`): [deployments/production.md](deployments/production.md). Halite Deploy was connected the same day; next: Forgejo.

## E6 Hardening
A security review against a threat table of its own, backups, a runbook.

*Status (2026-11-29):* first review pass done ([security-review-2026-11-29.md](security-review-2026-11-29.md)): four findings fixed, two open; later passes listed there. Backups are built (E5-S6).

*Status (2026-12-01):* the headers and CSP pass is done (finding 9, fixed in halite-id PR #12; finding 10 fixed in halite-id PR #14), so no review passes are left; the runbook is written ([runbook.md](runbook.md)), every procedure tried on a scratch instance of the coming v0.2.0. Still to do in production: copying backups off the server.

## Planned for the Halite app's M2
Story **ID-A**: the `halite-app` public client with a verified App Link redirect, JWT access tokens per resource (10 minutes), a token revocation endpoint, `/.well-known/assetlinks.json` and a fallback page at the callback path (D39, D41). Details: [../app/04-roadmap-and-stories.md](../app/04-roadmap-and-stories.md), M2. *Status (2026-12-02):* **done**, halite-id PR #16, released in v0.4.0, in production since 2026-12-02. Details: [02-design.md](02-design.md), "Tokens for an API, revocation and the Android app".

## Server work for the phone apps (from the step 8 review, 2026-12-03)
Before building the phone apps, the design workspace and the mobile design checked whether they could start. The developer then sorted the gaps they found (reported by the developer on 2026-12-03; none of it is built):
- **Decided by the owner on 2026-12-03:**
  - `get_login_creds` in `assetlinks.json` (Android sharing sign-in credentials between the site and an app), only for the suite's own registered apps and only with release-key fingerprints (D72);
  - disabling and re-enabling users through the API: admin-role tokens only, every change audited, never yourself or the owner; groups are read-only through the API at first (D74).
- **Waiting on the owner:** a protocol for signing in on the same phone. It goes to the owner through the design workspace; the developer recommends Halite ID's phone app as the broker, falling back to the browser, with "ID app or browser" as the default policy ([../suite/decisions.md](../suite/decisions.md), open questions).
- **Already planned:** a JSON API (`/api/v1`) for the phone apps, the `app_lock` claim, push notifications, and `apple-app-site-association` for iOS Universal Links (see [../mobile/README.md](../mobile/README.md)). *Not yet written as stories here.*
