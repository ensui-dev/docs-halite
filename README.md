# Halite documentation

Documentation for the Halite suite: separate, self-hosted Rust apps for CI/CD, Git hosting, project management, documentation and monitoring, with single sign-on. One folder per app; the code lives in each app's own repository.

## Suite
- [Vision](suite/vision.md): the apps, shared crates, how they integrate, order of work
- [Suite decisions](suite/decisions.md): decisions that apply to every app

## Apps and shared code
| Folder | App | Code repository | Status |
|---|---|---|---|
| [cicd/](cicd/) | Halite CI/CD: deploys with rollback through agents; pipelines later | halite-cicd | epics E1–E4 and most of E5 built: pull requests #1–#12 merged (through E3-S3), the rest open as #13–#29; control plane and agent in production; first real deploy of Virtual Clubroom on 2026-11-28 |
| [common/](common/) | Shared crates used by every app | halite-common | halite-core (`v0.1.0`); halite-auth, the full halite-ui and halite-audit released as `v0.2.0` |
| [id/](id/) | Halite ID: single sign-on for the Halite apps and Forgejo | halite-id (private) | E1 on GitHub; accounts (E2), OpenID Connect (E3) and passkeys (E4) built on branches not yet pushed; next integrations (E5); requirements and roadmap drafted |
| [app/](app/) | Halite app: mobile authenticator, dashboard and management (Android, iOS) | halite-app (local) | phase 0: Slint and Dioxus prototypes in progress; milestones decided |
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
