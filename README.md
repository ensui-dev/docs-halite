# Halite documentation

Documentation for the Halite suite: separate, self-hosted Rust apps for CI/CD, Git hosting, project management, documentation, monitoring, support and a suite dashboard. Each app works on its own; single sign-on and the links between apps are optional (D44). One folder per app; the code lives in each app's own repository.

## Suite
- [Vision](suite/vision.md): the apps, shared crates, how they integrate, order of work
- [Suite decisions](suite/decisions.md): decisions that apply to every app
- [Design system](suite/design-system.md): the shared look for web and mobile (D57; approved decisions DS1–DS15)
- [PostgreSQL for the whole suite](suite/postgresql.md): the move from SQLite (D38; in production since 2026-12-01)

## Apps and shared code
All Halite repositories are public since 2026-12-07 (D111), until Halite Forge hosts them with a clean history.

| Folder | App | Code repository | Status |
|---|---|---|---|
| [deploy/](deploy/) | Halite Deploy (formerly Halite CI/CD, D70): deploys with rollback on your own servers; pipelines later | halite-deploy (renamed from halite-cicd on 2026-12-03) | epics E1–E5 merged; control plane and `halite-host` in production; first real deploy and rollback of Virtual Clubroom on 2026-11-28; signing in through Halite ID since 2026-11-29; **v0.3.0 on PostgreSQL in production since 2026-12-01** |
| [common/](common/) | Shared crates used by every app | halite-common | halite-core, halite-auth, halite-ui, halite-audit (`v0.2.0`), halite-oidc (`v0.3.0`), halite-db and halite-audit on PostgreSQL (`v0.4.0`), `verify_access_token` (`v0.5.0`) |
| [id/](id/) | Halite ID: single sign-on for the Halite apps and Forgejo | halite-id | **in production** since 2026-11-29 (`halite-id.ensui.dev`; v0.3.0 on PostgreSQL since 2026-12-01), Halite Deploy signs in through it; next: ID-A for the Halite app, then Forgejo |
| [mobile/](mobile/) | Halite mobile apps: Halite Vault (formerly Halite Authenticator; its phone apps in halite-vault-mobile, and a web version planned at `vault.halite.sh`, D108), then Halite ID and Halite Deploy mobile; native UI on a shared Rust core | halite-core-mobile (renamed from halite-app on 2026-12-02); halite-vault, halite-id-mobile, halite-deploy-mobile (created 2026-12-02, the last as halite-cicd-mobile, renamed 2026-12-03; the last two still empty) | decided 2026-12-01 (D49–D55); N0 (shared core, UniFFI, Android AAR and iOS XCFramework), why a sign-in ended, and type, shapes and motion: halite-core-mobile PRs #17, #18 and #19, merged 2026-12-03 (no core release tagged yet); N1 (Halite Vault for Android) merged 2026-12-03 as halite-vault-mobile PR #1; Vault's step 8 screens being built |
| [app/](app/) | The Slint Halite app (frozen reference, D55) | halite-core-mobile, formerly halite-app | Slint chosen; M1 (encrypted authenticator) merged, with a TalkBack pass still to do; first device test on 2026-12-01; M2's app side merged (M2-S1 to M2-S4, the last on 2026-12-02); frozen |
| [fleet/](fleet/) | Halite Fleet (D81, named by D82): one hub for every server, for every app, at `fleet.halite.sh`; takes over Halite Deploy's servers and their connections (D83); a phone app (D84) | halite-fleet (to be created) | designed and approved 2026-12-04 (DS32); epic F1 planned; those merged on 2026-12-06, so it's next to build |
| [projects/](projects/) | Halite Projects: tickets, kanban, planning | — | first version decided 2026-12-01 (D35–D38, D43–D47); requirements and the PostgreSQL migration plan being drafted; built after the move to PostgreSQL (D47) |
| watch/ | Halite Watch: monitoring, logs, statuses | — | not started (phase 4) |
| [forge/](forge/) | Halite Forge: Git hosting, pull requests, CI, registry | — | not started; first in the order (D128); requirements are a draft for review |
| docs/ | Halite Docs: documentation app | — | not started (phase 7) |
| dash/ | Halite Dash: dashboards for every user, and the suite's control panel for admins (web and mobile) | — | added to the suite 2026-12-01 (D56); not started, place in the order to plan |
| desk/ | Halite Desk: help desk for feedback, reports and support | — | added to the suite 2026-12-01 (D43); not started, place in the order to confirm |

Folders for apps that haven't started are created when their planning begins.

## Conventions
- Documents state what is decided and built; anything not yet verified is marked as such.
- Decision numbers (D1, D2, …) are shared across the suite and app decision files.
- Story IDs are per app: `E<epic>-S<story>`.
- Examples and tests use a made-up person (`lee-m`, "Lee Moreau", `lee@example.net`), never the owner's name; `LICENSE` keeps its copyright line. The owner's request, confirmed by the owner to the repository workflow directly on 2026-12-08; done here in docs-halite PR #220 and in the code in halite-deploy PR #99 (d3f359e, from 7080594), halite-common PR #34 (f49d905, from 91edfef) and halite-id PR #31 (1bc1b87, from 1869b50) and halite-core-mobile PR #57 (4319f8d, from 77b6e3d, the `otpauth` tests' account name), all merged on 2026-12-08 (tests and examples only; as described in the pull requests).

Licence: [MIT](LICENSE)

## AI usage

Halite is built with AI assistance, and every change is reviewed by a person before it is merged. See [AI_USAGE.md](AI_USAGE.md).
