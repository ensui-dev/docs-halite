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
| 1 | medium | **PKCE downgrade:** a token request with a `code_verifier` was accepted even if the authorization request had no `code_challenge`, so an attacker who stripped PKCE from the request wasn't noticed | refused, per RFC 9700 §2.1.1 | fixed (halite-id 1bd3fff, pull request to come) |
| 2 | low | A consent form posted directly skipped the app-access check (D24); the token endpoint already refused such codes | no code is created without access | fixed (1bd3fff) |
| 3 | low | A `post_logout_redirect_uri` containing CR/LF caused a caught panic and a 500 (no header injection was possible) | URIs with control characters or whitespace are ignored | fixed (1bd3fff) |
| 4 | medium | **Open redirect in Halite CI/CD:** its return path allowed tabs, and browsers turn `/<TAB>/evil.example` into `//evil.example` in the post-sign-in meta refresh | all control characters refused | fixed in halite-cicd PR #34 (open, 2026-11-29) |
| 5 | low | PKCE is optional for confidential clients (the nonce and client secret already cover code injection; Forgejo may not send PKCE) | possible per-app "require PKCE" option | **open:** design choice |
| 6 | low | Adding a passkey (and probably making new recovery codes) needs only a valid session, not a recent sign-in, so a stolen session could add a passkey (the password is still needed to sign in) | possible: require a sign-in within the last 15 minutes for these changes | **open: the owner's call** |

## Still to review (later passes)
Session cookie attributes end to end; authorization on the account and admin pages (role changes, last-admin protection); recovery code storage; the setup link's lifecycle; headers and CSP across apps.
