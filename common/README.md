# halite-common: shared crates

Rust crates every Halite app uses. Code: the halite-common repository; apps depend on a tagged version of it (decision D10 in [../suite/decisions.md](../suite/decisions.md)).

| Crate | Purpose | Status |
|---|---|---|
| **halite-core** | config, logging, health checks, database helpers, error pages; the shared `/healthz` report (`About`, `Health`, `Check`, `Status`: overall status is the worst check) | started in E1-S1: `About` and the health report |
| **halite-ui** | Maud components, CSS design tokens, layout, `suspense()` streaming, htmx setup and hardening | started in E1-S1: page layout skeleton (text always escaped) |
| **halite-auth** | accounts, sessions, CSRF, roles, API tokens; OpenID Connect client for Halite ID | planned (Halite CI/CD story E3-S4) |
| **halite-audit** | insert-only audit log | planned |
| **halite-events** | signed event format shared between apps | planned |

"Started in E1-S1" refers to branch `feat/E1-S1-workspace`, not yet merged on 2026-11-28.
