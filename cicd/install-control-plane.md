# Installing the control plane

How to set up `halite-cicd` on its own server (decision D4: a small VPS). Matches halite-cicd's README and `packaging/` on branch `feat/E3-S6-control-plane-packaging` (8de6f34, README order fixed in 1692fcd), not yet merged on 2026-11-28. The full operations runbook comes in story E5-S3.

## Before you start
- A server with systemd and the `ca-certificates` package (needed to reach container registries), and root access.
- A DNS name for the agent port (agents connect to it; it goes into the listener's certificate), set to **DNS only** if it's on Cloudflare (its proxy can't carry the mutual-TLS connection), and for the dashboard a Cloudflare Tunnel (a "Published application" to `http://127.0.0.1:8080`). Cloudflare Access in front of the dashboard is optional; if you use it, leave `/hooks/` open for registry webhooks (decision D3 and design §2.5).

## 1. Install
From the release's `halite-cicd-vX.Y.Z-linux-<arch>.tar.gz` (static builds for x86-64 and arm64; check it against `SHA256SUMS` as for the agent):
```sh
tar -xzf halite-cicd-vX.Y.Z-linux-x86_64.tar.gz && cd halite-cicd-vX.Y.Z-linux-x86_64
sudo ./install-cicd.sh --no-start
```
The installer creates the system user `halite-cicd`, installs `/usr/local/bin/halite-cicd` and the systemd unit, creates `/var/lib/halite-cicd` (0700, the service user's) and `/etc/halite-cicd` (0750, root and the `halite-cicd` group), and writes `/etc/halite-cicd/config.toml` (0640) from the example if there isn't one. It checks the configuration and enables the service but doesn't start it.

**Use `--no-start` on the first install.** Without it, the service would start with the example values before you've set your own. (Alternatively, put your own `config.toml` in `/etc/halite-cicd` before the first run; the installer keeps an existing one.)

## 2. Configure
```sh
sudoedit /etc/halite-cicd/config.toml
```
```toml
data_dir = "/var/lib/halite-cicd"          # database and the agents' CA (managed by systemd)

[web]
listen = "127.0.0.1:8080"                  # loopback; published through the Cloudflare Tunnel
public_url = "https://halite.example.net"  # used for links, the Origin check and HSTS
client_ip_header = "CF-Connecting-IP"      # behind Cloudflare, the client's real address

[agents]
listen = "[::]:7443"                       # the agent port (mutual TLS); [::] covers IPv4 and IPv6
address = "halite.example.net:7443"        # what agents connect to; its host goes into the certificate
```
All fields: design §2.5.

## 3. Start and create the first admin
```sh
sudo ./install-cicd.sh --admin <your-login>
```
The installer checks the configuration as the service user (and stops with instructions if it isn't usable), creates the admin account and prints your one-time setup link (valid 1 hour), then enables and starts the service. The link signs in as the new admin, so don't leave it in shared logs. Open the link to choose a password and set up your authenticator app (design §2.5, Accounts).

## 4. Firewall
Open the agent port (7443 above) only to your agents' addresses, for IPv4 and IPv6 (decision D3). The dashboard listens on loopback only; reach it through the Cloudflare Tunnel. With nftables, a table of its own leaves your other rules (SSH included) untouched; this is how the production server does it:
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
Put it in `/etc/nftables.conf` (the example addresses are placeholders) and run `systemctl enable --now nftables`. Check from outside that 7443 is filtered, and from an agent's server that it connects.

## Admin commands
Run them as the service user, never as root (they refuse to, because root-owned files would break the service):
```sh
sudo -u halite-cicd halite-cicd agent add <server> --config /etc/halite-cicd/config.toml
sudo -u halite-cicd halite-cicd user add <login> --role deployer --config /etc/halite-cicd/config.toml
sudo -u halite-cicd halite-cicd audit --config /etc/halite-cicd/config.toml
```
Next: [install the agent on each application server](install-agent.md).

## Backups
The installer enables a daily backup (03:00 plus up to an hour) into `/var/lib/halite-cicd/backups`, keeping 14. They're on the same disk, so **copy them off the server** (rsync or restic from another machine, preferably encrypted): each backup holds the agents' CA key and `secret.key`. How to restore: [backup-restore.md](backup-restore.md).

## Upgrading
Run `install-cicd.sh` from the newer release package again; it keeps the configuration and restarts the service.
