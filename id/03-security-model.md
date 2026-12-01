# Halite ID: security model

Status: started 2026-11-28 from what's built (E2, E3); a full threat table and review come in E6. Shared protections (sign-in, lockouts, sessions, headers, audit) are the same as Halite CI/CD's ([../cicd/03-security-model.md](../cicd/03-security-model.md)).

## What Halite ID protects
| Asset | Why it matters | Protection |
|---|---|---|
| Signing keys | whoever has one can sign in as anyone to every app | ES256 private keys sealed with `secret.key` in the database; rotation with `halite-id keys rotate` |
| Database (from 0.3.0) | accounts, keys (sealed), tokens, audit | local PostgreSQL, database `halite_id`, peer authentication over the Unix socket as the `halite-id` system user, so there's no database password; the audit log keeps halite-audit's triggers, which refuse UPDATE, DELETE and TRUNCATE (halite-id PR #15, v0.3.0, in production since 2026-12-01) |
| `secret.key` | opens the signing keys | 0600 in the data directory; back up the whole data directory, encrypted |
| Client secrets | let an app exchange codes for tokens | shown once, stored as SHA-256, compared in constant time |
| Codes and tokens | grant access to apps | stored hashed; short-lived (codes 60 s, access and ID tokens 10 min); refresh tokens rotate, and any reuse revokes the whole family |
| Admin accounts | control over every user | only the owner changes, resets or disables admins (D34); the owner can't be demoted or disabled until ownership is handed over |
| Accounts | sign-in to every app at once | password plus mandatory authenticator code, recovery codes, lockouts, as in Halite CI/CD; passkeys or security keys as an alternative second factor (E4) |
| Passkeys | a registered key signs in as that person (with their password) | only public keys stored; user verification required; counter must increase; challenges single-use, per session and purpose, 5 minutes |

## The audit log on PostgreSQL (from 0.3.0)
**Protected from the app's own role (D48; halite-common PR #8, used by halite-cicd #38 and halite-id #15).** Each app has two PostgreSQL roles. The login role owns the app's tables. A second role, which can't log in, owns the database, the `public` schema, `audit_log` and its guard function; the app has only `SELECT` and `INSERT` on the log (and `SELECT` on its identity sequence, which `pg_dump` needs). Each protecting run revokes every other role's grant on the log and its sequence, so a grant the app made while it briefly owned a freshly loaded dump doesn't survive. It also refuses a log that isn't a plain table, or that has inheritance parents or children, so rows can't be hidden in or routed through a child table (halite-common PR #8). In the developer's container rehearsals on 2026-12-01 (Debian 13, upgrading from the released SQLite versions), the app was refused `UPDATE`, `DELETE`, `TRUNCATE`, `ALTER TABLE … DISABLE TRIGGER`, `DROP TABLE`, `DROP FUNCTION`, `DROP SCHEMA` and `DROP DATABASE`. Restoring needs the superuser (`sudo halite-<app> restore`). The dump is loaded as the app, so a planted dump can't do more than the app could, and the guard is rebuilt from the program's own SQL. **Remaining risk:** a restore brings back whatever data the backup holds, and a compromised app could write a backup with fabricated or missing audit entries. Restore only backups copied off the server or otherwise trusted. The protection is set up only for the default local database: with a custom `database_url`, the installer neither creates the roles nor protects the log; operators can do it by hand ([../cicd/install-control-plane.md](../cicd/install-control-plane.md), "Protecting a database with a custom `database_url`"), but restoring such a database isn't supported by the command line. Someone with root or PostgreSQL superuser access can still change anything. Later: a hash chain and export.

## Host hardening (E5-S6)
The systemd unit uses Halite CI/CD's strict sandbox (strict file-system protection, no home folders, no new privileges, restricted system calls, empty capabilities, memory limit) and adds `IPAddressAllow=localhost` / `IPAddressDeny=any`: Halite ID only answers the tunnel on localhost and never connects out, so it can't be used to reach anything else even if compromised. (Remove those two lines if it ever listens publicly.) Backups contain `secret.key`, which seals the signing keys: protect copies like the server itself. From 0.3.0 the unit still has `IPAddressDeny=any`. The Unix socket to PostgreSQL isn't IP traffic, and the unit keeps `AF_UNIX` in `RestrictAddressFamilies`, so the sandbox stays the same.

## Protections in the OpenID Connect flow (E3)
- Exact redirect-URI matching, and no redirects for unknown clients or mismatched URIs (no open redirects).
- PKCE with S256, required for public clients; a verifier without a challenge is refused (no downgrade, E6); codes bound to client, redirect URI, scopes, nonce and challenge; `iss` in the response (RFC 9207) against mix-up attacks.
- Code and refresh-token reuse revokes everything issued from that sign-in.
- Disabled users can't refresh; their access tokens stop working within 10 minutes.
- App access (E5-S1): an app that declares roles only admits people holding one; roles that need approval stay closed until an admin approves; losing every granting group removes the role at the next refresh.
- Sign-out: without a valid ID-token hint Halite ID asks before signing out (no silent sign-out by other sites); redirects after sign-out only to an app's registered site; token encodings are canonical, so a token has one spelling only.

## Differences from Halite CI/CD, and why
- **Session cookie `SameSite=Lax`** instead of `Strict`: single sign-on needs the cookie to be sent when an app sends someone to Halite ID. Cross-site form posts are still refused by the Origin check and CSRF tokens.
- **`/token` and `/userinfo` skip the Origin check**: they're called by apps' servers, not browsers, and are authenticated by client credentials or tokens instead.

## Reviews
- [First pass, 2026-11-29](security-review-2026-11-29.md): the OpenID Connect flow and Halite CI/CD's sign-in; four findings fixed (a PKCE downgrade and an open redirect among them), one open (PKCE for confidential clients), finding 6 fixed by decision D27 (re-authentication for adding passkeys), one accepted (fast hashing of recovery codes); a second pass found no new holes.

## Issues and constraints
- **Own WebAuthn and CBOR code (E4):** WebAuthn is verified by Halite ID's own code on ring instead of a library (webauthn-rs needs OpenSSL), including a hand-written CBOR reader for data that comes straight from the browser. *Fuzzing added (2026-11-28, halite-id PR #3):* four cargo-fuzz targets (CBOR reader; WebAuthn registration; WebAuthn assertion against ES256 and EdDSA keys; JOSE: canonical base64url, key IDs and ES256 verification, covering the logout `id_token_hint`), run in CI for 30 s each on every pull request and push and 10 minutes weekly (Mondays 04:30 UTC), with crashing inputs kept as artifacts; 546,577 local runs without a crash. Still to come: an explicit look at these parsers in the E6 security review. Attestation isn't evaluated (any authenticator is accepted), the usual choice for personal use.
- *Fixed (2026-11-28, halite-id PR #2):* `email_verified` was always `true` although users can change their own email, which could let one user take over another's account in an app that links accounts by verified email. Now it comes from `users.email_verified` (migration 0009): `true` for addresses an admin entered (and for existing users), `false` once a user changes their own address to a different one; saving the same address keeps it. A verification link that sets it back to `true` is a future story.
- **Constraint for E5:** Forgejo's OpenID Connect source must not link existing accounts automatically by email (its `ACCOUNT_LINKING` not set to `auto`); link by login or manually.
- **Built ahead of the owner's confirmation:** refresh-token family revocation and 10-minute access tokens implement requirements R5 and R6, which are still proposals ([01-requirements.md](01-requirements.md)).
