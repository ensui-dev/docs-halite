# Backups and restore (control plane)

Built in story E5-S2 (halite-cicd PR #23, merged). Agents keep no state that needs backing up: their key and certificate can be re-issued by enrolling again, and job results live on the control plane.

**Two formats.** Up to 0.2.x (in production today) the database is SQLite and backups use format 1, described from "What a backup contains" below. **From 0.3.0 the database is PostgreSQL** (D38, D47; built in halite-cicd PR #38 (draft, not merged), on halite-db from halite-common PR #8): backups use format 2, described in the next section. Version 0.3.0 refuses format 1 backups, saying they come from before the move to PostgreSQL and pointing to `halite-cicd migrate-from-sqlite`.

## From 0.3.0: PostgreSQL (built, not merged)
**What a backup contains.** It's still a folder named after the time, with `-002`, `-003` and so on when several are made in the same second:
- `database.dump`: `pg_dump --format=custom --no-owner --no-privileges`. It's a consistent snapshot, safe to take while the control plane serves.
- `ca/ca.key`, `ca/ca.pem`, `ca/server.key`, `ca/server.pem`, and `secret.key`, as before.
- `MANIFEST`: the format (`halite-cicd-backup 2`), the app and its version, and a SHA-256 of every file.

Folders are still 0700 and files 0600. A backup is still built in a hidden `.partial` folder, `--keep` still defaults to 14, and `backup.create` and the "Copy it off this server too" reminder are unchanged. The timer, the unit and the manual command stay the same. The backup unit now also starts after `postgresql.service`.

`pg_dump`, `pg_restore` and `psql` are taken from the `PATH`, or from `PG_BIN` if it's set. They must be at least as new as the server's version. With the default peer authentication there's no password. If `database_url` contains one, it's passed in `PGPASSWORD`, never on the command line.

**Restoring.** PostgreSQL must be running and the database reachable. The control plane must be stopped: restore refuses while `<data_dir>/halite-cicd.lock` is held.
1. `sudo systemctl stop halite-cicd`
2. `sudo -u halite-cicd halite-cicd restore /var/lib/halite-cicd/backups/<backup> --config /etc/halite-cicd/config.toml`
   - First it checks the backup: the format, every file against its checksum, and that `pg_restore --list` can read the dump.
   - Then it sets the current state aside in `<data_dir>/pre-restore-<time>/`: a fresh `database.dump` of the current database, plus the files it replaces.
   - The backup's files are staged first and renamed into place only once the database step succeeds. That step replaces the database's `public` schema with the dump's in a single transaction (`DROP SCHEMA public CASCADE`, then the restored objects, run by `psql --single-transaction`). Tables added by newer migrations don't survive next to the restored ones, and a failure leaves both the database and the files as they were.
3. `sudo systemctl start halite-cicd`

The restore is still recorded as `backup.restore` in the restored audit log. Audit entries written between the backup and the restore exist only in the `pre-restore-<time>` dump.

**Going back after a restore.** The `pre-restore-<time>` folder has no `MANIFEST` (halite-db's `restore` writes only the dump and the moved files), so `halite-cicd restore` refuses it. Getting that state back means running `pg_restore` by hand and moving the files back. *Raised with the developer on 2026-12-01: a manifest there would make it restorable with the same command.*

## Up to 0.2.x: SQLite (in production)
### What a backup contains
`halite-cicd backup` writes a folder named after the time (`<YYYYMMDDTHHMMSSZ>`, with `-002`, `-003`, … for several in the same second) containing:
- `halite.db`: a consistent copy of the database made with SQLite's `VACUUM INTO`, safe while the control plane is running;
- `ca/ca.key`, `ca/ca.pem`, `ca/server.key`, `ca/server.pem`: the agents' certificate authority and the agent listener's certificate;
- `secret.key`: the key that opens stored registry credentials and webhook secrets;
- `MANIFEST`: the format (`halite-cicd-backup 1`), the program version, when it was made, and a SHA-256 checksum for every file.

Each backup is built in a hidden `.partial` folder and renamed only when complete. Folders are 0700 and files 0600. The newest N backups are kept (default 14). Every backup is recorded in the audit log (`backup.create`), and the command ends with the reminder "Copy it off this server too, encrypted: it holds the CA key and secret.key." (the installer's closing note and the backup unit's comments say the same).

**A backup is as sensitive as the server itself:** with the CA key, anyone could issue agent certificates your control plane accepts, or pose as your control plane to your agents; with `secret.key` they could open the stored registry passwords. Protect every copy accordingly.

### Automatic daily backups
`install-cicd.sh` installs and enables two systemd units:
- `halite-cicd-backup.timer`: daily at 03:00 plus a random delay of up to 1 hour; runs a missed backup at the next boot (`Persistent=true`).
- `halite-cicd-backup.service`: runs `halite-cicd backup --keep 14` once, as the `halite-cicd` user, sandboxed, with no network access, at low CPU and idle disk priority.

By default backups are written to `/var/lib/halite-cicd/backups`, on the same disk as the data. **Copy them off the server**, for example with rsync or restic run from another machine, preferably to encrypted storage (restic encrypts by default). A backup that only exists on the server doesn't survive losing the server.

To take one by hand:
```sh
sudo -u halite-cicd halite-cicd backup --config /etc/halite-cicd/config.toml            # options: --to DIR, --keep N (1–1000)
```

### Restoring
1. Stop the control plane:
   ```sh
   sudo systemctl stop halite-cicd
   ```
   Restore refuses to run while it's serving ("the control plane is running … stop it first"), because the running control plane holds a lock on `<data_dir>/halite-cicd.lock`. The same lock stops a second `serve` from starting on the same data.
2. Restore:
   ```sh
   sudo -u halite-cicd halite-cicd restore /var/lib/halite-cicd/backups/<backup> --config /etc/halite-cicd/config.toml
   ```
   Before changing anything it checks the manifest format, every checksum, and the database's own integrity check. The files it replaces (including the database's `-wal` and `-shm` files) are moved to `<data_dir>/pre-restore-<time>/`, not deleted.
3. Start it again:
   ```sh
   sudo systemctl start halite-cicd
   ```

The restore is recorded in the restored database's audit log (`backup.restore`). Audit entries written between the backup and the restore exist only in the `pre-restore-<time>` copy, so keep that copy if you need them.

**Restoring onto a new server:** install the control plane there ([install-control-plane.md](install-control-plane.md)), copy the backup over, and restore. Because the same CA and `secret.key` come back, enrolled agents keep working (point the agents' DNS name at the new server) and stored secrets still open.
