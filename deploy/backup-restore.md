# Backups and restore (control plane)

Built in story E5-S2 (halite-cicd PR #23, merged). Servers running `halite-host` keep no state that needs backing up: their key and certificate can be re-issued by enrolling again, and job results live on the control plane.

**Two formats.** Up to 0.2.x (in production until 2026-12-01) the database is SQLite and backups use format 1, described from "What a backup contains" below. **From 0.3.0 the database is PostgreSQL** (D38, D47; halite-cicd PR #38, released in v0.3.0 and in production since 2026-12-01, on halite-db from halite-common PR #8, `v0.4.0`): backups use format 2, described in the next section. Version 0.3.0 refuses format 1 backups, saying they come from before the move to PostgreSQL and pointing to `halite-cicd migrate-from-sqlite`.

## From 0.3.0: PostgreSQL (in production since 2026-12-01)
**What a backup contains.** It's still a folder named after the time, with `-002`, `-003` and so on when several are made in the same second:
- `database.dump`: `pg_dump --format=custom --no-owner --no-privileges`. It's a consistent snapshot, safe to take while the control plane serves.
- `ca/ca.key`, `ca/ca.pem`, `ca/server.key`, `ca/server.pem`, and `secret.key`, as before.
- `MANIFEST`: the format (`halite-deploy-backup 2`), the app and its version, and a SHA-256 of every file.

Folders are still 0700 and files 0600. A backup is still built in a hidden `.partial` folder, `--keep` still defaults to 14, and `backup.create` and the "Copy it off this server too" reminder are unchanged. The timer, the unit and the manual command stay the same. If the CA or `secret.key` doesn't exist yet (right after installing, before the control plane has served), `backup` creates them, as serving would, so a first backup works. The backup unit now also starts after `postgresql.service`.

`pg_dump`, `pg_restore` and `psql` are taken from the `PATH`, or from `PG_BIN` if it's set. They must be at least as new as the server's version. With the default peer authentication there's no password. If `database_url` contains one, it's passed in `PGPASSWORD`, never on the command line.

**Backups from before the rename can't be restored by v0.5.0** (checked in the code: the manifest's first line must be `halite-deploy-backup 2`, and a backup made under the old name says `halite-cicd-backup 2`; its dump also names the old roles). That includes production's backups up to the move on 2026-12-03 and the installer's own backup at the move. To go back to one, use v0.4.0 (the rollback in [../suite/halite-sh-migration.md](../suite/halite-sh-migration.md)).

**Restoring.** PostgreSQL must be running. The control plane must be stopped, because restore refuses while `<data_dir>/halite-deploy.lock` is held. **Restore runs as root** (with the default `database_url`): the audit log is protected from the app's own database role (D48), so only PostgreSQL's superuser can replace the database. Run as the service user, it refuses with "… run the restore as root (sudo halite-deploy restore …)".
1. `sudo systemctl stop halite-deploy`
2. `sudo halite-deploy restore /var/lib/halite-deploy/backups/<backup> --config /etc/halite-deploy/config.toml`
   1. It checks the backup: the format, every file against its checksum, and that `pg_restore --list` can read the dump.
   2. It sets the current state aside in `<data_dir>/pre-restore-<time>/`: a `database.dump` of the current database, the files it replaces, and a `MANIFEST`. That folder is a backup in its own right.
   3. It builds the restored database next to the live one, as `halite_deploy_restoring`. The superuser creates it. **The dump is loaded over a connection that logs in as the app**, so a dump planted in the app's directory can't do more than the app could. Then, as the superuser, it rebuilds the audit log's guard from the program's own SQL (nothing the dump defined is kept), sets ownership and grants, and records `backup.restore` as the app.
   4. It swaps the databases by renaming. The previous database is kept as `halite_deploy_pre_restore_<time>`, and the command prints how to drop it once all is well: `sudo -u postgres dropdb halite_deploy_pre_restore_<time>`. Until then it takes up disk space.
   5. It renames the backup's staged files into place, owned by the service user. A failure before the swap leaves the live database and the files untouched.
   6. Run as root, it refuses to follow symlinks in the data directory, and it opens the lock file with `O_NOFOLLOW`.
3. `sudo systemctl start halite-deploy`

Audit entries written between the backup and the restore exist only in the kept database and in the `pre-restore-<time>` dump.

**Going back after a restore:** run the same command on `<data_dir>/pre-restore-<time>/`. Or, with the control plane stopped, swap the kept database back by renaming it.

**Only restore backups you trust.** A restore rebuilds the guard and the permissions, but the **data** is whatever the backup holds. A compromised control plane could write a backup with fabricated or missing audit entries. Restore from copies kept off the server, or from backups you otherwise trust.

Checked against halite-common PR #8, halite-cicd PR #38 and halite-id PR #15 on 2026-12-01.

## Up to 0.2.x: SQLite (in production until 2026-12-01)
### What a backup contains
`halite-deploy backup` writes a folder named after the time (`<YYYYMMDDTHHMMSSZ>`, with `-002`, `-003`, … for several in the same second) containing:
- `halite.db`: a consistent copy of the database made with SQLite's `VACUUM INTO`, safe while the control plane is running;
- `ca/ca.key`, `ca/ca.pem`, `ca/server.key`, `ca/server.pem`: the hosts' certificate authority and the host listener's certificate;
- `secret.key`: the key that opens stored registry credentials and webhook secrets;
- `MANIFEST`: the format (`halite-cicd-backup 1`), the program version, when it was made, and a SHA-256 checksum for every file.

Each backup is built in a hidden `.partial` folder and renamed only when complete. Folders are 0700 and files 0600. The newest N backups are kept (default 14). Every backup is recorded in the audit log (`backup.create`), and the command ends with the reminder "Copy it off this server too, encrypted: it holds the CA key and secret.key." (the installer's closing note and the backup unit's comments say the same).

**A backup is as sensitive as the server itself:** with the CA key, anyone could issue server certificates your control plane accepts, or pose as your control plane to your servers; with `secret.key` they could open the stored registry passwords. Protect every copy accordingly.

### Automatic daily backups
`install-deploy.sh` installs and enables two systemd units:
- `halite-deploy-backup.timer`: daily at 03:00 plus a random delay of up to 1 hour; runs a missed backup at the next boot (`Persistent=true`).
- `halite-deploy-backup.service`: runs `halite-deploy backup --keep 14` once, as the `halite-deploy` user, sandboxed, with no network access, at low CPU and idle disk priority.

By default backups are written to `/var/lib/halite-deploy/backups`, on the same disk as the data. **Copy them off the server**, for example with rsync or restic run from another machine, preferably to encrypted storage (restic encrypts by default). A backup that only exists on the server doesn't survive losing the server.

To take one by hand:
```sh
sudo -u halite-deploy halite-deploy backup --config /etc/halite-deploy/config.toml            # options: --to DIR, --keep N (1–1000)
```

### Restoring
1. Stop the control plane:
   ```sh
   sudo systemctl stop halite-deploy
   ```
   Restore refuses to run while it's serving ("the control plane is running … stop it first"), because the running control plane holds a lock on `<data_dir>/halite-deploy.lock`. The same lock stops a second `serve` from starting on the same data.
2. Restore:
   ```sh
   sudo -u halite-deploy halite-deploy restore /var/lib/halite-deploy/backups/<backup> --config /etc/halite-deploy/config.toml
   ```
   Before changing anything it checks the manifest format, every checksum, and the database's own integrity check. The files it replaces (including the database's `-wal` and `-shm` files) are moved to `<data_dir>/pre-restore-<time>/`, not deleted.
3. Start it again:
   ```sh
   sudo systemctl start halite-deploy
   ```

The restore is recorded in the restored database's audit log (`backup.restore`). Audit entries written between the backup and the restore exist only in the `pre-restore-<time>` copy, so keep that copy if you need them.

**Restoring onto a new server:** install the control plane there ([install-control-plane.md](install-control-plane.md)), copy the backup over, and restore. Because the same CA and `secret.key` come back, enrolled servers keep working (point the hosts' DNS name at the new server) and stored secrets still open.
