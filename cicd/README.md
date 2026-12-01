# Halite CI/CD

Self-hosted deployments for Docker Compose projects on VPSes, with pipelines and runners (CI) to follow. Code: the halite-cicd repository.

- **halite-agent** runs on each application server. It connects *out* to the control plane over mutual TLS, accepts only a fixed set of commands (deploy a version, roll back, status) for the projects in its local config, and deploys with health checks and automatic revert.
- **halite-cicd** is the control plane: one Rust binary with the web dashboard (axum + Maud + htmx), the agent listener, an internal CA for agent certificates, and a SQLite database.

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
| *next* | merged, not yet tagged: the owner role (#36, D34), sha2 0.11.3 (#37, a dependency update so CI's cargo-deny passes) |
| *0.3.0, planned* | PostgreSQL (D38, D47): draft PR #38 |
