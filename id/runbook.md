# Runbook (Halite ID)

Short checklists for operating Halite ID. Story E6 (hardening). Every procedure was tried end to end by the developer on 2026-12-01, on a scratch instance of the code that becomes **v0.2.0** (production runs v0.1.0 until that release is deployed; the owner commands below don't exist in v0.1.0).

Installation has its own guide, not repeated here: [install.md](install.md).

Commands run as the service user. Below, `HI` stands for:
```sh
sudo -u halite-id halite-id --config /etc/halite-id/config.toml
```
so `HI user list` means `sudo -u halite-id halite-id user list --config /etc/halite-id/config.toml`. Every change made with these commands is recorded in the audit log.

## The service at a glance
| | |
|---|---|
| Unit | `halite-id.service`, user `halite-id`, listening on `127.0.0.1:8081` behind the reverse proxy; the unit runs `halite-id check` before every start |
| Data | `/var/lib/halite-id`: `halite.db` and `secret.key`. **`secret.key` seals the signing keys and the client secrets: the database is useless without it, and anyone holding both can impersonate Halite ID.** |
| Logs | `journalctl -u halite-id` |
| Health | `curl -s http://127.0.0.1:8081/healthz` shows `"status":"ok"` |
| Backups | `halite-id-backup.timer`, daily at 03:00 |

## Before running any script on a server
Read the server's own copy of a script before running any of its subcommands there, as for Halite CI/CD ([../cicd/runbook.md](../cicd/runbook.md)).

## Upgrade
1. Download the release tarball and `SHA256SUMS`, and check the tarball against it.
2. Take a backup: `HI backup`.
3. From the unpacked folder: `sudo sh install-id.sh`. It keeps the configuration, replaces the binary and the units, and restarts the service.
4. Check health, then sign in to Halite CI/CD through Halite ID.

## Check the configuration
`HI check`.

## Add a person
`HI user add <login> --email EMAIL --name "NAME" [--admin]` prints a one-time setup link (password and two-factor), valid for **1 hour**. Send it over a private channel. The first admin ever created becomes the owner.

## Lost password, two-factor or device
`HI user reset <login>` clears the password and two-factor, ends all their sessions, re-enables the account if it was disabled, and prints a new setup link.

**Passkeys stay registered.** If a device holding a passkey was lost, ask the person to remove that passkey on their account page as soon as they've set up again. Only they can remove it; there is no command for it. A passkey is a second factor after the password, so it doesn't sign anyone in on its own.

## Someone leaves
`HI user disable <login>` (also ends their sessions); take them out of groups with `HI group leave <group> <login>`.

## The owner (D34)
- `HI user list` marks the owner `(owner)`.
- `HI user owner <login>` hands ownership to an enabled admin. It is also how ownership is recovered when the owner is gone or locked out (reset their account first if needed).
- The owner can't be disabled or demoted until ownership moves; the command line refuses too ("… is the owner: make another admin the owner first").
- `HI user role <login> admin|member` changes roles (the last admin can't be demoted).

## App access
- An app's roles: `HI app roles <client>`; declare one with `HI app role set <client> <role> --group G [--approval auto|admin]`.
- Requests waiting for approval: `HI access list --pending`, then `HI access approve|deny <login> <client> <role>`.

## Apps (clients)
- `HI client list`.
- `HI client secret <id>` makes a new secret, shown once; **the old one stops working at once**, so put the new one in the app's configuration straight away.
- `HI client remove <id>`.

## Rotate the signing key
`HI keys rotate`. The previous key stays published for 48 hours, so tokens already issued keep verifying; apps fetch the new key by themselves. Do it on a schedule if wanted, or **at once if `secret.key` may have leaked**; in that case also make a new secret for every client and reset every account.

## Audit
`HI audit --limit 50`.

## Backups
The timer runs `halite-id backup --keep 14` daily at 03:00 into `/var/lib/halite-id/backups/<UTC time>/`: `halite.db`, `secret.key` and a `MANIFEST` with a SHA-256 of each file. A backup is safe to take while Halite ID runs (`HI backup` by hand).

**Copy backups off the server, encrypted**: they contain `secret.key`. *Not done yet in production.*

## Restore
1. `sudo systemctl stop halite-id`.
2. `HI restore /var/lib/halite-id/backups/<time>`. It checks the `MANIFEST` first, and refuses while the service runs ("Halite ID is running … stop it first"). The files it replaces are kept in `/var/lib/halite-id/pre-restore-<time>/`.
3. `sudo systemctl start halite-id`, then check health.

Accounts, sessions and consents created after the backup are lost (confirmed in the scratch test).
