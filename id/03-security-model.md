# Halite ID: security model

Status: started 2026-11-28 from what's built (E2, E3); a full threat table and review come in E6. Shared protections (sign-in, lockouts, sessions, headers, audit) are the same as Halite CI/CD's ([../cicd/03-security-model.md](../cicd/03-security-model.md)).

## What Halite ID protects
| Asset | Why it matters | Protection |
|---|---|---|
| Signing keys | whoever has one can sign in as anyone to every app | ES256 private keys sealed with `secret.key` in the database; rotation with `halite-id keys rotate` |
| `secret.key` | opens the signing keys | 0600 in the data directory; back up the whole data directory, encrypted |
| Client secrets | let an app exchange codes for tokens | shown once, stored as SHA-256, compared in constant time |
| Codes and tokens | grant access to apps | stored hashed; short-lived (codes 60 s, access and ID tokens 10 min); refresh tokens rotate, and any reuse revokes the whole family |
| Accounts | sign-in to every app at once | password plus mandatory authenticator code, recovery codes, lockouts, as in Halite CI/CD |

## Protections in the OpenID Connect flow (E3)
- Exact redirect-URI matching, and no redirects for unknown clients or mismatched URIs (no open redirects).
- PKCE with S256, required for public clients; codes bound to client, redirect URI, scopes, nonce and challenge; `iss` in the response (RFC 9207) against mix-up attacks.
- Code and refresh-token reuse revokes everything issued from that sign-in.
- Disabled users can't refresh; their access tokens stop working within 10 minutes.

## Differences from Halite CI/CD, and why
- **Session cookie `SameSite=Lax`** instead of `Strict`: single sign-on needs the cookie to be sent when an app sends someone to Halite ID. Cross-site form posts are still refused by the Origin check and CSRF tokens.
- **`/token` and `/userinfo` skip the Origin check**: they're called by apps' servers, not browsers, and are authenticated by client credentials or tokens instead.

## Open issues
- **`email_verified` is always `true`, but users can change their own email** on their account page, without any check. An app that trusts verified emails to match or link accounts could let one user take over another's account there by entering that person's email. Forgejo can do this, depending on its account-linking setting. Options: send `email_verified: false` (or only `true` for emails an admin entered), make email admin-only, or add email verification; and configure Forgejo not to link accounts by email automatically. Raised with the developer on 2026-11-28.
- **Built ahead of the owner's confirmation:** refresh-token family revocation and 10-minute access tokens implement requirements R5 and R6, which are still proposals ([01-requirements.md](01-requirements.md)).
