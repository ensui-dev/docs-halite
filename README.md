# Halite documentation

Documentation for the Halite suite: separate, self-hosted Rust apps for CI/CD, Git hosting, project management, documentation and monitoring, with single sign-on. One folder per app; the code lives in each app's own repository.

## Suite
- [Vision](suite/vision.md): the apps, shared crates, how they integrate, order of work
- [Suite decisions](suite/decisions.md): decisions that apply to every app

## Apps and shared code
| Folder | App | Code repository | Status |
|---|---|---|---|
| [cicd/](cicd/) | Halite CI/CD: deploys with rollback through agents; pipelines later | halite-cicd | first two stories (workspace and CI, protocol crate) built, not yet merged |
| [common/](common/) | Shared crates used by every app | halite-common | first crates (halite-core, halite-ui) released as `v0.1.0` |
| id/ | Halite ID: single sign-on | — | not started (phase 2) |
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
