# Halite ID: roadmap and stories

**Draft, 2026-11-28:** proposed by the developer, not yet confirmed story by story with the owner. Scope, hosting and factors follow suite decisions D15–D18 ([../suite/decisions.md](../suite/decisions.md)). Story IDs follow `E<epic>-S<story>`, per app.

| Epic | Goal |
|---|---|
| **E1 Foundation** | the `halite-id` repository, and the shared code moved out of halite-cicd into halite-common |
| **E2 Accounts** | users, groups, passwords and authenticator codes, recovery codes, sessions, account and admin pages, audit |
| **E3 OpenID Connect provider** | the endpoints, tokens and client registration Halite apps and Forgejo sign in with |
| **E4 Passkeys** | WebAuthn as a second factor |
| **E5 Integrations** | Halite CI/CD and Forgejo signing in through Halite ID; production deployment |
| **E6 Hardening** | security review, backups, runbook |

## E1 Foundation
- **Repository `halite-id`:** Rust 1.100.1, edition 2024, and the same lints, cargo-deny rules and CI as halite-cicd.
  *Status (2026-11-28, story E1-S2):* on GitHub's `main` (a135d8b; the private repository `ensui-dev/halite-id` was created on 2026-11-28). Config in `/etc/halite-id/config.toml` by default: `data_dir` (default `/var/lib/halite-id`); `[web]` `listen`, `public_url` (also the OpenID Connect issuer; https, or `http://localhost`; no trailing slash) and `client_ip_header`; unknown keys refused. SQLite in `<data_dir>/halite.db` with the same file modes as halite-cicd. Server with halite-ui's hardening, a placeholder home page and `/healthz`; command line `--version`, `check`, `serve`; CI with fmt, clippy, tests and cargo-deny.
- **Move the shared code into halite-common:** halite-auth (passwords, TOTP, tokens, lockout), the audit log module, and the UI kit (components, assets, streaming) from halite-cicd become halite-common crates, as suite decision D10's note foresaw. Tag a halite-common release; halite-cicd switches to it with no change in behaviour.
  *Status (2026-11-28, story E1-S1):* halite-auth and the full halite-ui moved (halite-common PR #2: 6b86f20, fe08e33, b54d1ab; to be tagged `v0.2.0`); halite-cicd switched (`feat/ID-E1-shared-crates`, PR #28), pinned to revision `b54d1ab` until the tag. The audit log module hasn't moved yet.

## E2 Accounts
**First story: the shared audit log** (built: halite-common branch `feat/ID-E2-S1-audit`, 2a5501d, 2026-11-28). A new halite-common crate `halite-audit` (not a copy for Halite ID): `record()` with the folding of repeated refusals, the `Event`, `Outcome` and `Entry` types, `search()` with its `Filter`, `cli_actor()`, and the table schema with its append-only triggers as a SQL constant. Each app keeps its own migration file (sqlx embeds migrations per app), with a test checking that it matches the shared schema. halite-cicd switches to it with no change in behaviour.

*Status (2026-11-28):* E2 complete on halite-id branch `feat/E2-accounts`: E2-S2 users, groups and the admin command line (6c5797d); E2-S3 sign-in, setup links, sessions (91ba28d); E2-S4 recovery codes (8dc4f0b); E2-S5 account, user and group pages (ebd7648); 30 tests. halite-cicd hasn't switched to halite-audit yet. See [02-design.md](02-design.md).

Users (login, display name, email: Forgejo needs an email claim), groups, password (Argon2id) and authenticator codes, recovery codes (10 one-time codes, stored hashed), sessions, lockouts (per login and client address, as in Halite CI/CD since its security review), the account pages (moved from Halite CI/CD), admin pages for users and groups, and the append-only audit log.

## E3 OpenID Connect provider
- **Endpoints:** `/.well-known/openid-configuration`; JWKS with ES256 signing keys and rotation (old keys kept for verification); the authorization code flow with PKCE (S256, required for public clients); the token endpoint (`client_secret_basic` for confidential clients such as Forgejo, PKCE for public clients such as the Halite app); rotating refresh tokens; userinfo; RP-initiated logout.
- **ID token claims:** `sub` (a stable identifier), `preferred_username`, `name`, `email`, `email_verified`, `groups`.
- **Clients** are registered from the command line; first-party clients skip the consent screen.
- All Halite web conventions apply (CSP, CSRF tokens, Origin check).

*Status (2026-11-28):* E3 complete on halite-id branch `feat/E3-oidc`: keys and discovery, clients, authorization, tokens and userinfo, and RP-initiated logout (56 tests). See [02-design.md](02-design.md) and [03-security-model.md](03-security-model.md).

## E4 Passkeys
WebAuthn as a second factor, registered and managed on the account page. Passwordless sign-in: to be decided later.

*Status (2026-11-28):* built on halite-id branch `feat/E4-passkeys` (verification, account page, sign-in; 65 tests, also checked in headless Chromium). **Difference:** verification is Halite ID's own code on ring, not webauthn-rs (which needs OpenSSL); its parsers are fuzzed in CI (four targets, e4572aa). See [02-design.md](02-design.md) and [03-security-model.md](03-security-model.md).

## E5 Integrations
- An OpenID Connect client in halite-common (in halite-auth).
- Halite CI/CD: "Sign in with Halite ID", keeping **one** local admin sign-in (decision D17), and Halite ID groups mapped to CI/CD roles in its config.
- Forgejo configured as an OpenID Connect client (an authentication source), **without** automatic account linking by email (`ACCOUNT_LINKING` not `auto`; link by login or manually; security model).
- Production on the OVH VPS (decision D16): its own systemd unit and user, the `halite-id.ensui.dev` tunnel route, the backup timer.

**Later (not scheduled):** email verification by link, setting `email_verified` back to `true` after a user changes their address.

## E6 Hardening
A security review against a threat table of its own, backups, a runbook.
