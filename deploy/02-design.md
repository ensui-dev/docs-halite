# 2. Design

Status: draft for review, 2026-11-28. Crate versions are the latest stable on that date and get re-checked when each story starts.

## 2.1 Overview
**From 0.3.0 the control plane uses PostgreSQL** (D38, D47; halite-cicd PR #38, released in v0.3.0, in production since 2026-12-01; on halite-common's halite-db, PR #8, `v0.4.0`). `database_url` defaults to `postgres:///halite_cicd?host=/run/postgresql`: peer authentication, no password. `data_dir` keeps `ca/` and `secret.key`. `halite-cicd migrate-from-sqlite <halite.db>` copies the 13 tables of an old installation once. The audit log is now the shared halite-audit. Backups are `pg_dump` plus the CA and `secret.key` ([backup-restore.md](backup-restore.md)). The units start after `postgresql.service`. The SQLite details below describe 0.2.x and earlier, which ran in production until 2026-12-01.

```
            browser (optionally behind Cloudflare Access)
                   │ HTTPS, through the Cloudflare Tunnel
┌──────────────────▼───────────────────────────┐
│ halite-deploy (control plane) — one Rust binary  │
│  • web: axum + Maud + htmx (port A, local)   │
│  • host listener: TLS 1.3 + mTLS (port B)    │
│  • SQLite: users, projects, jobs, audit      │
│  • internal CA for server certificates       │
│  • registry client (OCI distribution API)    │
└──────────────────▲───────────────────────────┘
                   │ servers connect OUT, mutual TLS, long-lived
     ┌─────────────┴──────────────┐
┌────┴──────────────────┐   ┌─────┴─────────────────┐
│ halite-host (prod)    │   │ halite-host (other)   │
│  • fixed command set  │   │                       │
│  • compose driver     │   │                       │
│  • local config wins  │   │                       │
└───────────────────────┘   └───────────────────────┘
```

Principles:
1. **Servers connect out.** Production opens no inbound port, and nothing on the control plane holds a shell key to production.
2. **The server decides what is allowed.** Its local, root-owned config lists the projects, compose directories, image repositories and hooks. The control plane can only *ask* for actions on those, by name.
3. **Fixed command set.** Deploy a version, roll back, report status, ping. No arbitrary commands, no shell.
4. **Running applications never depend on the control plane.**

## 2.2 Repository layout (Cargo workspace)

```
halite-deploy/                 (repository; shared crates come from halite-common)
  Cargo.toml                 workspace
  crates/
    halite-deploy-proto/       messages, framing, version parsing (no I/O) — shared, fuzzed
    halite-host/             halite-host binary (on each server)
    halite-deploy/           control plane binary (uses halite-ui, halite-auth, halite-audit, halite-core from halite-common)
      assets/                stylesheet now; htmx and hl-fill.js later (embedded at build time)
      migrations/            SQLite migrations (embedded, applied at start)
  packaging/                 halite-host systemd unit, install.sh, example config (E2-S6)
  fuzz/                      cargo-fuzz targets for halite-deploy-proto
  bench/                     footprint harness (from prototypes/), run in CI
  prototypes/                the C/Rust/Go comparison code (write-up: benchmark/language-comparison.md in docs-halite)
```

## 2.3 Protocol (halite-deploy-proto)

Built in story E1-S2 (merged into halite-cicd as PR #2).

- **Transport:** TLS 1.3 only, mutual authentication, over TCP. One long-lived connection per server.
- **Framing:** 4-byte big-endian length (1..=65,536) + payload. Zero-length or larger frames close the connection. The decoder buffers at most two maximum-size frames (header included) and stays failed after its first error.
- **Encoding:** JSON via serde, messages tagged by a `type` field in snake_case, `deny_unknown_fields` on every message (decision D8). `ping` and `pong` are written as empty structs (`{"type":"ping"}`) because serde doesn't apply `deny_unknown_fields` to unit variants; a test caught it.
- **Handshake:** `halite-host` sends `hello` with its protocol version; the control plane answers `welcome` if it can speak that version, `refused` with a readable reason otherwise. The current protocol version is 1.
- **Liveness:** `halite-host` sends `heartbeat` every 15 s; the control plane must send `ping` at least every 20 s, and `halite-host` treats 60 s without any message as a dead connection and reconnects (rule added in E2-S1).

### Validated types
Every value is checked when a message is decoded; a message with an invalid value is rejected as a whole. Error messages quote at most 64 characters of the offending input.

| Type | Rule |
|---|---|
| `Version` | `vMAJOR.MINOR.PATCH`, 1–4 digits per part, no leading zeros (stricter than a deploy script's `^v\d+\.\d+\.\d+$`); or, from E7-S2 (halite-deploy PR #45, merged, in v0.5.0, in production since 2026-12-03), a candidate version `vMAJOR.MINOR.PATCH-rc.N` with the same digit rule and N ≥ 1, ordered before its release |
| `VersionLabel` | a `Version`, or any `Label` for versions that aren't releases (e.g. `main@abc1234`); only `Version`s can be deployed |
| Project name | `a-z`, `0-9`, `-`; 1–63 characters |
| Login | `a-z`, `0-9`, `-`; 1–39 characters (the dashboard user recorded by the deploy script) |
| `Label` | `[A-Za-z0-9._@+-]`, 1–64 characters (service names and states, `halite-host` version, non-release versions) |
| Log line | one line (no line breaks), at most 4,096 bytes; longer output is truncated before sending |
| Job ID | unsigned 64-bit integer |
| Enrolment token | `hl1_` followed by 64 lowercase hex digits (256 random bits); never shown in logs or debug output; a rejected token is never echoed back (E3-S2) |
| PEM | printable ASCII and line breaks, at most 16 KB, containing `-----BEGIN ` (certificates and certificate requests; E3-S2) |

### Control plane → halite-host
| Message | Fields | Meaning |
|---|---|---|
| `welcome` | `protocol` | handshake accepted |
| `refused` | `reason` | handshake refused (incompatible protocol, revoked server, …) |
| `deploy` | `job_id, project, version, by, major` | deploy that version; `by` is the dashboard login; `major: true` only after the dashboard's "review of this major version is done" confirmation |
| `rollback` | `job_id, project, by` | put the previous version back |
| `status` | `project` | report live/previous versions and service health |
| `ping` | — | liveness check; `halite-host` answers `pong` |
| `enrolled` | `name, certificate, ca` | reply to `enrol`: the server's name, its new certificate and the CA certificate; the connection then closes (E3-S2) |
| `renewed` | `certificate` | reply to `renew`; the session continues under the new certificate (E3-S2) |

### halite-host → control plane
| Message | Fields | Meaning |
|---|---|---|
| `hello` | `host_version, protocol, projects`, optional `candidates` (E7-S2) | first message after connecting; halite-agent 0.7 and older send `agent_version`, still accepted until the next release (D106) |
| `heartbeat` | `uptime_s, load_milli` | every 15 s; load average × 1000 as an integer, so JSON never has to carry NaN or infinity |
| `pong` | — | reply to `ping` |
| `job_log` | `job_id, seq, stream (stdout \| stderr), line` | one line of deploy output |
| `job_result` | `job_id, outcome, live, previous, duration_ms, message` | end of a job; `message` is the script's final error line, if any |
| `status_report` | `project, live, previous, healthy, services` | reply to `status`; `services` maps service name to state |
| `status_error` | `project, message` | `status` couldn't be answered (e.g. the script failed) |
| `enrol` | `token, csr, host_version` (`agent_version` from 0.7 and older, accepted as in `hello`) | first and only message on a connection without a client certificate: the one-time token and a certificate request (E3-S2) |
| `renew` | `csr` | inside an authenticated session: ask for a new certificate, for a new key (E3-S2) |

**Outcomes** map the script driver's exit codes: `succeeded` (0), `failed` (1), `rejected` (2), `busy` (3), `broken` (4: failed and the previous version couldn't be restored; alert).

**Idempotency** (`halite-host`'s side, built in E2-S2): `halite-host` keeps the last 100 jobs in its state file. A repeated `job_id` gets the recorded `job_result` instead of running again, also after `halite-host` restarts. A `job_id` reused for a different project is rejected. A job that was running when `halite-host` stopped is reported as `failed` at the next start, with "the host stopped while this job was running; check the project's status before retrying".

### Testing
Round-trip and rejection tests for every message, plus four cargo-fuzz targets (frame stream, control-plane messages, host messages, version parsing) on a pinned nightly toolchain (`nightly-2026-11-20`). Locally each target ran 10 minutes (≈ 27 million inputs in total) with no crash. CI runs each target for 30 s on every pull request and push, and 10 minutes in a weekly run (Mondays 04:00 UTC), sized to keep Actions minutes low on a private repository.

## 2.4 halite-host (on each server)

Connection, heartbeat and reconnect are built in story E2-S1 (merged as halite-cicd PR #3); project config and local state in E2-S2 (PR #4); the script driver in E2-S3a (PR #5); all merged.

- **Runtime:** tokio current-thread runtime + tokio-rustls (rustls 0.23, ring provider): one thread.
- **Command line:**
  | Command | Does |
  |---|---|
  | `halite-host --version` | prints the halite-host, halite-core and protocol versions |
  | `halite-host run [--config PATH]` | runs until SIGTERM or Ctrl-C; config defaults to `/etc/halite-host/config.toml` |
  | `halite-host check [--config PATH]` | validates the settings and the certificate files together without connecting; prints every problem (exit 1) or a one-line summary (exit 0) (E2-S2) |
  | `halite-host deploy <project> <vX.Y.Z> [--major] [--by LOGIN] [--config PATH]` | break-glass deploy on the server itself (E2-S4) |
  | `halite-host rollback <project> [--by LOGIN] [--config PATH]` | break-glass rollback (E2-S4) |
  | `halite-host status [<project>] [--json] [--config PATH]` | status of one or all configured projects (E2-S4) |

  Options may come in any order. `run` exits 0 after SIGTERM/Ctrl-C (the TLS session is closed cleanly with `close_notify`), 1 on configuration or certificate errors, 2 on bad arguments. Logs go to stderr; level from `HALITE_LOG` (`error`, `warn`, `info`, `debug`). The usage text lists all six commands.
- **Config** `/etc/halite-host/config.toml`, root-owned, read-only to `halite-host` (fields as built in E2-S1 and E2-S2):
  ```toml
  state_dir = "/var/lib/halite-host"    # optional; absolute path; this is the default

  [server]
  address = "halite.example.net:7443"   # host:port of the control plane's host listener
  name = "halite.example.net"           # TLS server name expected on its certificate
  ca = "/etc/halite-host/ca.pem"        # the only CA trusted (pins the control plane); root-owned
  cert = "/var/lib/halite-host/host.pem"  # this server's client certificate (written by halite-host enrol)
  key = "/var/lib/halite-host/host.key"   # its private key: 0600, owned by the service account, so it can renew

  [[project]]                           # repeatable
  name = "vclubroom"
  driver = "script"
  script = "/home/deploy/vclubroom/deploy/deploy.sh"
  env = { HOME = "/home/deploy" }       # the only variables the script gets
  major_flag = "--major"                # optional
  by_flag = "--by"                      # optional; this is the default
  timeout = "30m"                       # optional; this is the default
  ```
  | Field | Rule |
  |---|---|
  | `state_dir` | absolute path; default `/var/lib/halite-host` |
  | `server.address` | `host:port` (a port is required) |
  | `project.name` | `a-z`, `0-9`, `-`, 1–63 characters; unique |
  | `project.driver` | `script` (the only driver so far) |
  | `project.script` | absolute path to an existing regular file that is executable, not writable by group or others, in a directory not writable by others unless it has the sticky bit |
  | `project.env` | keys of upper-case letters, digits and `_` |
  | `project.major_flag`, `project.by_flag` | look like `--flag`; `by_flag` defaults to `--by` |
  | `project.timeout` | a whole number with `s`, `m` or `h` (e.g. `90s`, `20m`, `1h`); default `30m`; limit for one deploy or rollback |

  Unknown keys and unknown drivers are rejected. Validation reports every problem at once rather than stopping at the first; `run` refuses to start if there is any problem.
- **TLS:** TLS 1.3 only; only the configured CA is trusted; the client certificate is always presented.
- **Timings:**
  | What | Value |
  |---|---|
  | TCP connect + TLS handshake | ≤ 10 s |
  | `welcome` after `hello` | expected within 10 s |
  | `heartbeat` (`uptime_s`, `load_milli`) | every 15 s |
  | silence treated as a dead connection | 60 s without any message from the control plane (which must `ping` at least every 20 s, design §2.3) |
  `refused`, or a protocol version the control plane can't speak, ends the session.
- **Reconnect:** exponential backoff from 1 s to 60 s with "equal jitter" (each wait is between half and all of the current step); the backoff resets once a connection has stayed up for 60 s; after `refused` `halite-host` waits the maximum (60 s) before trying again.
- **Projects in `hello`:** `halite-host` lists its configured projects. `deploy`, `rollback` or `status` for any other project gets outcome `rejected` (or `status_error`) with "project X isn't configured on this host".
- **Measured** (release build, against an independent Python mutual-TLS server, median of 5 runs): `hello` sent 4.3 ms after start in E2-S1 and 3.6 ms in E2-S2 (budget < 50 ms); idle private memory 2.1 MB in E2-S1, 2.26 MB in E2-S2 and 2.4 MB in E2-S3a (budget ≤ 4 MB), unchanged after 2,000 pings; 1 thread; binary 2.0 MB in E2-S1 and 2.3 MB in E2-S3a (budget ≤ 5 MB); `hello` 2.8 ms after start in E2-S3a. This is a regular glibc build; the static musl builds the requirements ask for come in E2-S6.
- **Compose driver config** (later, for projects without their own script) would add fields such as:
  ```toml
  [[project]]
  name = "example"
  driver = "compose"
  compose_dir = "/srv/example"
  compose_files = ["compose.yaml", "compose.prod.yaml"]
  images = ["registry.example.net/example-backend"]
  rolling = ["backend"]                 # restarted one at a time, in this order
  health = { backend = "http://127.0.0.1:8080/health" }
  pre_deploy = "/srv/example/scripts/backup.sh"
  ```
- **Drivers.** Each project in `halite-host`'s config names a driver:
  - **`script`** (built in E2-S3a; halite-cicd PR #5): the project ships its own deploy script; `halite-host` runs it directly (no shell; a start that fails with "text file busy" is retried briefly, PR #5) with a fixed argument list, a cleared environment plus the project's `env`, and a time limit; streams its output as `job_log`; maps how it ended to an outcome; then reads `status --json` to report the live and previous versions. The script owns pulling, rolling restarts, health checks, automatic revert and its own state; `halite-host` keeps no copy of the versions. Full rules: [06-script-driver-contract.md](06-script-driver-contract.md); Virtual Clubroom's script is its first implementation ([integrations/vclubroom-deploy-script.md](integrations/vclubroom-deploy-script.md)).
  - **Jobs** run in the background and survive disconnects. Each result is recorded before it's sent, delivered by whichever connection is up, and marked delivered; undelivered results (including jobs interrupted by a stop) are sent right after the next `welcome`. A job that can't be recorded isn't run (`rejected`); a job ID resent while it runs doesn't start it again. `halite-host` frees the project (its running set and lock) *before* it reports the result, so a job sent the moment a result arrives (e.g. a rollback right after a deploy) isn't refused as busy (fix in halite-cicd PR #32, merged).
  - **Project lock** (E2-S4): every deploy or rollback, remote or from the command line, holds an exclusive `flock` on `<state_dir>/<project>.lock` (file 0600; the state directory is created 0700 if missing) for its whole run. The kernel releases it if the holder dies. A second deploy of the same project from anywhere on the server gets `busy`: "a deploy of X is already running on this server" (exit 3 on the command line). The in-memory one-job-per-project check stays as well. `status` requests also run in the background and answer with `status_report` or `status_error`.
  - **`compose`** (later, for projects without their own script): the built-in sequence below.
- **Compose driver** (the deploy sequence from F8, for the `compose` driver):
  1. pre-deploy hook (fails → abort, nothing changed);
  2. write `APP_VERSION=<version>` to the project's `.env.deploy`;
  3. `docker compose pull` for the listed services;
  4. for each service in `rolling`: `docker compose up -d --no-deps <service>`, wait for its health check (timeout, configurable). Caveat: Compose recreates *all* replicas of a service at once, so a service with several replicas (Virtual Clubroom's backend has two) needs the "scale up, wait healthy, retire old containers" technique: start new containers alongside the old ones with `--scale`, check health, then stop the old ones. E2-S3 proves this before relying on it;
  5. any failure → write the previous version back and repeat steps 3–4 (automatic revert), report `RolledBack`;
  6. success → update local state, post-deploy hook.
  Commands are spawned with argument arrays and a cleared environment; output lines stream as `JobLog`.
- **Local state** `<state_dir>/state.json` (built in E2-S2): the last 100 jobs and their results. Directory 0700, file 0600. Replaced atomically: write a temporary file, fsync it, rename it over the old one, fsync the directory. An unreadable state file is moved aside as `state.json.damaged-<unix time>` with a warning, and `halite-host` starts with empty state. Live and previous versions come from the project's own script (`status --json`), not from this file.
- **Break-glass commands** (requirement F17; built in E2-S4, halite-cicd PR #6, merged): for deploying on the server itself when the control plane is unavailable.
  - `deploy` and `rollback` use the same script driver as remote jobs. The script's stdout and stderr stream to the terminal's stdout and stderr, followed by a summary line such as `halite-host: vclubroom succeeded; live: v1.0.0` or `halite-host: vclubroom broken (<message>); live: …`. The exit code is the outcome: 0 succeeded, 1 failed, 2 rejected, 3 busy, 4 broken. An unknown project or an invalid version, login or option prints the reason and exits 2. These commands have no job ID and record nothing in `halite-host`'s job state.
  - `--by` defaults to `SUDO_USER`, then `USER`, made into a valid login (lower-cased, other characters become `-`, trimmed, at most 39 characters: `Lee.M` → `lee-m`); if neither works, `local`.
  - `status` prints one line per project (`vclubroom: live v1.0.0, previous v1.1.0, healthy (backend healthy, proxy running)`, or `NOT healthy`), or with `--json` one JSON object per line (`project, live, previous, healthy, services`). It exits 1 if any project's status failed.
  - `enrol` comes in E2-S5.
- **Enrolment** (built: `halite-host`'s side in E2-S5, halite-cicd PR #11; control-plane side in E3-S2; merged):
  - The admin runs `halite-deploy servers add <name>` on the control plane, which prints the command to run on the server as root within 15 minutes: `halite-host enrol --server HOST:PORT --token hl1_… --ca-sha256 HEX [--config PATH]`. The printed command works as-is.
  - `halite-host` generates an ECDSA P-256 key pair and a certificate request locally, and connects without a client certificate. It trusts the server only if the server's chain contains the CA whose SHA-256 fingerprint is the one given, and the server certificate verifies against that CA for HOST (so there's no trust on first use). On `enrolled` it checks that the returned CA has the same fingerprint.
  - It then writes, each file atomically: the CA to `<config dir>/ca.pem` (0640, root and the config directory's group); the key and certificate to `<state_dir>/host.key` and `host.pem` (0600, owned like the state directory, i.e. by the service account); and the `[server]` `address`, `name`, `ca`, `cert` and `key` settings into the config file, in place, keeping other settings and comments (config 0640, root and its group).
  - Nothing is written if anything fails, and a wrong fingerprint doesn't use up the token. Success prints "✓ enrolled as <name>" with the paths and next steps (exit 0); failure prints "✖ enrolment failed, nothing was changed: …" (exit 1).
  - **Why the key lives in the state directory:** the unprivileged `halite-host` must be able to replace its own key and certificate when it renews, and systemd keeps `/etc` read-only for it. The CA stays root-owned in `/etc/halite-host`, so a compromised server process can't change whom it trusts.
- **Renewal** (E2-S5): the TLS settings are rebuilt from the files for every connection. After each `welcome`, and every 6 hours, `halite-host` checks whether two-thirds of its certificate's lifetime has passed; if so it generates a new P-256 key, sends `renew`, and saves the new key and certificate atomically when `renewed` arrives. It first checks that it can write to the key's directory, and skips the renewal with a warning if not, because the control plane switches to the new certificate as soon as it issues it, and a renewal that can't be saved would lock the server out. If saving fails anyway, `halite-host` keeps using the new identity from memory and logs an error saying it must be re-enrolled after a restart. While it holds such an in-memory identity it prefers it over the files, so a later re-enrolment (e.g. after a CA rotation) only takes effect after `systemctl restart halite-host`; otherwise every reconnect reads the key and certificate from disk.
- **Packaging** (built in E2-S6, halite-cicd PR #8, merged):
  - **Release:** pushing a tag `vX.Y.Z` (it must match the workspace version) builds static musl binaries for x86-64 and arm64 (cargo-zigbuild with Zig 0.17.1) and publishes `halite-host-vX.Y.Z-linux-<arch>.tar.gz` (binary, `install.sh`, systemd unit, `config.example.toml`, LICENSE) with `SHA256SUMS` on a GitHub release. Running the workflow by hand is a dry run.
  - **`install.sh`** (run as root): `--user NAME` (the account that owns the projects' checkouts and scripts; default: creates the system user `halite-host`), `--binary PATH`, `--no-start`. Replaces `/usr/local/bin/halite-host` and `/etc/systemd/system/halite-host.service` atomically, sets up `/etc/halite-host` (security model §3.4) and creates `/var/lib/halite-host` (0700, the service account) ready for enrolment, writes `config.toml` from the example only if none exists, and starts or restarts the service only if `halite-host check` passes; skips systemd steps where systemd isn't running. Running it again is the upgrade.
  - **Systemd unit and its hardening:** security model §3.4.
  - **Step-by-step install:** [install-host.md](install-host.md).
  - **Graceful stop:** on SIGTERM `halite-host` closes its connection, logs "waiting for N running job(s) to finish", and exits once they're done.
  - **Measured** (static musl, x86-64): binary 2.5 MB, idle private memory 2.55 MB, during a deploy 2.6 MB, `hello` 2.7 ms after start. Release builds now meet the requirement for a static musl binary. After E2-S5 (enrolment and renewal): idle 2.8 MB, binary 2.7 MB.

## 2.5 Control plane (halite-deploy)

- **Stack:** axum 0.8, tokio, tower-http (compression, timeouts, security headers), Maud 0.27 for HTML, sqlx 0.9 with SQLite (runtime-checked queries in E3-S1; whether to switch to compile-time-checked queries with offline mode in CI is decided when real queries arrive in E3-S2/E3-S3), tower-sessions with a SQLite store, argon2 (Argon2id), totp-rs, rcgen for the internal CA, oci-client for the registry, tracing for logs.
- **Built so far** (E3-S1, halite-cicd PR #9, merged):
  - **Command line:** `halite-deploy --version`, `halite-deploy check [--config PATH]`, `halite-deploy serve [--config PATH]` (config default `/etc/halite-deploy/config.toml`). Exit 1 on configuration or database errors, 2 on bad arguments; log level from `HALITE_LOG`; graceful stop on SIGTERM or Ctrl-C.
  - **Config:**
    ```toml
    data_dir = "/var/lib/halite-deploy"      # optional; absolute; this is the default
    [web]
    listen = "127.0.0.1:8080"              # socket address
    public_url = "https://halite.example.net"   # https, or http://localhost / http://127.0.0.1 for testing; no trailing slash
    ```
    The host listener's `[hosts]` section (named `[agents]` before 0.8.0) comes in E3-S2.
  - **Database:** `<data_dir>/halite.db` (the directory is created 0700), files set to 0600 on open (E5-S1), WAL journal, `synchronous=NORMAL`, foreign keys on, 5 s busy timeout, at most 4 pooled connections. Migrations are embedded in the binary and applied at start; the first creates a `STRICT` table `settings(key, value)` and records `created_at`.
  - **Routes:** `GET /` (home page), `GET /healthz` (the shared halite-core health report with a `database` check; 200 when ok or degraded, 503 when down), `GET /static/halite-<16 hex digits>.css` (the stylesheet; the name is an FNV-1a hash of its contents, cached for a year as immutable), and a 404 page for everything else. Pages and `/healthz` are sent with `Cache-Control: no-store`.
  - **On every response:** the Content Security Policy and other headers in security model T8; HSTS (`max-age=31536000`) only when `public_url` is https. Request bodies are limited to 64 KB (413), requests time out after 30 s (408), panics become a 500, and every request is traced.
  - **Stylesheet** with design tokens and dark mode (follows the system preference, or `data-theme` on `<html>`); it moves into halite-ui in E4-S1.
  - **Measured** (release build): binary 3.8 MB; after 200 requests 6.4 MB RSS, 4.0 MB private memory, 2 threads (budget ≤ 30 MB idle).
- **Two listeners:**
  - Web UI on 127.0.0.1 only, published through the Cloudflare Tunnel. Cloudflare Access in front is optional: it must leave `/hooks/` open for registry webhooks, and the production deployment runs without it, relying on the dashboard's own sign-in ([deployments/production.md](deployments/production.md)).
  - Host listener on a public port, TLS 1.3 with client certificates required, firewall-limited to the servers' addresses (see decision D3).
- **Host listener, CA and registry** (built in E3-S2, halite-cicd PR #10, merged):
  - **Config:**
    ```toml
    [hosts]
    listen = "0.0.0.0:7443"                 # socket address the listener binds
    address = "halite.example.net:7443"     # host:port servers connect to; the host is the listener certificate's name (DNS name or IPv4)
    ```
  - **Internal CA** in `<data_dir>/ca` (0700; `ca.key`, `ca.pem`, `server.key`, `server.pem` all 0600, written atomically). The CA (ECDSA P-256, 10 years, may sign only end certificates) is created on first use. The listener's certificate names the `[hosts] address` host, is for server authentication, lasts 1 year, and is re-issued within 30 days of expiry or when the name changes. Server certificates use only the public key from the server's request (whose signature is verified; ECDSA P-256 or Ed25519 only), are named `halite-host <name>` (`halite-agent <name>` before 0.8.0), are for client authentication only, last 90 days and have a random 128-bit serial.
  - **Registry** (migration 0002): `hosts` (named `agents` until migration 0012, D106; name, when created and enrolled, current certificate's fingerprint, serial and expiry, when revoked, last seen time, address, `halite-host` version and projects) and `enrolment_tokens` (SHA-256 hash of the token only, the server it's for, expiry, when and from where it was used). Tokens last 15 minutes, work once, and a new token replaces any unused one. Enrolment happens in one transaction, and every token failure gives the same answer: "invalid or expired enrolment token".
  - **Identity:** a server is recognised by the SHA-256 fingerprint of its *current* certificate, as long as it isn't revoked. Enrolling again or renewing retires older certificates immediately, so there's no revocation list to publish.
  - **CA rotation** (built in E5-S5, halite-cicd PR #27, merged): `halite-cicd ca show` prints the CA's fingerprint and expiry; `halite-cicd ca rotate` (only while the control plane is stopped) creates a new CA, moves the old one to `<data_dir>/ca.old-<time>/`, keeps the database, and prints a fresh enrolment command for every unrevoked server. Audited `ca.rotate` and `host.token` ("ca rotation"). Procedure: [runbook.md](runbook.md).
  - **Command line:** `halite-deploy servers add <name>` (registers the server and prints its enrolment command), `servers token <name>` (a fresh token; refused for a revoked server), `servers list` (each server: waiting for enrolment, enrolled with last seen time, or revoked; version; projects), `servers revoke <name>`. The dashboard pages for this come in E4-S3.
  - **Listener:** TLS 1.3. A client certificate is optional at the TLS level so new servers can enrol, but a connection without one may only send `enrol` (answered with `enrolled`, then closed); a certificate from another CA fails the handshake. At most 256 connections; 10 s for the handshake and 10 s for the first message. With a certificate, its fingerprint must be current and unrevoked, and `hello` must carry a compatible protocol version to get `welcome`.
  - **Hub:** pings every 20 s and drops a server after 60 s of silence; writes the last seen time at most once a minute; re-checks the registry every 10 s and ends a session whose server was revoked or re-enrolled (`refused`, then closed); a newer connection from the same server replaces the older one ("replaced by a newer connection from the same host"). `renew` inside a session answers `renewed`, and the session continues under the new fingerprint. Job messages are only logged until jobs arrive in E3-S3.
  - **Measured:** with both listeners running, 7.9 MB RSS and 5.6 MB private memory.
- **Accounts and sign-in** (built in E3-S4, halite-cicd PR #13, merged):
  - **halite-auth** (security primitives, no storage or web code): passwords hashed with Argon2id (19 MiB, 2 passes, 1 lane, 128-bit salt, PHC string); password rules: 12–128 characters, no leading or trailing spaces; an unknown login still costs one hash (`verify_nothing`) so timing doesn't reveal which logins exist. TOTP per RFC 6238 (HMAC-SHA1, 6 digits, 30 s, one step either side, never a step at or before the last one used, all candidates compared in constant time) and the `otpauth://` link. Tokens: a prefix plus 256 random bits in hex, stored only as SHA-256, compared in constant time. Lockout: 5 free failures per key, then 1 minute doubling up to 1 hour, cleared by a success, at most 10,000 keys tracked. The crate now lives in halite-common (moved unchanged when Halite ID started; halite-common PR #2, pending merge).
  - **Users** (migration 0004: `users`, `user_setups`, `sessions`): `halite-deploy user add <login> --role admin|deployer|viewer` prints a one-time setup link `<public_url>/setup/hs1_…` valid for 1 hour; `user reset <login>` clears the password and TOTP, ends the user's sessions, re-enables the account and prints a new link; `user disable <login>` ends the sessions; `user list` shows each user as active, setup pending or disabled. Logins follow the login rule (design §2.3) and are matched case-insensitively at sign-in. Roles are stored; pages that depend on them come with the dashboard (E4).
  - **Setup page:** choose a password (typed twice), get the TOTP secret (shown in groups of 4, plus the `otpauth://` link), confirm with a code; the link works once. Since E4-S7 the page also shows the key as a QR code (inline SVG, allowed by the CSP).
  - **Sign-in in two steps:** `POST /login` with login and password creates a short "password" session (5 minutes) that can only submit a code; `POST /login/code` with a valid code replaces it with a "full" session under a new token. Every failure answers "Wrong login, password or code." (401). Codes are single-use: the last used step is updated atomically.
  - **Sessions:** expire after 12 hours idle or 7 days at most, and are pruned every 10 minutes; disabling or resetting a user ends theirs. The cookie holds a random token; only its SHA-256 is stored, with a 256-bit CSRF token per session, the client address and the browser's user agent (recorded for the future "your sessions" list in E4-S7, deliberately not checked).
  - **Guards:** every POST, PUT, PATCH or DELETE must carry an `Origin` equal to the dashboard's origin (scheme, host and port of `public_url`), otherwise 403. Exception (since PR #23): a missing or `null` Origin, which browsers send on some same-origin form posts, is accepted only if the browser marks the request `Sec-Fetch-Site: same-origin`, a header web pages can't set; a foreign Origin is refused regardless. Signed-in forms carry `_csrf` (sign-out checks it). Too many failures per login-and-address pair or per client address (since E5-S1; the login alone when no address is known) answer 429 "Too many attempts; try again in N minute(s)." without checking the password.
  - **Config:** `[web] client_ip_header` (optional, e.g. `"CF-Connecting-IP"` behind Cloudflare); when unset the connection's address is used for lockouts and sessions.
  - **Password hashing** runs on tokio's blocking thread pool, at most 2 at a time (a semaphore in the web state, acquired by the sign-in and setup handlers around the steps that hash; the code step doesn't hash). So hashing never takes more than 2 × 19 MiB; further sign-ins wait.
- **Signing in through Halite ID** (Halite ID's story E5-S4; halite-cicd PR #34, merged and released in halite-cicd **v0.2.0**; 191 tests, including 4 end to end against a fake Halite ID, and checked in headless Chromium against a real one):
  - **Config:** an optional `[halite_id]` section: `issuer`, `client_id` (default `halite-deploy`), `client_secret_file` (absolute path, owned by the service user, 0600; `check` makes sure it's readable), `local_admin`. The redirect URI is `<web.public_url>/auth/callback`. At Halite ID: `halite-id client add halite-cicd … --first-party`, then `halite-id app role set halite-cicd admin|deployer|viewer --group …`. All of it is in `packaging/cicd.config.example.toml`, commented out.
  - **Flow** (built on halite-oidc, halite-common `v0.3.0`): `/auth/start` stores the pending sign-in (state, nonce, PKCE verifier, return path) for 10 minutes in an `HttpOnly`, `SameSite=Lax` cookie `halite_sso` limited to `Path=/auth`; `/auth/callback` requires the state to match that cookie (single use), **a second factor** (`amr` contains `mfa`) and a CI/CD role in `roles`: the highest of admin, deployer and viewer wins; other roles give no access. It answers with a page that moves on by itself (a meta refresh), because the session cookie is `SameSite=Strict`; the return path refuses control characters and backslashes (an open redirect via a tab or `\`, found in Halite ID's review, [../id/security-review-2026-11-29.md](../id/security-review-2026-11-29.md)). Audited `signin.halite-id`.
  - **Accounts** (migration 0009, `users.oidc_subject`): found by Halite ID subject. On the first sign-in, an existing account with the same **login** is linked and bound to that subject (another identity is then refused); otherwise an account is created. The role follows Halite ID at every sign-in, **except for the local admin**, whose role Halite ID never changes. Linking by login is decision D26 ([05-decisions.md](05-decisions.md)).
  - **Local sign-in** (decision D17): with Halite ID configured, the sign-in page leads with "Sign in with Halite ID"; password sign-in is under "Local admin sign-in" and works only for `local_admin` (others get 403, pointing to Halite ID). Accounts without their own password show "Signs in with Halite ID" on the account page, linking to `<issuer>/account`.
  - **Not done yet:** signing out of Halite Deploy doesn't also sign out of Halite ID (halite-oidc's `logout_url()` is available); linking and unlinking accounts from the dashboard.
- **Owner role** (decision D34; halite-cicd PR #36, merged 2026-11-29, migration 0010; released in v0.2.1, in production since v0.3.0 on 2026-12-01): `users.is_owner`, at most one owner (a unique partial index). When the migration runs, the oldest active admin becomes the owner (in production: `ensui`); when there's no owner, the first admin created becomes it. **Only the owner** makes someone an admin (by changing their role or adding them as admin) and changes, resets or disables admins; other admins keep managing deployers and viewers. The owner can't be demoted or disabled, on the pages or from the command line, until another admin is made owner. "Make owner" on the users page (`POST /users/{login}/owner`, owner only, with a confirmation, audited `user.owner`) hands ownership to an enabled admin; the previous owner stays an admin. Command line: `user role <login> <role>` (keeps the last-admin rule) and `user owner <login>` (also recovers ownership if the owner's account is lost); `user list` marks the owner. The users page shows "admin · owner"; admin rows are read-only for other admins ("Only the owner changes admins"), and the admin role is offered only to the owner. Sign-ins through Halite ID never change the owner's role (as for `local_admin`).
- **Audit log** (built in E3-S5, halite-cicd PR #14, merged):
  - **Table** `audit_log` (migration 0005): id (`AUTOINCREMENT`), time (Unix seconds), actor (≤ 100 characters), action (a dotted code), target (≤ 200), outcome `ok`, `denied` or `failed`, client address (≤ 64), detail (≤ 500). Triggers abort every UPDATE and DELETE ("the audit log is append-only"). Writing an entry never blocks the action being audited; a failed write is logged as an error. A `denied` event repeating with the same action, actor, target and address is recorded at most once a minute, the next record noting "+N more like this in the minute before" (in memory, at most 10,000 keys; E5-S1). No retention or pruning for now; export and a hash chain are planned later.
  - **Actors:** a user's login; for `signin.password`, the entered login only if it matches an existing account, otherwise `unknown-login` with nothing of the typed text kept, not even a hash (a password typed into the login field must never reach the permanent log; a test checks this; PR #14); `signin.code` always has the real account from the session; `cli:<SUDO_USER or USER>` for control-plane commands; `host:<name>` (entries recorded before 0.8.0 keep `agent:<name>` as stored and are shown and searched as `host:<name>`, D106); `anonymous` (e.g. an enrolment with a bad token).
  - **Events:**
    | Action | Recorded |
    |---|---|
    | `signin.password` | ok; denied; denied "locked out"; failed (error) |
    | `signin.code` | ok; denied; denied "locked out" |
    | `signout` | ok; denied "CSRF token mismatch" |
    | `account.setup` | ok |
    | `user.add` (detail = role), `user.reset`, `user.disable` | from the command line, or from the dashboard by an admin (E4-S7) |
    | `user.role` | an admin changed a user's role (detail "role X"; E4-S7) |
    | `account.password`, `account.totp` | a user changed their password or authenticator: ok or denied (E4-S7) |
    | `account.signout_session`, `account.signout_others` | a user ended one or all of their other sessions (E4-S7) |
    | `host.add`, `host.token`, `host.revoke` | from the command line, or from the dashboard by the admin (E4-S3) |
    | `host.enrol` | ok as `host:<name>` (detail = `halite-host` version); denied as `anonymous` with the reason |
    | `host.renew` | ok |
    | `ca.rotate` | the hosts' CA was replaced (detail: old → new fingerprint prefixes; E5-S5) |
    | `host.connect` | denied, detail "certificate <fingerprint> not accepted" |
    | `project.add`, `project.remove` | from the dashboard, by the admin (E4-S3) |
    | `project.webhook_secret` | a new webhook secret was created (E4-S4) |
    | `registry.login`, `registry.logout` | from the command line (E4-S4) |
    | `webhook.registry` | every webhook call: ok, or denied (bad or missing signature), actor `webhook` (E4-S4) |
    | `backup.create`, `backup.restore` | from the command line or the daily timer (E5-S2) |
    | `job.abandon` | an admin gave up on a `lost` job (E4-S5) |
    | `job.start` | by the requesting user: ok ("deploy vX [major confirmed] of <project> on host #<id>"), or denied with the reason |
    | `job.finish` | by `host:<name>`: ok = succeeded, denied = rejected or busy, failed = failed or broken; detail = outcome |
    Settings changes (requirement F14) will be recorded once the control plane has settings that can change.
  - **Command line:** `halite-deploy audit [--limit N] [--config PATH]` (default 50, at most 10,000) prints `#<id> <ago>: <actor> <action> <target> <outcome> from <address> (<detail>)`, oldest first within the window. The dashboard has the same log at `/audit` (E4-S6, design §2.6).
- **Projects** (built in E4-S3; migration 0006): `projects` (name, unique; server; the project's name in that server's config; image repositories as JSON; created time; the server and server-project pair is unique). A project maps a dashboard name to one project on one server, so the same application can be several projects on several servers (e.g. staging and production). At most 10 image repositories, lower-case `registry/path`. Only a project that an unrevoked server reports in its `hello` can be added.
- **Deployment chains** (E7-S1, D64; merged on 2026-12-03, in v0.5.0, in production since 2026-12-03, halite-deploy PR #44):
  - **Tables** (PostgreSQL migration 0004): `chains` (name, unique; created time) and `chain_stages` (chain, position from 0, project). A project is in at most one chain (unique), and a project in a chain can't be removed until the chain is (`ON DELETE RESTRICT`). Removing a chain removes its stages and keeps the projects.
  - **Rules:** 2 to 5 existing projects per chain, first stage first (for example QA, then production).
  - **Command line:** `halite-deploy chain add <name> <project> <project>...` (first stage first), `chain list`, `chain remove <name>`; each takes `--config PATH`. Audited as `chain.add` (the detail is the order, such as "qa → prod") and `chain.remove`.
  - **Pages:** a "Deployment chains" card on `/projects` lists each chain and its stages; admins can add and remove chains there (CSRF token and the admin role, otherwise 403, like every admin action). The project page says where a project sits, for example "Stage 1 of 2 in chain *app*, before *app-prod*."
  - **Not in E7-S1:** gates, approvals and promotion (E7-S4), so a chain doesn't change how deploys work yet.
  - **Candidate versions** (E7-S2; merged on 2026-12-03, in v0.5.0, in production since 2026-12-03, halite-deploy PR #45). Script side: [06-script-driver-contract.md](06-script-driver-contract.md), "Candidate versions".
    - **Protocol:** `hello` gains an optional `candidates` list, the projects with `release_candidates = true`. It's left out when empty, so the protocol stays at version 1. A server that declares candidates is refused by an older control plane (unknown field).
    - **Stored** in `hosts.candidates` (PostgreSQL migration 0005, a JSON array), keeping only names the server also lists in `projects`.
    - **Rule:** candidates are listed, deployable and accepted by `/api/v1` only for a project that is a chain stage other than the last **and** whose server declared it. Elsewhere the refusal reads "Candidate versions deploy only to a chain's QA stages, never its last stage, and only when that server's host sets release_candidates for the project."
    - **Shown as** "Candidate · v1.5.0-rc.2" (DS24). In `/api/v1`, each of a project's versions gains `candidate` (true or false).
  - **Auto-deploy to the first stage** (E7-S3; merged on 2026-12-03, in v0.5.0, in production since 2026-12-03, halite-deploy PR #46, with the fix 355426e):
    - **When:** the signed registry webhook reports a version that wasn't in the project's cached list before, and the project is the first stage of a chain. The deploy runs as the actor and login `auto-deploy`.
    - **Rules:** only the newest new version, and only if it's newer than the live one. Candidates count only where E7-S2 allows them. Nothing happens on a project's very first read (there's no list to compare with), on later stages, or when the registry read fails.
    - **Major versions:** when the live version is a release, a new version of another major is skipped with "vX is another major version than the live vY: deploy it from the dashboard once its review is done". When nothing is live yet, or the live version is a label such as `main@abc1234`, there's no major to compare with, so the new version is deployed. That matches deploys from the dashboard, which ask for the major-version confirmation only when a release is live (intended, confirmed by the developer on 2026-12-02). D64's "never a major version" is about promotion to production, which E7-S4 enforces.
    - **Offline or busy server:** the deploy isn't queued; the skip is audited with the reason.
    - **Audit:** `chain.auto_deploy` (target the project, actor `auto-deploy`): ok with "vX, new in the registry: job N", or denied with the reason. The job also records its usual `job.start` event with actor `auto-deploy`.
    - **Reserved login:** `auto-deploy` (`accounts::RESERVED_LOGINS`). `user add` refuses it ("auto-deploy is reserved for the control plane's own actions; choose another login"), and a Halite ID sign-in can't create it (it's treated as unusable, like a missing login). The check covers new logins only: an account named `auto-deploy` made before this release isn't blocked, and its actions would look automatic in the audit log, so check for one before upgrading. Production has none (checked read-only by the developer on 2026-12-03).
    - **Pages:** a first stage's project page reads "This project is the first stage of chain X: a new version the webhook reports is deployed here automatically, unless it's another major version." Other projects keep "It only refreshes the list; it never deploys." The chains card says new versions deploy automatically to the first stage, except new majors.
  - **Health on demand** (E7-S4a, for the promotion gates of D68; merged on 2026-12-03, in v0.5.0, in production since 2026-12-03, halite-deploy PR #48):
    - **How:** the control plane sends the protocol's existing `status` message and waits for `status_report` or `status_error` (until now the hub only logged them; the protocol is unchanged). The limit is 75 s, since the script gets 1 minute for `status --json`. Requests for the same project at the same time share one; a request older than the limit is presumed lost and sent again.
    - **Failures shown:** "the server's host isn't connected"; "the status couldn't be read: <last line>"; "the server's host didn't answer within 75 s"; "the server's host disconnected before answering".
    - **Stored** (PostgreSQL migration 0006): `project_status`, one row per project with the last check (`checked_at`, `healthy`, `live`, `previous`, `services` as JSON, `error`), deleted with the project.
    - **Page:** a "Health" card on the project page: a healthy or unhealthy badge, the live and previous versions, the services, and "Checked N ago"; before any check, "Not checked yet. A check runs the script's status command on the server." Deployers and admins get "Check now" (`POST /projects/<name>/status`, CSRF token; the page waits for the answer). A viewer gets 403 and sees the card without the button. A check within 10 s of the last one reuses its answer.
    - **Not audited** (a read-only script command), and not in `/api/v1` yet.
  - **Gates and promotion** (E7-S4b, D68, D75; merged on 2026-12-06 as halite-deploy PR #52 (98ac8db and 3edd7b8), released in Halite Deploy v0.6.0, in production since 2026-12-06). As reported by the developer and checked against that commit:
    - **Stored** (PostgreSQL migration 0007): `chains.approver_role` (`admin` or `deployer`, default `admin`) and `chains.min_hours` (0 to 720, default 0); a new table `approvals` (`project_id`, the stage the version may go to; `version`; `approved_by`; `approved_at`), keyed by stage and version.
    - **Gates** (D68), all required to promote a version to the next stage:
      1. it's live on the stage before, and the last finished job there succeeded and left it live; that job's finish time starts the clock;
      2. a fresh `status --json` from the stage before reports it healthy with that version live, checked when promoting (a check within 10 s is reused);
      3. the chain's minimum hours have passed since gate 1's job ("ready in 3 h 20 min" until then);
      4. it's approved for the next stage, and the approval was given after gate 1's job finished (fix 3edd7b8, part of PR #52). After a rollback on the stage before and a new deploy of the same version, it needs approving again. Approving again replaces an older approval; an approval given since that job stays. A version whose last job on the stage before failed can't be approved: "The job that put vX live on <prev> didn't succeed: approve it once a deploy there does."

      Also refused: a version already live on the next stage, and a candidate version going to a stage that doesn't take candidates. Promoting to another major version needs the usual review checkbox.
    - **Later stages take versions only by promotion** (D75): on the dashboard and in `/api/v1`. Admins may deploy there directly by ticking a required box, "Skip the chain's gates (not promoted from <prev>; recorded in the audit log)"; deployers see no Deploy buttons there, and the page says "Versions arrive here by promotion from <prev>, on its page." Rolling back is never gated. Removing the chain lifts the rule.
    - **Pages:** a stage that has a next one gets a "Promotion to <next>" card. It shows each gate as done or not yet, and "Approved by X, N ago". It has two buttons:
      - "Approve vX for <next>", for the chain's approver role (deployers and up when it's `deployer`);
      - "Promote vX to <next>", for deployers and admins, once gates 1, 3 and 4 pass and the next stage's server is online and idle (gate 2 is checked on the click).

      The chains card on `/projects` gains a Gates column, such as "approval by an admin, no minimum time" or "approval by a deployer or admin, 24 h on each stage first", and an admin form (Approved by, Hours on each stage first, Save gates).
    - **Routes:** `POST /projects/{next}/approve` and `POST /projects/{next}/promote` (form: CSRF token, `version`, `major`); `POST /chains/{name}/gates` (`approver`, `min_hours`; admins only).
    - **`/api/v1`:** a deploy to a later stage answers 409 `promotion_required` to deployers. Admins get 409 `bypass_confirmation_required` unless the body has `"bypass_gates": true`. Approving and promoting through the API are E7-S4c (below).
    - **Command line:** `halite-deploy chain gates <name> --approver admin|deployer --min-hours N`; `chain list` prints the gates.
    - **Audit:** `chain.approve` (ok, or denied with the reason; detail "vX from <prev>"); `chain.promote` (ok with "vX from <prev>: job N", or denied with the reason); `chain.bypass` (ok with "vX, not promoted from <prev> (chain C)"); `chain.gates` (such as "approver deployer, minimum 24 h").
    - **A bypass needs a recent second factor** (D77; merged on 2026-12-06 as halite-deploy PR #53 (4ec7218), released in Halite Deploy v0.6.0, in production since 2026-12-06; PostgreSQL migration 0008). As reported by the developer and checked against that commit:
      - `sessions.confirmed_at` (0 = never) records the session's last second-factor check: set at a sign-in with the authenticator code, and from Halite ID's `auth_time` at a Halite ID sign-in, so an old Halite ID session doesn't count as fresh.
      - A bypass needs a check from the last 5 minutes (`accounts::CONFIRM_FOR`, 300 s). Local accounts type a fresh authenticator code in the bypass form; without one the answer is 403 "Skipping the gates needs your second factor again: enter a fresh authenticator code, or confirm with Halite ID from the project's page."
      - Halite ID accounts follow "confirm it's you with Halite ID" on the later stage's page: `GET /auth/again?next=…` goes to Halite ID with `prompt=login&max_age=0`. The callback accepts it only for the same person (by subject), with a second factor in `amr`, and an `auth_time` no earlier than the round trip's start. `oidc_pending.again_session` remembers which session to update, because the callback arrives without the `SameSite=Strict` cookie. Audited as `signin.confirm`, ok or denied. A boosted (htmx) request to `/auth/again` or `/auth/start` gets 200 with `HX-Redirect` to the same address, so the browser loads it as a full page before going to Halite ID; it creates no pending row or state cookie (halite-deploy PR #109, in 0.11.0).
      - `/api/v1`: `bypass_gates` needs a token whose `auth_time` is within 5 minutes, otherwise 401 `reauthentication_required`.
      - **Deploy order:** Halite ID with halite-id PR #24 (`prompt=login` and `max_age`, [../id/02-design.md](../id/02-design.md)) must be in production before Halite Deploy with PR #53 (*done:* Halite ID v0.6.0 has been in production since 2026-12-06, 22:51 UTC); until then, a confirmation through Halite ID is refused.
  - **Approving and promoting from the phone** (E7-S4c; merged on 2026-12-06 as halite-deploy PR #54 (349a46f), released in Halite Deploy v0.6.0, in production since 2026-12-06). As reported by the developer and checked against that commit:
    - `GET /api/v1/projects/{name}` gains `promotion` on a stage that has a next one: `to`, `chain`, `approver_role`, `min_hours`, `version`, `already_there`, `succeeded_at`, `ready_at`, `healthy`, `health_checked_at`, `approved_by`, `approved_at` and `blockers`. A later stage gets `promoted_from`.
    - `POST /api/v1/projects/{next}/approve` with `{version}` needs the chain's approver role (otherwise 403 `insufficient_role`) and answers 200 with `{project, version, approved_by, approved_at, new}`.
    - `POST /api/v1/projects/{next}/promote` with `{version, confirm_major}` answers 202 with the job; its health check runs fresh.
    - Both are signed actions (device key, nonce, idempotency key; D40). New 409 codes: `not_a_later_stage`, `not_approved` and `gate_not_passed`; `major_confirmation_required` applies as for deploys. Audited as `chain.approve` and `chain.promote`, with the device key in the detail.
  - **Auto-promote** (E7-S4d, D64, D78; merged on 2026-12-06 as halite-deploy PR #55 (dbb707d and 38bee8e), released in Halite Deploy v0.6.0, in production since 2026-12-06; PostgreSQL migration 0009). As reported by the developer and checked against that commit:
    - **Stored:** `chains.auto_promote` (off by default).
    - **How:** a background task runs every minute (`auto_promote::run`) as the actor and login `auto-promote`, now reserved like `auto-deploy`. For each step of each auto-promoting chain, it promotes when:
      - the stage before has a release live after a successful job, and nothing blocks it (the minimum time is over, it isn't already on the next stage, the candidate rule allows it);
      - a release is live on the next stage, and the version isn't another major version than that one. With nothing live there, or a label such as `main@abc1234`, a person promotes the first one, as for another major version: refused with "no release is live on <next> to compare vX with: a person promotes the first one" (fix 38bee8e, part of PR #55);
      - there was no earlier automatic attempt for this version since it arrived on the stage before;
      - the next stage's server is online and idle, and a fresh health check passes.

      No approval is needed (D78).
    - **Audit:** `chain.promote` by `auto-promote`, ok with "vX from <prev>: job N (automatic)". Refusals (another major version, a failed health check and so on) are recorded once per stage, version and reason. That memory lives in the process, so a refusal may be recorded again after a restart. The audit log (halite-common's `halite-audit`) also folds a denial that repeats with the same action, actor, target and address into the earlier record, so two refusals of different versions may share one line. A failed automatic promotion isn't retried until the version arrives on the stage before again.
    - **Turning it on:** admins, on the chains card ("Turn on auto-promote", with a confirmation). It needs a recent second factor (D64), as for a bypass (D77): a session confirmed within 5 minutes, a fresh authenticator code for local accounts, or "confirm it's you with Halite ID" for Halite ID accounts. Otherwise 403, audited as `chain.auto_promote` denied "on: no recent second factor". Turning it off needs no second factor. Audited as `chain.auto_promote` "on" or "off". Route: `POST /chains/{name}/auto-promote` (`on=1|0`, `code`).
    - **Command line:** `halite-deploy chain auto-promote <name> on|off`. It needs access to the server, so it asks for no second factor.
    - **Marked:** an "auto-promote" badge on the chains card; the gates text adds "; promotes automatically (no approval, never a major version)". The promotion card shows the badge and "Chain X promotes automatically once the other gates pass, within a minute; another major version still needs a person.", and its approval line reads "No approval needed: this chain promotes automatically." `/api/v1`'s `promotion` object gains `auto_promote`.
  - **Refreshing an earlier stage from production** (E7-S5b, D64, D79, D80; merged on 2026-12-06 as halite-deploy PR #57 (2a0bb89), released in Halite Deploy v0.6.0, in production since 2026-12-06; PostgreSQL migration 0010). The script side is in [06-script-driver-contract.md](06-script-driver-contract.md), "Data refresh". As reported by the developer and checked against that commit:
    - **Stored:** `chains.copy_data` and `chains.unscrubbed_data` (both off by default); `hosts.refresh_data` (the projects the server's `hello` declares); jobs can now be `export` and `import`, and an export's result is kept in `jobs.export_reference` and `jobs.export_scrubbed`; a new table `refreshes` (chain, target, source, `requested_by`, `state` running, succeeded or failed, `step` version, export, import or done, `version`, the three job IDs, `message`, `created_at`, `finished_at`).
    - **Chain settings** (admins, on the chains card; `POST /chains/{name}/data` with `copy=1|0`, `unscrubbed=1|0`, `code`):
      - "Allow copying production's data to earlier stages";
      - then, separately, "Allow unscrubbed copies (earlier stages are then protected like production)".

      Turning either on needs a recent second factor (D64), otherwise 403. Turning copying off also turns unscrubbed copies off. Audited as `chain.copy_data` "copy on|off, unscrubbed on|off", or denied with ": no recent second factor". Badges: "copies data" (neutral) and "unscrubbed data copies" (shown as bad).
    - **Page:** an earlier stage's page gets a "Refresh from <last stage>" card, only when the chain allows copying. It explains the steps and the scrubbing, shows the last refresh with its jobs, and has "Refresh <stage> from <last>" with a confirmation. Admins only, with a recent second factor (D80): a code field for local accounts, or "Confirm it's you with Halite ID". Route: `POST /projects/{name}/data-refresh`.
    - **Steps:**
      1. if production's live release differs, deploy it to the stage, with the major-version confirmation when the majors differ;
      2. export on production (with `--unscrubbed` only when the chain allows it);
      3. import on the stage, with the export's reference.

      Each job starts as the admin's login. The control plane waits for each one (checking every 0.5 s, for at most 3 hours), and a failed step ends the refresh with that job's message. An export that reports an unscrubbed copy the chain doesn't allow is never imported. A restart marks running refreshes failed ("the control plane restarted during the refresh; check both projects and start it again").
    - **Refused when** the chain doesn't allow copying, either project isn't declared with `refresh_data`, a server is offline, a job is running, or a refresh is already running.
    - **Audit:** `chain.refresh`: ok with "refresh N from <last>" (plus " (unscrubbed copies allowed)" when they are), then ok "refresh N finished" or failed "refresh N failed: …"; or denied with the reason.
    - **History:** the job history and the job page show "data export" and "data import".
- **Host hub:** one task per connected server; commands go through a per-server channel; job output fans out to dashboard viewers through a broadcast channel (backs the live log view).
- **Jobs** (built in E3-S3, halite-cicd PR #12, merged):
  - **States:** `sent` (the command was handed to the server's connection) → `running` (the first output line arrived) → `succeeded | failed | rejected | busy | broken` (the server's outcome). If the connection drops while a job is `sent` or `running`, it becomes `lost`; when the server reconnects and reports, `lost` is resolved to the outcome (or back to `running` if more output arrives first). There is no queued state: starting a job for a server that isn't connected is refused (requirement F12). If the connection drops between recording the job and handing over the command, the job is recorded as `rejected` with "the host disconnected before the job could be sent".
  - **Rules:** a job can start only if the server is connected and listed the project in its `hello`. At most one unfinished job (`sent`, `running` or `lost`) per server and project, enforced by a unique partial index; a `lost` job keeps blocking the project because it may still be running. Job IDs come from SQLite `AUTOINCREMENT` and are never reused, since servers answer repeated IDs from their own record.
  - **Storage** (migration 0003): `jobs` (id, server, project, action `deploy` or `rollback`, version, major confirmation, requested by, state, message, live and previous versions, created, started = first output, finished, duration reported by the server) and `job_logs` (job, sequence number, stream `stdout` or `stderr`, line, received time), at most 20,000 lines per job; a repeated sequence number is ignored.
  - **Integrity:** output and results are accepted only for an unfinished job of the same server that sent them, so a result forged for another server's job, or a repeat, changes nothing.
  - **From the dashboard** (E4-S5): deploys, rollbacks, live output and abandoning `lost` jobs, design §2.6. Status requests from the dashboard: not yet.
- **Versions and registries** (built in E4-S4, halite-cicd PR #19, merged):
  - **Deployable versions** are the `vX.Y.Z` tags present in *every* image repository of the project, newest first.
  - **Registry client:** the OCI distribution API (`/v2/<name>/tags/list`), with the Bearer token challenge (anonymous, or Basic with stored credentials) and `Link` pagination (at most 20 pages). Each request is limited to 15 s and 2 MiB. HTTPS only; plain `http://` only for loopback addresses. `docker.io` means `registry-1.docker.io` (with `library/` for official images). Uses the system's CA certificates, so the `ca-certificates` package is required; `install-deploy.sh` warns if it's missing.
  - **Cache** (migration 0007, `version_cache`): a list is fresh for 5 minutes; refreshed at most every 10 s. A failed read keeps the last good list and shows the error.
  - **Credentials:** `halite-deploy registry login <host> --username <user>` (the secret is read from standard input, never from the command line), `registry logout <host>`, `registry list`; audited `registry.login` / `registry.logout`. Stored sealed (see Secrets).
  - **Webhook:** `POST /hooks/registry/<name>` with a per-project secret. Accepted signatures: `X-Hub-Signature-256: sha256=<hex>` (GitHub) or `X-Forgejo-Signature` / `X-Gitea-Signature: <hex>`, HMAC-SHA256, compared in constant time. Answers 202 and refreshes in the background; 401 if unsigned or badly signed; 404 for an unknown project. It never deploys, except on a chain's first stage from E7-S3 (see "Deployment chains"). From E7-S3 a signed call reads the registry at once, even within the 10 s minimum between reads, but reads are coalesced per project: at most one runs and one waits. The answers are 202 "refreshing", 202 "refreshing after the current read", and 202 "a refresh is already waiting" (no read). Every call is audited as `webhook.registry` (ok or denied, actor `webhook`). `/hooks/` is exempt from the Origin check (it isn't called from a browser).
- **Secrets** (E4-S4): `<data_dir>/secret.key` (32 random bytes, 0600, created automatically) seals registry credentials (`registry_credentials` table) and project webhook secrets (`projects.webhook_secret`) with ChaCha20-Poly1305, each bound to its context. Without `secret.key` the database can't decrypt them, so **back up the whole data directory**, not just the database (the example config says so).
- **Database:** PostgreSQL through `halite-db` (a database URL; sqlx migrations 0001 to 0013, checked against halite-deploy main 8dff03b). Tables: hosts (created as `agents`, renamed in 0012), projects, jobs, job_logs, version_cache, project_status, refreshes; users, user_setups, sessions, oidc_pending, device_keys, settings; audit_log (insert-only, guarded by triggers), api_nonces, api_idempotency, enrolment_tokens, registry_credentials; chains, chain_stages, approvals; changelogs, changelog_releases, changelog_tokens, changelog_upload_failures. Applied migrations are never edited, since their checksums are checked, so old names such as `agents` remain inside them.
- **Backups** (built in E5-S2, halite-cicd PR #23, merged): `halite-cicd backup [--to DIR] [--keep N]` writes a timestamped folder with the database (`VACUUM INTO`), the CA files, `secret.key` and a checksum manifest, keeping the newest N (default 14); a daily systemd timer runs it. `halite-cicd restore <backup>` needs the control plane stopped, verifies everything before changing anything, and keeps the replaced files in `pre-restore-<time>/`. `serve` holds a lock on `<data_dir>/halite-cicd.lock`, so a restore or a second `serve` can't run against live data. Details and procedure: [backup-restore.md](backup-restore.md).

- **JSON API for the mobile apps** (CICD-A, halite-cicd PR #39; CICD-B, PR #40; both merged, in v0.4.0, tagged 2026-12-02). The module documentation in `src/api.rs` and `src/device_keys.rs` is the reference.
  - **Base:** `/api/v1`, JSON only. It exists only when signing in through Halite ID is configured; otherwise every path answers 404 `not_available`.
  - **Authentication:** `Authorization: Bearer` with a Halite ID access token (RFC 9068: `typ` `at+jwt`, ES256, audience the dashboard's public URL), checked offline against Halite ID's published keys with halite-oidc's `verify_access_token` (halite-common v0.5.0). The sign-in must have used a second factor, as on the web (403 `second_factor_required`). The account is found, linked or created, and its role set from the token's roles, exactly as a web sign-in through Halite ID does. No role gives 403 `no_role`; a disabled account, 403 `account_refused`; a bad token, 401 `invalid_token` with `WWW-Authenticate`.
  - **Reads (any role):** `GET servers` (servers not revoked: name, online, `host_version`, also sent under its old name `agent_version` until it's removed (D106), last seen), `projects`, `projects/{name}` (versions, live and previous, history, `rollback_target`, or `null` with `rollback_unavailable`), `jobs?before=` (50 a page), `jobs/{id}` (with `abandoned_by` and `abandoned_at`), and `jobs/{id}/log?after=` (pieces of at most 64 KiB).
  - **Polling:** every answer has an `ETag`; `If-None-Match` gets 304 with no body. `Cache-Control: private, no-cache`.
  - **Errors:** RFC 9457 problem documents with a `code`; validation problems name the field (`errors: [{field, message}]`).
  - **Rate limits:** 300 requests per account per minute, and 30 refused tokens per address per minute; then 429 `rate_limited` with `Retry-After`.
  - **Job states:** `sent`, `running`, `lost`, `succeeded`, `failed`, `rejected`, `busy`, `broken`.
  - **Signed actions (CICD-B, D40):** `POST projects/{name}/deploy` with `{version, confirm_major}` (deployers and admins; a different major version than the live one needs `confirm_major`, else `major_confirmation_required`); `POST projects/{name}/rollback` (only to the current `rollback_target`, else 409 `rollback_target_changed`; crossing a major version also needs `confirm_major`); `POST jobs/{id}/abandon` (admins). Each carries `Halite-Device-Key`, `Halite-Nonce`, `Halite-Signature` (base64url DER, ECDSA P-256 with SHA-256) and `Idempotency-Key`.
    - **The signed text** is these lines joined by newlines: `halite-signed-request-v1`, `POST`, the path and query, the base64url SHA-256 of the body, the nonce, the key's ID, and the access token's `jti`. So a stolen access token alone can't act, a signature can't be replayed, and it's tied to the request, the key and the sign-in.
    - **Nonces:** `POST nonce`; single use, valid 60 seconds, bound to the account.
    - **Device keys:** `POST device-keys` with `{name, public_key}` (an EC P-256 key as base64url SPKI) needs a sign-in less than 5 minutes old (else 401 `reauthentication_required`); at most 10 per person. `DELETE device-keys/{key_id}`, or "Phones that can deploy" on the web account page. Audited `device_key.add` and `device_key.remove`; jobs are audited as usual, with the actor.
    - **Idempotency:** a key is claimed atomically before acting. The same key with the same request gets the first answer again, kept for 24 hours; the same key with another request gives 422 `idempotency_key_reused`; a request still running gives 409 `in_progress`. A claim left without an answer (a crash mid-request) is released after 300 seconds.
    - **Other codes:** `device_signature_required`, `unknown_device_key`, `nonce_expired`, `bad_signature` (401); `insufficient_role` (403); `idempotency_key_required` (400); `validation` (400); `conflict` (409).
  - **Reading your own device keys** (merged on 2026-12-03, halite-deploy PR #43; in v0.5.0, in production since 2026-12-03): `GET device-keys` and `GET device-keys/{key_id}`, own keys only; someone else's or a removed key gives 404. The web card "Phones that can deploy" gets the anchor `#phones`, which Halite ID links to after a password or authenticator change (D65).

## 2.6 Frontend (axum + Maud + htmx)

- **Components** (built in E4-S1, halite-cicd PR #16, merged) are Rust functions returning `Markup` with typed props, now in halite-common's halite-ui crate (moved and generalised when Halite ID started; halite-cicd PR #28, with no change in behaviour). Built so far: `public_page` (no scripts; sign-in and setup), `app_page` (header navigation marking the current page with `aria-current`, the signed-in user and role, a sign-out form, a skip link, a `#toasts` live region), `badge` (good, warn, bad, neutral), `card`, `table`, `empty` (empty-state message), `ago` (relative time with the exact time on hover). Still to come as needed: dialogs, form fields, toasts' content, skeletons, the log viewer.
- **Navigation without reloads:** `hx-boost="true"` on the body, with the `preload` extension (pages fetched on hover). The server returns full pages and htmx swaps the body, so the page never reloads; the planned separate "`#content` only" responses turned out unnecessary (difference from the plan). The `HxRequest` extractor (reads `HX-Request`, `HX-Boosted`, `HX-Target`) is in place for E4-S2's fragments. htmx requests send the session's CSRF token in an `X-CSRF-Token` header (`hx-headers` on the body); sign-out accepts it from the header or the form.
- **Streamed holes (PPR-style)** (built in E4-S2, halite-cicd PR #17, merged): pages are written once; slow parts ("holes") are declared with `ui::hole(id, skeleton, lazy)` and `ui::skeleton(lines)` (pulsing bars that respect reduced-motion settings).
  - **Full page load:** `stream::page` sends the page at once, up to the marker `<!--hl-holes-->` that `app_page` places just before `</body>`. The holes run concurrently, each limited to 15 s (then it shows an error message), and each is sent as soon as it's ready, in any order, as `<template id="hl-fill-X">…</template><hl-fill for="X"></hl-fill>`; then the rest of the page. Headers: `Cache-Control: no-store` and `X-Accel-Buffering: no`. The page is rendered per request rather than pre-rendered once at startup as first planned; at a measured first byte of 0.44 ms the difference doesn't matter. Whether the Cloudflare Tunnel buffers streamed HTML is still to be checked at first production use.
  - **`hl-fill`** (`assets/hl-fill.js`): a custom element loaded in `<head>` without `defer`, so it's defined before holes stream in. When the parser reaches one, it moves the preceding template's content into the element with that ID, removes `aria-busy`, lets htmx process the new content if htmx is loaded, and removes the template and itself. No inline scripts.
  - **In-page navigation:** htmx waits for whole responses, so boosted requests render each hole as `<div id="X" class="hole" aria-busy="true" hx-get="/fragments/X" hx-trigger="load" hx-swap="innerHTML">skeleton</div>` and the response is immediate. `GET /fragments/{id}` requires a full signed-in session (401 otherwise), answers 404 for an unknown ID, and is sent with `Cache-Control: no-store`.
  - **First use:** the overview's "Servers" table (name; online, offline, not enrolled or revoked; last seen; `halite-host` version).
  - **Measured:** with a 300 ms hole, first byte after 0.44 ms (target < 20 ms), complete after about 302 ms; headless Chromium under the dashboard's exact CSP filled two streamed holes in arrival order and removed the templates, with no CSP or script errors.
- **Live updates:** Server-Sent Events (htmx `sse` extension) push rendered HTML for job logs, job status and server online/offline badges. Built so far (E4-S3): `GET /events` for signed-in users (401 otherwise) sends the event `hosts`, the re-rendered servers table, on every server connect or disconnect and every admin change (the hub's broadcast channel); keep-alive every 15 s; once the session has ended it sends `signed-out` instead of data.
- **Pages** (built in E4-S3, halite-cicd PR #18, merged). Navigation: Overview, Projects, Servers (History and Audit added in E4-S6).
  - **Servers** (`/servers`, every signed-in user): name, status (online, offline, not enrolled, revoked), last seen, `halite-host` version, reported projects; the table updates live over SSE. Admins also get "Add a server" (`POST /servers`), which shows the one-time enrolment command (`halite-host enrol --server <hosts.address> --token hl1_… --ca-sha256 <fingerprint>`, valid 15 minutes, shown once), and per server "New enrolment command" (`POST /servers/{name}/token`) and "Revoke" (`POST /servers/{name}/revoke`, with a confirmation).
  - **Project page** (`/projects/<name>`, linked from the list; E4-S4): details and the deployable versions as a streamed hole, with the live one marked; "Read the registry again" for deployers and admins. Admins also see the webhook URL (`<public_url>/hooks/registry/<name>`) and "Create a new secret" (shown once; the old one stops working at once).
  - **Deploy and rollback** (built in E4-S5, halite-cicd PR #20, merged), on the project page, for deployers and admins:
    - a Deploy button on each listed version that isn't live; for a version whose major differs from the live one, in either direction, a required box "Another major version than the live one: its review is done" (the user's rule: a new major reaches production only after its review), sent as `major=true`;
    - "Roll back" (with a confirmation) under the live version, when it's known;
    - both are hidden while the server is offline or the project has an unfinished job, and the page says why and links to that job.
    - `POST /projects/<name>/deploy` (`_csrf`, `version`, `major=1`) checks the CSRF token, the role, that the version is a valid `vX.Y.Z` in the cached deployable list, and the major confirmation (400 or 403 page otherwise); then starts the job (audited `job.start`) and redirects (303) to `/jobs/<id>`. Busy, offline, not sent or unknown project: a 409 page. `POST /projects/<name>/rollback` does the same without the version checks.
  - **Job page** (`/jobs/<id>`, every signed-in user): state badge (an abandoned job shows "abandoned"), what was asked, project, who, when, message; once finished, also the live version afterwards, the one before, and the duration; the output lines, with stderr styled differently.
    - While the job is unfinished, `div#job` connects to `/jobs/<id>/events?after=<last seq>` (SSE, 401 without a session). Events: `line` (new output lines as escaped HTML, at most 500 per event, appended), `state` (the summary, replaced when the state changes), `done` (the finished view replaces the live one and the stream closes), and `signed-out` once the session has ended (re-checked every 30 s while idle). The hub only signals that something changed; listeners re-read the database, so a slow listener loses nothing.
    - **Abandon** (admins, with a confirmation, `lost` jobs only, 409 otherwise): `POST /jobs/<id>/abandon` sets the job to `broken` with `abandoned_by` and, unless it already has one, the message "abandoned: the host never reported a result" (migration 0008). This frees the project; a late result from the server is ignored, and `halite-host`'s own lock still refuses overlapping runs on the server. Audited `job.abandon`.
  - **History** (`/history`, every signed-in user; built in E4-S6, halite-cicd PR #21, merged): all jobs, newest first, 50 per page, with "Older" keeping the filters; filters for project, state and who; columns job (link), what, project, state, who, when, duration. For a project that was removed, the project column shows the server's project name "on <server>".
  - **Audit** (`/audit`, admins only; others get a 403 page and don't see it in the navigation; E4-S6): newest first, 50 per page; filters for actor (exact; actor names link to their filter), action prefix (e.g. `signin.`; `%` and `_` are taken literally) and outcome; shows id, when, actor, action, target, outcome, address and detail.
  - **Log download** (`/jobs/<id>/log.txt`, every signed-in user, 401 otherwise; E4-S6): the job's stored output as plain text, stderr lines prefixed `[err] `, sent as the attachment `job-<id>.log`; linked from finished job pages. Project pages also show a "Recent jobs" card (the last 10) linking to the project's history.
  - **Your account** (`/account`, every signed-in user; the login in the header links here; built in E4-S7, halite-cicd PR #22, merged):
    - **Change password:** the current password, the new one twice (same rules as at setup) and a current code. Signs out your other sessions. Audited `account.password` (ok or denied).
    - **Pair a new authenticator** (`/account/totp`): a new key shown as a QR code (inline SVG), in groups of 4, and as an `otpauth://` link; needs the password, a code from the current key and a code from the new one. The old key stops working and other sessions are signed out. A wrong code from the new key keeps the same key for another try. Audited `account.totp`.
    - **Sessions:** each full session with when it was signed in, last activity, address, browser, and which one is this one. "Sign out" for one session (`POST /account/sessions/{id}/end`, only your own, and not the current one) and "Sign out everywhere else" (`POST /account/sessions/end-others`). Audited `account.signout_session` / `account.signout_others`.
    - Codes used to re-authenticate are marked as used, so they can't be replayed.
  - **Users** (`/users`, admins only; in the navigation for admins only; E4-S7): add a user (login and role), which shows the one-time setup link `<public_url>/setup/hs1_…` (valid 1 hour); per user, change role, Reset (clears the password and authenticator, signs out, re-enables, new link) and Disable (signs out), each with a confirmation. Audited `user.add`, `user.role` (detail "role X"), `user.reset`, `user.disable`. Guards against locking everyone out: admins can't act on themselves here (409, pointing to Your account), and the last enabled admin can't be demoted or disabled. The `halite-deploy user` commands stay as the break-glass path.
  - **Navigation** entries carry a minimum role: Overview, Projects, Servers and History for everyone; Audit and Users for admins.
  - **App shell** (built in E4-S8, halite-cicd PR #25, merged; deployed on 2026-11-28): a sticky top bar (a menu button on phones, the brand with a salt-crystal mark, and on the right the account (icon, login and role, linking to `/account`) and a sign-out icon button); a side strip of icon-and-label entries (Overview, Projects, Servers, History, then an admin group: Audit log, Users) with an accent bar on the current page. "Collapse" shrinks the strip to icons; the choice is kept in the browser's localStorage and applied by `assets/hl-nav.js`, loaded in `<head>` so it takes effect before the page is drawn. On phones the strip is a drawer, closed by its backdrop, Escape or following a link. Icons are inline SVG, so the CSP doesn't change. Accent colour "blue halite": `#4b3fd1` in light mode, `#a69bff` in dark mode, with an `--on-accent` text colour that keeps buttons readable in both. Card headings are in sentence case; tables use tabular figures.
  - **Projects** (`/projects`, every signed-in user): project; server with its online badge (and "as <server project>" when the names differ); live version (from the last job that reported one); last deploy (state badge, who, when). Admins also get "Add a project" (pick an unclaimed server/project pair, give it a name and its image repositories, one per line) and "Remove" (with a confirmation; the job history is kept).
  - **Rules for every admin action:** a CSRF token (form field or `X-CSRF-Token`) and the admin role, otherwise a 403 page; each action is recorded in the audit log as the signed-in user.
- **Assets:** vendored and embedded in the binary, served from the dashboard's own origin with hashed URLs and immutable caching: htmx 2.0.11, htmx-ext-preload 2.1.2 and htmx-ext-sse 2.2.4 (all 0BSD), each checked against its npm integrity hash; recorded in `crates/halite-deploy/assets/vendor/VENDOR.md`, with a test pinning their SHA-256s. Hand-written CSS with design tokens and dark mode (it also supplies `.htmx-indicator`). No Alpine.js unless a real need appears (it would need its CSP build).
- **htmx hardening:** `htmx-config` meta: `allowEval: false`, `allowScriptTags: false`, `selfRequestsOnly: true`, `historyCacheSize: 0` (no sensitive pages in localStorage), `includeIndicatorStyles: false` (htmx's indicator styles are inline, which the CSP forbids), `defaultSwapStyle: innerHTML`, `scrollIntoViewOnBoost: false`.

## 2.7 Deployment of the system itself

- halite-deploy runs on its own OVH VPS-1 (decision D4) as its own system user, data in `/var/lib/halite-deploy` (0700), as a systemd service with the hardening from the security model. Packaged in E3-S6 (halite-cicd PR #15, merged): installer `install-deploy.sh [--admin LOGIN] [--binary PATH] [--no-start]` (system user `halite-deploy`; `/var/lib/halite-deploy` 0700; `/etc/halite-deploy` 0750 root:halite-deploy with `config.toml` 0640 written from the example only if absent; configuration checked as the service user; optional first admin with its setup link; firewall reminder), and a systemd unit (security model §3.4) that sets `MALLOC_MMAP_THRESHOLD_=1048576`, because otherwise glibc keeps the memory freed after Argon2 password hashes (measured: 28 MB RSS after two sign-ins, versus about 8.5 MB with the setting). Admin commands (`servers`, `user`, `audit`) refuse to run unless the effective user owns the data directory ("run admin commands as that user, e.g. `sudo -u halite-deploy halite-deploy ...`"). Step-by-step: [install-control-plane.md](install-control-plane.md).
- halite-host runs on each application VPS as a systemd service, as the account that owns the projects' checkouts (or a dedicated `halite-host` user), installed and upgraded with `install.sh` from a release package.
- Releases of Halite itself: one workflow builds both binaries as static musl for x86-64 and arm64 (cargo-zigbuild; it installs rustfmt and clippy with the toolchain up front, PR #8, because adding them lazily during the build sometimes collided with the runner's own cargo-fmt) and publishes `halite-deploy-vX.Y.Z-linux-<arch>.tar.gz` (binary, `install-deploy.sh`, unit, example config, LICENSE) and `halite-host-vX.Y.Z-linux-<arch>.tar.gz` with one `SHA256SUMS`, titled "Halite Deploy vX.Y.Z" (E3-S6). Sizes: halite-host 2.8 MB (x86-64) / 2.4 MB (arm64), control plane 5.4 / 4.8 MB (6.1 MB on x86-64 after E4-S4, 6.4 MB after E4-S7, which adds the `qrcode` crate). `halite-host` can't update itself in v0.1.
