# Runbook (Halite CI/CD)

Short checklists for operating Halite CI/CD. Story E5-S3. **Draft, 2026-11-28: not yet tried step by step**; the developer is checking every step against a scratch control plane and agent.

Installation and backups have their own guides, not repeated here:
- [Installing the control plane](install-control-plane.md)
- [Installing the agent on a server](install-agent.md)
- [Backups and restore](backup-restore.md)

Commands on the control plane run as the service user. Below, `HC` stands for:
```sh
sudo -u halite-cicd halite-cicd --config /etc/halite-cicd/config.toml
```
so `HC agent list` means `sudo -u halite-cicd halite-cicd agent list --config /etc/halite-cicd/config.toml`.

## Before running any script on a server
- [ ] Read the copy **on that server** first (`less <path>`), not the one in the repository: it may be an older version that behaves differently. (On 2026-11-28 an old `deploy.sh` treated `status --json` as a git ref and fast-forwarded a production checkout; [deployments/production.md](deployments/production.md).)

## Upgrade the control plane
- [ ] Download the new `halite-cicd-vX.Y.Z-linux-<arch>.tar.gz` and check it against `SHA256SUMS`.
- [ ] Unpack it on the control plane's server and run `sudo sh install-cicd.sh` from the unpacked folder. It keeps `/etc/halite-cicd/config.toml`, replaces the binary and the systemd units, and restarts the service.
- [ ] Check health: `curl -s http://127.0.0.1:8080/healthz` shows `"status":"ok"`.
- [ ] Check agents: `HC agent list` shows them connected again (they reconnect by themselves within seconds).

## Upgrade an agent
- [ ] Download the new `halite-agent-vX.Y.Z-linux-<arch>.tar.gz` and check it against `SHA256SUMS`.
- [ ] Unpack it on the server and run `sudo sh install.sh --user <user>` with **the same user as before** (for Virtual Clubroom's server: `--user deploy`). Without `--user` the installer uses the `halite-agent` account, which would switch the agent to a different user than the one that owns the deploy scripts.
- [ ] The restart waits for a running deploy to finish (up to 35 minutes).
- [ ] Check: `systemctl is-active halite-agent` says `active`; `journalctl -u halite-agent -n 20` shows it connected; the dashboard's Servers page shows it online with the new version.

## Deploy when the control plane is down (break glass)
- [ ] On the application server, as the account the agent runs as (e.g. `sudo -u deploy …`):
  - `halite-agent deploy <project> vX.Y.Z` (add `--major` when the major version differs from the live one and its review is done)
  - `halite-agent rollback <project>`
  - `halite-agent status`
- [ ] It uses the same per-project lock as jobs from the dashboard, so it can't overlap one; if one is running it exits with code 3 (busy).
- [ ] These deploys aren't recorded on the control plane; note what you did (e.g. in the project's ticket) and check the dashboard once the control plane is back.

## Enrol a new server
The firewall entry has to come first, or the agent can't connect.
- [ ] On the control plane, add the server's IPv4 and IPv6 addresses (or its /64) to the `agents_v4` / `agents_v6` sets in `/etc/nftables.conf`, then `sudo nft -f /etc/nftables.conf`. See [Firewall](#firewall).
- [ ] Add the server: dashboard → Servers → "Add a server", or `HC agent add <name>`. Copy the one-time command (valid 15 minutes; keep it private).
- [ ] On the server: install the agent ([install-agent.md](install-agent.md)) and run the one-time command as root.
- [ ] Add its projects to `/etc/halite-agent/config.toml`, run `halite-agent check`, then `sudo systemctl restart halite-agent`.
- [ ] Check: the server shows online on the Servers page, with its projects.

## Revoke a server
- [ ] Dashboard → Servers → "Revoke", or `HC agent revoke <name>`. The agent is disconnected within 10 seconds and can't reconnect unless it's enrolled again.
- [ ] Remove its addresses from `agents_v4` / `agents_v6` and run `sudo nft -f /etc/nftables.conf`.
- [ ] If the server is being retired, stop and disable the agent there (`sudo systemctl disable --now halite-agent`).

## Lost admin access
- [ ] On the control plane: `HC user reset <login>`. It clears the password and authenticator, signs the user out everywhere, re-enables the account and prints a new setup link (valid 1 hour).
- [ ] Keep the link private: it sets the account's password. Open it and set up the account again.

## Restore the control plane
- [ ] Follow [backup-restore.md](backup-restore.md): stop, restore, start.

## Rotate the agents' certificate authority
**Not supported yet.** The only way today is a new data directory, which means re-enrolling every agent:
- [ ] Take a backup ([backup-restore.md](backup-restore.md)), then stop the control plane and move `/var/lib/halite-cicd` aside.
- [ ] Start it again: it creates a new CA (and a new, empty database).
- [ ] Recreate users and projects, and enrol every server again (above).
This loses the history and audit log on the live system (they remain in the backup). A proper rotation is a known gap; see the roadmap.

## Firewall
Open the agent port only to your agents' addresses, for IPv4 and IPv6 (decision D3). The layout the production server uses, in `/etc/nftables.conf`:
```
table inet halite {
    set agents_v4 { type ipv4_addr; flags interval; elements = { 203.0.113.10 } }
    set agents_v6 { type ipv6_addr; flags interval; elements = { 2001:db8:1::/64 } }
    chain input {
        type filter hook input priority 0; policy accept;
        tcp dport 7443 ip saddr @agents_v4 accept
        tcp dport 7443 ip6 saddr @agents_v6 accept
        tcp dport 7443 counter drop
    }
}
```
- [ ] After editing: `sudo nft -f /etc/nftables.conf`; make sure `nftables` is enabled (`systemctl enable --now nftables`).
- [ ] Check from outside that the port is filtered, and from an agent's server that it connects.
- [ ] OVH's Edge Network Firewall can be added in front as an extra layer; check its current limits first (from memory it handles IPv4 only, so the host firewall is still needed for IPv6).
