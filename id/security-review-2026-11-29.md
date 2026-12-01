# Halite ID security review, first pass (2026-11-29)

Story E6. Done by the developer, covering Halite ID's OpenID Connect flow and Halite CI/CD's new sign-in through it. Recorded here as reported; the fixes were checked against their commits by the documentation session.

## Reviewed and found sound
- **`/authorize`:** exact `redirect_uri` match; `response_type=code` only; PKCE S256 only, required for public clients; `state` and `nonce` length-capped.
- **`/token` client authentication:** confidential clients must present their secret, public clients none; disabled clients refused; one non-revealing error.
- **Code exchange:** single use with family revocation on reuse; bound to the client; 60-second expiry; `redirect_uri` must match; a code presented by the wrong client isn't consumed.
- **Refresh tokens** bound to their client.
- **Origin check** exempts only `/token` and `/userinfo`.
- **Consent form** protected by its CSRF token.
- **Return paths:** Halite ID's `safe_next` rejects control characters; the sign-out redirect check isn't fooled by `userinfo@host` tricks; Halite CI/CD's own redirects only use numeric IDs and validated project names.

## Findings
| # | Severity | Finding | Fix | Status |
|---|---|---|---|---|
| 1 | medium | **PKCE downgrade:** a token request with a `code_verifier` was accepted even if the authorization request had no `code_challenge`, so an attacker who stripped PKCE from the request wasn't noticed | refused, per RFC 9700 §2.1.1 | fixed (halite-id PR #8) |
| 2 | low | A consent form posted directly skipped the app-access check (D24); the token endpoint already refused such codes | no code is created without access | fixed (halite-id PR #8) |
| 3 | low | A `post_logout_redirect_uri` containing CR/LF caused a caught panic and a 500 (no header injection was possible) | URIs with control characters or whitespace are ignored | fixed (halite-id PR #8) |
| 4 | medium | **Open redirect in Halite CI/CD:** its return path allowed tabs, and browsers turn `/<TAB>/evil.example` into `//evil.example` in the post-sign-in meta refresh | control characters and backslashes refused (browsers also treat `\` like `/`) | fixed (halite-cicd PR #34) |
| 5 | low | PKCE is optional for confidential clients (the nonce and client secret already cover code injection; Forgejo may not send PKCE) | possible per-app "require PKCE" option | **open:** design choice |
| 6 | low | Adding a passkey needs only a valid session, so a stolen session could add a passkey (the password is still needed to sign in). The second pass confirmed it's the only security-relevant account change without re-authentication: changing the password and making new recovery codes already need the current password and a code | ask for the current password and a code when adding a passkey too (consistent with the other changes, rather than a time window) | **fixed** (decision D27; halite-id PR #9) |
| 7 | low | Recovery codes (about 59 bits: 12 symbols from a 31-symbol alphabet) are stored with fast SHA-256, so after a database leak a determined attacker could guess them offline; but a recovery code never signs anyone in without the password | possibly a slow hash later | **accepted** for now |

## Second pass (2026-11-29): no new holes
Reviewed and found sound:
- **Session cookie:** `HttpOnly`, `SameSite=Lax` (needed for single sign-on), `Secure` and the `__Host-` prefix over HTTPS; the cookie that clears it has the same attributes.
- **Setup links:** valid 1 hour, single use, stored only as SHA-256, replaced when reissued, refused for disabled users.
- **Recovery codes:** stored as SHA-256, consumed atomically (only an unused code can be marked used); making new ones needs the current password and a code (see finding 7 for their strength).
- **Admin pages:** admins can't change their own role or disable themselves, and the last active admin can't be removed or disabled; role changes, resets and disabling all pass through that guard with a CSRF token.

Finding 6 was refined and finding 7 added (table above).

## Found later (2026-11-29)
| # | Severity | Finding | Fix | Status |
|---|---|---|---|---|
| 8 | medium | **Any admin could demote, disable or reset another admin** (a reset hands over a setup link for that admin's account), in Halite ID and in Halite CI/CD. Reported by the owner; the second pass had checked only self-protection and the last admin | an owner role above the admins (decision D34) | fixed in the code (halite-id PR #11, halite-cicd PR #36, both merged 2026-11-30); production still behaves the old way until releases with them are deployed |

## Still to review (later passes)
Headers and CSP across the apps. (Halite CI/CD's admin pages were covered by its own review, [../cicd/security-review-2026-11-28.md](../cicd/security-review-2026-11-28.md).)
