# halite-common: shared crates

Rust crates every Halite app uses. Code: the halite-common repository; apps depend on a tagged version of it (decision D10 in [../suite/decisions.md](../suite/decisions.md)).

| Crate | Purpose | Status |
|---|---|---|
| **halite-core** | config, logging, health checks, database helpers, error pages; the shared `/healthz` report (`About`, `Health`, `Check`, `Status`: overall status is the worst check) | started in E1-S1 (v0.1.0): `About` and the health report |
| **halite-auth** | security primitives for accounts: password hashing and rules (Argon2id), TOTP, tokens, lockout; later an OpenID Connect client for Halite ID | moved here unchanged from halite-cicd (Halite ID story E1-S1) |
| **halite-ui** | the shared web interface: assets (CSS, vendored htmx and its extensions, `hl-fill.js`, `hl-nav.js`); streamed holes (`stream`); components (badge, card, table, empty, ago, skeleton, hole, QR code, icons); page frames `public_page(app, …)` and `app_page(&Shell, …)`, where `Shell` carries the app name, navigation and admin navigation entries, login, role, account link and CSRF token; and `web`: `harden()` (64 KiB body limit, 30 s timeout, panics caught, CSP and the other security headers, HSTS over https), `same_origin()` (the `Sec-Fetch-Site` rule), `asset_routes()`, `origin_of()` | moved here from halite-cicd and generalised for several apps (Halite ID story E1-S1) |
| **halite-audit** | the append-only audit log: `record()` with folding of repeated refusals, `Event`/`Outcome`/`Entry`, `search()` and `Filter`, `cli_actor()`, and the table schema with its triggers as a SQL constant (each app keeps its own migration, tested against it) | built on halite-common branch `feat/ID-E2-S1-audit` (2a5501d, 2026-11-28; Halite ID's first E2 story); used by Halite ID |
| **halite-events** | signed event format shared between apps | planned |

`v0.1.0` (PR #1, 429df9e) has halite-core and the first halite-ui skeleton. The move of halite-auth and the full halite-ui is halite-common PR #2 (6b86f20, fe08e33, b54d1ab), not yet merged on 2026-11-28; it will be tagged `v0.2.0`. Until then halite-cicd pins revision `b54d1ab`.
