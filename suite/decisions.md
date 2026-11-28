# Suite decisions

Decisions that apply to every Halite app. Numbers are shared with the per-app decision files (Halite CI/CD's are in [../cicd/05-decisions.md](../cicd/05-decisions.md)), so a number means the same decision everywhere.

## Made (2026-11-28)

| # | Decision | Why |
|---|---|---|
| D3a | Personal project | owner's choice |
| D5 | Licence: MIT, for every Halite repository | owner's choice |
| D6 | Repositories live as **private repositories on the owner's personal GitHub** until Halite Forge exists, then move | owner's choice; documentation lives in its own repository, **docs-halite** (decided 2026-11-28) |
| D9 | Halite is a **suite** of separate Rust apps: CI/CD, Forge, Projects, Docs, Watch, plus Halite ID; see [vision.md](vision.md) (Watch added 2026-11-28) | one coherent replacement for Forgejo, project tools and docs, with lower resource use and tight integration |
| D10 | **One repository per app plus `halite-common`** for the shared crates (ui, auth, audit, events, core); apps depend on halite-common by git tag. Local layout `~/halite/<repo>`; this repo is `halite-cicd`, its control-plane binary `halite-cicd`, its protocol crate `halite-cicd-proto`, the agent stays `halite-agent` | owner's choice (clean boundaries; shared changes are released from halite-common and picked up per app) Note (2026-11-28): halite-auth starts inside halite-cicd's workspace and moves to halite-common when Halite ID starts, and the dashboard components start in halite-cicd's `ui` module and move to halite-ui when a second app needs them, to avoid a release of halite-common for every change while they're being built. |
| D11 | Sign-in across the suite through **Halite ID**, an OpenID Connect provider built in phase 2, before the second app | one sign-in and 2FA for everything; apps stay independent |
| D12 | Order: CI/CD deploys → Halite ID → Projects → Watch → CI/CD pipelines → Forge → Docs (Watch placed after Projects on 2026-11-28); Forgejo runs meanwhile and the old repos are rescued first | owner's choice |
| D13 | While halite-common is private, apps' CI fetches it with a **fine-grained, read-only GitHub token for halite-common only**, stored as the `HALITE_COMMON_TOKEN` secret; no expiration (owner's choice) | keeps halite-common private; the token can read one repository and nothing else |

## Open

None at the moment.
