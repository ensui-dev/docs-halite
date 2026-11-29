# 3. Security model

Status: draft for review, 2026-11-28.

This system can change what runs in production, so it is designed so that no single compromised piece hands an attacker more than "redeploy a version that already exists".

## 3.1 Assets

| Asset | Why it matters |
|---|---|
| Ability to deploy/roll back | changes production |
| Internal CA private key | can mint agent certificates (impersonate agents) |
| Agent private keys | can impersonate that agent to the control plane |
| User credentials, TOTP secrets, sessions | dashboard access |
| Registry credentials | read (and possibly push) images; stored sealed with `secret.key` |
| `secret.key` (control plane) | decrypts registry credentials and webhook secrets; 0600 in the data directory |
| Backups (control plane) | contain the database, the CA key and `secret.key`: as sensitive as the server itself; 0700/0600 locally, and must be protected (ideally encrypted) wherever they're copied (E5-S2) |
| Audit log | accountability; must not be silently altered |

## 3.2 Actors and trust boundaries

- **Browser user** → (optionally Cloudflare Access) → Tunnel → halite-cicd web listener (127.0.0.1). In production there's no Access in front, so the sign-in page is reachable from the internet and the dashboard's own sign-in (T9) is the only barrier.
- **Agent** → public agent port → halite-cicd agent listener (mutual TLS).
- **Forgejo CI runners** share the control plane's VPS and execute pull-request code: treated as **untrusted neighbours**.
- **Registry and forge webhooks** → halite-cicd (HMAC-signed).
- **Application VPS** trusts its local agent config, not the control plane.

## 3.3 Threats and mitigations

| # | Threat | Mitigation |
|---|---|---|
| T1 | Control plane fully compromised | Agents accept only the fixed command set, for projects and image repositories in their **local** config; versions validated on the agent; no shell, no arbitrary paths or arguments. Worst case: redeploying an existing version of an allowed image. Image signature verification (later) closes the "attacker pushed a malicious tag" gap. |
| T2 | Stolen enrolment token | 256 random bits; one-time, 15-minute lifetime, a new token replaces unused ones; only its SHA-256 hash is stored; bound to the agent entry it was made for; never logged or echoed; every failure gives the same answer; when and from which address it was used is recorded (built in E3-S2; audit log in E3-S5). Stealing a token alone isn't enough to impersonate the control plane to the agent, because the agent also pins the CA fingerprint (T4). |
| T3 | Stolen agent key | Certificates last 90 days. Only the current certificate of an unrevoked agent is accepted (by SHA-256 fingerprint), so revoking an agent or re-enrolling it rejects the old certificate at once, and the hub ends live sessions within 10 s; no revocation list is needed. Renewal issues a certificate for a new key, so keys rotate (automatically at two-thirds of the lifetime, E2-S5). Agent port limited to known agent addresses; the key file is 0600 in the agent's own state directory (0700), readable by the agent user and root only. |
| T4 | Impersonating the control plane to an agent | At enrolment the agent checks the CA's SHA-256 fingerprint, which the admin copies from `halite-cicd agent add` (no trust on first use); afterwards it trusts only that CA, stored root-owned in `/etc/halite-agent` where the agent can't replace it; TLS 1.3 only; server name checked. |
| T5 | Command injection on the agent | Typed messages (`deny_unknown_fields`), strict version grammar, processes spawned with argument arrays and a cleared environment, hooks are fixed paths from local config. Parsers fuzzed in CI. The agent refuses a script that group or others can modify, or one under a directory (at any level) not owned by root or the script's owner or writable by everyone without the sticky bit (E5-S1). |
| T6 | CI runner on the same VPS reads control-plane secrets | halite-cicd runs as its own user; `/var/lib/halite-cicd` 0700; runners as another user with rootless Docker and no access to the host's Docker socket; systemd `ProtectHome`, `PrivateTmp`. CA key file 0600. Resolved by decision D4: halite-cicd runs on its own VPS, so no CI runner shares its machine; the isolation measures still apply if that ever changes. |
| T7 | Session theft / CSRF | Built in E3-S4: session cookie `HttpOnly; SameSite=Strict; Path=/`, plus `Secure` and the `__Host-halite` name over HTTPS; only the token's SHA-256 is stored; a new token at each sign-in step; 12 h idle and 7-day absolute expiry; disabling or resetting a user ends their sessions. Since E4-S7 users see their own sessions and can end any of them, and changing the password or authenticator signs out the others. Every state-changing request must carry the dashboard's `Origin` (else 403; a missing or `null` Origin passes only with the browser-set `Sec-Fetch-Site: same-origin`), and signed-in forms carry a per-session CSRF token. **Difference from the plan, deliberate:** sessions record the browser's user agent but aren't bound to it, because user agents change with every browser update (binding would sign people out for no reason) and anyone holding the cookie can copy the user agent too, so it adds no real protection; the cookie's other properties and short lifetime are the protection. A stolen cookie works until it expires or the session is ended. Since E4-S1, htmx requests also carry the CSRF token in an `X-CSRF-Token` header. |
| T8 | XSS | Maud escapes everything by default; `PreEscaped` banned for user data (lint/review rule; the inline-SVG icon helper accepts only `&'static str`, so it can't be handed runtime text, PR #25); CSP `default-src 'self'; script-src 'self'; style-src 'self'; img-src 'self' data:; object-src 'none'; base-uri 'none'; frame-ancestors 'none'; form-action 'self'` plus `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: same-origin` (sends nothing to other sites; it was `no-referrer` until PR #23, which made browsers send `Origin: null` and broke form posts), `Cross-Origin-Opener-Policy` and `Cross-Origin-Resource-Policy: same-origin`, and a `Permissions-Policy` denying camera, microphone, geolocation and payment (on every response since E3-S1); htmx eval and script-tag processing off; no inline scripts (the streaming helper uses a custom element). Job log lines are escaped text. |
| T9 | Brute-force sign-in | Built in E3-S4: Argon2id (19 MiB, 2 passes); mandatory TOTP as a second step, codes single-use (including codes used to re-authenticate for account changes, E4-S7); changing a password or authenticator needs the current password and a current code; lockout per login-and-client-address pair and per client address after 5 failures (keyed by login and address since E5-S1, so nobody can lock a known login out from elsewhere) (1 minute doubling to 1 hour) answered without checking the password; the same message for every failure; unknown logins cost the same hash time. Cloudflare Access in front would add an identity check before the page loads, but it's optional and, by decision D14, not used in production (it would also block `/hooks/`); behind Cloudflare, `client_ip_header` makes lockouts use the real client address. Failures are recorded in the audit log once it exists (E3-S5). With Halite ID configured (Halite ID's E5-S4), only the local admin can use a password here; everyone else signs in through Halite ID, which must report a second factor (`amr` contains `mfa`). |
| T10 | Forged webhooks | Built in E4-S4: HMAC-SHA256 with a per-project secret (stored sealed), compared in constant time; unsigned or badly signed calls get 401 and are audited. A webhook can only trigger a version-list refresh, never a deploy, and refreshes happen at most every 10 s. **Difference from the plan:** no timestamp or replay window (GitHub and Forgejo don't sign one); replaying a valid call only triggers another refresh, so it's harmless. |
| T11 | Replay or duplicate commands | Commands only travel inside the mutual-TLS session; a connection without a client certificate can only enrol; job IDs are unique and the agent ignores repeats (returns the stored result). |
| T12 | Denial of service on the agent port | Firewall allowlist; handshake timeout; frame size limit; one connection per certificate. Running applications are unaffected by a control-plane outage anyway. |
| T13 | Audit tampering | Built in E3-S5: the `audit_log` table is append-only, enforced by triggers that abort every UPDATE and DELETE, so entries can't be changed or removed through the application or SQL. Repeated unauthenticated refusals are folded (at most one per minute per action, actor, target and address, with a "+N more like this" note; E5-S1), so they can't grow the log without bound. Because nothing can be removed, nothing sensitive is written: a sign-in attempt with a login that matches no account is recorded as `unknown-login`, so a password typed into the login field never reaches the log; entries are included in the daily backups (E5-S2), and a restore records itself in the restored log. Not covered: someone with direct write access to the database file can still replace it. Later: hash chain and export. |
| T14 | Secrets leaking into logs | Tokens, passwords and keys never logged; structured logging with explicit fields; secret types implement redacting `Debug`. |
| T15 | Supply chain (crates) | `Cargo.lock` committed; `cargo deny` (licences, advisories, duplicate and banned crates); `cargo deny check advisories` in CI (the RustSec database); minimal dependencies, reviewed when added. |
| T16 | Deploy breaks production | Automatic revert on failed health checks; database backup before every deploy; expand/contract migration rule in each application. |

## 3.4 Host hardening

**halite-agent systemd unit** (as built in E2-S6, halite-cicd `packaging/halite-agent.service` in halite-cicd PR #8, merged):
- Runs as the account that owns the projects' checkouts and scripts (`User=` set by `install.sh --user`), or a dedicated system user `halite-agent` by default. The installer adds that user to the `docker` group if it exists, which is root-equivalent: accepted and documented, because deploy scripts run Docker.
- `/etc/halite-agent` is root-owned, mode 0750, group = the agent user's group; files in it lose group write and all access for others (re-applied on every install or upgrade, including when the user changes). The agent can read its config and the pinned CA but not change them. Its own key and certificate live in the state directory (`/var/lib/halite-agent`, 0700, owned by the agent user; files 0600) so it can renew them (E2-S5).
- `ExecStartPre=halite-agent check` (no start with a bad config); `Restart=always` after 5 s; `StateDirectory=halite-agent` (0700); `UMask=0022` (since PR #25; it was 0077): deploy scripts inherit it, and owner-only files they create (checkouts, generated files such as Virtual Clubroom's changelog) would break bind mounts read by non-root containers. The agent's own key, certificate and state are still created with explicit private modes inside its 0700 directory.
- Sandboxing: `NoNewPrivileges`, `ProtectSystem=full`, `PrivateTmp`, `PrivateDevices`, `ProtectKernelTunables`, `ProtectKernelModules`, `ProtectKernelLogs`, `ProtectControlGroups`, `ProtectClock`, `ProtectHostname`, `RestrictSUIDSGID`, `RestrictRealtime`, `RestrictNamespaces`, `LockPersonality`, `RestrictAddressFamilies=AF_UNIX AF_INET AF_INET6`, `SystemCallArchitectures=native`, `SystemCallFilter=@system-service`, `CapabilityBoundingSet=` (empty), `MemoryMax=512M`.
- Stopping: `KillMode=mixed` and `TimeoutStopSec=35min`, so a stop lets running deploys finish (the agent waits for them; raise the timeout if a project's own timeout is longer than 30 minutes).

**Differences from the original plan, and what they mean:**
| Planned | Built | Why | Effect |
|---|---|---|---|
| `ProtectSystem=strict` with `ReadWritePaths=` limited to the state directory and the compose directories | `ProtectSystem=full` (`/usr`, `/boot`, `/efi` and `/etc` read-only; everything else writable as far as Unix permissions allow) | deploy scripts write their checkouts and state under `/home` and elsewhere, which differ per project | the agent and its scripts can write wherever the agent user can. Sites can tighten it with `systemctl edit halite-agent` (`ProtectSystem=strict` plus `ReadWritePaths=` for their projects) |
| `ProtectHome=read-only` | not set | same reason: checkouts usually live under `/home` | home directories are as accessible as Unix permissions allow |
| `MemoryMax=64M` | `MemoryMax=512M` | the limit covers the whole service, including the scripts and the Docker CLI they run, not just the agent (which itself stays near 2.5 MB) | a runaway script is still capped |

**halite-cicd systemd unit** (as built in E3-S6, `packaging/halite-cicd.service` in halite-cicd PR #15, merged): the strict sandbox the plan called for, with no exceptions.
- Runs as the system user and group `halite-cicd`, with no Docker access. `ExecStartPre=halite-cicd check`; `Restart=always` after 5 s; `KillMode=mixed`, `TimeoutStopSec=30s`; `StateDirectory=halite-cicd` (0700) is the data directory; `UMask=0077`; `Environment=HALITE_LOG=info` and `MALLOC_MMAP_THRESHOLD_=1048576`; `MemoryMax=256M`.
- Sandboxing: `NoNewPrivileges`, `ProtectSystem=strict`, `ProtectHome=yes`, `PrivateTmp`, `PrivateDevices`, `ProtectKernelTunables`, `ProtectKernelModules`, `ProtectKernelLogs`, `ProtectControlGroups`, `ProtectClock`, `ProtectHostname`, `ProtectProc=invisible`, `RestrictSUIDSGID`, `RestrictRealtime`, `RestrictNamespaces`, `LockPersonality`, `MemoryDenyWriteExecute`, `RestrictAddressFamilies=AF_UNIX AF_INET AF_INET6`, `SystemCallArchitectures=native`, `SystemCallFilter=@system-service` minus `@privileged @resources`, `CapabilityBoundingSet=` (empty). `systemd-analyze security` rates it 1.3 ("OK"), as reported by the developer.
- `/etc/halite-cicd` is root-owned (0750, group `halite-cicd`), its config 0640: the service can read but not change its configuration.

## 3.4b Reviews
- Later finding (2026-11-29, reported by the owner): any admin could demote, disable or reset another admin; fixed by an owner role above the admins (D34; [../id/security-review-2026-11-29.md](../id/security-review-2026-11-29.md), finding 8).
- [First pass, 2026-11-28](security-review-2026-11-28.md): T1–T16 checked against the code and production; five fixes, four risks accepted for now.

## 3.5 Security practices in the project

- Every parser in `halite-cicd-proto` has a fuzz target; CI runs each for a fixed time per pull request and longer nightly.
- `#![forbid(unsafe_code)]` in all three crates (dependencies like ring contain audited unsafe/assembly; accepted).
- Security-relevant changes get a threat-model check against this table before merging.
- A security review before the first production use (story E5-S1).
