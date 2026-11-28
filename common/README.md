# halite-common: shared crates

Rust crates every Halite app uses. Code: the halite-common repository; apps depend on a tagged version of it (decision D10 in [../suite/decisions.md](../suite/decisions.md)).

| Crate | Purpose | Status |
|---|---|---|
| **halite-core** | config, logging, health checks, database helpers, error pages; the shared `/healthz` report (`About`, `Health`, `Check`, `Status`: overall status is the worst check) | started in E1-S1: `About` and the health report |
| **halite-ui** | Maud components, CSS design tokens, layout, `suspense()` streaming, htmx setup and hardening | started in E1-S1: page layout skeleton (text always escaped). The dashboard's real components (E4-S1) live **for now in halite-cicd's `ui` module** and move here when a second app needs them |
| **halite-auth** | security primitives for accounts: password hashing and rules, TOTP, tokens, lockout; later OpenID Connect client for Halite ID | built in Halite CI/CD story E3-S4, **for now inside halite-cicd's workspace** (`crates/halite-auth`); moves here when Halite ID starts |
| **halite-audit** | insert-only audit log | planned |
| **halite-events** | signed event format shared between apps | planned |

"Started in E1-S1" is released as halite-common `v0.1.0` (merged in PR #1, commit 429df9e, 2026-11-28).
