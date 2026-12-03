# Installing Halite ID

How to put Halite ID on its server: the same OVH VPS as the Halite Deploy control plane (decision D16), published as `halite-id.ensui.dev` through the same Cloudflare Tunnel. Matches halite-id's `packaging/` from story E5-S6 (halite-id PR #7, released in v0.1.0). Each step that touches production needs the owner.

## 0. PostgreSQL (from 0.3.0)
From 0.3.0 the database is PostgreSQL on the same server (since v0.3.0, halite-id PR #15); up to 0.2.x it's an SQLite file. Install it first: `apt install postgresql`. With the default `database_url` (`postgres:///halite_id?host=/run/postgresql`), `install-id.sh` creates the login role `halite-id`, which owns the app's tables, and the owner role `halite_id_owner`, which can't log in and owns the database `halite_id`, the `public` schema and the audit log. The app may only read and add audit rows (D48). The installer's steps are the same as Halite Deploy's ([../deploy/install-control-plane.md](../deploy/install-control-plane.md), "Before you start"). The same page covers protecting a database with a custom `database_url` by hand. The app connects over the Unix socket with peer authentication, so there's no password. Upgrading an SQLite installation works as for Halite Deploy ([../deploy/install-control-plane.md](../deploy/install-control-plane.md), "Upgrading to 0.3.0"): the installer stops the service, runs `halite-id migrate-from-sqlite` once, and keeps the old file as `halite.db.pre-postgres`. Coming from v0.1.0, the oldest active admin becomes the owner (D34). Email addresses stay unique ignoring case, through a unique index on `lower(email)`.

## 1. Get a release
A tag `vX.Y.Z` builds static musl tarballs for x86-64 and arm64 with `SHA256SUMS`. Download the one for the server and check it against `SHA256SUMS`.

## 2. Install, set the issuer, then start with the first admin
```sh
tar -xzf halite-id-vX.Y.Z-linux-x86_64.tar.gz && cd halite-id-vX.Y.Z-linux-x86_64
sudo ./install-id.sh
```
The first run creates the system user `halite-id`, installs `/usr/local/bin/halite-id`, the systemd units and `/var/lib/halite-id`, writes `/etc/halite-id/config.toml` from the example, and **stops**: it won't start Halite ID while `public_url` is still the example, because `public_url` is the issuer written into every token and has to be chosen once.
```sh
sudoedit /etc/halite-id/config.toml
```
```toml
data_dir = "/var/lib/halite-id"
[web]
listen = "127.0.0.1:8081"                  # Halite Deploy uses 8080
public_url = "https://halite-id.ensui.dev" # the issuer; don't change it later
client_ip_header = "CF-Connecting-IP"
```
```sh
sudo ./install-id.sh --admin <login> --email <email> --name "<name>"
```
This creates the first admin, prints their one-time setup link (keep it private), and starts the service.

**Known issue in v0.1.0:** the installer starts the service before creating the admin, so both apply the database migrations at once and creating the admin can fail with "duplicate column name: email_verified". The service itself is fine; just run `sudo -u halite-id halite-id user add <login> --email <email> --name "<name>" --admin` again. Fixed in later versions (halite-id PR #10).

## 3. Publish it through the tunnel
In Cloudflare, add a public hostname to the existing tunnel: `halite-id.ensui.dev` → `http://127.0.0.1:8081`. Then open the setup link and set up the admin account (password and authenticator).

## 4. Connect Halite Deploy
Commands for Halite ID run as its service user; the default config path (`/etc/halite-id/config.toml`) applies, so `--config` isn't needed.

1. Register Halite Deploy as a client:
   ```sh
   sudo -u halite-id halite-id client add halite-cicd --name "Halite Deploy" --redirect https://halite-cicd.ensui.dev/auth/callback --first-party
   ```
   It prints the **client secret once**. Save it as Halite Deploy's secret file, for example `/etc/halite-cicd/halite-id-secret`, owned by `halite-cicd`, mode 0600. If it's lost, `sudo -u halite-id halite-id client secret halite-cicd` issues a new one, which replaces the old.
2. Create groups and give them CI/CD roles:
   ```sh
   sudo -u halite-id halite-id group add cicd-admins             # likewise cicd-deployers, cicd-viewers as needed
   sudo -u halite-id halite-id group join cicd-admins <login>
   sudo -u halite-id halite-id app role set halite-cicd admin --group cicd-admins
   ```
   Add `--approval admin` to a role to require an admin's approval for each person (decision D24).
3. In Halite Deploy's `/etc/halite-cicd/config.toml`:
   ```toml
   [halite_id]
   issuer = "https://halite-id.ensui.dev"
   client_secret_file = "/etc/halite-cicd/halite-id-secret"
   local_admin = "<the existing local admin login>"   # keeps password sign-in for this one account (decision D17)
   ```
   then `sudo systemctl restart halite-cicd`. Details: [../deploy/02-design.md](../deploy/02-design.md), "Signing in through Halite ID".

## Backups
The installer enables a daily backup (03:00 plus up to an hour) into `/var/lib/halite-id/backups`, keeping 14: a consistent copy of the database and `secret.key` (which seals the signing keys), with checksums. From 0.3.0 the copy is `database.dump` (`pg_dump`) plus `secret.key`, format 2, and restoring needs PostgreSQL running ([../deploy/backup-restore.md](../deploy/backup-restore.md), "From 0.3.0"). Copy them off the server, encrypted, as for Halite Deploy. Restore: stop Halite ID, `sudo -u halite-id halite-id restore <backup>`, start it again; the procedure and its checks are the same as [Halite Deploy's](../deploy/backup-restore.md).
