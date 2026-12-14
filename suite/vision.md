# 0. The Halite suite

Status: vision, agreed 2026-11-28; Halite Watch added the same day, placed after Projects; Halite ID's scope and the Halite app decided the same day (D15–D23) (decisions D9–D12 in [decisions.md](decisions.md): suite of separate apps, one repo per app + halite-common, sign-in through Halite ID, this order). Each app gets its own requirements/design/security documents when it starts.

## 0.1 Goal

A suite of separate, self-hosted apps, in Rust on the same stack (axum, PostgreSQL: D38), with web frontends moving from Maud and htmx to Next.js (D57; the Rust apps become APIs behind them), that together replace Forgejo, GitHub's project tools and external docs, with:
- **lower resource usage** than what they replace;
- **tight integration** between the apps (one sign-in, links and events across them);
- **better** ticket management, kanban boards and everything else, feature-rich, efficient and fast.

## 0.2 The apps

| App | Replaces | Core |
|---|---|---|
| **Halite Deploy** | Forgejo Actions / GitHub Actions + deploy scripts | deploys with rollback on your servers (CD), keeping full CI/CD flexibility as a pipeline app, with pipelines built in, run through Deploy when Forge is there too (D127, D132) — the deploy part is what [../deploy/](../deploy/) plans |
| **Halite Forge** | Forgejo | Git hosting (SSH/HTTPS), code browsing, pull requests and reviews, releases, package/container registry (it replaces GitHub Packages for the mobile core, D58); mainly CI, with runners compatible with the major Git hosts and import and export to them (D126, D127) |
| **Halite Projects** | Forgejo issues, GitHub Projects | tickets, kanban boards, planning (epics, stories, milestones), linked work across repos |
| **Halite Docs** | wikis, external docs sites | documentation and knowledge base, linked to code, tickets and releases |
| **Halite Watch** | uptime monitors, Prometheus/Grafana, log stacks, status pages | monitoring across the suite and the projects it deploys: health checks and uptime, metrics, log collection and search, status dashboards, alerts |
| **Halite Desk** | Forgejo support repository, external help desks | help desk: feedback, bug reports, feature requests and support management; can create Halite Projects tickets, e.g. from bug reports and feature requests (D43) |
| **Halite Dash** | per-app admin pages, separate monitoring dashboards | web and native mobile dashboard for every user: stats, metrics, tables and graphs for each suite app within their access; for admins, the suite's control panel (all stats, every connected app's settings, integrations, Halite ID's policies) (D56); place in the order to plan |
| **Halite Fleet** | each app's own program on each server | one program (`halite-host`) per server for every app that runs work there: projects defined on the server (images and description), a command line to edit them, a grant per app, its own web app at `fleet.halite.sh` and a phone app; it takes over Halite Deploy's servers and their CA (D81–D84; designed and approved, DS32; the plan is epic F1 in [../fleet/](../fleet/), built after epic E7 of Halite Deploy) |
| **Halite ID** (foundation) | each app's own accounts | single sign-on for the Halite apps and Forgejo (OpenID Connect provider), users, groups, two-factor authentication (authenticator codes, passkeys and security keys, recovery codes), sessions (decisions D15–D18) |
| **Halite mobile apps** | separate authenticator apps, logging in to each dashboard | native Android (Kotlin, Compose) and iOS (Swift, SwiftUI) apps on a shared Rust core: **Halite Vault** (standalone, formerly Halite Authenticator, D62), then one mobile app per web app, starting with Halite ID's and Halite Deploy's, each with what its web app does plus push, biometric confirmation, widgets and passkeys (D49–D54; [../mobile/](../mobile/)). Replaces the single Halite app, which was planned as an Android and iOS app in Rust: an authenticator, plus a dashboard and management tool for the whole suite, with push notifications (decisions D19–D22) |

Every app is its own binary, database and deployment, and is useful on its own (D44: the suite is modular; every connection between apps is optional). The mobile apps are the exception in form (D51); the Halite app was planned as a mobile app rather than a server, and talks to the others through their APIs.

## 0.3 Shared foundation (Rust crates used by every app)

They live in their own repository, **halite-common**, released with version tags; each app depends on a tagged version (decision D10). Local layout: `~/halite/<repo>`.

All documentation for the suite and every app lives in one more repository, **docs-halite** (this one), one folder per app.

- **halite-ui**: *to be replaced by the Next.js frontends and the shared design system (D57).* Today: the Maud component library, CSS design tokens, layout, `suspense()` streaming, htmx setup and hardening, so every app looks and behaves the same.
- **halite-auth**: OpenID Connect client for Halite ID, sessions, CSRF, roles, API tokens.
- **halite-audit**: the insert-only audit log.
- **halite-events**: the event format apps publish and consume (signed webhooks first; a message bus only if needed).
- **halite-core**: config, logging, health checks, database helpers, error pages. Every app exposes the same `/healthz` and `/metrics` endpoints and writes structured JSON logs, so Halite Watch can monitor any of them without per-app work.

## 0.4 How the apps integrate

**Design rule (D44, 2026-12-01):** every integration below is optional. No app depends on another being installed: each integration is switched on in the app's config and degrades gracefully when the other app is absent (links hidden, events not sent, local sign-in kept); each app has its own install, documentation and release; code is shared only through halite-common. For example, Halite ID can be used on its own as an OpenID Connect provider, and Halite Deploy must not require Halite Projects or Halite Forge.


- **One sign-in** through Halite ID when it's set up (the default across the suite, D11; optional under D44); each app checks permissions itself. Forgejo signs in through it too (its built-in OpenID Connect support). Halite Deploy keeps one local admin sign-in for when ID is down (D17).
- **The mobile apps** (D51) sign in through Halite ID, through the system browser by default (D54), and use their web app's JSON API (starting with Halite Deploy's); push notifications go through APNs and FCM and never carry secrets (D20).
- **Events** (signed): Forge emits push, tag and pull-request events → CI/CD runs pipelines and deploys; CI/CD emits pipeline and deploy results → Forge shows checks, Projects moves tickets ("deployed in v1.2.0"); Projects and Docs link to commits, PRs and releases.
- **Monitoring** through Halite Watch: it checks every app's health endpoint, collects metrics and logs, and shows statuses suite-wide; deploys from CI/CD appear as markers on its timelines, and its alerts can open tickets in Projects. On application servers, the existing `halite-host` can also report host and container metrics and ship logs, so servers don't need a second program (to be decided when Watch is designed).
- **Public APIs** for everything the dashboards can do.
- **Works with outsiders too**: each app also integrates with GitHub/Forgejo through the same events and APIs. That's what allows migrating one piece at a time, and keeps each app usable without the others.

## 0.5 Order of work

| Phase | What | Why this order |
|---|---|---|
| now | **Halite Forge v1** (D128; scope D126; on the target architecture from its first commit, D129) | the owner's main need; the repositories stay on GitHub and move once, to Forge v1 after its security review, with no Forgejo stopgap (D125). Other apps move alongside only where Forge needs them. Rescuing the old repos: open |
| 1 | **Halite Deploy: deploys** ([../deploy/](../deploy/)), extracting halite-ui/auth/audit/core as they're built | smallest useful piece; immediate value for Virtual Clubroom |
| 2 | **Halite ID** | needed before a second app, so sign-in isn't built twice |
| 2b | **Mobile apps** (D52): Halite Vault (formerly Halite Authenticator, D62) → Halite ID mobile → Halite Deploy mobile; the others follow their web apps | decided 2026-12-01, replacing D23's single Halite app (its Slint version is frozen as a reference, D55) |
| 3 | **Halite Projects** | the biggest current dissatisfaction; needs no Git hosting (links to Forgejo/GitHub at first). First version decided 2026-12-01 (D35–D38, D45–D46); requirements being drafted. Built after CI/CD and ID move to PostgreSQL and the Halite app's M2 server stories (D47) |
| 3b | **Halite Desk** (D43) | position **to confirm**; the developer suggests after Projects, since it creates tickets there |
| 4 | **Halite Watch** | monitors the suite and Virtual Clubroom early, before the bigger Forge work (position confirmed 2026-11-28) |
| 5 | **Halite Deploy: pipelines and runners** | builds on phase 1; triggered by Forgejo/GitHub webhooks until Forge exists. *2026-12-14:* pipelines are built into Deploy and also into Forge, without overlapping (D132; how is open); Halite's own workflow format (D131); runners part of Fleet when it's installed (D133); built alongside Forge where Forge needs it (D128) |
| ~~6~~ | ~~**Halite Forge**~~ | moved to now by D128 (2026-12-13) |
| 7 | **Halite Docs** | links everything together |

Each phase ends with the app in daily use, replacing its outside counterpart, before the next starts in earnest.

## 0.6 Being realistic

- Each app is a large project on its own; Forge alone replaces something built over a decade. The plan works because every phase delivers a usable app, and outside tools keep covering the rest until replaced.
- Security weight grows with each app (Forge holds all code; ID holds all identities), so each gets its own threat model and review before production use.
- Resource targets are set per app from measurements of what it replaces (e.g. Forgejo's actual memory use) once it's running.
