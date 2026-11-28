# Backups and restore (control plane)

Built in story E5-S2 (halite-cicd branch `feat/E5-S2-backups`, 21e79ac and 22ae1a6, not yet merged on 2026-11-28). Agents keep no state that needs backing up: their key and certificate can be re-issued by enrolling again, and job results live on the control plane.

## What a backup contains
`halite-cicd backup` writes a folder named after the time (`<YYYYMMDDTHHMMSSZ>`, with `-002`, `-003`, … for several in the same second) containing:
- `halite.db`: a consistent copy of the database made with SQLite's `VACUUM INTO`, safe while the control plane is running;
- `ca/ca.key`, `ca/ca.pem`, `ca/server.key`, `ca/server.pem`: the agents' certificate authority and the agent listener's certificate;
- `secret.key`: the key that opens stored registry credentials and webhook secrets;
- `MANIFEST`: the format (`halite-cicd-backup 1`), the program version, when it was made, and a SHA-256 checksum for every file.

Each backup is built in a hidden `.partial` folder and renamed only when complete. Folders are 0700 and files 0600. The newest N backups are kept (default 14). Every backup is recorded in the audit log (`backup.create`), and the command ends with the reminder "Copy it off this server too, encrypted: it holds the CA key and secret.key." (the installer's closing note and the backup unit's comments say the same).

**A backup is as sensitive as the server itself:** with the CA key, anyone could issue agent certificates your control plane accepts, or pose as your control plane to your agents; with `secret.key` they could open the stored registry passwords. Protect every copy accordingly.

## Automatic daily backups
`install-cicd.sh` installs and enables two systemd units:
- `halite-cicd-backup.timer`: daily at 03:00 plus a random delay of up to 1 hour; runs a missed backup at the next boot (`Persistent=true`).
- `halite-cicd-backup.service`: runs `halite-cicd backup --keep 14` once, as the `halite-cicd` user, sandboxed, with no network access, at low CPU and idle disk priority.

By default backups are written to `/var/lib/halite-cicd/backups`, on the same disk as the data. **Copy them off the server**, for example with rsync or restic run from another machine, preferably to encrypted storage (restic encrypts by default). A backup that only exists on the server doesn't survive losing the server.

To take one by hand:
```sh
sudo -u halite-cicd halite-cicd backup --config /etc/halite-cicd/config.toml            # options: --to DIR, --keep N (1–1000)
```

## Restoring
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
