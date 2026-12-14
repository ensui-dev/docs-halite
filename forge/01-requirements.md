# Halite Forge: requirements

Status: **draft for review**, 2026-12-14. Written by the developer from the owner's decisions of 2026-12-13 (D125–D129), a survey of what the rest of the suite already expects from a Git host, and research into the other Git hosts' runner, webhook, migration and package protocols (sources in section 11). Open questions for the owner are in section 10; nothing here is decided beyond D125–D129 and the decisions it cites.

Halite Forge replaces Forgejo and GitHub for the suite's code (vision §0.2): Git hosting, code browsing, pull requests and reviews, releases, CI, and a package registry. It's first in the order (D128), and the repositories move to it once, when v1 has passed its security review (D125).

**Words.** "Forge" only ever means Halite Forge. GitHub, GitLab, Forgejo, Gitea and Bitbucket as a group are "Git hosts" (the owner's naming decision through the design, 2026-12-13).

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
- **Compatible with every major Git host, as far as each one allows (D127).** Section 4 sets out, per Git host, what's possible: some protocols are open, some are undocumented, and Bitbucket's runners can't be served by anyone else at all. Where a stock runner can't connect, Forge still runs that host's workflow files on its own runners.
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
- **Accounts:** local accounts with passwords and a second factor (authenticator codes, passkeys and security keys, recovery codes), as Deploy has (D17); and, when configured, **sign-in through Halite ID** (OpenID Connect, PKCE), linking by login and never by email (D25), with access only for people who have a role for Forge (D24). Logins follow ID's rule: a–z, 0–9 and `-`, 1–39 characters.
- **Organisations and teams**, with roles per organisation and per repository (read, triage, write, maintain, admin), and an owner role above admins (D34).
- **SSH keys, signing keys, personal access tokens** with scopes and an expiry; **repository-scoped tokens** (read, or read and tag-create) for CI and for Deploy's Release (E10 R-1); **deploy keys** per repository. Every token is shown once (design pattern 10).
- **Second factor for sensitive actions** as across the suite (D99, D123; pattern 02): within the last 5 minutes on the web, a device-key signature on phones. At least: deleting or transferring a repository, changing protected-branch rules, creating admin tokens, adding an organisation owner, accepting a runner registration.
- **Audit log** of every permission, setting, token, key and protection change, insert-only (halite-audit).

### 2.3 Code browsing
- Files and folders at any branch, tag or commit; syntax highlighting; Markdown, images, PDFs; rendered README; blame; history per file and folder; raw and download.
- Commits, branches, tags, compare between any two refs; search within a repository (file names and code), then across repositories.
- Fast on big repositories: listing a folder and showing a file stay under the suite's response-time budget on a repository the size of the largest one we have (to measure).

### 2.4 Pull requests and reviews
- Pull requests from branches and from forks; draft; title, Markdown description, labels, assignees, reviewers (people and teams), linked work items (Halite Projects keys like `VCR-123`, or Forge's own, see 10.6).
- **The diff**: unified and split, per file, with whitespace options, rename detection, large-file and generated-file folding, "viewed" marks, and changes since your last review.
- **Reviews**: comments on lines and ranges, threads that resolve, suggestions that apply as commits, approve or request changes; required reviewers and code owners (`CODEOWNERS`).
- **Checks**: CI runs (section 3) and outside statuses (commit status API) on the head commit, required checks blocking the merge; logs one click away (pattern 07).
- **Merge**: the repository's allowed methods, a merge queue later; auto-merge when checks pass.
- Notifications (web, email, phone push) for review requests, mentions, check failures.

### 2.5 Tags and releases
- Releases on tags, with Markdown notes and **assets** (downloadable by URL with a checksum, anonymously for public repositories, with a token otherwise: what SwiftPM's binary targets and today's `fetch-core.sh` need).
- Tag creation through the API by a repository-scoped token, for Deploy's Release (D124, E10-S3), with the same "never moved, never reused" rule.
- Release notes can come from Halite Deploy's changelog when it's connected (D85, D88); without Deploy, Forge drafts them from merged pull requests.

### 2.6 Webhooks and events
- **Signed webhooks** for push, tag, pull request (opened, updated, merged, closed), review, check, release and package events, per repository and per organisation, with delivery history and redelivery.
- **Payload formats:** the suite's own event format (signed, with a timestamp, refused when older than 5 minutes: the format the E8 changelog work set), **plus** Gitea-shaped payloads with both `X-Gitea-Event` and GitHub's `X-GitHub-Event` and `X-Hub-Signature-256` headers, so existing Gitea/Forgejo integrations (Woodpecker, Renovate, chat bots) and Deploy's current registry hook (which accepts `X-Hub-Signature-256`) work unchanged.
- No redirects on delivery; webhook endpoints stay reachable without any access proxy in front (Deploy's D14 rule applies to Forge's own `/hooks/` too).

### 2.7 Mirrors
- **Push mirrors** to any Git host over HTTPS or SSH, on every push and on a schedule: the GitHub mirror of D105, which keeps the suite's code public on GitHub for open-source access and can run GitHub Actions there (section 3.3).
- **Pull mirrors** from any Git host, on a schedule and by webhook.
- Contributions arriving on the GitHub mirror (pull requests from outside contributors) are brought into Forge as pull requests, keeping the author, and the mirror never accepts direct pushes (to confirm: 10.8).

### 2.8 Import and export (D127)
- **Import** from GitHub, GitLab, Forgejo, Gitea and Bitbucket (Cloud and Data Center): Git with LFS, wiki, labels, milestones, releases with assets, pull requests with reviews and comments, and issues where Forge or Halite Projects takes them (10.6); authors matched to Forge accounts where they exist, otherwise kept as named guests. One repository or a whole organisation; re-runnable as a pull mirror until the switch. Gitea's MIT-licensed `services/migrations` is the structural reference for the per-host downloaders.
- **Export**, as far as each Git host allows:
  - to Forgejo and Gitea: through their migration API, which can pull from a Gitea-compatible Forge (section 2.10) with pull requests and issues; F3 (Forgejo's Friendly Forge Format) later, as it settles;
  - to GitLab: GitLab's own Gitea importer pulls from Forge's Gitea-compatible API, keeping pull requests and issues;
  - to GitHub and Bitbucket: Git, LFS, releases, and pull requests and issues re-created through their APIs (GitHub and Bitbucket accept no third-party import with original authors and times: the re-created items name the importing account and quote the original author and time);
  - a full **backup export** of a repository or organisation in Forge's own documented format, which Forge imports back with full fidelity.

### 2.9 Package registry (D58, D126)
- **v1:** Maven (the Android AAR and the Gradle plugin under `sh.halite.*`), the SwiftPM registry (source archives) plus **binary targets** as release or generic-package assets fetched by URL and checksum (the SwiftPM registry specification doesn't cover binaries), and **generic** packages.
- Then Cargo (sparse index), npm, OCI images (the distribution spec, with its conformance suite) so Deploy can read versions from Forge as from any registry (it lists tags through `GET /v2/<name>/tags/list` with `Link` pages and a Bearer challenge), and the rest of what Forgejo offers. Order to confirm (10.7).
- **Access per package and per repository**, not only per owner: GitHub's packages couldn't grant one repository access to another's (D104), which forced a broad token.
- A package event (webhook) on every publish, so Deploy's auto-deploy (D64) can listen to Forge directly.

### 2.10 API
- Forge's own **JSON API** (`/api/v1`, OpenAPI, versioned, ETags, pagination by cursor), complete enough that everything the web and phone apps do is possible through it (vision §0.4).
- A **Gitea/Forgejo-compatible API surface**: the subset that tea, Renovate, Woodpecker, IDE plugins, GitLab's Gitea importer and Forgejo/Gitea migration use (repositories, branches, commits, compare, contents, pull requests and reviews, statuses, releases, tags, webhooks, users and organisations). This is the de facto second standard after GitHub's API; no Git host serves a GitHub-compatible API, and `gh` only talks to GitHub. With it, Deploy (E8-S4, E10) and Projects talk to Forge through the code they already have for Forgejo, instead of a third adapter.
- Health and metrics: `/healthz` and `/metrics` and JSON logs like every app (vision §0.3), so Watch needs nothing special.

## 3. CI (D127)

### 3.1 What runs
- **Workflow files from every major Git host**, on Forge's runners:
  - GitHub Actions YAML (`.github/workflows/` and Forgejo's `.forgejo/workflows/`), including `uses:` actions fetched from GitHub or a configured mirror, matrices, `needs`, reusable workflows, artifacts, caches, services, secrets and variables, environments, and OpenID Connect tokens for cloud deploys;
  - GitLab CI YAML (`.gitlab-ci.yml`), with `include`, `extends`, `rules`, stages, artifacts and caches, expanded by Forge as GitLab's server does;
  - Bitbucket Pipelines YAML (`bitbucket-pipelines.yml`), translated to Forge's job model;
  - Woodpecker YAML, through Woodpecker itself connecting to Forge (it supports Gitea-compatible hosts).
- **Halite Deploy pipelines** (D127): Forge runs pipelines defined in Halite Deploy, as a runner pool Deploy can use, and hands a built release to Deploy for CD (tag → build → Deploy's chain). Deploy has no pipeline format yet; what "run Halite Deploy pipelines" means precisely is question 10.2.
- One native format is needed for Forge's own features (10.1).

### 3.2 Which runners connect
| Runner | How | Can a third-party server serve it? |
|---|---|---|
| **Forgejo runner / Gitea act_runner** | Their Connect-RPC protocol: 5 calls (register, declare, fetch task, update task, update log), proto files public (MIT) | **Yes**, small and well understood; v1 |
| **Halite's own runner** | Forge's own protocol; Linux, macOS (the iOS builds and the core's XCFramework, D22, D59, need macOS), Windows later; containers or the host | Ours; v1 (10.3: its own program or part of `halite-host`) |
| **GitLab Runner** | Its job API (`/api/v4/jobs/request`, trace, artifacts): REST, undocumented, moving to a gRPC Job Router | Technically yes, no one has done it outside GitLab; later |
| **GitHub actions/runner** | GitHub's Actions service and Broker protocol: undocumented, changes without notice (the cache service was replaced in 2025); one unofficial server exists | Only by reverse-engineering, fragile; research item |
| **Bitbucket Pipelines runner** | Bitbucket Cloud only, proprietary, no protocol | **No**; Bitbucket workflow files run on Forge's runners instead |

### 3.3 CI elsewhere, results in Forge
- A repository can run its CI on GitHub Actions through its push mirror (D105), on GitLab CI, or on any outside CI, and the results show in Forge as checks on the pull request: through the commit status API (any token) or, on GitHub, check runs read through a **Halite Forge GitHub App** (GitHub lets only apps write check runs; Forge reads them back). This is how the iOS builds can keep running on GitHub's macOS runners until Forge's own macOS runner is ready.
- Forge also sends its own results back to a Git host it mirrors from (statuses on GitHub, GitLab, Bitbucket, Forgejo and Gitea).

### 3.4 Runner security
- Runners register with a one-time token (pattern 10), accepted with a second factor (2.2); each is scoped to an organisation or repository and labelled (OS, architecture, capabilities).
- Jobs from forks never see secrets and need a maintainer's approval to run on shared runners; secrets are masked in logs; logs and artifacts expire by policy.
- Each job runs in a fresh container or VM; a runner on the control plane's machine is never the default (Deploy's security model keeps runners off the control plane's server, D4).

## 4. Compatibility summary (D127)
| Git host | Runners | Workflow files | Import into Forge | Export from Forge | Mirrors | Status back |
|---|---|---|---|---|---|---|
| GitHub | research (undocumented) | yes | full (API) | Git + re-created PRs and issues | push and pull | statuses; checks via the App |
| GitLab | later (undocumented API) | yes | full (API) | full, via GitLab's Gitea importer | push and pull | statuses |
| Forgejo | **yes** | yes | full | full, via their migration | push and pull | statuses |
| Gitea | **yes** | yes | full | full, via their migration | push and pull | statuses |
| Bitbucket | **impossible** (Cloud-only, proprietary) | yes, translated | full (API) | Git + re-created PRs | push and pull | build statuses |

## 5. Phone app
Forge's phone app (Android and iOS, `halite-forge-mobile` by D109's naming) follows the web app (D52): pull requests and reviews (reading diffs, commenting, approving with the device key), checks and their logs, releases, notifications by push (never carrying code or secrets, D20), and approving sensitive actions (pattern 18). Its design comes with the web design.

## 6. How Forge connects to the other apps
| App | Connection (each optional, D44) |
|---|---|
| **Halite ID** | Sign-in (OpenID Connect, roles per app, D24, D25); step-up with `/auth/again` for sensitive actions (D123); `at+jwt` access tokens for API calls between first-party apps (D39). Without ID, Forge's local accounts. |
| **Halite Deploy** | Deploy reads commits and pull requests (E8-S4) and creates release tags (E10) through Forge's Gitea-compatible API with a repository-scoped token; Forge's tag and package events trigger Deploy's versions refresh and auto-deploy (D64); Forge runs Deploy's pipelines (3.1); Deploy's deploy results show on Forge's commits and releases; Deploy's changelog fills Forge's release notes (D85, D88). |
| **Halite Projects** | Ticket keys in branches, commits and pull requests link both ways; "Closes VCR-123" closes the ticket on merge; "released in" from the first tag containing the merge (D88). |
| **Halite Watch** | `/healthz`, `/metrics`, JSON logs; CI and deploy markers on timelines. |
| **Halite Dash** | Forge's stats and admin API (D56). |
| **Halite Fleet** | Whether Forge's runners run through `halite-host`, the one program per server for every app that runs work there (D81–D84): question 10.3. |
| **Halite Docs** | Links to code, commits, pull requests and releases; documentation from repositories later. |
| **Mobile core** | The Maven and SwiftPM packages and the XCFramework asset (2.9, D58). |

## 7. What other parts of the suite need first (D128)
- **halite-common `halite-events`:** the suite's signed event format (HMAC-SHA256 over the body with a timestamp, 5-minute window) as a crate, with Gitea/GitHub-style output alongside. Deploy's registry hook (no timestamp, T10) then accepts both.
- **halite-common** web packages for code-heavy pages (diff, file tree, code view, review threads), designed first (section 9).
- **Halite ID:** Forge as a client with its roles; checking whether ID needs anything new (for example, device-key approval of Git operations from the phone).
- **Halite Deploy:** its Gitea-API client (E8-S4, E10) checked against Forge; its pipeline definition (10.2).
- **Design:** Forge's accent colour (still free), and the new patterns (section 9).

## 8. Moving the suite's repositories (D125, D105, D111)
- When v1 passes its security review: each repository is created on Forge **with a clean history** (backlog, D111), and GitHub becomes the push mirror (D105).
- What changes with the move, prepared beforehand: the Git URLs in `Cargo.toml` and the pnpm lockfiles (`github:` and `codeload.github.com` sources) and Deploy's source check; the CI workflows (Forge's runners, or GitHub Actions on the mirror reporting back); the packages from GitHub Packages to Forge's registry (D58, D104); the secrets.
- Pull request numbers and links cited across the docs and decisions point at GitHub's history: they stay valid on GitHub's archived history, and the new history on Forge starts fresh (to confirm: 10.9).

## 9. Design (D57, D118)
- The design workspace has no Forge-specific design yet. New: code view, file tree, diff (unified and split), review threads and suggestions, merge box, CI run graph, runner and registry pages, Forge's accent colour.
- Existing approved patterns Forge uses: 06 job status (CI runs and checks), 07 live output (runner logs), 18 approvals (reviews, phone first), 05 not allowed, 16 identity, 03 sign-in, 10 secrets once (tokens, keys, runner registration), 08 and 08b lists and filters, 14 what changed, 15 chains, 20 and 21 release notes, 12 navigation, 13 forms, 19 notifications, 04 and 04b errors, offline and live data.
- The Rust API is built while the design is drawn; no page is built before its design is approved.

## 10. Open questions for the owner
1. **Forge's native workflow format.** Recommendation: **GitHub Actions YAML is Forge's native format**, since it has by far the most actions and examples, Forgejo and Gitea already use it, and the suite's workflows are written in it; GitLab, Bitbucket and Woodpecker files run through translation. The alternative is a new Halite format, translated to and from all of them.
2. **"Forge runs Halite Deploy pipelines" (D127).** Deploy has deploys and chains, not pipelines. Recommendation: Deploy owns the **pipeline definition** (build, test, release, deploy, with its chains and gates); Forge's runners execute the build and test stages of it like any other workflow, and hand the release to Deploy for CD. Deploy keeps its own runners too, so it works without Forge (D44).
3. **The runner program.** Recommendation: **one Halite runner, built into `halite-host`** (Fleet's one program per server, D81) for servers, and the same code as a standalone `halite-runner` for machines that aren't Fleet servers (this Mac as the macOS runner). The stock Forgejo and Gitea runners connect too.
4. **GitHub's runner.** Its protocol is undocumented and changes. Recommendation: v1 runs GitHub Actions workflows on Forge's runners and can hand them to GitHub Actions through the mirror; serving the stock GitHub runner stays a research item, revisited if it settles.
5. **Bitbucket's runner** can't be served by anyone (Cloud-only, proprietary). Recommendation: accept "Bitbucket compatible" as running `bitbucket-pipelines.yml` on Forge's runners, plus import, export, mirrors and statuses.
6. **Issues in Forge.** Tickets are Halite Projects' job (D35), but under D44 Forge alone needs somewhere for issues (and imports carry them). Options: (a) Forge has simple issues of its own, and hands them to Projects when it's connected; (b) Forge has no issues, and an import without Projects keeps them only in the backup export. Recommendation: (a).
7. **Registry order after v1's Maven, SwiftPM and generic.** Recommendation: OCI next (Deploy reads images), then Cargo (the suite is Rust), then npm.
8. **The GitHub mirror and outside contributors.** Recommendation: the mirror is push-only from Forge; outside pull requests on GitHub are imported into Forge (author kept) and answered there, with the GitHub pull request closed by a link.
9. **Clean history and old links.** Recommendation: archive each GitHub repository's current history under a new name (`<repo>-history`) before the mirror force-pushes the clean history, so every PR and commit link in the docs keeps working.
10. **Where Forge runs.** Its own server, or the OVH server that runs Halite ID and Deploy (it has PostgreSQL already)? And `forge.halite.sh` (D69's pattern)? Recommendation: its own server, since Forge holds all the code and runs CI traffic, with the runners on separate machines (D4).
11. **Repositories.** `halite-forge` and `halite-forge-mobile`, created by the owner when the plan is approved.
12. **The old repositories on idle disks** (D12's first step): rescue now to private GitHub repositories, to the existing Forgejo, or as a backup until Forge hosts them? (an open row in decisions.md.)

## 11. Sources (checked 2026-12-13)
- Forgejo/Gitea runner protocol: `gitea.com/gitea/actions-proto-def` (`proto/runner/v1/services.proto`); Forgejo admin and Actions docs (`forgejo.org/docs/latest/admin/actions/`, `…/user/actions/github-actions/`); forgejo-runner's licence change to GPL-3.0-or-later (code.forgejo.org/forgejo/runner PR #773).
- GitHub runner: depot.dev's description of the listener and Broker flow; GitHub's changelog on the 2025 cache service change; GitHub docs on check runs (apps only) and on mirroring.
- GitLab: Runners API docs; the undocumented job API (gitlab-org/gitlab issue 31735); Job Router docs; project import/export docs (NDJSON, version-coupled); mirroring docs (pull mirroring is paid).
- Bitbucket: Atlassian's runner docs and community answers (Cloud-only).
- Migration: Gitea's `services/migrations` (MIT); GitHub Enterprise Importer docs; F3 (code.forgejo.org/limiting-factor/gof3, NLnet).
- Git: gitprotocol-v2 and gitprotocol-http; gitoxide's `crate-status.md` (no server side); russh; the Git LFS batch API spec.
- Packages: Maven repository layout; the SwiftPM registry specification (`swiftlang/swift-package-manager`, `Documentation/PackageRegistry/Registry.md`) and the Swift forums thread on binary targets; Cargo registry index and web API docs; npm registry API; OCI distribution spec 1.1; Forgejo's package types.
- Footprint: YunoHost forum measurements of Forgejo and Gitea; GitLab's requirements and memory-constrained docs.
- The suite's own expectations: decisions.md (D4, D10, D12–D25, D34, D38, D44, D48, D51–D60, D64, D69, D81–D105, D109–D129), vision.md, deploy/ (02-design, 03-security-model, 04-roadmap E8 and E10), id/, projects/01-requirements.md, the design's patterns and `web/apps/release.md`.
