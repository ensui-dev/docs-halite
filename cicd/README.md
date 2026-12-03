# Halite CI/CD

> **Being renamed Halite Deploy** and moved to `deploy.halite.sh` (owner's decisions on 2026-12-03, D69 and D70 in [../suite/decisions.md](../suite/decisions.md)), after E7-S4a and before the rest of epic E7. The plan: [../suite/halite-sh-migration.md](../suite/halite-sh-migration.md). These pages keep the old name and the `cicd/` path until docs PRs #104 and #105 merge.

Self-hosted deployments for Docker Compose projects on VPSes, with pipelines and runners (CI) to follow. Code: the `ensui-dev/halite-deploy` repository, named halite-cicd until 2026-12-03 (GitHub redirects; pull request numbers carry over, so "halite-cicd PR #44" is halite-deploy PR #44).

- **halite-agent** runs on each application server. It connects *out* to the control plane over mutual TLS, accepts only a fixed set of commands (deploy a version, roll back, status) for the projects in its local config, and deploys with health checks and automatic revert.
- **halite-cicd** is the control plane: one Rust binary with the web dashboard (axum + Maud + htmx), the agent listener, an internal CA for agent certificates, and a PostgreSQL database (SQLite until v0.2.x).

## Documents
1. [Requirements](01-requirements.md)
2. [Design](02-design.md)
3. [Security model](03-security-model.md)
4. [Roadmap and stories](04-roadmap-and-stories.md)
5. [Decisions](05-decisions.md) (suite-wide ones: [../suite/decisions.md](../suite/decisions.md))
6. [Script driver contract](06-script-driver-contract.md): what a project's deploy script must do to be driven by Halite
- [Installing the control plane](install-control-plane.md)
- [Installing the agent on a server](install-agent.md)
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
