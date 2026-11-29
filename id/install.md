# Installing Halite ID

How to put Halite ID on its server: the same OVH VPS as the Halite CI/CD control plane (decision D16), published as `halite-id.ensui.dev` through the same Cloudflare Tunnel. Matches halite-id's `packaging/` from story E5-S6 (halite-id `feat/E5-S6-deploy`, 520e925, pull request to come on 2026-11-29). Each step that touches production needs the owner.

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
listen = "127.0.0.1:8081"                  # Halite CI/CD uses 8080
public_url = "https://halite-id.ensui.dev" # the issuer; don't change it later
client_ip_header = "CF-Connecting-IP"
```
```sh
sudo ./install-id.sh --admin <login> --email <email> --name "<name>"
```
This creates the first admin, prints their one-time setup link (keep it private), and starts the service.

## 3. Publish it through the tunnel
In Cloudflare, add a public hostname to the existing tunnel: `halite-id.ensui.dev` → `http://127.0.0.1:8081`. Then open the setup link and set up the admin account (password and authenticator).

## 4. Connect Halite CI/CD
On the same server, as the `halite-id` user (`sudo -u halite-id halite-id … --config /etc/halite-id/config.toml`):
- `client add halite-cicd --name "Halite CI/CD" --redirect https://halite-cicd.ensui.dev/auth/callback --first-party`, which prints the client secret once;
- `app role set halite-cicd admin --group <group>` (and `deployer`, `viewer` as needed).

Then in Halite CI/CD put the secret in a file (owned by `halite-cicd`, 0600) and enable the `[halite_id]` section of `/etc/halite-cicd/config.toml` ([../cicd/02-design.md](../cicd/02-design.md), "Signing in through Halite ID"); keep `local_admin` set (decision D17).

## Backups
The installer enables a daily backup (03:00 plus up to an hour) into `/var/lib/halite-id/backups`, keeping 14: a consistent copy of the database and `secret.key` (which seals the signing keys), with checksums. Copy them off the server, encrypted, as for Halite CI/CD. Restore: stop Halite ID, `sudo -u halite-id halite-id restore <backup>`, start it again; the procedure and its checks are the same as [Halite CI/CD's](../cicd/backup-restore.md).
