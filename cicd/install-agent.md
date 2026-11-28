# Installing the agent on a server

How to put `halite-agent` on an application server and connect it to the control plane. Matches halite-cicd's README and `packaging/` on branch `feat/E2-S5-enrolment` (f07bc3c), not yet merged on 2026-11-28. The full operations runbook (upgrades, certificate authority rotation, restore, firewall) comes in story E5-S3.

## Before you start
- A running control plane ([install it first](install-control-plane.md)) with its `[agents]` listener reachable from the server, on a port open only to your servers' addresses (decision D3).
- Root access on the server, and the name of the account that owns the projects' checkouts and deploy scripts (for example `deploy`).

## 1. On the control plane: register the server
```sh
sudo -u halite-cicd halite-cicd agent add <name> --config /etc/halite-cicd/config.toml
```
It prints the exact enrolment command to run on the server, valid for 15 minutes and usable once. If it expires, `halite-cicd agent token <name>` (also as the service user) prints a new one.

## 2. On the server: install
Each release (tag `vX.Y.Z`) has static Linux builds for x86-64 and arm64.
```sh
tar -xzf halite-agent-vX.Y.Z-linux-x86_64.tar.gz && cd halite-agent-vX.Y.Z-linux-x86_64
sha256sum -c ../SHA256SUMS --ignore-missing
sudo ./install.sh --user deploy        # the account that owns the projects' checkouts and scripts
```
Without `--user`, the installer creates a system user `halite-agent`. It installs the binary and the systemd unit, prepares `/etc/halite-agent` (root-owned) and `/var/lib/halite-agent` (the agent user's state directory), and writes `/etc/halite-agent/config.toml` from the example if there isn't one. Details: design §2.4, Packaging; hardening: security model §3.4.

## 3. On the server: enrol
Paste the command from step 1:
```sh
sudo halite-agent enrol --server HOST:PORT --token hl1_… --ca-sha256 HEX
```
It checks the control plane against the fingerprint, then writes the pinned CA to `/etc/halite-agent/ca.pem`, the agent's key and certificate to `/var/lib/halite-agent/agent.key` and `agent.pem`, and the `[server]` section of the config. If anything fails, nothing is changed.

## 4. On the server: add projects and start
```sh
sudoedit /etc/halite-agent/config.toml   # add one [[project]] block per project
sudo halite-agent check                  # lists every problem, or a one-line summary
sudo systemctl restart halite-agent
```
A project block, for a script that follows the [script driver contract](06-script-driver-contract.md):
```toml
[[project]]
name = "vclubroom"
driver = "script"
script = "/home/deploy/vclubroom/deploy/deploy.sh"
env = { HOME = "/home/deploy" }      # the only variables the script gets (plus PATH)
major_flag = "--major"               # if the script guards major versions
timeout = "20m"                      # default 30m
```
The script must be executable and modifiable only by its owner. All config fields and their rules: design §2.4.

**Watch the script's mode after a git checkout.** With a umask of 002 (common for deploy users), git writes the script as 775, and `halite-agent check` refuses it because the group can modify it. Set it to 755 (`chmod 755 deploy/deploy.sh`); git doesn't track that bit, so it stays.

## Upgrading
Run `install.sh` from the newer release package again. It keeps the configuration and restarts the service, which waits for a running deploy to finish first. Certificates renew automatically; nothing to do there.

## If the control plane is down
Use the break-glass commands on the server itself: `halite-agent deploy <project> <vX.Y.Z>`, `halite-agent rollback <project>`, `halite-agent status` (design §2.4).
