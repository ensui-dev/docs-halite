# Halite documentation

Documentation for the Halite suite: separate, self-hosted Rust apps for CI/CD, Git hosting, project management, documentation and monitoring, with single sign-on. One folder per app; the code lives in each app's own repository.

## Suite
- [Vision](suite/vision.md): the apps, shared crates, how they integrate, order of work
- [Suite decisions](suite/decisions.md): decisions that apply to every app

## Apps and shared code
| Folder | App | Code repository | Status |
|---|---|---|---|
| [cicd/](cicd/) | Halite CI/CD: deploys with rollback through agents; pipelines later | halite-cicd | epics E1–E5 merged; control plane and agent in production; first real deploy and rollback of Virtual Clubroom on 2026-11-28; next: signing in through Halite ID |
| [common/](common/) | Shared crates used by every app | halite-common | halite-core, halite-auth, halite-ui, halite-audit (`v0.2.0`), halite-oidc (`v0.3.0`) |
| [id/](id/) | Halite ID: single sign-on for the Halite apps and Forgejo | halite-id (private) | E1–E4 merged, and from E5 app access (S1, S2) and the `amr` claim (S4); next: Halite CI/CD and Forgejo signing in through it, then production; requirements and roadmap drafted |
| [app/](app/) | Halite app: mobile authenticator, dashboard and management (Android, iOS) | halite-app (local) | phase 0 measured (Slint, Dioxus, Tauri + Leptos); waiting for the owner's choice of stack |
| projects/ | Halite Projects: tickets, kanban, planning | — | not started (phase 3) |
| watch/ | Halite Watch: monitoring, logs, statuses | — | not started (phase 4) |
| forge/ | Halite Forge: Git hosting, pull requests, registry | — | not started (phase 6) |
| docs/ | Halite Docs: documentation app | — | not started (phase 7) |

Folders for apps that haven't started are created when their planning begins.

## Conventions
- Documents state what is decided and built; anything not yet verified is marked as such.
- Decision numbers (D1, D2, …) are shared across the suite and app decision files.
- Story IDs are per app: `E<epic>-S<story>`.

Licence: [MIT](LICENSE)
