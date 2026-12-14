# Halite Forge: requirements

Status: **draft for review**, 2026-12-14. Written by the developer from the owner's decisions of 2026-12-13 (D125–D130), the owner's answers of 2026-12-14 to four of the open questions (D131–D134; section 10, marked "answered"), a survey of what the rest of the suite already expects from a Git host, and research into the other Git hosts' runner, webhook, migration and package protocols (sources in section 11; the protocol and licence claims are the developer's research, not checked elsewhere). The remaining open questions are in section 10; nothing here is decided beyond D125–D134 and the decisions it cites.

Halite Forge replaces Forgejo and GitHub for the suite's code (vision §0.2): Git hosting, code browsing, pull requests and reviews, releases, CI, and a package registry. It's first in the order (D128), and the repositories move to it once, when v1 has passed its security review (D125).

**Words.** "Forge" only ever means Halite Forge. GitHub, GitLab, Forgejo, Gitea and Bitbucket as a group are "Git hosts" (D130).

## 1. Principles
- **Standalone, and the best citizen of the suite (D44, D127).** Forge works with no other Halite app installed: its own accounts, its own CI, its own registry. Each connection (Halite ID, Deploy, Projects, Watch, Dash, Fleet) is switched on in config and degrades cleanly when the other app is absent.
- **Never lowered to fit another app (D128).** Where Forge needs something another app or halite-common doesn't have yet, that piece is built there, alongside Forge, not faked inside Forge.
- **Target architecture only, from the first commit (D129).** As the developer applies it (D129 marks this as the developer's reading until the owner confirms it):
  - the Rust app is an API only: no Maud or htmx pages, not even temporary ones;
  - the web frontend is Next.js in `web/` of Forge's own repository, as D115 sets for every app (the Rust app keeps the session; CSP as D120);
  - an OpenAPI contract from the first endpoint, checked in CI, that the web, the phone app and outside tools all use;
  - PostgreSQL (D38, D48's two roles per app; `suite/postgresql.md`), the current halite-common, the insert-only audit log;
  - the suite's event format from the start; `halite-events` doesn't exist yet, so it's built in halite-common first (section 7);
  - no interim stand-ins; pages wait for the approved design (D57, D118) while the API is built.
- **Compatible with every major Git host, as far as each one allows (D127).** Section 4 sets out, per Git host, what's possible: some protocols are open, some are undocumented, and Bitbucket's runners can't be served by anyone else at all. Where a stock runner can't connect, Forge still runs that host's workflow files on its own runners, natively rather than by translation (10.1).
- **Lighter than what it replaces (vision §0.1).** Forgejo's measured peak is about 230 MB and Gitea's about 370 MB for a small instance; Forge's Rust server aims for **under 150 MB resident when idle**, excluding PostgreSQL and runners, and is measured against Forgejo once it runs (vision §0.6).
- **Every app gets a phone app.** Forge's phone app follows its web app (D52), on the shared core (D51): reviews, checks, approvals and notifications first.

## 2. First version (v1): what the repositories move to (D126)

### 2.1 Git hosting
- **Smart HTTP and SSH**, Git protocol v2, partial clone (`--filter`), shallow clone. The server runs `git upload-pack` / `receive-pack` underneath, as Forgejo, Gitea and GitLab do; gitoxide (gix) is used for reading (browsing, diffs, refs), since it can't serve Git yet.
- An **embedded SSH server** (russh) on its own port, mapping `git-upload-pack` / `git-receive-pack` / `git-lfs-authenticate` to the repository, with `GIT_PROTOCOL` passed through. No system accounts, no `authorized_keys` file.
- **Git LFS**: the batch API (basic transfer), locks, and SSH authentication.
- **Anonymous read** for public repositories over HTTPS, including a **tarball-by-commit endpoint** with stable bytes. Today every lockfile and Deploy's source check name GitHub's `codeload.github.com/.../tar.gz/<sha>` and `github.com/...` git URLs (halite-common `README.md`; `web/scripts/check-sources.mjs`); they move to Forge's equivalents on the move (section 8).
- **Push rules per repository**: protected branches and tags (who may push, no force-push, no delete), required checks and reviews before merge, signed commits required or not, file size limit. Tags that look like versions are never moved or deleted once made (as E10 assumes).
- **Signature verification** for commits and tags: OpenPGP, SSH and X.509, against keys the person added to their account; shown on commits, tags and pull requests.
- **Merge settings per repository**: squash, merge commit, rebase, each switchable, and delete the branch after merge. The suite's own repositories use squash only and delete branches (D60, D115).
- Fork, transfer, rename (old URLs redirect, but webhook POSTs never depend on a redirect), archive, delete with a grace period.

### 2.2 People, organisations and permissions
- **Accounts:** full local accounts with passwords and a second factor (authenticator codes, passkeys and security keys, recovery codes), so Forge works on its own (D44). This goes further than Deploy, which keeps only one local admin sign-in and signs everyone else in through Halite ID (D17); see 10.13. And, when configured, **sign-in through Halite ID** (OpenID Connect, PKCE), linking by login and never by email (D25), with access only for people who have a role for Forge (D24). Logins follow ID's rule: a–z, 0–9 and `-`, 1–39 characters.
- **Organisations and teams**, with roles per organisation and per repository (read, triage, write, maintain, admin), and an owner role above admins (D34).
- **SSH keys, signing keys, personal access tokens** with scopes and an expiry; **repository-scoped tokens** (read, or read and tag-create) for CI and for Deploy's Release (E10 R-1); **deploy keys** per repository. Every token is shown once (design pattern 10).
- **Second factor for sensitive actions** as across the suite (D99, D123; pattern 02): within the last 5 minutes on the web, a device-key signature on phones. At least: deleting or transferring a repository, changing protected-branch rules, creating admin tokens, adding an organisation owner, accepting a runner registration.
- **Audit log** of every permission, setting, token, key and protection change, insert-only (halite-audit).

### 2.3 Code browsing
- Files and folders at any branch, tag or commit; syntax highlighting; Markdown, images, PDFs; rendered README; blame; history per file and folder; raw and download.
- Commits, branches, tags, compare between any two refs; search within a repository (file names and code), then across repositories.
- Fast on big repositories: listing a folder and showing a file stay under the suite's response-time budget on a repository the size of the largest one we have (to measure).

### 2.4 Pull requests and reviews
- Pull requests from branches and from forks; draft; title, Markdown description, labels, assignees, reviewers (people and teams), linked issues (Forge's own, or Halite Projects tickets like `VCR-123` when Projects is connected; 2.11).
- **The diff**: unified and split, per file, with whitespace options, rename detection, large-file and generated-file folding, "viewed" marks, and changes since your last review.
- **Reviews**: comments on lines and ranges, threads that resolve, suggestions that apply as commits, approve or request changes; required reviewers and code owners (`CODEOWNERS`).
- **Checks**: CI runs (section 3) and outside statuses (commit status API) on the head commit, required checks blocking the merge; logs one click away (pattern 07).
- **Merge**: the repository's allowed methods, a merge queue later; auto-merge when checks pass. The merge box and pull request states shown as word chips are designed (DS44–DS46).
- Notifications (web, email, phone push) for review requests, mentions, check failures.

### 2.5 Tags and releases
- Releases on tags, with Markdown notes and **assets** (downloadable by URL with a checksum, anonymously for public repositories, with a token otherwise: what SwiftPM's binary targets and today's `fetch-core.sh` need).
- Tag creation through the API by a repository-scoped token, for Deploy's Release (D124, E10-S3), with the same "never moved, never reused" rule.
- Release notes can come from Halite Deploy's changelog when it's connected (D85, D88); without Deploy, Forge drafts them from merged pull requests.

### 2.6 Webhooks and events
- **Signed webhooks** for push, tag, pull request (opened, updated, merged, closed), review, check, release and package events, per repository and per organisation, with delivery history and redelivery.
- **Payload formats:** the suite's own event format (signed, with a timestamp, refused when older than 5 minutes: the format the E8 changelog work set), **plus** Gitea-shaped payloads with both `X-Gitea-Event` and GitHub's `X-GitHub-Event` and `X-Hub-Signature-256` headers, so existing Gitea/Forgejo integrations (Woodpecker, Renovate, chat bots) and Deploy's current registry hook (which accepts `X-Hub-Signature-256`) work unchanged.
- No redirects on delivery (a webhook POST doesn't follow one), and Forge's own `/hooks/` endpoints stay reachable without any access proxy in front, as Deploy's webhook endpoint is (deploy/02-design.md, its webhook section).

### 2.7 Mirrors
- **Push mirrors** to any Git host over HTTPS or SSH, on every push and on a schedule: the GitHub mirror of D105, which keeps the suite's code public on GitHub for open-source access and can run GitHub Actions there (section 3.3).
- **Pull mirrors** from any Git host, on a schedule and by webhook.
- Contributions arriving on the GitHub mirror (pull requests from outside contributors) are brought into Forge as pull requests, keeping the author, and the mirror never accepts direct pushes (to confirm: 10.8).

### 2.8 Import and export (D127)
- **Import** from GitHub, GitLab, Forgejo, Gitea and Bitbucket (Cloud and Data Center): Git with LFS, wiki, labels, milestones, releases with assets, pull requests with reviews and comments, and issues (into Forge's own issues, or into Halite Projects when it's connected; 2.11); authors matched to Forge accounts where they exist, otherwise kept as named guests. One repository or a whole organisation; re-runnable as a pull mirror until the switch. Gitea's MIT-licensed `services/migrations` is the structural reference for the per-host downloaders.
- **Export**, as far as each Git host allows:
  - to Forgejo and Gitea: through their migration API, which can pull from a Gitea-compatible Forge (section 2.10) with pull requests and issues; F3 (Forgejo's Friendly Forge Format) later, as it settles;
  - to GitLab: GitLab's own Gitea importer pulls from Forge's Gitea-compatible API, keeping pull requests and issues;
  - to GitHub and Bitbucket: Git, LFS, releases, and pull requests and issues re-created through their APIs (GitHub and Bitbucket accept no third-party import with original authors and times: the re-created items name the importing account and quote the original author and time);
  - a full **backup export** of a repository or organisation in Forge's own documented format, which Forge imports back with full fidelity.

### 2.9 Package registry (D58, D126, D144)
- **v1:** Maven (the Android AAR and the Gradle plugin under `sh.halite.*`), the SwiftPM registry (source archives) plus **binary targets** as release or generic-package assets fetched by URL and checksum (the SwiftPM registry specification doesn't cover binaries), and **generic** packages.
- **Also in v1 (D144):** Cargo (sparse index), npm, and OCI images (the distribution spec, with its conformance suite) so Deploy can read versions from Forge as from any registry (it lists tags through `GET /v2/<name>/tags/list` with `Link` pages and a Bearer challenge), and the rest of what Forgejo offers. Order to confirm (10.7).
- **Access per package and per repository**, not only per owner: GitHub's packages couldn't grant one repository access to another's (D104), which forced a broad token.
- A package event (webhook) on every publish, so Deploy's auto-deploy (D64) can listen to Forge directly.

### 2.10 API
- Forge's own **JSON API** (`/api/forge/v1`, D135; OpenAPI, versioned, ETags, pagination by cursor), complete enough that everything the web and phone apps do is possible through it (vision §0.4).
- A **Gitea/Forgejo-compatible API surface** at `/api/v1` (D135), where outside tools look for it: the subset that tea, Renovate, Woodpecker, IDE plugins, GitLab's Gitea importer and Forgejo/Gitea migration use (repositories, branches, commits, compare, contents, pull requests and reviews, statuses, releases, tags, webhooks, users and organisations). This is the de facto second standard after GitHub's API; no Git host serves a GitHub-compatible API, and `gh` only talks to GitHub. With it, Deploy (E8-S4, E10) and Projects talk to Forge through the code they already have for Forgejo, instead of a third adapter.
- Health and metrics: `/healthz` and `/metrics` and JSON logs like every app (vision §0.3), so Watch needs nothing special.

### 2.11 Issues (D134)
- **Without Halite Projects, Forge has its own issues, and they're relatively feature-rich** (the owner's words): kinds, labels (scoped), milestones, assignees, Markdown with attachments, comments and reactions, templates, parent and child, dependencies, references from commits and pull requests ("Closes #12" closes on merge), lists with filters in the URL, saved views, a simple board, search, and notifications. Imports from other Git hosts land here.
- **With Projects connected, issues live in Projects and are linked:** Forge shows a repository's Projects tickets where its issues would be, links work both ways (ticket keys in branches, commits and pull requests), and Forge's existing issues move into Projects once, keeping their numbers as references, so nothing lives in two places.
- One data model with Projects where it overlaps (kinds, scoped labels, parent and child, dependencies, milestones), so the move is lossless; the shared parts belong in halite-common, not copied (D129).

### 2.12 Compatibility status (D147)
- **What's compatible is shown, and computed, not written by hand.** The owner's requirement (D147): a compatibility status view lists what Forge is currently compatible with, wherever other platforms might expect compatibility, and it is driven by actual logic, never by hard-coded text.
- *How (the developer's design, accepted by the owner on 2026-12-14: “yes to 0.11.1 and the compatibility plan”, given in the developer's session and relayed by the developer):*
  1. **A compatibility registry in code:** each compatibility feature (Gitea API endpoints, runner protocols, workflow formats, registry formats, import and export) registers next to its implementation; a CI test fails on an undeclared or dangling entry.
  2. **Coverage against pinned upstream specifications** (Gitea's OpenAPI document, the workflow syntaxes): the router and parsers compared with the specification, giving counts and a “not supported yet” list.
  3. **Conformance results:** CI runs the real clients (git, tea, forgejo-runner and act_runner, npm, cargo, docker, Maven, SwiftPM) against a real Forge, and each release embeds the results with the tools' versions and the date. Nothing shows as supported without a passing test; at most “untested”.
  4. **Live state,** such as the connected runners by type and protocol.
  - Served at `GET /api/forge/v1/compatibility` (in the OpenAPI document, D135) and on a **Compatibility** page on the web and the phone, public by default.

## 3. CI (D127)

### 3.1 What runs (D131, D132)
- **Halite's own workflow format is Forge's native format,** "to allow the most flexibility" (the owner's words): it's designed for the suite, including Deploy's stages, chains and gates (below).
- **The other Git hosts' formats run natively, not translated** ("they should be integrated in a native way and avoid translating as it's likely to be less efficient", the owner's words). Each format has its own reader and its own semantics in Forge's CI engine, sharing the job, runner, log, artifact, cache and secret machinery underneath:
  - GitHub Actions YAML (`.github/workflows/` and Forgejo's `.forgejo/workflows/`), including `uses:` actions fetched from GitHub or a configured mirror, matrices, `needs`, reusable workflows, artifacts, caches, services, secrets and variables, environments, and OpenID Connect tokens for cloud deploys;
  - GitLab CI YAML (`.gitlab-ci.yml`), with `include`, `extends`, `rules`, stages, artifacts and caches, evaluated by Forge as GitLab's server does;
  - Bitbucket Pipelines YAML (`bitbucket-pipelines.yml`);
  - Woodpecker YAML, natively as well; Woodpecker itself can also connect to Forge (it supports Gitea-compatible hosts).
- **Pipelines in both Forge and Deploy, without overlap** (the owner's answer to 10.2): both apps can define and run pipelines, and Deploy gets pipelines built in too. When Forge runs **alone**, it has the full set: build, test, release, and its own deploy steps. When Forge and Deploy run **together**, they don't do the same thing twice: pipelines "run through Deploy" (the owner's words), and Forge supplies the code, the events, the runners' jobs it's asked for, and shows the results. How the two split the work without duplicating code, as the developer proposes it (to confirm in Deploy's and Forge's designs):
  - the workflow format and the CI engine (reading every format, scheduling jobs, the runner protocol) live in **halite-common**, so both apps run the same engine and neither copies the other (D129);
  - alone, each app runs the engine itself; together, Forge hands its pipeline runs to Deploy, which runs them on the shared runners (the run graph says "Runs through Halite Deploy", and re-run and cancel stay in Forge: DS47) and reports each run back to Forge as checks;
  - Deploy's existing deploys, chains and gates (D64) become stages of that same pipeline format.

### 3.2 Which runners connect
| Runner | How | Can a third-party server serve it? |
|---|---|---|
| **Forgejo runner / Gitea act_runner** | Their Connect-RPC protocol: 5 calls (register, declare, fetch task, update task, update log), proto files public (MIT) | **Yes**, small and well understood; v1 |
| **Halite's own runner** | The suite's runner protocol (in halite-common); Linux, macOS (the iOS builds and the core's XCFramework, D22, D59, need macOS), Windows later; containers or the host. Part of Fleet's `halite-host` when Fleet runs, and a standalone runner when it doesn't (D133) | Ours; v1 |
| **GitLab Runner** | Its job API (`/api/v4/jobs/request`, trace, artifacts): REST, undocumented, moving to a gRPC Job Router | Technically yes, no one has done it outside GitLab; later |
| **GitHub actions/runner** | GitHub's Actions service and Broker protocol: undocumented, changes without notice (the cache service was replaced in 2025); one unofficial server exists | Only by reverse-engineering, fragile; research item |
| **Bitbucket Pipelines runner** | Bitbucket Cloud only, proprietary, no protocol | **No**; Bitbucket workflow files run on Forge's runners instead |

Any other runner type that becomes possible to serve is added (the owner: "stock forgejo/gitea runners and other runner types if they are available should also be able to connect").

### 3.3 CI elsewhere, results in Forge
- A repository can run its CI on GitHub Actions through its push mirror (D105), on GitLab CI, or on any outside CI, and the results show in Forge as checks on the pull request: through the commit status API (any token) or, on GitHub, check runs read through a **Halite Forge GitHub App** (GitHub lets only apps write check runs; Forge reads them back). This is how the iOS builds can keep running on GitHub's macOS runners until Forge's own macOS runner is ready.
- Forge also sends its own results back to a Git host it mirrors from (statuses on GitHub, GitLab, Bitbucket, Forgejo and Gitea).

### 3.4 Runner security
- Runners register with a one-time token (pattern 10), accepted with a second factor (2.2); each is scoped to an organisation or repository and labelled (OS, architecture, capabilities).
- **Every runner is accepted by a Forge admin with a second factor**, a runner on a Halite Fleet server included (the device key on phones, DM38): Fleet's admin turns Forge's runner on for a server, and Forge's admin accepts which organisation's or repository's jobs it takes (DS49).
- Jobs from forks never see secrets and need a maintainer's approval to run on shared runners; secrets are masked in logs; logs and artifacts expire by policy.
- Each job runs in a fresh container or VM; a runner on the control plane's machine is never the default (Deploy's security model keeps runners off the control plane's server, D4).

## 4. Compatibility summary (D127)
This table is the intent for v1. What Forge is actually compatible with at any time is on its Compatibility page and `GET /api/forge/v1/compatibility`, computed from the code and its tests (D147, 2.12).

| Git host | Runners | Workflow files | Import into Forge | Export from Forge | Mirrors | Status back |
|---|---|---|---|---|---|---|
| GitHub | research (undocumented) | yes | full (API) | Git + re-created PRs and issues | push and pull | statuses; checks via the App |
| GitLab | later (undocumented API) | yes | full (API) | full, via GitLab's Gitea importer | push and pull | statuses |
| Forgejo | **yes** | yes | full | full, via their migration | push and pull | statuses |
| Gitea | **yes** | yes | full | full, via their migration | push and pull | statuses |
| Bitbucket | **impossible** (Cloud-only, proprietary) | yes, natively | full (API) | Git + re-created PRs | push and pull | build statuses |

## 5. Phone app
Forge's phone app (Android and iOS, `halite-forge-mobile`, following the existing `halite-<app>-mobile` repositories (D111) follows the web app (D52): pull requests and reviews (reading diffs, commenting, approving with the device key), checks and their logs, releases, notifications by push (never carrying code or secrets, D20), and approving sensitive actions (pattern 18). Its design comes with the web design.

## 6. How Forge connects to the other apps
| App | Connection (each optional, D44) |
|---|---|
| **Halite ID** | Sign-in (OpenID Connect, roles per app, D24, D25); step-up with `/auth/again` for sensitive actions (D123); `at+jwt` access tokens for API calls between first-party apps (D39). Without ID, Forge's local accounts. |
| **Halite Deploy** | Deploy reads commits and pull requests (E8-S4) and creates release tags (E10) through Forge's Gitea-compatible API with a repository-scoped token; Forge's tag and package events trigger Deploy's versions refresh and auto-deploy (D64); together, pipelines run through Deploy on the shared engine, with no work done twice (3.1); Deploy's deploy results show on Forge's commits and releases; Deploy's changelog fills Forge's release notes (D85, D88). |
| **Halite Projects** | When connected, issues live in Projects (2.11); ticket keys in branches, commits and pull requests link both ways; "Closes VCR-123" closes the ticket on merge; "released in" from the first tag containing the merge (D88). |
| **Halite Watch** | `/healthz`, `/metrics`, JSON logs; CI and deploy markers on timelines. |
| **Halite Dash** | Forge's stats and admin API (D56). |
| **Halite Fleet** | When Fleet runs, the runner is part of `halite-host`, the one program per server for every app that runs work there (D81–D84; named by D106); without Fleet, a standalone runner (D133). |
| **Halite Docs** | Links to code, commits, pull requests and releases; documentation from repositories later. |
| **Mobile core** | The Maven and SwiftPM packages and the XCFramework asset (2.9, D58). |

## 7. What other parts of the suite need first (D128)
- **halite-common `halite-events`:** the suite's signed event format (HMAC-SHA256 over the body with a timestamp, 5-minute window) as a crate, with Gitea/GitHub-style output alongside. Deploy's registry hook (no timestamp, T10) then accepts both.
- **halite-common** web packages for code-heavy pages (diff, file tree, code view, review threads), designed first (section 9).
- **halite-common, CI:** the Halite workflow format, the CI engine with a native reader per Git host's format, and the runner protocol, shared by Forge and Deploy (3.1).
- **halite-common, issues:** the parts of the issue model Forge and Projects share (2.11).
- **Halite Fleet:** the runner inside `halite-host`, with the same code as the standalone runner (3.2).
- **Halite ID:** Forge as a client with its roles; checking whether ID needs anything new (for example, device-key approval of Git operations from the phone).
- **Halite Deploy:** its Gitea-API client (E8-S4, E10) checked against Forge; pipelines built into Deploy on the shared engine, with deploys, chains and gates as stages (3.1).
- **Design:** Forge's accent colour (still free), and the new patterns (section 9).

## 8. Moving the suite's repositories (D125, D105, D111)
- When v1 passes its security review: each repository is created on Forge **with a clean history** (backlog, D111), and GitHub becomes the push mirror (D105).
- What changes with the move, prepared beforehand: the Git URLs in `Cargo.toml` and the pnpm lockfiles (`github:` and `codeload.github.com` sources) and Deploy's source check; the CI workflows (Forge's runners, or GitHub Actions on the mirror reporting back); the packages from GitHub Packages to Forge's registry (D58, D104); the secrets.
- Pull request numbers and links cited across the docs and decisions point at GitHub's history: they stay valid on GitHub's archived history, and the new history on Forge starts fresh (to confirm: 10.9).

## 9. Design (D57, D118)
- The design workspace has no Forge-specific design yet. New: code view, file tree, diff (unified and split), review threads and suggestions, merge box, CI run graph, runner and registry pages, Forge's accent colour.
- Existing approved patterns Forge uses: 06 job status (CI runs and checks), 07 live output (runner logs), 18 approvals (reviews, phone first), 05 not allowed, 16 identity, 03 sign-in, 10 secrets once (tokens, keys, runner registration), 08 and 08b lists and filters, 14 what changed, 15 chains, 20 and 21 release notes, 12 navigation, 13 forms, 19 notifications, 04 and 04b errors, offline and live data.
- The Rust API is built while the design is drawn; no page is built before its design is approved.

## 10. Questions for the owner
Answered by the owner in the developer's session on 2026-12-14 (1, 2, 3 and 6), quoted:
1. **Forge's native workflow format — answered (D131):** "for Halite's own, it should be halite's own format to allow the most flexibility, but allow other formats to integrate seamlessly too. They should be integrated in a native way and avoid translating as it's likely to be less efficient". (The developer had recommended GitHub Actions YAML as native.) See 3.1.
2. **"Forge runs Halite Deploy pipelines" (D127) — answered (D132):** "both are able to define, but the same things should not overlap, for example when the suite is ran with Halite Deploy and Halite Forge together they should integrate well together and have the things run through Deploy, but when Forge is working indepenedently it should still be able to have full support of its functionalities. So Deploy should also have pipelines built into it". See 3.1 for the developer's proposed split (a shared engine in halite-common), to confirm.
3. **The runner program — answered (D133):** "yes it should be a part of Fleet, when Fleet is a part of the running suite, but following the same philosophy that Halite Deploy or Halite Forge should also be able to run indepenedently, they have to work in either scenarios. And yes stock forgejo/gitea runners and other runner types if they are available should also be able to connect". The macOS runner for the iOS builds is a Mac the owner provides, running the standalone runner. Accepting a runner, a Fleet one included, is Forge's admin's step (DS49).
4. **GitHub's runner.** Its protocol is undocumented and changes. Recommendation: v1 runs GitHub Actions workflows on Forge's runners and can hand them to GitHub Actions through the mirror; serving the stock GitHub runner stays a research item, revisited if it settles. *Answered (D145):* as recommended; serving GitHub's own runner is researched later.
5. **Bitbucket's runner** can't be served by anyone (Cloud-only, proprietary). Recommendation: accept "Bitbucket compatible" as running `bitbucket-pipelines.yml` on Forge's runners, plus import, export, mirrors and statuses. *Answered (D146):* as recommended.
6. **Issues in Forge — answered (D134):** "Forge has its own issues when Projects isn't connected, this should still be relatively feature rich, but when Projects connect it should live in Projects and they end up linked". See 2.11.
7. **Registry order after v1's Maven, SwiftPM and generic.** Recommendation: OCI next (Deploy reads images), then Cargo (the suite is Rust), then npm. *Answered (D144):* “All three in v1”: OCI, Cargo and npm join v1 (2.9).
8. **The GitHub mirror and outside contributors.** Recommendation: the mirror is push-only from Forge; outside pull requests on GitHub are imported into Forge (author kept) and answered there, with the GitHub pull request closed by a link. *Answered (D143):* as recommended.
9. **Clean history and old links.** Recommendation: archive each GitHub repository's current history under a new name (`<repo>-history`) before the mirror force-pushes the clean history, so every PR and commit link in the docs keeps working. *Answered (D142):* as recommended.
10. **Where Forge runs.** *Answered (D136, D137):* on the production server next to Halite Deploy and Halite ID, with its own system user and database, and runners never on that server; at `forge.halite.sh`, a DNS-only record to the server, which serves its own HTTPS (Caddy, Let's Encrypt) and runs Forge's SSH server on port 22, so clone links read `git@forge.halite.sh:org/repo.git`; the server's admin SSH moves to 2022 at launch. Cloudflare Spectrum may put Forge behind Cloudflare later. Off-server backups go to Cloudflare R2, encrypted with restic (D138).
11. **Repositories.** *Answered (D136):* `halite-forge` (“halite-forge is fine”), created by the owner; `halite-forge-mobile` for the phone app as proposed, not separately confirmed.
12. **The old repositories on idle disks** (D12's first step): rescue now to private GitHub repositories, to the existing Forgejo, or as a backup until Forge hosts them? (an open row in decisions.md.) *Answered (D141):* an encrypted copy in the off-server backup now (D138), imported into Forge at v1, never on a third-party Git host first.
13. **Full local accounts.** Forge working alone (D44) needs full local accounts (2.2), more than Deploy's single local admin (D17). Recommendation: yes, with the same second-factor rules as Halite ID; when ID is connected, new accounts come from ID and local sign-in can be switched off except for one admin. *Answered (D140):* as recommended.
14. **The shared CI engine** (3.1): the developer's proposal for "no overlap" puts the workflow format, the engine and the runner protocol in halite-common, used by both Forge and Deploy. Recommendation: confirm, since it's what keeps the two apps from building the same thing twice. *Answered (D139):* as recommended.

## 11. Sources (checked 2026-12-13)
- Forgejo/Gitea runner protocol: `gitea.com/gitea/actions-proto-def` (`proto/runner/v1/services.proto`); Forgejo admin and Actions docs (`forgejo.org/docs/latest/admin/actions/`, `…/user/actions/github-actions/`); forgejo-runner's licence change to GPL-3.0-or-later (code.forgejo.org/forgejo/runner PR #773).
- GitHub runner: depot.dev's description of the listener and Broker flow; GitHub's changelog on the 2025 cache service change; GitHub docs on check runs (apps only) and on mirroring.
- GitLab: Runners API docs; the undocumented job API (gitlab-org/gitlab issue 31735); Job Router docs; project import/export docs (NDJSON, version-coupled); mirroring docs (pull mirroring is paid).
- Bitbucket: Atlassian's runner docs and community answers (Cloud-only).
- Migration: Gitea's `services/migrations` (MIT); GitHub Enterprise Importer docs; F3 (code.forgejo.org/limiting-factor/gof3, NLnet).
- Git: gitprotocol-v2 and gitprotocol-http; gitoxide's `crate-status.md` (no server side); russh; the Git LFS batch API spec.
- Packages: Maven repository layout; the SwiftPM registry specification (`swiftlang/swift-package-manager`, `Documentation/PackageRegistry/Registry.md`) and the Swift forums thread on binary targets; Cargo registry index and web API docs; npm registry API; OCI distribution spec 1.1; Forgejo's package types.
- Footprint: YunoHost forum measurements of Forgejo and Gitea; GitLab's requirements and memory-constrained docs.
- The suite's own expectations: decisions.md (D4, D10, D12–D25, D34, D38, D44, D48, D51–D60, D64, D69, D81–D106, D109–D134), vision.md, deploy/ (02-design, 03-security-model, 04-roadmap E8 and E10), id/, projects/01-requirements.md, the design's patterns and `web/apps/release.md`.
