# Runbook (Halite Deploy)

Short checklists for operating Halite Deploy. Story E5-S3. Every procedure was tried end to end on a scratch control plane and server by the developer on 2026-11-28.

Installation and backups have their own guides, not repeated here:
- [Installing the control plane](install-control-plane.md)
- [Installing halite-host on a server](install-host.md)
- [Backups and restore](backup-restore.md)

Commands on the control plane run as the service user. Below, `HC` stands for:
```sh
sudo -u halite-deploy halite-deploy --config /etc/halite-deploy/config.toml
```
so `HC servers list` means `sudo -u halite-deploy halite-deploy servers list --config /etc/halite-deploy/config.toml`.

## Before running any script on a server
- [ ] Read the copy **on that server** first (`less <path>`), not the one in the repository: it may be an older version that behaves differently. (On 2026-11-28 an old `deploy.sh` treated `status --json` as a git ref and fast-forwarded a production checkout; [deployments/production.md](deployments/production.md).)

## Upgrade the control plane
- [ ] **To 0.3.0 only** (the move to PostgreSQL, halite-cicd PR #38; production moved on 2026-12-01): install PostgreSQL first, then follow [install-control-plane.md](install-control-plane.md), "Upgrading to 0.3.0".
- [ ] Download the new `halite-deploy-vX.Y.Z-linux-<arch>.tar.gz` and check it against `SHA256SUMS`.
- [ ] Unpack it on the control plane's server and run `sudo sh install-deploy.sh` from the unpacked folder. It keeps `/etc/halite-deploy/config.toml`, replaces the binary and the systemd units, and restarts the service.
- [ ] Check health: `curl -s http://127.0.0.1:8080/healthz` shows `"status":"ok"`.
- [ ] Check servers: `HC servers list` shows them connected again (they reconnect by themselves within seconds).

## Upgrade halite-host on a server
- [ ] Download the new `halite-host-vX.Y.Z-linux-<arch>.tar.gz` and check it against `SHA256SUMS`.
- [ ] Unpack it on the server and run `sudo sh install.sh`. It keeps the user the installed `halite-host` already runs as (it prints "keeping the installed unit's user deploy (pass --user to change it)"); pass `--user` only to change it. **Servers installed before halite-cicd PR #26:** their old installer falls back to the `halite-agent` account without `--user`, so use the new release's `install.sh` (or pass `--user deploy` explicitly).
- [ ] The restart waits for a running deploy to finish (up to 35 minutes).
- [ ] Check: `systemctl is-active halite-host` says `active`; `journalctl -u halite-host -n 20` shows it connected; the dashboard's Servers page shows it online with the new version.

## Deploy when the control plane is down (break glass)
- [ ] On the application server, as the account `halite-host` runs as (its state directory is private to that account), e.g. `sudo -u deploy`:
  - `halite-host deploy <project> vX.Y.Z [--major] [--by LOGIN]` (`--major` when the major version differs from the live one and its review is done)
  - `halite-host rollback <project> [--by LOGIN]`
  - `halite-host status [<project>] [--json]`
- [ ] It works while the `halite-host` service is running. The script's output is shown, then a summary such as `demo succeeded; live: v1.2.3`; the exit code is the outcome (0 succeeded).
- [ ] It uses the same per-project lock as jobs from the dashboard, so it can't overlap one; if one is running it exits with code 3 (busy).
- [ ] These deploys aren't reported to the control plane: they don't appear in its history or audit log. Note what you did (e.g. in the project's ticket) and check the dashboard once it's back (its live version updates after the next job run from the dashboard).

## Enrol a new server
The firewall entry has to come first, or the server can't connect.
- [ ] On the control plane, add the server's IPv4 and IPv6 addresses (or its /64) to the `hosts_v4` / `hosts_v6` sets (on production, use the set names in its `/etc/nftables.conf`, recorded at setup as `agents_v4` / `agents_v6`; to verify at the 0.10.0 install) in `/etc/nftables.conf`, then `sudo nft -f /etc/nftables.conf`. See [Firewall](#firewall).
- [ ] Add the server: dashboard → Servers → "Add a server", or `HC servers add <name>`. Copy the one-time command (valid 15 minutes; keep it private).
- [ ] On the server: install `halite-host` ([install-host.md](install-host.md)) and run the one-time command as root.
- [ ] Add its projects to `/etc/halite-host/config.toml`, run `halite-host check`, then `sudo systemctl restart halite-host`.
- [ ] Check: the server shows online on the Servers page, with its projects.

## Revoke a server
- [ ] Dashboard → Servers → "Revoke", or `HC servers revoke <name>` (shows "Host <name> revoked: its certificate is no longer accepted."). The server is refused within about 10 seconds ("control plane refused this host: this certificate isn't accepted …") and can't reconnect unless it's enrolled again; it keeps retrying with a growing wait (up to about a minute) until stopped.
- [ ] Remove its addresses from `hosts_v4` / `hosts_v6` (on production, use the set names in its `/etc/nftables.conf`, recorded at setup as `agents_v4` / `agents_v6`; to verify at the 0.10.0 install) and run `sudo nft -f /etc/nftables.conf`.
- [ ] If the server is being retired, stop and disable `halite-host` there (`sudo systemctl disable --now halite-host`).

## Lost admin access
- [ ] On the control plane: `HC user reset <login>`. It clears the password and authenticator, signs the user out everywhere, re-enables the account and prints a new setup link (valid 1 hour).
- [ ] Keep the link private: it sets the account's password. Open it and set up the account again.

## Restore the control plane
- [ ] Follow [backup-restore.md](backup-restore.md): stop, restore, start. From 0.3.0, PostgreSQL must be running and the restore runs as root (`sudo halite-deploy restore …`, D48).

## Rotate the hosts' certificate authority
`halite-deploy ca rotate` (story E5-S5). Users, projects, history and the audit log are kept; every server enrols again. To see the current CA: `HC ca show` (fingerprint and expiry; the CA lasts 10 years).
- [ ] Take a backup: `HC backup` ([backup-restore.md](backup-restore.md)).
- [ ] `sudo systemctl stop halite-deploy` (rotation refuses to run while it's serving: "the control plane is running: stop it first …").
- [ ] `HC ca rotate`. It prints the old and new CA (fingerprint and expiry), moves the old one to `/var/lib/halite-deploy/ca.old-<time>/`, and prints for every unrevoked server: "On <name>, as root, within 15 minutes: `halite-host enrol … --ca-sha256 <new>`".
- [ ] `sudo systemctl start halite-deploy`.
- [ ] On each server, run its printed command as root. No restart is needed: `halite-host` reads its certificates from disk on every reconnect (tested: connected with the new CA 0.8 s after enrolling). Expect it within about a minute, since a server the control plane refused waits up to a minute between attempts. If one doesn't show up, `sudo systemctl restart halite-host`; this is needed when its journal shows it once failed to save a renewed certificate, because it then keeps that identity in memory and prefers it over the files. A command that expired: `HC servers token <name>` prints a new one.
- [ ] Check: `HC servers list` shows every server enrolled and seen.
- [ ] Securely delete `ca.old-<time>/` (it holds the old CA's private key); the encrypted backups keep a copy.

The rotation is recorded in the audit log: `ca.rotate` (old and new fingerprint prefixes) and a `host.token` per server with detail "ca rotation".

## Firewall
Open the host port only to your servers' addresses, for IPv4 and IPv6 (decision D3). An example layout for `/etc/nftables.conf` (the set names are free to choose; production's own names are to verify on the server):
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
- [ ] After editing: `sudo nft -f /etc/nftables.conf`; make sure `nftables` is enabled (`systemctl enable --now nftables`).
- [ ] Check from outside that the port is filtered, and from an enrolled server that it connects.
- [ ] OVH's Edge Network Firewall can be added in front as an extra layer; check its current limits first (from memory it handles IPv4 only, so the host firewall is still needed for IPv6).
