# Production deployment (Halite CI/CD control plane)

The owner's live installation. Specific to this deployment; the general procedure is in [../install-control-plane.md](../install-control-plane.md). In production since 2026-11-28, set up by the developer with the owner's go-ahead.

| | |
|---|---|
| Server | OVH VPS-1 (decision D4), Debian 13, x86-64 |
| Build | first installed from static binaries built locally from the work that became halite-cicd PR #23 (before the code was on GitHub). CI release builds exist since **v0.2.0** (the first tagged release, which also adds signing in through Halite ID); whether production runs v0.2.0 yet isn't recorded here |
| Dashboard | `https://halite-cicd.ensui.dev`, through a Cloudflare Tunnel: `cloudflared` runs as a service; the route is a "Published application" to `http://127.0.0.1:8080`; Cloudflare created the CNAME to `<id>.cfargotunnel.com` |
| Cloudflare Access | **not used** (see below) |
| Agent port | `halite-agents.ensui.dev:7443`; A and AAAA records set to DNS only (Cloudflare's proxy can't carry the mutual-TLS connection); `[agents] listen = "[::]:7443"` (IPv4 and IPv6) |
| Firewall | nftables, `/etc/nftables.conf`, its own `table inet halite`: sets `agents_v4` and `agents_v6` (interval sets, so an agent server's whole /64 can be listed); TCP 7443 accepted from those sets, counted and dropped otherwise; everything else (SSH included) untouched; `systemctl enable --now nftables` |
| Install | `config.toml` placed in `/etc/halite-cicd` first, then `install-cicd.sh --admin <login>`; the installer's output (containing the one-time setup link) kept in a root-only log (0600) |
| Footprint | about 7 MB RSS right after start |

**Checked at setup:** from outside, port 7443 is filtered; from an agent's server, TCP connects and TLS 1.3 presents `CN=halite-agents.ensui.dev` issued by the Halite agents CA.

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
| Upgraded | 2026-11-28 17:07 UTC to a build of halite-cicd PR #26 (security review fixes: script directory checks, "text file busy" retry); `halite-agent check` run against the production config first, then `install.sh --user deploy`; reconnected within a second |
| Fixes found | the agent unit's umask changed to 0022 (PR #25, security model §3.4); `deploy.sh` had mode 775 from the deploy user's umask and was set to 755 (install-agent.md) |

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

**Not yet:** copying backups off the server (backup-restore.md), an operations task for the owner.
