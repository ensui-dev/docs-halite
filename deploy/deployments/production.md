# Production deployment (Halite Deploy control plane)

The owner's live installation. Specific to this deployment; the general procedure is in [../install-control-plane.md](../install-control-plane.md). In production since 2026-11-28, set up by the developer with the owner's go-ahead.

| | |
|---|---|
| Server | OVH VPS-1 (decision D4), Debian 13, x86-64 |
| Build | first installed from static binaries built locally from the work that became halite-cicd PR #23 (before the code was on GitHub). CI release builds exist since **v0.2.0** (the first tagged release, which also adds signing in through Halite ID); production ran **v0.2.0** from 2026-11-29, **v0.3.0** (PostgreSQL) from 2026-12-01 and **v0.4.0** from 2026-12-02, **v0.5.0**, the first release as Halite Deploy, from 2026-12-03, and runs **v0.6.0** since 2026-12-06 (below) |
| Dashboard | `https://deploy.halite.sh` since 2026-12-03 (`https://halite-cicd.ensui.dev` before), through a Cloudflare Tunnel: `cloudflared` runs as a service; the route is a "Published application" to `http://127.0.0.1:8080`; Cloudflare created the CNAME to `<id>.cfargotunnel.com` |
| Cloudflare Access | **not used** (see below) |
| Host port | `hosts.halite.sh:7443` since 2026-12-07; checked on the server by the developer at the 0.10.0 install (2026-12-08): `config.toml` has `[hosts]` (not `[agents]`), listening on `[::]:7443` with `address = "hosts.halite.sh:7443"` (`agents.halite.sh` from 2026-12-03 and `halite-agents.ensui.dev` before that stay as aliases on the listener certificate, the older one until about 2027-01-05); A and AAAA records set to DNS only (Cloudflare's proxy can't carry the mutual-TLS connection); `[hosts]` with `listen = "[::]:7443"` (IPv4 and IPv6); `[agents]` before 0.8.0, still read as an alias |
| Firewall | nftables, `/etc/nftables.conf`, its own `table inet halite`: sets `hosts_v4` and `hosts_v6` since 2026-12-08 (`agents_v4` and `agents_v6` from setup until then; renamed by the developer, below) (interval sets, so a server's whole /64 can be listed); TCP 7443 accepted from those sets, counted and dropped otherwise; everything else (SSH included) untouched; `systemctl enable --now nftables` |
| Install | `config.toml` placed in `/etc/halite-cicd` first, then `install-cicd.sh --admin <login>`; the installer's output (containing the one-time setup link) kept in a root-only log (0600) |
| Footprint | about 7 MB RSS right after start |

**Checked at setup (2026-11-28, under the names used then):** from outside, port 7443 is filtered; from an agent's server, TCP connects and TLS 1.3 presents `CN=halite-agents.ensui.dev` issued by the Halite agents CA (now the hosts CA, D106).

**No Cloudflare Access in front of the dashboard (difference from the design):** Access would also block the registry webhooks at `/hooks/`, and the dashboard has its own sign-in (password plus authenticator code, lockouts, the same message for every failure; security model T9). The sign-in page is therefore reachable from the internet. Decided (D14, [../05-decisions.md](../05-decisions.md)): it stays this way; the dashboard's own sign-in and two-factor are enough. (Adding Access later would need a Bypass policy for `/hooks/*` so registry webhooks keep working.)

**Found during setup:**
- the installer warned falsely about missing CA certificates on Debian (fixed in halite-cicd PR #23);
- the first real setup form was refused ("this request didn't come from the dashboard"): `Referrer-Policy: no-referrer` made browsers send `Origin: null`, which the exact Origin check refused; tests had set Origin directly. Fixed and deployed in PR #23 (Referrer-Policy `same-origin`; `null`/missing Origin accepted only with `Sec-Fetch-Site: same-origin`), verified through the tunnel. The first admin setup link was replaced with `user reset` after being exposed.

## Agent: Virtual Clubroom's server (2026-11-28)
| | |
|---|---|
| Server | the Hetzner server running Virtual Clubroom |
| Install | `install.sh --user deploy`, then enrolled as `vclubroom-prod` (the enrolment command was passed machine to machine, the token never printed) |
| Project | `name = "vclubroom"`, `driver = "script"`, `script = "/home/deploy/vclubroom/deploy/deploy.sh"`, `env = { HOME = … }`, `major_flag = "--major"`, `timeout = "20m"` |
| Connection | over IPv6, allowed by the control plane's `/64` firewall set; agent memory 2.8 MB RSS |
| Upgraded | to halite-agent **0.6.0** on 2026-12-06, 23:12 UTC, connecting to `agents.halite.sh:7443` (below); first, on 2026-11-28 17:07 UTC, to a build of halite-cicd PR #26 (security review fixes: script directory checks, "text file busy" retry); `halite-agent check` run against the production config first, then `install.sh --user deploy`; reconnected within a second |
| Fixes found | the agent unit's umask changed to 0022 (PR #25, security model §3.4); `deploy.sh` had mode 775 from the deploy user's umask and was set to 755 (install-host.md) |

## Incident: production clone fast-forwarded (2026-11-28)
While setting up the agent, `deploy.sh status --json` was run on the Hetzner server without first reading that server's copy of the script. It was still the version from before the script contract, which treats any argument as a git ref: it fetched and fast-forwarded the production clone from `44e7471` to `6b17643`. Nothing was rebuilt or restarted. Lesson for the runbook (E5-S3): read the server's copy of a script before running it, since it may not be the version in the repository.

## First deploy through Halite (2026-11-28, 16:36 UTC)
As reported by the developer:
- Virtual Clubroom **v1.1.0**, deployed by `ensui` from the dashboard: job 1, `succeeded`; audit log entries `job.start` (#12) and `job.finish` (#13, `agent:vclubroom-prod`).
- Afterwards `deploy.sh status --json` reports live `v1.1.0`, previous `null`, healthy; both backends and the proxy run the `ghcr.io` v1.1.0 images.
- The umask fix worked: `deploy/release-notes/changelog.json` was written 644.
- How the earlier blockers were resolved: Virtual Clubroom's "Release images" workflow built v1.1.0; the images stay private on GitHub's registry, with a `docker login ghcr.io` for the `deploy` user on the server and the control plane's own `read:packages` credentials (`halite-cicd registry login`). The "404 Not Found" previously shown under Versions only meant no image had been published yet.

## First rollback through Halite (2026-11-28)
As reported by the developer; both started by `ensui` from the dashboard:
| Job | When (UTC) | What | Result |
|---|---|---|---|
| 2 | 20:09:44 | deploy v1.1.1 | succeeded |
| 3 | 20:11:16 | roll back | succeeded |

Afterwards `deploy.sh status --json` reports live `v1.1.0`, previous `v1.1.1`, healthy; the backends and the proxy run the `:v1.1.0` images. The script's history shows none → v1.1.0, v1.1.0 → v1.1.1, v1.1.1 → v1.1.0, all ok. `deploy.sh` is still 755 (v1.1.1's `chmod go-w` keeps it that way) and `changelog.json` is 644. The audit log has `job.start` and `job.finish` for both jobs.

## v0.2.0 and signing in through Halite ID (2026-11-29)
Done by the developer with the owner's OK:
- **Upgrade:** v0.2.0 installed from the GitHub release at 06:32 UTC with `install-cicd.sh`, after a backup (`20261129T063256Z`); the systemd unit was unchanged; migration 0009 applied; the agent `vclubroom-prod` reconnected within about a second.
- **Registered at Halite ID:** client `halite-cicd` (confidential, first-party), redirect `https://halite-cicd.ensui.dev/auth/callback`; the client secret written straight from the command's output to `/etc/halite-cicd/halite-id-secret` (0600, `halite-cicd`) without being displayed; groups `cicd-admins` (member `ensui`), `cicd-deployers`, `cicd-viewers` granting the app roles admin, deployer and viewer, all with automatic approval.
- **Enabled:** `[halite_id]` in `/etc/halite-cicd/config.toml` (issuer `https://halite-id.ensui.dev`, `local_admin = "ensui"`); the previous file kept as `config.toml.before-halite-id`; `check` passed; after the restart the log reports signing in through Halite ID with local admin `ensui`.
- **Checked from outside** (by the developer, and again by the documentation review): `/healthz` reports v0.2.0 ok; the sign-in page offers "Sign in with Halite ID" with "Local admin sign-in" below; `/auth/start` redirects to Halite ID's `/authorize` with `client_id`, `redirect_uri`, scope `openid profile`, `state`, `nonce` and an S256 challenge; the `halite_sso` cookie is `HttpOnly`, `Secure`, `SameSite=Lax`, `Path=/auth`, 10 minutes.
- **First sign-in:** the owner's first sign-in through Halite ID links the existing local account `ensui` (D26). The workaround of signing in at Halite ID first in Chromium-based browsers was needed until Halite ID v0.3.0 was deployed on 2026-12-01 ([../../id/deployments/production.md](../../id/deployments/production.md)).

**Not yet:**
- *Done 2026-12-01:* the owner role (D34) is deployed with v0.3.0.
- The agent on Virtual Clubroom's server still runs the earlier build; v0.2.0's agent adds the busy-race fix. Upgrading it is a separate change on that server and needs the owner's OK ([../runbook.md](../runbook.md), "Upgrade halite-host on a server").
- Copying backups off the server (backup-restore.md), an operations task for the owner.

## v0.3.0 and PostgreSQL (2026-12-01)
- **Moved:** both apps upgraded to v0.3.0 from the GitHub releases, on halite-common `v0.4.0`. Halite CI/CD and Halite ID moved between 19:33 and 19:35 UTC.
- **PostgreSQL 17** on the same server: the Unix socket for the apps, and TCP on loopback only (`127.0.0.1:5432` and `[::1]:5432`, Debian's default `listen_addresses = 'localhost'`); nftables doesn't open 5432. The apps connect over the socket with peer authentication, so there's no database password.
- **Data:** copied over from SQLite by the installer's one-time move. The old file is kept as `halite.db.pre-postgres`; it can be deleted once everything is confirmed well.
- **Audit log protected (D48):** it's owned by `halite_cicd_owner` and the app can only add rows.
- **Backups:** the daily backup now writes a PostgreSQL dump (format 2). Restores run as root ([../backup-restore.md](../backup-restore.md), "From 0.3.0").
- **Checked from outside** (by the documentation review, 2026-12-01): `/healthz` reports `halite-cicd` 0.3.0, `core_version` 0.4.0, status ok, with the `database` check ok.
- **Approval:** done by the developer with the owner's OK, given on 2026-12-01 ("yes for tagging, merging, and the move").
- **Owner (D34):** `ensui` became the owner on upgrade; `user list` shows "ensui: admin (owner)".
- With v0.3.0 production also has the owner role (D34, PR #36).

## v0.4.0 (2026-12-02)
- **Deployed:** Halite ID v0.4.0 and Halite CI/CD v0.4.0 from the GitHub releases, between 02:59 and 03:01 UTC, by the developer with the owner's OK. The checksums were verified; the installers and systemd units are identical to v0.3.0's.
- **Backups first:** each app took a backup before the upgrade (`20261202T025949Z`).
- **Migrations:** at version 3 in both apps.
- **The agent** `vclubroom-prod` reconnected after the upgrade.
- **The JSON API** (`/api/v1`, CICD-A and CICD-B) is live. It's usable once the phone app's client is registered in Halite ID, which waits for the app's client ID and signing fingerprint (registered on 2026-12-03, below).
- **Not in production then** (in production since 2026-12-03, below): halite-deploy #43–#48, merged on 2026-12-03: reading your own device keys (#43) and epic E7 up to E7-S4a (#44–#46, #48), plus a dependency fix (#47). They're in Halite Deploy v0.5.0 with the rename (D70, halite-deploy PR #50), tagged on 2026-12-03 on bf797c1 (version bump PR #51); it's installed in the cutover below.
- **Checked from outside** (by the documentation review, 2026-12-02): `/healthz` reports `halite-cicd` 0.4.0, `core_version` 0.5.0, status ok, with the `database` check ok; `/api/v1/servers` without a token answers 401 with `WWW-Authenticate: Bearer error="invalid_token"`.

## v0.5.0 on deploy.halite.sh (2026-12-03, about 09:11–09:14 UTC)
The rename and the move (D69, D70), done by the developer with the owner's OK, following [../../suite/halite-sh-migration.md](../../suite/halite-sh-migration.md), section 3. As reported by the developer:
- **Backups first:** both apps at `20261203T091141Z`, and the installer's own backup at `20261203T091319Z`.
- **Installed:** Halite Deploy v0.5.0 from the GitHub release; the checksums were verified, and the installer is byte-identical to the v0.5.0 tag's.
- **The installer moved the old install:** the database `halite_cicd` became `halite_deploy`, with both roles renamed; the system user and group were renamed; `/etc` and `/var/lib` are now under `halite-deploy`. The commands on these pages now use the new names.
- **Config:** `public_url = "https://deploy.halite.sh"`; agents at `agents.halite.sh:7443` with `aliases = ["halite-agents.ensui.dev"]`; the issuer `https://id.halite.sh` with the new `halite-deploy` client and its secret.
- **The listener certificate** was issued again with both names, `agents.halite.sh` and `halite-agents.ensui.dev`; the agents CA is unchanged.
- **The agent** `vclubroom-prod` reconnected, still on the old name.
- **Migrations:** at version 6; the logs are clean.
- **Webhooks:** none to change, because the `vclubroom` project has no webhook secret set.
- **Checked from outside** (by the documentation review, 2026-12-03): `https://deploy.halite.sh/healthz` reports `halite-deploy` 0.5.0, `core_version` 0.5.0, status ok, with the `database` check ok; `/api/v1/servers` without a token answers 401 with `WWW-Authenticate: Bearer error="invalid_token"`; `agents.halite.sh` and `halite-agents.ensui.dev` both resolve.
- **Gap (documentation review, 2026-12-03):** right after the cutover, `halite-id.ensui.dev` and `halite-cicd.ensui.dev` didn't resolve at all (NXDOMAIN on public DNS), although the plan keeps the old tunnel hostnames for about a month. Old links and bookmarks therefore fail instead of redirecting, and Cloudflare's redirect rules only act on a hostname that has a proxied DNS record. The redirects need those records (the old tunnel hostnames again, or proxied placeholder records).
- *Resolved on 2026-12-03:* the owner's redirect rules are in place. Checked from outside by the documentation review: `https://halite-cicd.ensui.dev/account` answers 301 to `https://deploy.halite.sh/account`.
- **Done later on 2026-12-03** (in Halite ID, with the owner's OK; reported by the developer; see [../../id/deployments/production.md](../../id/deployments/production.md)): the `halite-cicd` client and the `cicd-*` groups are removed, and the phone app's client `halite-deploy-android` is registered. The JSON API is now usable from the phone app.
- **Still to do:** the cleanup around 2027-01-05. *Done on 2026-12-06:* the Hetzner agent's `server.address` (with v0.6.0, below); no agent uses the `halite-agents.ensui.dev` name any more.

## Virtual Clubroom's images renamed (2026-12-03)
After the GitHub organisation rename, the `vclubroom` project's images were changed with the owner's OK, as reported by the developer:
- **How:** one SQL transaction run as the PostgreSQL superuser on the server, because Halite Deploy has no feature for editing images yet (it's on the backlog; Halite Fleet's projects defined on the agent, D81 and D82, would replace it). The transaction updated `projects.images`, deleted the project's `version_cache` row, and inserted an audit row.
- **Now** (read-only output sent by the developer): the images are `ghcr.io/ft-unix/vclubroom-backend` and `ghcr.io/ft-unix/vclubroom-proxy`, previously `ghcr.io/42-unix-club/…`. Audit row #50, at 21:29:31 UTC: `cli:debian`, `project.images`, `vclubroom`, ok, "images moved from ghcr.io/42-unix-club to ghcr.io/ft-unix (GitHub organisation renamed); by hand with the owner's OK".
- **Note (documentation review):** the actor `cli:debian` is how the admin command line records its actions, but no command was run here. The row was written by hand, and only its detail says "by hand".
- **The saved `ghcr.io` login reads the `ft-unix` images:** the registry was read again at 21:37:26 UTC, and the version list holds v1.2.0, v1.1.1 and v1.1.0 (reported by the developer).

## v0.6.0 (2026-12-06, 23:10 UTC)
- **Deployed:** Halite Deploy v0.6.0, by the developer (as reported by the developer). From the GitHub release, tag `v0.6.0` on 9aa7072: halite-deploy #59, the version bump, on top of epic E7 (#52 to #57: gates and promotion, the bypass's fresh second factor, approving from phones, auto-promote, and refreshing an earlier stage). Halite ID v0.6.0, which the fresh second factor needs, went out first ([../../id/deployments/production.md](../../id/deployments/production.md)).
- **Checked by the developer:** the archive's checksum, locally and on the server; the installer and the systemd units are identical to v0.5.0's.
- **Backup first:** `20261206T231032Z`. **Migrations:** 7 to 10 applied (approvals, the confirmation fields, auto-promote, and the data-copy settings).
- **After the deploy** (reported by the developer): `/healthz` 200, the dashboard sends people to sign in, and the agent `vclubroom-prod` reconnected within a second.
- **The agent on the Hetzner server, upgraded at 23:12 UTC** with the owner's OK (as reported by the developer): halite-agent 0.6.0 from the release (checksum verified), and `server.address` switched to `agents.halite.sh:7443` (server name `agents.halite.sh`); the old config is kept as `config.toml.before-halite-sh`. The unit is now described as "Halite Deploy agent" and keeps `User=deploy` and `UMask=0022`. It reconnected as `vclubroom-prod` within a second; the app's containers weren't touched.
- **Data refresh (E7-S5)** is now possible once a project sets `refresh_data` and has a chain ([../06-script-driver-contract.md](../06-script-driver-contract.md)); Virtual Clubroom has neither yet.
- **Checked from outside** (by the documentation review, 2026-12-06): `/healthz` reports `halite-deploy` 0.6.0, `core_version` 0.5.0, status ok, with the `database` check ok; `/` answers 303 to `/login`; the release `Halite Deploy v0.6.0` and its tag (on 9aa7072) are on GitHub.
- *Not yet used in production:* the fresh sign-in for a gate bypass (`prompt=login` against Halite ID), the first time an admin bypasses a gate.

## v0.7.0 (2026-12-07, about 04:35 UTC)
The release pull request **halite-deploy #71** merged on 2026-12-07 (f1f29c2; a version bump only, as #59 was; checked). **Tagged** `v0.7.0` ("Halite Deploy 0.7.0", annotated, on f1f29c2) on the owner's word after main's CI passed; the release run 47749504506 succeeded (both builds and the publish), and the release is published, not a draft (checked). Its assets: `halite-agent-v0.7.0-linux-{aarch64,x86_64}.tar.gz`, `halite-deploy-v0.7.0-linux-{aarch64,x86_64}.tar.gz` and `SHA256SUMS`. It carries halite-deploy #60 to #65, #67, #68 and #70.

**Deployed** with the owner's OK ("Yes, after the tag", given to the developer on 2026-12-07), Halite Deploy before the agent (#62's migration 0011 and #68's agent messages). As reported by the developer:
- both archives' checksums were checked locally and on each server, and the installers match the tag (neither changed since v0.6.0; the agent's service file gains `ExecReload`);
- **control plane:** a backup (20261207T043503Z), then `install-deploy.sh` at 04:35 UTC; migration 0011 applied; vclubroom-prod reconnected at 04:35:27, within a second. Checked afterwards: `/healthz` reports halite-deploy 0.7.0 (core 0.5.0) and the database ok, and `/` answers 303;
- **the Hetzner agent:** halite-agent 0.7.0 installed at 04:35:54 UTC with no job running; the user stays `deploy` and the configuration was kept; it connected to `agents.halite.sh:7443`, and `agent list` shows "agent 0.7.0". The installer ran `systemctl daemon-reload` itself (#64), and `systemctl reload halite-agent` works ("configuration reloaded: connecting again with the new projects");
- the uploaded files were removed from both servers.

## Planned: a QA stage for Virtual Clubroom
Reported by the developer on 2026-12-03, as relayed from Virtual Clubroom's development: the owner decided on a QA → production chain for Virtual Clubroom (its epic E41). QA will be at `qa.clubroom.ft-unix.club` on a new OVH VPS, with demo data only and no `refresh_data`. Virtual Clubroom's team asks for the Halite setup (an agent and the chain) once the VPS exists. Nothing is set up yet.

## v0.8.0 and the halite-host rename (2026-12-07, 06:48 UTC; D106)
**Merged on 2026-12-07 as halite-deploy #72** (9154ad1, from 58df2be and 1cb0a11; checked against the commits), followed by #73 (1666be8, the late-change audit); main's tree equals #73's tip (checked). Not released and not deployed. It ships in a release after 0.7.0; until then everything here still says `halite-agent`, as it runs.
- **The program:** `halite-host`, with `halite-host.service`, `/etc/halite-host/config.toml`, `/var/lib/halite-host` (`host.key`, `host.pem`) and the archive `halite-host-vX.Y.Z-linux-<arch>.tar.gz`.
- **`packaging/install.sh` moves an existing `halite-agent`:** it stops it (waiting for a running deploy to finish), moves `/etc` and `/var/lib`, renames `agent.key` and `agent.pem`, rewrites the configuration's paths and `agents.halite.sh` to `hosts.halite.sh` (keeping a copy as `config.toml.before-halite-host`), removes the old unit, and links `/usr/local/bin/halite-agent` to `halite-host` for one release.
- **Halite Deploy:** the configuration's `[hosts]` (with `[agents]` still read for one release); `halite-deploy servers add|token|revoke|list`, as the design names it (with `agent` accepted for one release); the hosts CA is the same CA (D83); new audit entries say `host:<name>` and `host.…`, and old entries are stored unchanged but shown and found as `host:`; the API errors `host_offline`, `rejected_by_host` and `host_timeout`; `/api/v1/servers` gives `host_version`, and `agent_version` too for one release.
- **The database:** a new migration, 0012, renames the table, columns, indexes, constraints and sequences (no existing migration is edited; checked). Moving from SQLite still works: it imports under the old names, then renames.
- **The protocol:** a hello carries `host_version`, and `agent_version` from halite-agent 0.7 is still read.
- Checked: "agent" is left in the code only for these one-release fallbacks, the legacy SQLite names and their tests.

**The release:** halite-deploy #75 ("chore: release 0.8.0", a version bump only) merged on 2026-12-07 as a410ceb (from c92214a; checked); tagged `v0.8.0` on a410ceb, annotated "Halite Deploy 0.8.0", on the owner's word to the repository workflow (checked). The release run (47765640982) succeeded, and the v0.8.0 release has `halite-deploy` and `halite-host` archives for linux-x86_64 and linux-aarch64, with `SHA256SUMS` (checked). 

**Upgrade order** (each step needed the owner's OK):
1. DNS for `hosts.halite.sh`, DNS only, A and AAAA records like `agents.halite.sh`. **Done (2026-12-07, by the owner):** it resolves to the same addresses as `agents.halite.sh` (checked).
2. Halite Deploy's configuration: `[hosts]` `address = "hosts.halite.sh:7443"`, `aliases = ["agents.halite.sh"]`; then upgrade Halite Deploy, which reissues the listener's certificate with both names.
3. Then the hosts.

**Deployed** at 06:48 UTC on 2026-12-07, with the owner's OK given to the developer. As reported by the developer:
- **control plane:** a backup (20261207T064802Z); the configuration's `[agents]` became `[hosts]`, with `address = "hosts.halite.sh:7443"` and aliases `agents.halite.sh` and `halite-agents.ensui.dev` (the older address, still kept); 0.8.0 installed and migration 0012 ran; the listener's certificate carries all three names. Checked afterwards: `/healthz` reports halite-deploy 0.8.0 (core 0.5.0), status ok. (The listener's certificate couldn't be read from here, so its names are as reported.)
- **vclubroom-prod:** halite-host 0.8.0; the installer moved halite-agent across, and `/usr/local/bin/halite-agent` stays as a symlink for one release; it connects to `hosts.halite.sh`, the old comments in its configuration were renamed too, and reload works.
- the uploaded files were removed from both servers.

## serde_json 1.0.157 (RUSTSEC-2026-0649 and -0650; merged on 2026-12-07)

*Security note:* serde_json is updated to 1.0.157 for the advisories RUSTSEC-2026-0649 and RUSTSEC-2026-0650, merged as halite-deploy PR #77 (ce705f4; checked: `Cargo.lock` on main has 1.0.157). Released and deployed in v0.9.0, below.

## v0.9.0: changelog storage and serde_json (2026-12-07, 11:58 UTC)

**Released:** the annotated tag "Halite Deploy 0.9.0" on 7e9f653 (halite-deploy PR #78, "Release Halite Deploy 0.9.0"; after main's CI passed; on the owner's word, given directly to the repository workflow; checked). The GitHub release, published at 11:55 UTC, has `halite-deploy` and `halite-host` archives for linux aarch64 and x86_64, and `SHA256SUMS` (checked). It contains E8-S2's storage and upload APIs (halite-deploy PR #76, migration 0013) and serde_json 1.0.157 (PR #77).

**Deployed** at 11:58 UTC, on the owner's OK given to the developer. As reported by the developer: migration 0013 applied; vclubroom-prod stays on halite-host 0.8.0, since 0.9.0 changes only its version number there.

- **Checked from outside** (by the documentation review): `https://deploy.halite.sh/healthz` reports `halite-deploy` 0.9.0, `core_version` 0.6.0, status ok, with the `database` check ok.
- This closes RUSTSEC-2026-0649 and -0650 in Halite Deploy's production. The changelog pages (CD-14 to CD-16) wait for Next.js (D114).

## v0.10.0: the web pages (2026-12-08)

**Released:** see [../04-roadmap-and-stories.md](../04-roadmap-and-stories.md) and [../README.md](../README.md) (tag `v0.10.0` on 1e6a4cf, checked).

**Installed** on 2026-12-08 by the developer, with the owner's OK given to the developer directly that day (as reported by the developer; confirmed by the owner to the repository workflow directly on 2026-12-08). Before installing, the developer compared the server's copy of the installer with the `v0.10.0` tag and took a backup. As read from the server by the developer:
- **Version:** "halite-deploy 0.10.0 (halite-core 0.6.0) protocol 1", on Debian, x86-64.
- **The pages:** `halite-deploy-web` runs on 127.0.0.1:3000 with the bundled Node.js v26.14.0. The installer added `web.frontend_secret_file = /etc/halite-deploy/frontend-secret`.
- **`config.toml`:** `[web]` listens on 127.0.0.1:8080 with `public_url = "https://deploy.halite.sh"`; `[hosts]` as in the table above; `[halite_id]` at `https://id.halite.sh`.
- **The firewall:** at the install, still the sets `agents_v4` / `agents_v6` from setup; renamed later that day (below).
- **The tunnel:** `cloudflared` is a remote-managed tunnel (`tunnel run --token-file`), so its routes, including the pages' paths, are set in the Cloudflare dashboard, not in a file on the server.
- **Backups:** the daily timer writes to `/var/lib/halite-deploy/backups` and keeps the newest 14.

**Checked from outside** (by the documentation review, 2026-12-08): `/healthz` reports `halite-deploy` 0.10.0, `core_version` 0.6.0, status ok, with the `database` check ok. `/`, `/history` and `/projects` answer 303 to `/login` with the control plane's fixed CSP, and `/_next/` answers 404. *At that point the pages weren't routed yet* (confirmed by the developer).

**The pages' tunnel routes, live on 2026-12-08:** set by the owner in the Cloudflare dashboard (as reported by the developer; the list and its order confirmed by the owner to the repository workflow directly on 2026-12-08). The routes, in order: `id.halite.sh` to 127.0.0.1:8081; `deploy.halite.sh` with the paths `^/$`, `^/history$`, `^/jobs/[0-9]+(/live)?$` and `^/_next/.*` to `localhost:3000`; `deploy.halite.sh` with no path to 127.0.0.1:8080; then the old `halite-id.ensui.dev` and `halite-cicd.ensui.dev` hostnames, still to 8081 and 8080. The path routes must sit above the hostname's catch-all (Cloudflare uses the first match; the dashboard adds new routes at the bottom).
- **Checked from outside by the developer:** `/`, `/history`, `/jobs/1` and `/jobs/1/live` are answered by the pages (signed out, an absolute redirect to `/login` without the control plane's CSP); a `/_next/static` chunk returns 200 `application/javascript`; `/projects`, `/servers`, `/api/v1/me` and `/healthz` still come from the control plane with its fixed CSP; `cloudflared` logged no errors.
- **Checked again by the documentation review (2026-12-08):** `/`, `/history` and `/jobs/1` answer 303 to `/login` without the control plane's CSP header, while `/projects` and `/healthz` still carry it.

## Firewall sets renamed to `hosts_v4` / `hosts_v6` (2026-12-08; FW-1)
The last step of the rename from "agent" to "host" (D106), so production matches [../install-control-plane.md](../install-control-plane.md) and [../runbook.md](../runbook.md).
- **Decided:** FW-1 (a), rename `agents_v4` / `agents_v6` to `hosts_v4` / `hosts_v6` atomically; the owner's answer in the design workspace on 2026-12-08 ("A", answering "SITE-1 a, SITE-2 a, FW-1 a"; an operations choice, so no design commit). The OK for the change on production was given by the owner to the developer directly that day (as reported by the developer). Both confirmed by the owner to the repository workflow directly on 2026-12-08.
- **Done** by the developer on 2026-12-08 (as reported by the developer): in `table inet halite`, the sets are now `hosts_v4` and `hosts_v6`, with the same addresses and the same three rules on port 7443; applied atomically in one `nft -f`; the previous file is kept as `/etc/nftables.conf.before-hosts`. vclubroom-prod stayed connected.

## v0.10.1 (2026-12-08, 15:51 UTC)
**Installed** by the developer with the owner's OK, given to the developer directly (as reported by the developer; confirmed by the owner to the repository workflow directly on 2026-12-08): `install-deploy.sh` from the v0.10.1 release, after a backup (20261208T155114Z). No change to the configuration, the tunnel or the firewall; vclubroom-prod reconnected. The release carries halite-deploy PR #101: a request from the old pages' htmx links (`HX-Request: true`) to `/`, `/history` or `/jobs/{id}` gets `HX-Redirect`, so the page loads in full instead of blank.
- **Checked from outside** (by the developer, and again by the documentation review): `/healthz` reports `halite-deploy` 0.10.1, `core_version` 0.6.0, status ok, with the `database` check ok; `/history` with `HX-Request: true` answers 200 with `HX-Redirect: /history` and `Cache-Control: private, no-store`.

## v0.11.0 (2026-12-14, 04:54 UTC)
**Installed** by the developer with the owner's OK given to the developer directly ("OK on all", as reported by the developer; not confirmed here), the first install from the MacBook over SSH: `install-deploy.sh` from the v0.11.0 release, after a backup (20261214T045440Z). Before it, as reported by the developer: the x86-64 archive checked against `SHA256SUMS` on the Mac and again on the server; `install-deploy.sh` and its four units byte-identical to the v0.11.0 tag's `packaging/` (unchanged since v0.10.1), and the server's units matching them with no drop-ins; the server's copy of the installer read before running it; no unfinished jobs (a read-only query). No migrations ("The database is up to date"); no change to the configuration, the tunnel or the firewall; vclubroom-prod reconnected at 04:54:51 (`halite-host` 0.8.0). The release carries halite-deploy PRs #103 to #106, #109 and #110.
- **Checked from outside** (by the developer, and again by the documentation review): `/healthz` reports `halite-deploy` 0.11.0, `core_version` 0.8.0, status ok, with the `database` check ok; a boosted `/auth/again` (`HX-Request: true`) answers 200 with `HX-Redirect: /auth/again` and `Cache-Control: no-store` (#109 live); a plain `/auth/again` signed out answers 303 to `/login`.
- **A cosmetic log line** (as reported by the developer): on the restart systemd logged `halite-deploy-web.service` "Failed with result 'exit-code'", because the old Node process exits with 143 on SIGTERM; it started again at once. The unit has no `SuccessExitStatus=143`; the developer is sending a one-line fix.

## 2 GB swap (2026-12-14)
**Added** by the developer with the owner's OK given to the developer directly ("approval on the 2GB swap"; as reported by the developer, not checked here), ahead of Halite Forge joining this server (D136): `/swapfile`, 2 GB, in `/etc/fstab`, with `vm.swappiness=10`. The developer reports the server at 2 vCPU and 3.8 GB RAM (3.3 GB free) with 35 GB of disk free.

## SSH: keys only, and port 2022 alongside 22 (2026-12-14)
**Changed** by the developer with the owner's approval given to the developer directly (as reported by the developer), ahead of Halite Forge taking port 22 (D137):
- `/etc/ssh/sshd_config.d/05-halite-keys-only.conf` sets `PasswordAuthentication no` and `KbdInteractiveAuthentication no`, overriding cloud-init's `PasswordAuthentication yes`. *Security note (documentation review):* until this change, the server's SSH accepted passwords, as cloud-init had set it up.
- `10-halite-ports.conf`: sshd listens on 2022 as well as 22. At Forge's launch, admin SSH keeps only 2022 and Forge's SSH server takes 22 (listen on both, verify, then drop 22).
- **Checked** by the developer: keys work on both ports, passwords are refused. **Checked from outside** by the documentation review: ports 22 and 2022 both accept connections, and a password-only attempt on 2022 is refused with `Permission denied (publickey)`, so only public keys are offered.
