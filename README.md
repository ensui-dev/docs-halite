# Halite documentation

Documentation for the Halite suite: separate, self-hosted Rust apps for CI/CD, Git hosting, project management, documentation and monitoring, with single sign-on. One folder per app; the code lives in each app's own repository.

## Suite
- [Vision](suite/vision.md): the apps, shared crates, how they integrate, order of work
- [Suite decisions](suite/decisions.md): decisions that apply to every app
- [PostgreSQL for the whole suite](suite/postgresql.md): the planned move from SQLite (D38; draft)

## Apps and shared code
| Folder | App | Code repository | Status |
|---|---|---|---|
| [cicd/](cicd/) | Halite CI/CD: deploys with rollback through agents; pipelines later | halite-cicd | epics E1–E5 merged; control plane and agent in production; first real deploy and rollback of Virtual Clubroom on 2026-11-28; v0.2.0 in production, signing in through Halite ID since 2026-11-29 |
| [common/](common/) | Shared crates used by every app | halite-common | halite-core, halite-auth, halite-ui, halite-audit (`v0.2.0`), halite-oidc (`v0.3.0`) |
| [id/](id/) | Halite ID: single sign-on for the Halite apps and Forgejo | halite-id (private) | **in production** since 2026-11-29 (v0.1.0, `halite-id.ensui.dev`), Halite CI/CD signs in through it; next: Forgejo |
| [app/](app/) | Halite app: mobile authenticator, dashboard and management (Android, iOS) | halite-app (private) | Slint chosen; M1 (encrypted authenticator with biometrics) started |
| [projects/](projects/) | Halite Projects: tickets, kanban, planning | — | first version decided 2026-12-01 (D35–D38); requirements and the PostgreSQL migration plan being drafted |
| watch/ | Halite Watch: monitoring, logs, statuses | — | not started (phase 4) |
| forge/ | Halite Forge: Git hosting, pull requests, registry | — | not started (phase 6) |
| docs/ | Halite Docs: documentation app | — | not started (phase 7) |

Folders for apps that haven't started are created when their planning begins.

## Conventions
- Documents state what is decided and built; anything not yet verified is marked as such.
- Decision numbers (D1, D2, …) are shared across the suite and app decision files.
- Story IDs are per app: `E<epic>-S<story>`.

Licence: [MIT](LICENSE)
