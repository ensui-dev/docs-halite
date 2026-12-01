# halite-common: shared crates

Rust crates every Halite app uses. Code: the halite-common repository; apps depend on a tagged version of it (decision D10 in [../suite/decisions.md](../suite/decisions.md)).

| Crate | Purpose | Status |
|---|---|---|
| **halite-core** | config, logging, health checks, database helpers, error pages; the shared `/healthz` report (`About`, `Health`, `Check`, `Status`: overall status is the worst check) | started in E1-S1 (v0.1.0): `About` and the health report |
| **halite-auth** | security primitives for accounts: password hashing and rules (Argon2id), TOTP, tokens, lockout; later an OpenID Connect client for Halite ID | moved here unchanged from halite-cicd (Halite ID story E1-S1; PR #2, merged) |
| **halite-ui** | the shared web interface: assets (CSS, vendored htmx and its extensions, `hl-fill.js`, `hl-nav.js`); streamed holes (`stream`); components (badge, card, table, empty, ago, skeleton, hole, QR code, icons); page frames `public_page(app, …)` and `app_page(&Shell, …)`, where `Shell` carries the app name, navigation and admin navigation entries, login, role, account link and CSRF token; and `web`: `harden()` (64 KiB body limit, 30 s timeout, panics caught, CSP and the other security headers, HSTS over https), `same_origin()` (the `Sec-Fetch-Site` rule), `asset_routes()`, `origin_of()` | moved here from halite-cicd and generalised for several apps (Halite ID story E1-S1; PR #2, merged) |
| **halite-audit** | the append-only audit log: `record()` with folding of repeated refusals, `Event`/`Outcome`/`Entry`, `search()` and `Filter`, `cli_actor()`, and the table schema with its triggers as a SQL constant (each app keeps its own migration, tested against it) | built in Halite ID's first E2 story (PR #3, merged); used by Halite ID; halite-cicd hasn't switched to it yet |
| **halite-oidc** | the OpenID Connect client (relying party) for apps signing in through Halite ID: authorization code flow with PKCE (S256), `state` and `nonce`, a confidential client with HTTP Basic, ES256 ID tokens; everything from the provider treated as untrusted (discovery must name exactly the configured issuer; HTTPS endpoints, plain HTTP only on localhost; signature from a published key, audience, issuer, expiry and nonce checked); `begin()`, `finish()`, `logout_url()`, and `used_second_factor()` (the `amr` claim contains `mfa`) | built for Halite ID's E5-S3 (PR #4), released in **`v0.3.0`** (tagged on 119294d); used by Halite CI/CD's sign-in through Halite ID (halite-cicd pins `v0.3.0`); its token and key parsers are fuzzed (halite-common PR #5): `jws` (canonical base64url round-trip; parsing, `alg`/`kid` and ES256 verification never panic) and `jwk` (single keys and key sets never panic; an accepted key is always a 65-byte point starting with `0x04`), 30 s each in CI on every pull request and push and 10 minutes weekly (Mondays 05:00 UTC); 1,044,945 local runs without a crash |
| **halite-events** | signed event format shared between apps | planned |

`v0.1.0` (PR #1, 429df9e) has halite-core and the first halite-ui skeleton. PR #2 (halite-auth and the full halite-ui) and PR #3 (halite-audit) are released as **`v0.2.0`** (tagged on abd47b5); PR #4 (halite-oidc) as **`v0.3.0`** (tagged on 119294d).

## Releases
| Tag | Contents |
|---|---|
| `v0.1.0` | halite-core and the first halite-ui skeleton (PR #1) |
| `v0.2.0` | halite-auth and the full halite-ui (PR #2), halite-audit (PR #3) |
| `v0.3.0` | halite-oidc (PR #4) |
| *next* | merged, not yet tagged: sha2 0.11.3 (#7, a dependency update so CI's cargo-deny passes; 0.11.2 was yanked) |

**How to release:** bump `[workspace.package] version` in `Cargo.toml`, merge, then tag `vX.Y.Z` with the same version; a CI job fails any tag whose version doesn't match (added in halite-common PR #6). Before that, the crates' version stayed `0.1.0` through `v0.2.0` and `v0.3.0`, so apps built on those tags report `core_version` 0.1.0 in their health reports (production Halite ID does); the next tag they pin will report correctly.
