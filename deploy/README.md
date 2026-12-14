# Halite Deploy

> **Formerly Halite CI/CD** (renamed by the owner on 2026-12-03, D70), **on `https://deploy.halite.sh` since 2026-12-03** (D69; [../suite/halite-sh-migration.md](../suite/halite-sh-migration.md)). These pages were in `cicd/` until 2026-12-03. Production runs v0.5.0 under the new names since 2026-12-03: the binary `halite-deploy`, its units, `/etc/halite-deploy`, `/var/lib/halite-deploy` and the database `halite_deploy`; installs before v0.5.0 used `halite-cicd` in each of those places. Pages that record history (the deployment log and the decisions) keep the name Halite CI/CD as it was.

Self-hosted deployments for Docker Compose projects on VPSes, with pipelines and runners (CI) to follow. Code: the `ensui-dev/halite-deploy` repository, named halite-cicd until 2026-12-03 (GitHub redirects; pull request numbers carry over, so "halite-cicd PR #44" is halite-deploy PR #44).

- **halite-host** runs on each application server. It connects *out* to the control plane over mutual TLS, accepts only a fixed set of commands (deploy a version, roll back, status) for the projects in its local config, and deploys with health checks and automatic revert.
- **halite-deploy** is the control plane: one Rust binary with the web dashboard (axum + Maud + htmx), the host listener, an internal CA for the servers' certificates, and a PostgreSQL database (SQLite until v0.2.x).

## Documents
1. [Requirements](01-requirements.md)
2. [Design](02-design.md)
3. [Security model](03-security-model.md)
4. [Roadmap and stories](04-roadmap-and-stories.md)
5. [Decisions](05-decisions.md) (suite-wide ones: [../suite/decisions.md](../suite/decisions.md))
6. [Script driver contract](06-script-driver-contract.md): what a project's deploy script must do to be driven by Halite
- [Installing the control plane](install-control-plane.md)
- [Installing halite-host on a server](install-host.md)
- [Backups and restore](backup-restore.md)
- [Runbook](runbook.md): upgrades, break-glass deploys, enrolling and revoking servers, lost admin access, CA rotation
- [Production deployment](deployments/production.md): the owner's live installation
- [Security review, first pass](security-review-2026-11-28.md)
- [Integration: Virtual Clubroom's deploy script](integrations/vclubroom-deploy-script.md)
- [Language benchmark: C vs Rust vs Go](benchmark/language-comparison.md): why it's written in Rust

## Releases
| Tag | Contents |
|---|---|
| `v0.2.0` | the first tagged release: everything through epic E5, the security review fixes, CA rotation, and signing in through Halite ID (PR #34); version bump in PR #35 |
| `v0.2.1` | the owner role (#36, D34), sha2 0.11.3 (#37, a dependency update so CI's cargo-deny passes); tagged 2026-11-30 |
| `v0.3.0` | PostgreSQL (D38, D47) and the audit log protected from the app's own role (D48): PR #38, on halite-common `v0.4.0`; tagged 2026-12-01, **in production since 2026-12-01** |
| `v0.4.0` | the JSON API for the mobile apps: CICD-A (`/api/v1`, read with Halite ID access tokens), PR #39, and CICD-B (device keys; deploy, roll back and abandon from the app), PR #40; both merged 2026-12-02 ([02-design.md](02-design.md), "JSON API for the mobile apps"); tagged 2026-12-02 on 3d8d51d, on halite-common `v0.5.0`; **in production since 2026-12-02** ([deployments/production.md](deployments/production.md)) |
| `v0.5.0` | the first release as Halite Deploy (D70): reading your own device keys (#43), deployment chains, candidate versions, auto-deploy to the first stage and health on demand (E7-S1 to E7-S4a: #44, #45, #46, #48), pin-project-lite 0.2.19 (#47) and the rename with the installer's one-time move of an existing install (#50); version bump in PR #51; tagged 2026-12-03 on bf797c1 and published the same day (06:15 UTC) with `halite-deploy` and `halite-agent` for x86_64 and aarch64 and `SHA256SUMS`, the checksums verified; **in production since 2026-12-03**, installed in the halite.sh cutover ([deployments/production.md](deployments/production.md)) |
| `v0.6.0` to `v0.9.0` | *rows not yet written here*; the changes are in [04-roadmap-and-stories.md](04-roadmap-and-stories.md) and each tag's GitHub release |
| `v0.10.0` | the first release with the Next.js pages (D57, D118): Overview, Projects, Project, Job and History (#81, #89 to #92), typed from the OpenAPI document (#87) and checked for accessibility, size and layout (#86) and against the real API (#93); Deploy, Roll back and Abandon on the web (#96), signed with a second factor from the last 5 minutes (D123, #95); releases carry the pages with their own Node.js (#82, D121); the project page fixes (#97); made-up names in tests (#99); the installer's route list (#100). No migrations. Version bump in #98; tagged 2026-12-08 on 1e6a4cf; installed in production on 2026-12-08, with the pages routed through the tunnel the same day ([deployments/production.md](deployments/production.md)) |
| `v0.10.1` | a link from a server-rendered page opens the new pages in full (#101); version bump in #102; tagged 2026-12-08 on 917afa8; in production since 2026-12-08 |
| `v0.11.0` | the web review's API additions (#103), faster web CI (#104), the design review's fixes for the pages (#105), the Rust pages on halite-common `v0.8.0` (#106), “Confirm it's you” from the Rust pages (#109) and serde 1.0.230 (#110); version bump in #111; tagged 2026-12-14 on 7ce3057; no installation in production reported yet |
