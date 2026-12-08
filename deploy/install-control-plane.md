# Installing the control plane

How to set up `halite-deploy` on its own server (decision D4: a small VPS). Matches halite-cicd's README and `packaging/` (merged in halite-cicd PR #15). The full operations runbook comes in story E5-S3.

## Before you start
- **From 0.3.0: PostgreSQL on the same server** (Debian: `apt install postgresql`). Since v0.3.0 (halite-cicd PR #38); up to 0.2.x the database is an SQLite file and this isn't needed. With the default `database_url` (`postgres:///halite_cicd?host=/run/postgresql`), the installer sets up two PostgreSQL roles (D48). `halite-cicd` is the app's login role: it owns the app's tables and can create new ones. `halite_cicd_owner` can't log in: it owns the database `halite_cicd`, the `public` schema and the audit log, of which the app may only read and add rows. As root, the installer runs:
  1. `halite-deploy db-setup-sql | runuser -u postgres -- psql` (the roles and the database);
  2. `halite-deploy check` as the service user (it stops here, without error, if the configuration isn't usable yet);
  3. the one-time move from SQLite (`migrate-from-sqlite`), if `halite.db` is there;
  4. `halite-deploy migrate` as the service user (the migrations, before the service starts);
  5. `halite-deploy db-protect-sql | runuser -u postgres -- psql`, which hands the audit log and its guard to the owner role and leaves the app only `SELECT` and `INSERT` on it.

  `halite-deploy db-setup-sql` and `db-protect-sql` only print the SQL, so you can read it first. The app connects over the Unix socket with peer authentication, so no password exists anywhere. **If `database_url` is set to something else**, the installer leaves the database alone: you create it beforehand, the installer **doesn't protect the audit log**, and restores run as the service user (as root, `restore` refuses any database but the default one). To protect it anyway, see "Protecting a database with a custom `database_url`" below. Without PostgreSQL, the installer stops with "PostgreSQL isn't installed: install it first …".
- A server with systemd and the `ca-certificates` package (needed to reach container registries), and root access.
- A DNS name for the host port (servers connect to it; it goes into the listener's certificate), set to **DNS only** if it's on Cloudflare (its proxy can't carry the mutual-TLS connection), and for the dashboard a Cloudflare Tunnel (a "Published application" to `http://127.0.0.1:8080`). From 0.10.0 the web pages run on `127.0.0.1:3000` and get their own routes on the same hostname: the paths `^/$`, `^/history$`, `^/jobs/[0-9]+(/live)?$` and `^/_next/.*` to `http://localhost:3000`, placed **above** the hostname's catch-all route to 8080, since Cloudflare uses the first route that matches and the dashboard adds new routes at the bottom. Everything else, including `/projects`, `/servers`, `/api` and `/hooks/`, stays on 8080 for now. Cloudflare Access in front of the dashboard is optional; if you use it, leave `/hooks/` open for registry webhooks (decision D3 and design §2.5).

## 1. Install
From the release's `halite-deploy-vX.Y.Z-linux-<arch>.tar.gz` (static builds for x86-64 and arm64; check it against `SHA256SUMS` as for `halite-host`):
```sh
tar -xzf halite-deploy-vX.Y.Z-linux-x86_64.tar.gz && cd halite-deploy-vX.Y.Z-linux-x86_64
sudo ./install-deploy.sh --no-start
```
The installer creates the system user `halite-deploy`, installs `/usr/local/bin/halite-deploy` and the systemd unit, creates `/var/lib/halite-deploy` (0700, the service user's) and `/etc/halite-deploy` (0750, root and the `halite-cicd` group), and writes `/etc/halite-deploy/config.toml` (0640) from the example if there isn't one. It checks the configuration and enables the service but doesn't start it.

**Use `--no-start` on the first install.** Without it, the service would start with the example values before you've set your own. (Alternatively, put your own `config.toml` in `/etc/halite-deploy` before the first run; the installer keeps an existing one.)

## 2. Configure
```sh
sudoedit /etc/halite-deploy/config.toml
```
```toml
data_dir = "/var/lib/halite-deploy"          # the hosts' CA and secret.key (managed by systemd); up to 0.2.x also the SQLite database
# database_url = "postgres:///halite_deploy?host=/run/postgresql"   # from 0.3.0; this is the default

[web]
listen = "127.0.0.1:8080"                  # loopback; published through the Cloudflare Tunnel
public_url = "https://halite.example.net"  # used for links, the Origin check and HSTS
client_ip_header = "CF-Connecting-IP"      # behind Cloudflare, the client's real address

[hosts]
listen = "[::]:7443"                       # the host port (mutual TLS); [::] covers IPv4 and IPv6
address = "halite.example.net:7443"        # what servers connect to; its host goes into the certificate
```
All fields: design §2.5.

## 3. Start and create the first admin
```sh
sudo ./install-deploy.sh --admin <your-login>
```
The installer checks the configuration as the service user (and stops with instructions if it isn't usable), creates the admin account and prints your one-time setup link (valid 1 hour), then enables and starts the service. The link signs in as the new admin, so don't leave it in shared logs. Open the link to choose a password and set up your authenticator app (design §2.5, Accounts).

## 4. Firewall
Open the host port (7443 above) only to your servers' addresses, for IPv4 and IPv6 (decision D3). The dashboard listens on loopback only; reach it through the Cloudflare Tunnel. With nftables, a table of its own leaves your other rules (SSH included) untouched; this is how the production server does it:
```
table inet halite {
    set hosts_v4 { type ipv4_addr; flags interval; elements = { 203.0.113.10 } }
    set hosts_v6 { type ipv6_addr; flags interval; elements = { 2001:db8:1::/64 } }
    chain input {
        type filter hook input priority 0; policy accept;
        tcp dport 7443 ip saddr @hosts_v4 accept
        tcp dport 7443 ip6 saddr @hosts_v6 accept
        tcp dport 7443 counter drop
    }
}
```
Put it in `/etc/nftables.conf` (the example addresses are placeholders, and the set names are free to choose) and run `systemctl enable --now nftables`. Check from outside that 7443 is filtered, and from an enrolled server that it connects.

## Admin commands
Run them as the service user, never as root (they refuse to, because root-owned files would break the service):
```sh
sudo -u halite-deploy halite-deploy servers add <server> --config /etc/halite-deploy/config.toml
sudo -u halite-deploy halite-deploy user add <login> --role deployer --config /etc/halite-deploy/config.toml
# from v0.5.0 (E7-S1, halite-deploy PR #44, merged, in v0.5.0, in production since 2026-12-03): link projects in order, first stage first
sudo -u halite-deploy halite-deploy chain add <name> <qa project> <production project> --config /etc/halite-deploy/config.toml
sudo -u halite-deploy halite-deploy audit --config /etc/halite-deploy/config.toml
```
Next: [install `halite-host` on each application server](install-host.md).

## Backups
The installer enables a daily backup (03:00 plus up to an hour) into `/var/lib/halite-deploy/backups`, keeping 14 (from 0.3.0 a `pg_dump` of the database plus the CA and `secret.key`). They're on the same disk, so **copy them off the server** (rsync or restic from another machine, preferably encrypted): each backup holds the hosts' CA key and `secret.key`. How to restore: [backup-restore.md](backup-restore.md).

## Protecting a database with a custom `database_url`
The installer only automates the default local setup (intended, confirmed by the developer on 2026-12-01). On another PostgreSQL server you can set up the same protection (D48) by hand:
1. **Before the first start**, as your PostgreSQL superuser, connected to the `postgres` database: `halite-deploy db-setup-sql | psql …`. It creates the login role `halite-deploy` (without a password: add one with `ALTER ROLE` if your server needs it), the owner role `halite_deploy_owner` (no login), and the database `halite_deploy`. The names are fixed, so `database_url` must point at `halite_deploy` and log in as `halite-cicd`. The script uses `psql` meta-commands, so run it with `psql`.
2. As the app: `halite-deploy migrate --config …`.
3. As the superuser again: `halite-deploy db-protect-sql | psql …`.
4. **After every upgrade**, repeat step 3 once the upgrade's migrations have run.

**Restoring** a protected database on a custom server isn't supported by the command line: root restore reaches the local superuser through `runuser`. You'd repeat its steps by hand:
1. create a new database owned by `halite_deploy_owner`;
2. load the dump into it while logged in as `halite-deploy`;
3. run `db-protect-sql` against it;
4. with the control plane stopped, swap it in by renaming.

The other choice is to leave such a database unprotected and restore as the service user. *Possible later:* a `--superuser-url` option for `restore` (not built).

For Halite ID it's the same with `halite-id`, the database `halite_id` and the owner role `halite_id_owner`.

## Upgrading
Run `install-deploy.sh` from the newer release package again; it keeps the configuration and restarts the service.

**Upgrading from Halite CI/CD (before v0.5.0):** the v0.5.0 installer moves the install once, when `/etc/halite-cicd` exists and `/etc/halite-deploy` doesn't: it backs up with the old binary, renames the database and roles, the system user and group, and `/etc` and `/var/lib`, and rewrites the paths in `config.toml` (keeping the old file as `config.toml.before-rename`). Details: [../suite/halite-sh-migration.md](../suite/halite-sh-migration.md), section 1. **Backups made before the move can't be restored by v0.5.0** ([backup-restore.md](backup-restore.md)); the way back to them is v0.4.0.

**Upgrading to 0.3.0 (the move to PostgreSQL, halite-cicd PR #38; done in production on 2026-12-01).** This was under the old names, `halite-cicd`:
1. Install PostgreSQL first: `apt install postgresql`.
2. Take a backup with the old version: `HC backup` ([runbook.md](runbook.md)).
3. Run the new `install-cicd.sh`. Seeing `/var/lib/halite-cicd/halite.db`, it:
   - stops the service;
   - runs `halite-cicd migrate-from-sqlite /var/lib/halite-cicd/halite.db` once, copying all 13 tables into the new database;
   - renames `halite.db` (and any `-wal` and `-shm` files) to `halite.db.pre-postgres`;
   - protects the audit log (`db-protect-sql`, above).

   Coming from v0.2.0, the oldest active admin becomes the owner (D34).
   If the copy fails, `halite.db` is left unchanged, and going back means installing the previous release again.
4. Check health. Delete `halite.db.pre-postgres` once everything is well.

Backups made before the move are SQLite backups, which 0.3.0 refuses to restore ([backup-restore.md](backup-restore.md)). Keep the old binary and `halite.db.pre-postgres` until you're sure.
