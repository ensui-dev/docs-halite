# Security review, first pass (2026-11-28)

Story E5-S1. Done by the developer on halite-cicd branch `feat/E5-S1-security-review` (on top of E4-S8), walking threats T1–T16 of the [security model](03-security-model.md) against the code and both production servers. Recorded here as reported; fixes checked against the commits by the documentation session.

## Checked on the live servers
| Threat | Checked | Result |
|---|---|---|
| T8 | security headers on the live sign-in page | all present |
| T6 | control-plane permissions | `/var/lib/halite-cicd` 0700; `ca/*` and `secret.key` 0600; `/etc/halite-cicd` 0750 root:halite-cicd |
| T3, T4 | agent permissions and certificate | `/var/lib/halite-agent` 0700 with key, certificate and state 0600; `/etc/halite-agent` and `ca.pem` 0750/0640 root:deploy; certificate valid 90 days (to 2027-02-26) |
| T14 | secrets in logs | no `hl1_`, `hs1_`, PEM blocks or `password=`/`token=` in either service's journal |
| T12 | agent listener limits | 10 s handshake, 64 KiB frames, 256 connections |

## Findings and fixes
| # | Threat | Finding | Fix | Deployed |
|---|---|---|---|---|
| 1 | T9 | The sign-in lockout was keyed by login alone, so anyone could keep a known login (e.g. the admin) locked out from anywhere, up to an hour at a time. | Keyed by login **and** client address (login alone when no address is known); the per-address lockout stays; the authenticator code still guards against guessing. `170ba3c` | control plane |
| 2 | T13 | The append-only audit log could be grown without bound by unauthenticated refusals (bad sign-ins, badly signed webhooks). | A denied event repeating with the same action, actor, target and address is recorded at most once a minute; the next record's detail says "+N more like this in the minute before". Ok and failed events are always recorded. Tracked in memory, at most 10,000 keys. On production, 5 bad webhooks gave 1 entry. `188b82b` | control plane |
| 3 | — | `halite.db`, `-wal` and `-shm` were 0644 on production (first created from a shell with umask 022); the 0700 directory kept others out. | The control plane sets them to 0600 when it opens the database; production now 0600. `a496ebe` | control plane |
| 4 | T3, T5 | The agent checked only the script's own directory for world-write. | Every directory above the script must belong to root or the script's owner, and not be world-writable unless sticky (group-writable is allowed). The Hetzner layout passes. `340e23e` | agent, 2026-11-28 17:07 UTC (built from `f5b0638`; the new `check` passed against production's config before installing) |
| 5 | — | The registry's 404 looked like an error when nothing had been published. | The hint says "nothing published there yet: has a release been built?" when credentials are stored. `d2256c7` | control plane |

## Accepted for now
These are known and accepted at this stage, rather than fixed:
- **`/healthz` is public** and shows the control plane's and halite-core's versions, which helps an attacker match known vulnerabilities to a version. It's what Halite Watch will read; restricting it can be revisited then.
- **Setup and enrolment tokens travel in a URL and a command line.** They're one-time and short-lived (1 hour and 15 minutes), but may be seen in browser history, terminal scrollback or shell history; use them promptly and don't share them.
- **Lockout and audit-folding state is kept in memory** and resets when the control plane restarts.
- **Clients behind the same address share a lockout** (for example, several people behind one NAT).

## Documentation corrections from this review
- T15 said CI runs `cargo audit`; it runs `cargo deny check advisories`, which reads the same RustSec database.
