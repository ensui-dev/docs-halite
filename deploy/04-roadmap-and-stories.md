# 4. Roadmap and stories

Status: draft for review, 2026-11-28. Story IDs follow `E<epic>-S<story>`; branches `<type>/<ID>-<desc>` as in Virtual Clubroom.

## 4.1 Epics

| Epic | Goal | Done when |
|---|---|---|
| **E1 Foundations** | workspace, CI, protocol crate | CI green with fmt/clippy/tests/deny/audit/fuzz; `halite-cicd-proto` complete and fuzzed |
| **E2 Agent** | an agent that deploys and rolls back a compose project, remotely and by hand | Virtual Clubroom deploys and rolls back on a test stack via `halite-agent` CLI and via a test control plane |
| **E3 Control plane core** | server skeleton, agent hub, CA and enrolment, accounts, audit | agent enrols and stays connected; admin signs in with TOTP; audit records it all |
| **E4 Dashboard** | the web interface | deploy/rollback from the browser with live logs; history; PPR-style streamed pages |
| **E5 Hardening and first production use** | review, backups, runbook, Virtual Clubroom in production | security review passed; Virtual Clubroom production deployed through it |
| **E7 Deployment chains** (D64; draft, after the M2 release, before Halite Projects) | QA → production chains: auto-deploy to QA, promotion gates, release candidates on QA, refreshing QA from production | a release tag deploys itself to QA and is promoted to production only through the chain's gates |
| **E8 Changelogs** (D85–D94; planned, after Halite Fleet's F1) | changelogs for every project, from the project's own commit style, kept per version and stage, read by apps and web pages | a tag push uploads the release's changelog, and the project's page, API and feeds show it per stage |
| E6+ Later | CI tokens, notifications, signatures, stats | as prioritised (several environments and approvals before production moved to E7) |

Dependency outside this repo: Virtual Clubroom needs versioned images in a registry and a compose file that reads `APP_VERSION` (its CI/CD epic E22). E2 can be built and tested against a demo compose project before that lands.

## 4.2 Stories

### E1 Foundations
- **E1-S1 Workspace and CI** — create `halite-common` (shared crates halite-core and halite-ui as skeletons, tagged `v0.1.0`) and this repo's Cargo workspace with its three crates depending on it by git tag; `rust-toolchain.toml` pinned; CI (GitHub Actions now, Forgejo Actions later) running `cargo fmt --check`, `clippy -D warnings`, tests, `cargo deny`, `cargo audit`; `#![forbid(unsafe_code)]`; licence file; README.
  *Acceptance:* a pull request with a clippy warning or a vulnerable dependency fails CI.
  *Status (2026-11-28):* halite-common's part is merged (PR #1, 429df9e) and tagged `v0.1.0`; halite-cicd's part is merged (PR #1). Rust pinned to 1.100.1. A separate `cargo audit` step was not added: cargo-deny's advisories check reads the same RustSec database. Verified locally: a planted clippy warning and a dependency with a known advisory (RUSTSEC-2020-0071) both fail the checks; halite-cicd's checks were first run against a local copy of halite-common, before its `v0.1.0` tag was published. Release binaries: 290 KB each. CI on GitHub runs on every pull request.
- **E1-S2 Protocol crate** — frame codec (limits as in the prototypes), message enums with serde, version grammar, protocol versioning; property tests (round-trip) and cargo-fuzz targets for the frame decoder, message decoding and version parser.
  *Acceptance:* every malformed input from the prototype suite is rejected; fuzzers run 10 minutes without a finding; 100 % of message variants round-trip.
  *Status (2026-11-28):* merged into halite-cicd (PR #2). Four fuzz targets ran 10 minutes each locally with no finding; CI fuzzes 30 s per target per pull request and 10 minutes weekly. The message set grew during the story (handshake replies, `by`/`major` on deploys, `status_error`, `pong`); see design §2.3.
- **E1-S3 Footprint harness** — port the prototype harness (halite-cicd `prototypes/harness`) to measure the real agent; CI fails if the agent exceeds the budgets in requirements §1.5.
  *Status (2026-11-28):* merged into halite-cicd (PR #7). `bench/footprint.py <agent binary> [--runs N] [--summary FILE]` plays the control plane (a Python mutual-TLS server, independent of the agent's Rust TLS stack, with a throwaway CA and certificates made by openssl), gives each run fresh agent state, and measures from `/proc`, outside the process: time from start to `hello` (TLS handshake included), private memory idle after 2 s, private memory after 2,000 ping/pong exchanges, peak private memory during a deploy whose script prints 500 lines (sampled every 10 ms; it also checks that all 500 lines and a `succeeded` result arrive), and binary size. It exits 1 if a median is over budget and 2 on a harness error. CI job "agent footprint budgets" runs it with 5 runs on every pull request and writes the table to the job summary. Local medians: `hello` 3.6 ms, idle 2.5 MB, after pings 2.5 MB, during a deploy 2.6 MB, binary 2.4 MB (glibc build; static musl in E2-S6).

### E2 Agent
- **E2-S1 Connect, heartbeat, reconnect** — tokio current-thread + rustls client with client certificate; `Hello`/`Heartbeat`/`Ping`; backoff with jitter; graceful shutdown.
  *Acceptance:* with a test server: connects in < 50 ms; reconnects after the server restarts; idle private memory ≤ 4 MB.
  *Status (2026-11-28):* merged into halite-cicd (PR #3). Measured against an independent Python mutual-TLS server: `hello` 4.3 ms after start, idle private memory 2.1 MB (unchanged after 2,000 pings), binary 2.0 MB. Adds the protocol rule that the control plane pings at least every 20 s (agent gives up after 60 s of silence). See design §2.4.
- **E2-S2 Local config and state** — TOML config (root-owned, validated at start with clear errors), atomic state file, job-ID idempotency.
  *Status (2026-11-28):* merged into halite-cicd (PR #4). Adds `halite-agent check`, script safety checks, and recovery from a damaged state file or a job interrupted by a stop; `hello` 3.6 ms after start, idle private memory 2.26 MB. See design §2.4.
- **E2-S3a Script driver** — run a project's own deploy script with a fixed argument list, stream its output, map exit codes (0 succeeded, 1 failed, 2 rejected, 3 busy, 4 broken → alert), read state with `status --json` (accepting `main@<sha>` versions), pass the dashboard user with `--by`, and `--major` only after the dashboard's "review of this major version is done" confirmation; per-project environment allowlist (e.g. `HOME`). Built against the generic contract ([06-script-driver-contract.md](06-script-driver-contract.md)) with renamable `--by` and major flags; tested against a reference script in the test suite and against Virtual Clubroom's script.
  *Status (2026-11-28):* merged into halite-cicd (PR #5). Checked against a copy of Virtual Clubroom's real `deploy.sh` on a throwaway compose project: status, rejected (no `.env`), busy (lock held), failed (no git remote) and a resent job ID (recorded result returned). A full real deploy is part of E5-S4. Release build: `hello` 2.8 ms after start, idle private memory 2.4 MB, binary 2.3 MB.
  *Acceptance:* drives Virtual Clubroom's `deploy/deploy.sh` on a test stack: deploy, failed deploy (reverted by the script), rollback and status all reported correctly; a concurrent request gets "busy".
- **E2-S3 Compose driver** (later; for projects without a script) — the deploy sequence (hooks, pull, rolling restart with health checks, automatic revert); prove multi-replica rolling restart; output streamed as `JobLog`.
  *Acceptance:* against a demo compose project with two replicas: a deploy keeps the site answering throughout; a deliberately broken version reverts automatically; the pre-deploy hook failing aborts with nothing changed.
- **E2-S4 Break-glass CLI** — `deploy`, `rollback`, `status` subcommands using the same driver.
  *Status (2026-11-28):* merged into halite-cicd (PR #6). Adds a per-project lock file shared by remote jobs and the command line, so two deploys of one project can't overlap on a server. See design §2.4.
- **E2-S5 Enrolment client** — key generation, CSR, token exchange, certificate storage and renewal. Must pin the CA by the `--ca-sha256` fingerprint during enrolment, save `ca.pem` from `enrolled`, and renew with a new key (the control-plane side is built in E3-S2; design §2.4).
  *Status (2026-11-28):* merged into halite-cicd (PR #11). The command printed by `halite-deploy agent add` was run as-is against `halite-cicd serve`. Changes the agent's key and certificate location to the state directory (CA stays in `/etc/halite-agent`); renews automatically at two-thirds of the lifetime, checked after each `welcome` and every 6 hours. Idle 2.8 MB, binary 2.7 MB.
- **E2-S6 Packaging** — static musl builds (x86-64, arm64), hardened systemd unit, install script, release workflow.
  *Status (2026-11-28):* merged into halite-cicd (PR #8). The unit's sandboxing is looser than first planned in three places (`ProtectSystem=full` instead of `strict`, no `ProtectHome`, `MemoryMax=512M` instead of 64M); reasons and effects in security model §3.4. Static musl x86-64: 2.5 MB binary, 2.55 MB idle, 2.7 ms to `hello`.
- **E2-S7 Driver remapping** (later; not scheduled) — per-project `commands` and `exit_codes` in the agent config so scripts with different words or exit codes fit without a wrapper (see the script driver contract).

### E3 Control plane core
- **E3-S1 Server skeleton** — axum app, config, SQLite + migrations (sqlx offline), embedded assets, `/healthz`, structured logging, security headers.
  *Status (2026-11-28):* merged into halite-cicd (PR #9). Queries are runtime-checked for now (sqlx offline mode is decided when real queries arrive). Release build: 3.8 MB binary, 4.0 MB private memory after 200 requests. See design §2.5.
- **E3-S2 Internal CA and agent listener** — CA creation on first run (rcgen), mutual-TLS listener, agent hub, enrolment endpoint with one-time tokens, revocation.
  *Status (2026-11-28):* merged into halite-cicd (PR #10). Two changes from the original plan: revocation works by accepting only each agent's current certificate fingerprint instead of a serial deny list, and renewal takes a new key instead of the same one. Agents are managed from the command line (`halite-deploy agent add | token | list | revoke`) until the dashboard pages in E4-S3. See design §2.5 and security model T2–T4.
- **E3-S3 Jobs** — job table and state machine, one-active-job-per-project rule, `lost` handling on reconnect.
  *Status (2026-11-28):* merged into halite-cicd (PR #12). Final states: `sent → running → succeeded | failed | rejected | busy | broken`, with `lost` for dropped connections (the earlier plan's `queued` and `rolled_back` states are gone). One unfinished job per agent and project. See design §2.5.
- **E3-S4 Accounts** — admin bootstrap CLI, Argon2id passwords, mandatory TOTP enrolment, sessions (tower-sessions + SQLite), CSRF, roles, rate limiting. Built as the `halite-auth` crate in halite-common, because Halite ID (phase 2) will reuse the same account code and add OpenID Connect on top; when ID ships, halite-cicd switches to signing in through it and keeps one local admin account for break-glass access.
  *Status (2026-11-28):* merged into halite-cicd (PR #13). halite-auth was placed in halite-cicd's workspace for now (moves to halite-common when Halite ID starts). Users are managed from the command line (`halite-deploy user add | reset | disable | list`) with a one-hour setup link; two-step sign-in; no QR code on the setup page at first (added in E4-S7). See design §2.5 and security model T7, T9.
- **E3-S5 Audit log** — insert-only table with triggers, recording from all of the above.
  *Status (2026-11-28):* merged into halite-cicd (PR #14). Records sign-ins, sign-outs, account setup, user and agent commands, enrolment, renewal, refused connections, and job start and finish; read with `halite-deploy audit`. See design §2.5 and security model T13.
- **E3-S6 Control-plane packaging** (added 2026-11-28; to be built after E3-S5) — static build and release, hardened systemd unit with `Environment=MALLOC_MMAP_THRESHOLD_=1048576` (keeps memory near 8.5 MB after password hashing instead of 28 MB, design §2.7) and `StateDirectory` for `data_dir`, install script that bootstraps the first admin with `halite-deploy user add`, and a firewall note for the agent port (decision D3).
  *Status (2026-11-28):* merged into halite-cicd (PR #15). Strict systemd sandbox; installer with `--admin` bootstrap; one release workflow for both binaries. See design §2.7, security model §3.4, [install-control-plane.md](install-control-plane.md).

### E4 Dashboard
- **E4-S1 Layout and components** — Maud layout and component set, CSS tokens and dark mode, `hx-boost` navigation with the `HxRequest` extractor, htmx config hardening, CSP.
  *Status (2026-11-28):* merged into halite-cicd (PR #16). htmx 2.0.11 with preload and SSE extensions vendored and pinned; components in halite-cicd's `ui` module for now; boosted navigation returns full pages (no `#content`-only responses needed). See design §2.6.
- **E4-S2 Streamed holes** — `suspense()` helper, pre-rendered shell, `hl-fill` custom element, lazy fragments during navigation.
  *Acceptance:* a page with a 300 ms hole sends its first byte in < 20 ms and fills the hole without inline scripts; the same page via navigation shows the skeleton then the content.
  *Status (2026-11-28):* merged into halite-cicd (PR #17). Acceptance met: first byte 0.44 ms with a 300 ms hole; filled under the real CSP in headless Chromium without inline scripts; navigation shows skeletons that load from `/fragments/<id>`. Open: check that the Cloudflare Tunnel doesn't buffer streamed pages at first production use. See design §2.6.
- **E4-S3 Servers and projects pages** — enrol/revoke agents (shows the enrolment command), define projects, live online badges over SSE.
  *Status (2026-11-28):* merged into halite-cicd (PR #18). Servers page with live status over SSE, enrolment commands and revocation; projects page mapping a dashboard project to an agent's project, with image repositories; admin-only actions, audited. See design §2.5–2.6.
- **E4-S4 Versions** — registry client, tag filtering, cache, signed webhook refresh, refresh button.
  *Status (2026-11-28):* merged into halite-cicd (PR #19). Versions = tags present in every image repository of the project; cached 5 minutes; signed webhook (GitHub or Forgejo/Gitea style) that only refreshes; registry credentials and webhook secrets sealed with `secret.key`. See design §2.5–2.6 and security model T10.
- **E4-S5 Deploy and rollback** — confirm dialog, job creation, live log viewer over SSE, result toast, concurrency message.
  *Status (2026-11-28):* merged into halite-cicd (PR #20). Deploy/rollback buttons with the major-version confirmation in both directions ("its review is done"), job page with live output over SSE, admin abandon for `lost` jobs.
- **E4-S6 History and audit pages** — filters, job detail with full log.
  *Status (2026-11-28):* merged into halite-cicd (PR #21). History page with filters and paging, admin-only audit page with filters, plain-text log download, recent jobs on project pages. See design §2.6.
  *Resolved in E4-S5:* admins can abandon a job stuck in `lost` from its job page.
- **E4-S7 Account pages** — password change, TOTP reset, session list and sign-out of other sessions, user management for admins.
  *Status (2026-11-28):* merged into halite-cicd (PR #22); this completes E4. Password and authenticator changes (with QR code), own sessions list, admin user management with guards against locking out the last admin. See design §2.6.
- **E4-S8 App shell** (added 2026-11-28) — top bar, collapsible side navigation with an admin group, phone drawer, accent palette.
  *Status (2026-11-28):* merged into halite-cicd (PR #25); deployed to production. See design §2.6.

### E5 Hardening and first production use
- **E5-S1 Security review** — walk the threat table, test each mitigation, fix findings.
  *Status (2026-11-28):* first pass done in halite-cicd PR #26: five fixes (lockout keyed by login and address, audit folding, database file modes, agent script directory checks, a registry hint), four risks accepted for now. Report: [security-review-2026-11-28.md](security-review-2026-11-28.md). All fixes deployed (the agent's on 2026-11-28 at 17:07 UTC).
- **E5-S2 Backups** — scheduled `VACUUM INTO` + CA copy, restore procedure tested. Must include `secret.key` (since E4-S4), or the sealed registry credentials and webhook secrets are lost.
  *Status (2026-11-28):* merged into halite-cicd (PR #23). `backup` and `restore` commands, daily systemd timer, lock against restoring live data. Restore procedure: [backup-restore.md](backup-restore.md). Copying backups off the server is left to the operator (rsync or restic from another machine).
- **E5-S3 Runbook** — links to the existing guides rather than repeating them (install-control-plane.md, install-agent.md, backup-restore.md); covers install, enrol, upgrade, break-glass deploy, CA rotation, restore, and firewall setup for the agent port (host nftables rules for IPv4 and IPv6 as the baseline; provider firewalls such as OVH's Edge Network Firewall as an optional layer, after checking their current limits). Include: read the server's copy of any script before running it (production incident, 2026-11-28); the deploy script's mode after a checkout (install-agent.md).
  *Status (2026-11-28):* written as [runbook.md](runbook.md), every procedure tried end to end on a scratch control plane and agent. CA rotation is now the `ca rotate` command (E5-S5). The agent installer now keeps the installed user on upgrades (halite-cicd PR #26).
- **E5-S4 Virtual Clubroom in production** — agent on the production VPS, project defined, first real deploy and rollback.
  *Status (2026-11-28):* done. First real deploy (v1.1.0, 16:36 UTC), then a deploy of v1.1.1 and a rollback to v1.1.0 (20:09 and 20:11 UTC), all from the dashboard through the agent `vclubroom-prod`, all succeeded (as reported by the developer; [deployments/production.md](deployments/production.md)). With this, epic E5 is complete apart from copying backups off the server, an operations task for the owner.
- **E5-S5 CA rotation** (added 2026-11-28) — rotate the agents' CA with one command, keeping users, projects and history; agents re-enrol with printed commands.
  *Status (2026-11-28):* merged into halite-cicd (PR #27). `halite-deploy ca show` and `ca rotate`; runbook updated.

### E7 Deployment chains (D64; released in v0.6.0, in production since 2026-12-06)
Order: after the Halite app's M2 release (halite-cicd v0.4.0 deployed), before Halite Projects.
- **E7-S1 Chains:** the model and pages: a migration, command-line commands, audit events. *Status (2026-12-03):* merged on 2026-12-03, in v0.5.0, in production since 2026-12-03 (halite-deploy PR #44). Details: [02-design.md](02-design.md), "Deployment chains". Gate settings are left out on purpose and arrive with E7-S4, so nothing configurable is shown before it's enforced.
- **E7-S2 Release candidates:** the version grammar accepts `vX.Y.Z-rc.N` on QA projects only; the script contract gains an optional "accepts release candidates" declaration ([06-script-driver-contract.md](06-script-driver-contract.md)). The interface calls them "candidate versions", labelled "Candidate · v1.5.0-rc.2" (DS24, [../suite/design-system.md](../suite/design-system.md)). *Status (2026-12-03):* merged on 2026-12-03, in v0.5.0, in production since 2026-12-03 (halite-deploy PR #45). Details: [06-script-driver-contract.md](06-script-driver-contract.md), "Candidate versions", and [02-design.md](02-design.md), "Deployment chains".
- **E7-S3 Auto-deploy to the first stage** when the registry webhook (`/hooks/`) reports a new release tag. *Status (2026-12-03):* merged on 2026-12-03, in v0.5.0, in production since 2026-12-03 (halite-deploy PR #46, with the coalescing fix). Details: [02-design.md](02-design.md), "Deployment chains"; security: [03-security-model.md](03-security-model.md), T10.
- **E7-S4 Gates, approvals and promotion**, in the dashboard and in `/api/v1` as a signed action (D40), so the phone app can approve. The gates were settled by the owner on 2026-12-03 (D68): a minimum approver role per chain (admin, or deployer and above; never a viewer); the same person may approve and promote, each step audited; a version passes the previous stage when it's live there, its deploy there succeeded, a fresh `status --json` reports it healthy, and the minimum time (0–720 hours per chain, default 0, counted from that successful deploy) has elapsed. Split into four pieces:
  - **E7-S4a On-demand status:** the control plane asks the agent for `status --json` and shows health on the project page (until now the hub only logs `StatusReport`). *Status (2026-12-03):* merged on 2026-12-03, in v0.5.0, in production since 2026-12-03 (halite-deploy PR #48). Details: [02-design.md](02-design.md), "Deployment chains". **Epic E7 pauses here** for the rename to Halite Deploy and the move to `halite.sh` (D69, D70).
  - **E7-S4b Gate settings and "Promote vX to <next stage>"** on the dashboard.
    *Status (2026-12-03):* merged on 2026-12-06 as halite-deploy PR #52 (98ac8db and 3edd7b8), released in Halite Deploy v0.6.0, in production since 2026-12-06, with the owner's rule that later stages take versions only by promotion (D75). Details: [02-design.md](02-design.md), "Deployment chains", "Gates and promotion".
  - **E7-S4c Approval as a signed `/api/v1` action.**
    *Status (2026-12-03):* merged on 2026-12-06 as halite-deploy PR #54 (349a46f), after PR #53 (an admin's bypass needs a recent second factor, D77); released in Halite Deploy v0.6.0, in production since 2026-12-06. Details: [02-design.md](02-design.md), "Deployment chains".
  - **E7-S4d Auto-promote** (D64: second factor to turn on, clearly marked, audited as automatic, never a major version).
    *Status (2026-12-03):* merged on 2026-12-06 as halite-deploy PR #55 (dbb707d and 38bee8e), released in Halite Deploy v0.6.0, in production since 2026-12-06. Auto-promote replaces the approval step (D78). Details: [02-design.md](02-design.md), "Deployment chains", "Auto-promote".
- **E7-S5 Refresh QA from production:** the version, plus the opt-in `refresh-data` hook (off by default, enabled per chain, second factor required, scrubbing by default; CI/CD orchestrates and never stores the data).
  - **E7-S5a The script contract and the agent:** `refresh-data export` and `import`, the export's report, the protocol messages. *Status (2026-12-03):* merged on 2026-12-06 as halite-deploy PR #56 (c0de670 to e4aa9b6), released in Halite Deploy v0.6.0, in production since 2026-12-06. Details: [06-script-driver-contract.md](06-script-driver-contract.md), "Data refresh". The scripts move the data (D79).
  - **E7-S5b On the dashboard** (*status (2026-12-03):* merged on 2026-12-06 as halite-deploy PR #57 (2a0bb89), released in Halite Deploy v0.6.0, in production since 2026-12-06; this completes epic E7; details: [02-design.md](02-design.md), "Refreshing an earlier stage from production"): the chain setting "copy data" (turning it on needs the second factor); a separate "unscrubbed copies" setting (second factor, stating that QA is protected like production); and "Refresh <stage> from <last stage>" (admins only, second factor; D80), which deploys production's version to QA if it differs, then runs the export on production and the import on QA.
- **Settled by the owner on 2026-12-01** (after the documentation review):
  - **Auto-promote stays, clearly flagged:** turning it on for a chain needs the second factor; the dashboard marks auto-promoting chains clearly; each promotion is audited as automatic; major versions are never auto-promoted.
  - **Data copies scrub by default:** the script must report that it scrubbed personal data. An unscrubbed copy needs a separate per-chain setting, confirmed with the second factor, stating that QA is protected like production.
  - **Changing the script contract** affects Virtual Clubroom's deploy script (deploy/06); its maintainers are told when E7-S2 starts. *Done on 2026-12-02:* the developer told them the contract gains an opt-in declaration and nothing changes for their production server.

### E8 Changelogs (planned, D85–D94; design answers DS35)
The owner decided it on 2026-12-06 (reported by the developer). Order: after Halite ID and Halite Deploy 0.6.0 (both in production since 2026-12-06) and the small additions to Halite Deploy's API ("Server work for the phone apps" below); then Halite Fleet's F1 first and E8 after it (D94). The design workspace designs the pages; the owner answered its questions on 2026-12-06 (D91–D93, DS35). Nothing is designed or built. Story numbers are the documentation's; the developer proposed the stories.
- **E8-S1 The parser and the command line:** a shared `halite-common` crate that reads commits, `CHANGELOG.md` and change files with the presets and custom rules (D86), and the `halite-changelog` command line that previews locally and uploads from CI (D88).
- **E8-S2 Storage and pages:** Halite Deploy stores each release's changelog (D87), takes uploads with a project token, and shows a page per project and per stage.
- **E8-S3 Reading:** the read API, the public switch, read tokens, the feeds and the webhook (D89).
- **E8-S4 Reading GitHub or Forgejo directly,** for projects without CI: commits, pull request titles and labels.
- **E8-S5 Clients:** the halite-mobile-core module and the `<halite-changelog>` web component (D90).
- **E8-S6 Halite Projects** (a Projects story): "Released in vX" on tickets, and closing tickets automatically when their release ships.
- **E8-S7 Adoption across every Halite repository,** mobile included: `.halite/changelog.toml` with Conventional Commits, a CI check on pull request titles, and release workflows that upload.
- **From Virtual Clubroom's E19-S03:** add highlights per release, and map story-ID scopes (for example `E7-S4b`) to areas.

**Addressing** (engineering, from the developer, agreed with the design workspace on 2026-12-06 and recorded in its `web/api-notes.md` and D35 on the web branch, a9d13ec; it follows from D93's one changelog per chain; the project editor CD-15 gets a "Changelog address" setting):
- **A slug per changelog,** unique, defaulting to the chain's name (or the project's, for a project without a chain). Renaming answers 301 from the old slugs. A slug can't equal another project's name unless that project is in the chain.
- **Public:** `/p/{slug}/changelog`, plus `.atom` and `.json`, with no stage information.
- **API:** the canonical paths are under `/api/v1/changelogs/{slug}/` (the list, `{version}`, `latest`, `summary`, held changes, entries, preview, upload, upload failures, tokens). `/api/v1/projects/{project}/changelog…` is a convenience that resolves the project to its chain's changelog and fills in the stage from that project. Read and upload tokens belong to the changelog, so one CI token serves every stage. (This replaces D89's per-project paths and E8's "project token".)
- **Command line:** `--changelog <slug>` is canonical; `--project <name>` is accepted and resolved by the server. **Web component:** `changelog=` is canonical; `project=` is an alias.
- **Joining a chain:** the chain's changelog wins. The project's old one stays read-only, and its public page redirects once the chain's is public, until an admin deletes it. Highlights and edits for matching versions are copied over only if the admin ticks "Bring over highlights and edits". **Leaving a chain** starts a fresh changelog from the next upload.
- **Old slugs stay reserved** to their changelog for as long as it exists, so no other changelog can claim one and catch its redirects or feed readers. Deleting a changelog frees its slugs only after 90 days, during which they answer 410 Gone. (The developer, 2026-12-06, answering the documentation review.)
- **A private changelog looks missing:** its public page, feeds and anonymous API answer 404, exactly as for a changelog that doesn't exist (the design has one 404 page for both), so slugs don't reveal private projects. Signed-in readers use the API, not `/p/`. (The developer, 2026-12-06, answering the documentation review.)

**Security, decided by the developer** (engineering decisions, not the owner's, on 2026-12-06, answering points the documentation review raised):
- **Untrusted text:** everything from commits, pull requests and change files is stored as plain text and rendered by escaping, never as raw HTML. The rendered Markdown allows only inline code and links; links may be `https`, `http` or `mailto`, and anything else is shown as text. Feeds carry escaped text, and the web component builds DOM text nodes, never `innerHTML`.
- **The upload token:** one changelog (so one chain), upload only; it can't deploy or read anything else, and it's stored hashed. An upload for a version already published is refused unless an admin first reopens that version (audited), which changes its ETag. Highlights and entry overrides are edited in Halite Deploy, not uploaded.
- **Making a project public** shows a preview of what becomes visible (the latest release's entries as the public page will show them, and whether pull request and ticket links are included), needs the second factor, and is audited.
- **Reading GitHub or Forgejo (E8-S4):** read-only credentials per project: a GitHub fine-grained token or GitHub App installation limited to the repository (contents: read, metadata, pull requests: read), or a Forgejo token with `read:repository`. They're stored encrypted like the registry credentials, never shown again, and used only on the server.
- **The webhook** is signed like the suite's other events: HMAC-SHA256 over the body with a timestamp, a secret per webhook, and anything older than 5 minutes refused as a replay.

### Server work for the phone apps (from the step 8 review, 2026-12-03)
Before building the phone apps, the design workspace and the mobile design checked whether they could start. The developer then sorted the gaps they found (reported by the developer on 2026-12-03; none of it is built):
- **New, small additions to `/api/v1`,** planned after Halite Deploy 0.6.0 (reported by the developer on 2026-12-06; not yet in pull requests):
  - History filters, as on the dashboard's history page.
  - The caller's own role.
  - When the registry was last read ("registry read at") in the versions response.
  - Revoking a server through the API.
  - Standard output and standard error kept apart in the log API. This one is bigger, because the log is stored merged today.
- **Live Activities:** later, with the iOS app, after the Android app's M2 and push notifications (D73).
- **Already planned:** chains and gates (E7-S4b to E7-S4d), push notifications, Deploy's admin APIs, live updates over Server-Sent Events, and reason codes. *Not yet written as stories here,* except E7-S4b to E7-S4d.

## 4.3 First three stories in order
1. E1-S1 Workspace and CI.
2. E1-S2 Protocol crate.
3. E2-S1 Agent connect, heartbeat, reconnect (with a minimal test server in the test suite, before the real control plane exists).

## Planned for the Halite app's M2
- **CICD-A:** a JSON API v1 under `/api/v1` accepting Halite ID's JWT access tokens (D39), with the web pages' roles; servers, projects, jobs, deploy, rollback, abandon; rate limits and idempotency keys. *Status (2026-12-02):* merged (halite-cicd PR #39, in v0.4.0, tagged 2026-12-02). Described in [02-design.md](02-design.md), "JSON API for the mobile apps".
- **For CICD-A:** Halite ID's JWT access tokens (ID-A, halite-id PR #16, released in halite-id v0.4.0) are signed with the same keys as ID tokens, so the API must check `typ` `at+jwt` and its own `aud`, which keeps an ID token from being accepted as an access token. Built as halite-oidc's `Client::verify_access_token(token, resource)` in halite-common PR #9 (released in v0.5.0). It checks `typ` (`at+jwt` or `application/at+jwt`), the ES256 signature from a published key, the issuer, `aud` against the given resource, expiry and a subject.
- **CICD-B:** device keys; deploy and rollback from the app need a signature from a registered key (D40). The app's side is built (halite-app PR #15, M2-S4); the server side is merged (halite-cicd PR #40, in 0.4.0). Reading your own keys (`GET /api/v1/device-keys` and `GET /api/v1/device-keys/{key_id}`, 404 when removed or not the caller's), so a phone can check its key without acting, is merged (halite-deploy PR #43, 2026-12-03; in v0.5.0, in production since 2026-12-03). The request format CICD-B checks (`POST /device-keys` within 5 minutes of signing in, `POST /nonce`, the `halite-signed-request-v1` signing input, and the `Halite-Device-Key`, `Halite-Nonce`, `Halite-Signature` and `Idempotency-Key` headers) is in [../app/02-design.md](../app/02-design.md), "Deploy, roll back and abandon".

Details: [../app/04-roadmap-and-stories.md](../app/04-roadmap-and-stories.md), M2.
