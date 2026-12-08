# PostgreSQL for the whole suite

Status: **in production since 2026-12-01** (19:33–19:35 UTC), following D38 and D47. Released in halite-common `v0.4.0` (PR #8), halite-cicd `v0.3.0` (PR #38) and halite-id `v0.3.0` (PR #15). Below is the plan as written before the move; what production runs is in [../deploy/deployments/production.md](../deploy/deployments/production.md) and [../id/deployments/production.md](../id/deployments/production.md). Server figures were measured by the developer on 2026-12-01, before the move.

**Server:** PostgreSQL 17 from Debian 13 on the OVH VPS (3.8 GB RAM, 2 vCPUs, 37 GB free, no PostgreSQL yet; Halite ID uses 6.6 MB of memory and Halite Deploy 8.6 MB today). Listening on a Unix socket only; one database and one role per app, peer authentication (no passwords), so each app's systemd user can only reach its own database.

**Code:** sqlx with the Postgres driver in all three apps; shared helpers in halite-common (pool, migrations, health check, backup). Queries move from SQLite SQL to Postgres SQL (types, `RETURNING`, `ON CONFLICT`, timestamps); the insert-only audit triggers are rewritten in PL/pgSQL. Tests run against a throwaway Postgres cluster started by the test harness (`initdb` in a temp dir), locally and in CI.

**Backups:** `pg_dump` per database (custom format) plus `secret.key`, with a MANIFEST as today; restore with `pg_restore` into a stopped app. The timers and `--keep` stay.

**Moving CI/CD and ID:** each app gets a one-time `migrate-from-sqlite <halite.db>` command that copies every table into the new database inside one transaction and checks row counts. Run with the service stopped, after a backup; the old SQLite files stay for rollback. Order: Halite Deploy first (less critical), then Halite ID; both before Halite Projects is built (D47, owner's decision on 2026-12-01). Production steps need the owner's OK.

**What changes for availability:** both apps then depend on the Postgres server. The CI/CD local admin sign-in (D17) still covers "Halite ID is down", but not "Postgres is down". A Postgres outage stops everything on the VPS.

## Notes from the documentation review
- **Who owns the tables.** With peer authentication, each app's system user connects as its own database role. If that role also owns the tables, it can drop the insert-only audit triggers, as the app can with SQLite today. PostgreSQL makes a stronger split possible: a separate owner role for migrations, and the app's role granted only what it needs (on the audit table, `INSERT` and `SELECT` only). **Adopted, decision D48 (owner's decision on 2026-12-01):** halite-db's `roles` module, in halite-common PR #8. Restoring then needs the superuser: `sudo halite-<app> restore`.
- **Breaking glass.** Halite Deploy's servers can still deploy when the control plane is down ([../deploy/runbook.md](../deploy/runbook.md), "Deploy when the control plane is down"); that path doesn't depend on PostgreSQL.
