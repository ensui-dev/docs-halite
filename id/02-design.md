# Halite ID: design

Status: started 2026-11-28, written as Halite ID is built. Scope and hosting: suite decisions D15–D18 ([../suite/decisions.md](../suite/decisions.md)). Roadmap: [04-roadmap-and-stories.md](04-roadmap-and-stories.md) (draft).

Halite ID shares its foundations with Halite Deploy through halite-common (halite-core, halite-auth, halite-ui, halite-audit; [../common/README.md](../common/README.md)), so sign-in, sessions, lockouts, security headers and the audit log behave the same way in both. Where a behaviour is the same as in CI/CD, this document says so and points to [CI/CD's design](../deploy/02-design.md) instead of repeating it.

## Configuration (E1-S2)
`/etc/halite-id/config.toml` by default; unknown keys are refused.
```toml
data_dir = "/var/lib/halite-id"            # optional; this is the default
[web]
listen = "127.0.0.1:8081"                  # socket address (example)
public_url = "https://halite-id.ensui.dev" # also the OpenID Connect issuer; https (or http://localhost); no trailing slash
client_ip_header = "CF-Connecting-IP"      # optional
```

## Database
**From 0.3.0: PostgreSQL** (D38, D47; halite-id PR #15, released in v0.3.0, in production since 2026-12-01; on halite-common's halite-db, `v0.4.0`). `database_url` in the config defaults to `postgres:///halite_id?host=/run/postgresql`: peer authentication over the Unix socket, with up to 8 connections, a 5-second wait for a free one, and a 30-second statement timeout. The migrations start again from `0001_schema`, which includes a unique index on `lower(email)`, and `0002_audit`. `halite-id migrate-from-sqlite <halite.db>` copies an old installation once. Backups are `pg_dump` plus `secret.key` ([../deploy/backup-restore.md](../deploy/backup-restore.md)). The `data_dir` keeps `secret.key` and the lock. Up to 0.2.x (in production until 2026-12-01): SQLite in `<data_dir>/halite.db`, with the same settings and file modes as halite-cicd. Migrations:
- `0001_settings`: the settings table;
- `0002_accounts`: `users`, `user_setups`, `sessions`, `groups`, `group_members`;
- `0003_audit`: the audit log, which must equal halite-audit's shared schema (a test enforces it);
- `0004_recovery_codes`: one-time recovery codes, stored as SHA-256 hashes;
- `0005_signing_keys`, `0006_clients`, `0007_authorization` (authorization codes and remembered consents), `0008_tokens` (access and refresh tokens): the OpenID Connect provider (E3);
- `0009_email_verified`: whether each user's email address is vouched for;
- `0011_app_access`: `app_roles` (per app; approval `auto` or `admin`), `app_role_groups` (which groups grant a role), `app_access` (requests and decisions: pending, approved, denied);
- `0010_passkeys`: `passkeys` (unique credential ID, algorithm, public key, sign counter, name, created and last used) and `webauthn_challenges` (per session and purpose, 32 bytes, 5 minutes, usable once).

## Accounts (E2-S2, E2-S3)
Merged in halite-id PR #1 (30 tests).
- **Users:** login (`a-z`, `0-9`, `-`, 1–39 characters; becomes the `preferred_username` claim), display name (1–100 characters, no control characters), email (unique, compared case-insensitively, basic validation), role.
- **Roles:** `admin` manages Halite ID itself; `member` can only sign in. What someone may do in each app comes from their **groups**, which each app maps to its own roles.
- **Groups:** name (`a-z`, `0-9`, `-`, 1–39; sent to apps as is) and a description. Removing a group removes its memberships. A user's group names will become the `groups` claim.
- **Setup links, reset, disable and sessions** work as in Halite Deploy.

## Sign-in
Ported from Halite Deploy:
- the setup page sets a password and an authenticator (the QR code and `otpauth://` link name the issuer "Halite ID");
- two-step sign-in (`/login`, then `/login/code`), with single-use codes;
- lockouts per login-and-address pair and per address;
- sessions expire after 12 hours idle or 7 days at most;
- the same-origin rule on POSTs and CSRF tokens on signed-in forms;
- every change and sign-in recorded through halite-audit.

The cookie is `__Host-halite-id` over HTTPS and `halite_id` over plain HTTP (local testing), so it never collides with Halite Deploy's. Since E3-S3 it's `SameSite=Lax` rather than `Strict` (difference from Halite Deploy): a `Strict` cookie isn't sent when an app sends someone to Halite ID, which would break single sign-on. The Origin check and CSRF tokens are unchanged, and sign-in carries a safe `next` path through both steps so people return to the app's request.

The home page greets the signed-in user; signed-out visitors are sent to `/login`. Navigation: Home, plus Users and Groups for admins, and the account link.

## Recovery codes (E2-S4)
- 10 codes per user, each 12 symbols shaped `xxxx-xxxx-xxxx`, drawn from 31 symbols with no look-alikes (no `0`/`o`, no `1`/`l`/`i`): about 59 random bits each. Stored as SHA-256 only (a slow hash adds nothing at that strength). A new set replaces the old one.
- Shown once, on the page that completes account setup.
- The second sign-in step (`/login/code`) accepts either a 6-digit authenticator code or a recovery code; a recovery code can be typed in any case, with spaces or dashes. It's used up when it works, audited as `signin.recovery` (ok or denied), and subject to the same lockouts.

## Pages (E2-S5)
- **Your account** (`/account`):
  - Profile: name and email (they're sent to apps); audited `account.profile`.
  - Change password, new authenticator, sessions: as in Halite Deploy, with one difference (D65): a password change or a new authenticator also revokes every refresh and access token Halite ID issued, so every app and phone is signed out, as an admin reset already did. Only the current browser session stays. Phones' device keys stay registered. With halite-id PR #19, the confirmation reads "Password changed. Your other sessions and apps are signed out within 10 minutes." (DS26), because access tokens already issued last that long. It links to each app's list of phones that can act for the person. An app registers its list with `halite-id client device-keys-url <id> <url> --verb <verb>` (or `--none`; migration 0004 adds `device_keys_url` and `device_keys_verb`; audited `client.device_keys_url`). With the verb `deploy` the link reads "Review phones that can deploy"; without a verb, "Review phones in <app>". With none registered there's no link (D44). The sign-out is merged (halite-id PR #18); the link, its wording and the verb are merged too (halite-id PR #19). The confirmation is also to link to "Review phones that approve your sign-ins", Halite ID's own Phones page (D65, DS26), once that page exists with the Halite ID mobile app's approvals.
  - Recovery codes: how many are unused, and "Make new recovery codes" (needs the current password and a code; shows the new set once; the old codes stop working; audited `account.recovery_codes`, ok or denied).
- **Users** (`/users`, admins): add a user (login, name, email, role member or admin), which shows the setup link; change role, reset, disable; admins can't act on themselves here, and the last enabled admin is protected.
- **Groups** (`/groups`, admins): the list with member counts and an add form (name and "What it's for"); each group's page (`/groups/<name>`) with "Add a member" (choosing among enabled users who aren't members), "Remove from group" and "Remove this group" (with a confirmation). Audited `group.add`, `group.join`, `group.leave`, `group.remove`.

## OpenID Connect provider (E3)
Merged in halite-id PR #2 (56 tests, including an ID token verified against the published JWKS).

### Keys and discovery (E3-S1)
- ES256 signing keys (ring); the key ID is the RFC 7638 thumbprint. Private keys are sealed with `<data_dir>/secret.key` (ChaCha20-Poly1305), as in Halite Deploy. The first key is created on first use.
- `halite-id keys rotate` makes a new active key; retired keys stay in the JWKS for 48 hours (longer than any token they signed can live), then disappear.
- `/.well-known/openid-configuration` (issuer = `public_url`) and `/jwks`.

### Clients (E3-S2)
- **Confidential** clients (e.g. Forgejo) get a secret `hcs_…`, shown once, stored as SHA-256, compared in constant time. **Public** clients (e.g. the Halite app) have no secret and must use PKCE.
- Redirect URIs must match exactly: `https`; `http` only for loopback; or a private-use scheme containing a dot (e.g. `dev.ensui.halite:/callback`); no fragments.
- First-party clients skip the consent screen.
- Command line: `halite-id client add <id> --name N --redirect URI … [--public] [--first-party]`, `client secret <id>` (new secret), `client remove <id>`, `client list`.

### Authorization (E3-S3): `GET /authorize`
- An unknown client or a redirect URI that doesn't match gets an error page, never a redirect; other errors go back to the app with `state`.
- `response_type=code` only; the `openid` scope is required; PKCE with S256 only (verifier 43–128 characters), required for public clients. `prompt=none` returns `login_required` or `consent_required` instead of showing a page.
- Consent is per client and set of scopes, and remembered; the consent form (`POST /authorize`, Allow / Don't allow) carries a CSRF token.
- The authorization code `hco_…` lasts 60 seconds, is stored hashed, and is bound to the client, redirect URI, scopes, nonce, PKCE challenge and sign-in time. It's returned with `state` and `iss` (RFC 9207).
- Audited `oidc.authorize` and `oidc.consent`.

### Tokens (E3-S4): `POST /token`, `/userinfo`
- **Client authentication:** HTTP Basic (URL-encoded) or `client_secret_post`; public clients send only `client_id`.
- **Authorization code grant:** the code must be unused and unexpired, for the same client and redirect URI, with a matching S256 verifier. Reusing a code revokes every token issued from it (its family).
- **Refresh token grant:** refresh tokens rotate on every use; reusing a used one revokes the family; disabled users are refused.
- **Tokens:**
  | Token | Form | Lifetime |
  |---|---|---|
  | ID token | ES256 JWT: `iss`, `aud`, `sub` (the user's numeric ID as a string; users are never deleted), `iat`, `exp`, `auth_time`, `nonce`, `amr` (how the person signed in, below), and per scope: `profile` → `preferred_username`, `name`; `email` → `email`, `email_verified` (`true` only for addresses an admin entered; `false` after a user changes their own, since halite-id PR #2; see the security model); `groups` → `groups` | 10 minutes |
  | access token | `hat_…`, opaque | 10 minutes |
  | refresh token | `hrt_…`, opaque | 30 days |
- `Cache-Control: no-store` on every response; errors as in RFC 6749; audited `oidc.token`.
- `GET`/`POST /userinfo` with a Bearer access token; otherwise 401 `invalid_token`.
- `/token` and `/userinfo` are exempt from the Origin check (apps call them server to server).
- **`amr`** (E5-S4, halite-id PR #6): how the person signed in, recorded with the session and kept across refreshes: `pwd` (password only, the first sign-in step), `pwd otp mfa` (password and an authenticator or recovery code), `pwd hwk user mfa` (password and a passkey with user verification). `mfa` means a second factor was used; apps that require one check for it (halite-oidc's `used_second_factor()`).

### Sign-out (E3-S5): `GET /logout` (OpenID Connect RP-Initiated Logout 1.0)
- **With a valid `id_token_hint`** (one of Halite ID's own ID tokens: ES256 signature checked against a key still in the JWKS, its issuer, and the app as audience): the person is signed out of Halite ID at once (audited `signout` with detail "by <client>"), then sent to `post_logout_redirect_uri` (with `state`) only if it's on the same scheme and host as one of the app's registered redirect URIs, otherwise to `/login`. A hint whose audience isn't the given `client_id`: 400.
- **Without a valid hint:** a confirmation page ("Sign out of Halite ID?") that submits to the existing `POST /logout` with a CSRF token, so another site can't sign people out silently. Visitors already signed out are sent to a registered site, or shown "You're signed out of Halite ID".
- Apps' own sessions are untouched: there's no back-channel logout yet.
- **Base64url decoding is canonical:** leftover bits must be zero and a lone final symbol is rejected, so a token has exactly one valid spelling (tests found that changing the last signature character didn't change the decoded bytes).

## Passkeys and security keys (E4)
Merged in halite-id PR #3 (65 tests). A second factor, used instead of an authenticator code; passwordless sign-in is not built (to decide later).

**Own WebAuthn verification (difference from the roadmap):** the planned webauthn-rs crate needs OpenSSL, which conflicts with the suite's pure-Rust static builds (ring and rustls only), so Halite ID verifies WebAuthn itself on ring:
- `cbor.rs`: a minimal, bounded CBOR reader (definite lengths only, nesting at most 8, every length checked).
- **Registration** (attestation `none`): client data of type `webauthn.create` with the issued challenge, exactly the expected origin and not cross-origin; authenticator data with the RP ID hash (SHA-256 of the RP ID), user present, user verified (required) and attested credential data; COSE key ES256 / P-256 (stored as a 65-byte point) or EdDSA / Ed25519 (32 bytes). RSA keys aren't supported. Attestation statements aren't evaluated.
- **Assertion:** the signature over authenticator data ‖ SHA-256(client data JSON), ES256 (DER) or Ed25519; the sign counter must increase, unless both the stored and the new value are 0 (authenticators without a counter).

**On the account page:** a "Passkeys and security keys" card listing them, with Remove (with a confirmation) and a name field plus "Add a passkey". `POST /account/passkeys/options` (since decision D27 it first needs the current password and a code, checked before any challenge is issued: a wrong pair gets 403 "The password or code is wrong.", is audited `passkey.add` denied, and stores no challenge; RP ID = `public_url`'s host; ES256 and EdDSA; user verification required; resident key preferred; attestation none; the person's existing keys excluded; at most 10 per user), `POST /account/passkeys`, `POST /account/passkeys/{id}/remove`. Audited `passkey.add` (ok or denied) and `passkey.remove`.

**At sign-in:** if the person has passkeys, the code step offers "use a passkey". `POST /login/passkey/options` (needs the password-stage session and the `X-CSRF-Token` header) lists only that person's keys; `POST /login/passkey` checks the response against that person's stored key (user verification required), updates the counter and last use, replaces the session with a full one under a new token, and returns the safe next path. Failures count toward the same lockouts; audited `signin.passkey`.

**Browser side:** `assets/hl-passkey.js`, served by Halite ID as `/static/hl-passkey-<hash>.js`, so the CSP doesn't change.

**Tested:** a software P-256 authenticator end to end in the test suite, and in headless Chromium with a virtual CTAP2 authenticator (DevTools protocol): registered from the account page, then used at the code step. **Fuzzed** (halite-id PR #3): the CBOR reader, registration and assertion parsing, and JOSE decoding, in a separate cargo-fuzz workspace on `nightly-2026-11-20`, 30 s per target in CI on every pull request and 10 minutes weekly.

## App access (E5-S1, decision D24)
Merged in halite-id PR #4 (71 tests).
- **Roles per app:** each app (client) can declare roles; each role is granted by one or more groups and has an approval mode, `auto` (the default) or `admin` (an admin approves each person once). Approval is a gate on top of groups: leaving every group that grants a role removes it. Apps that declare no roles stay open to every signed-in user.
- **At `/authorize`:** with no role, the person sees "No access"; with a role that needs approval, "Waiting for approval", and a pending request is recorded. With `prompt=none` the answer is `access_denied`. Audited `oidc.access.request` and `oidc.access`.
- **The `roles` claim:** the ID token and userinfo carry the person's roles in that app, recomputed on every refresh; a refresh with no role left gets `invalid_grant`.
- **Command line** (all audited): `halite-id app role set <client> <role> [--group G …] [--approval auto|admin]`, `app role remove <client> <role>`, `app roles <client>`, `access list [--pending]`, `access approve <login> <client> <role>`, `access deny <login> <client> <role>`.
- **Admin pages** (E5-S2, halite-id PR #4): **Apps** (`/apps`: each app's roles, or "Open to every signed-in user"); each app's page (`/apps/{client}`: a roles card with the granting groups, "Automatic" or "An admin approves each person", and Remove with a confirmation; an "Add or change a role" form with name, groups as checkboxes and the approval choice); **Access requests** (`/access`: pending requests first, with person, app, role and when asked, and Approve / Deny; then decided requests with the decision, who decided, and a button to change it). Admins see "N access requests are waiting…" on the home and Apps pages; the admin navigation gains Apps and Access requests. Members get 403; every POST checks the CSRF token; changes are audited `app.role.set`, `app.role.remove`, `access.approve`, `access.deny`, with the deciding admin's login (`cli:<user>` from the command line). Known cosmetic issue: in halite-ui's inline forms a link-style button sits slightly lower than a filled one (a halite-common fix for later).

## Production packaging (E5-S6)
Merged in halite-id PR #7 (74 tests; installer tried in a Debian container, backup and restore by hand); released in halite-id v0.1.0. Step by step: [install.md](install.md).
- **Backups:** `halite-id backup [--to DIR] [--keep N]` (default `<data_dir>/backups`, keeping 14) writes a consistent copy of the database (`VACUUM INTO`, safe while serving) and `secret.key`, with a checksum manifest; folders 0700, files 0600. `halite-id restore <dir>` checks the checksums and the database's integrity, refuses while Halite ID runs (`serve` holds `<data_dir>/halite-id.lock`), and moves replaced files to `pre-restore-<time>/`. A port of Halite Deploy's backup module; a candidate for halite-common later, to avoid two copies.
- **systemd:** `halite-id.service` (user `halite-id`, `StateDirectory=halite-id`, `check` before start, the same sandbox as halite-cicd, plus network access limited to localhost: `IPAddressAllow=localhost`, `IPAddressDeny=any`, since it's reached only through the tunnel and makes no outgoing connections); `halite-id-backup.service` and `.timer` (daily at 03:00 plus up to an hour, keeping 14).
- **Installer** `install-id.sh [--admin LOGIN --email E --name N] [--binary PATH] [--no-start]`: refuses to start while `public_url` is still the example (it's the issuer in every token).
- **Releases:** a tag `vX.Y.Z` builds static musl tarballs for x86-64 and arm64 with `SHA256SUMS`; pull requests that touch packaging get a dry run.

- **Redirects after form posts** (halite-id PR #12, merged 2026-11-30; released in v0.2.0, in production since v0.3.0 on 2026-12-01): Halite ID's Content Security Policy has `form-action 'self'`, and browsers apply it to every redirect that follows a form post. In headless Chromium, a post answered with a redirect to another site, directly or through a same-site hop, was blocked. That broke **Allow/Deny on the consent page** (third-party apps) and **a fresh sign-in started by an app** (the code form, then `/authorize`, then the app's `redirect_uri`). Fix: a middleware for the whole router. A post whose redirect leaves the site, or goes to `/authorize`, gets a `no-store` page with a meta refresh and a Continue link instead, keeping `Set-Cookie`; redirects within the site are unchanged. The target comes only from the server's own `Location` header and is HTML-escaped in both places.
- **Owner role** (decision D34; halite-id PR #11, merged 2026-11-30, migration 0013; released in v0.2.0, in production since v0.3.0 on 2026-12-01): `users.is_owner`, at most one owner (a unique partial index). When the migration runs, the oldest active admin becomes the owner (in production: `ensui`); when there's no owner, the first admin created becomes it. **Only the owner** makes someone an admin (by changing their role or adding them as admin) and changes, resets or disables admins; other admins keep managing members. The owner can't be demoted or disabled, on the pages or from the command line, until another admin is made owner. "Make owner" on the users page (`POST /users/{login}/owner`, owner only, with a confirmation, audited `user.owner`) hands ownership to an enabled admin; the previous owner stays an admin. Command line: `user role <login> <role>` (keeps the last-admin rule) and `user owner <login>` (also recovers ownership if the owner's account is lost); `user list` marks the owner. The users page shows "admin · owner"; admin rows are read-only for other admins ("Only the owner changes admins"), and the admin role is offered only to the owner.

## Tokens for an API, revocation and the Android app (ID-A; halite-id PR #16, released in v0.4.0, in production since 2026-12-02)
Implements D39 and D41 for the Halite app's M2.
- **APIs:** a registered client becomes an API with `halite-id client resource <id> <https://…>` (or `--none`). The URI is its RFC 8707 resource indicator, for example Halite Deploy's public URL, and must be `https://host[/path]` with no query or fragment. Migration `0003_app_tokens` adds `resource` to clients (unique when set), authorization codes and refresh tokens.
- **Asking for one:** only a first-party app may name an API with `resource` in the authorization request; others are refused. The token request may repeat the same resource but not name another, and refreshes keep it.
- **The access token** is then a JWT for that API (RFC 9068): `typ` `at+jwt`, `aud` the resource, the person's roles in that API, valid 10 minutes, signed with the ID-token keys. The API checks it offline against `/jwks`. Without `resource`, the access token stays opaque and works only at `/userinfo`.
- **Revocation** (`POST /revoke`, RFC 7009, listed in discovery as `revocation_endpoint`), with the same client authentication as `/token`:
  - A refresh token ends its whole sign-in (the token family).
  - An opaque access token stops working at `/userinfo`. A JWT access token stays valid at an API until it expires, at most 10 minutes, because APIs check it offline.
  - Unknown tokens, and tokens of another client, get the same answer, so the endpoint can't be used to test tokens.
- **Android app (`[android_app]`, optional):** with `package` and `sha256_cert_fingerprints` set, Halite ID serves `/.well-known/assetlinks.json` for the app (cached 1 hour) and a plain page at `/app/callback` for when the App Link doesn't open the app.
  - *Merged (halite-id PR #20, for 0.5.0):* several phone apps, one `[[android_app]]` table each, with `name`, `path`, `package` and `sha256_cert_fingerprints`. `assetlinks.json` lists them all; each app's callback is `/app/<path>/callback` (its own fallback page, never the code), unknown paths give 404, and paths and packages must be unique, so a link resolves to a single package. The single `[android_app]` table and `/app/callback` are removed; production configures none, so nothing breaks. Halite Deploy's phone app uses `/app/deploy/callback` (D70; configured in production on 2026-12-03).

## Asking for a fresh sign-in (halite-id PR #24, 4144b06; in production since Halite ID v0.6.0 on 2026-12-06)
Needed by Halite Deploy's D77. As reported by the developer and checked against that commit:
- `/authorize` honours `prompt=login` and `max_age` (seconds; 0 means the same as `prompt=login`; an unreadable value counts as 0).
- When the session is older than `max_age`, or `prompt=login` is sent, the session ends and `/login?next=…&login=<the same login>` shows "Sign in again" with the note "The app asks you to confirm it's you: sign in again, with your second factor." The way back to `/authorize` leaves `prompt` and `max_age` out.
- With `prompt=none`, the app gets `login_required` instead.
- Discovery adds `prompt_values_supported` `["none", "login"]`, and the ID token's `auth_time` says when the sign-in happened.

## Command line
Run as the owner of the data directory; every change is recorded in the audit log.

| Command | Does |
|---|---|
| `halite-id user add <login> --email E --name N [--admin]` | creates a user and prints a setup link `<public_url>/setup/hs1_…`, valid 1 hour |
| `halite-id user reset <login>`, `user disable <login>`, `user list` | as in Halite Deploy |
| `halite-id group add <name> [--description T]`, `group remove <name>`, `group list` | manage groups |
| `halite-id group join <group> <login>`, `group leave <group> <login>`, `group members <group>` | manage memberships |
| `halite-id audit [--limit N]` | read the audit log |
| `halite-id --version`, `check`, `serve` | as in Halite Deploy |

## Next
The rest of E5: admin pages for app roles and access requests, an OpenID Connect client in halite-common, Halite Deploy and Forgejo signing in through Halite ID, production.
