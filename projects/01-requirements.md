# Halite Projects: requirements

Status: **draft for review**, 2026-12-01. Written by the developer from the owner's decisions of the same day (D35–D38); the open questions in section 5 are with the owner. Facts about today's Forgejo backlog were checked against Virtual Clubroom's importer documentation; the server figures were measured by the developer on 2026-12-01.

Replaces Forgejo issues (and what was left of GitHub Projects) for the team's planning and tickets. Decided by the owner on 2026-12-01: tickets, boards, epics and stories, links to Git, plus the missing pieces found below (D35); a one-time import of the Forgejo backlog (D36); the team signs in through Halite ID with roles per project (D37); OVH with PostgreSQL, and Halite CI/CD and Halite ID move to PostgreSQL too (D38).

## 1. What we use today (what the import must carry)
From `vclubroom/vclubroom` on tickets.ensui.dev (314 issues: 21 epics, 79 stories, 214 tasks, E01–E21):
- **Kinds** as labels: `kind/epic`, `kind/story`, `kind/task` (plus bugs and chores created by hand).
- **Hierarchy through dependencies**: an epic depends on its stories, a story on its tasks; the parent can't close before its children.
- **Release milestones**: `v1.0.0` … `v1.3.0`.
- **Scoped labels**: `priority/…`, `track/…`, `layer/…`.
- **Text conventions**: IDs in titles (`E04-S01 · …`), estimates, acceptance criteria and branch names in descriptions.
- **A separate support repository**, `vclubroom/support`, linked to development work (E18-S03).

## 2. First usable version (M1), in daily use before anything else
### Tickets
- One ticket type with a **kind** (epic, story, task, bug, chore; the list is configurable per project), title, Markdown description, status, assignees, labels, priority, estimate, due date, milestone.
- A **key per project**, like `VCR-123`, stable for ever, used in links, commits and branches.
- Comments (Markdown), edits recorded, an **activity history** on each ticket (who changed what, when).
- **Attachments**: images and files in descriptions and comments, with size limits, stored on disk next to the database and in backups.
- **Templates** per kind, e.g. a story with "As a … I want … so that …" and acceptance criteria.

### Planning
- **Parent and child** (epic → story → task) as a real field, not a dependency trick. The parent shows its children's progress, and closing a parent with open children asks first.
- **Dependencies**: blocks / is blocked by, plus "related to". Blocked tickets are shown as such on boards and lists.
- **Milestones / releases** with a date and progress, and a **roadmap** view: milestones on a timeline with their epics.
- **Scoped labels** (`priority/high`): only one per scope on a ticket, like today's priority/track/layer labels.

### Boards and lists
- A **kanban board** per project: columns are statuses, drag to change status (htmx; keyboard alternative), WIP limits optional, swimlanes by epic or assignee.
- A **list view** with filters (kind, status, label, assignee, milestone, text) and sorting; filters live in the URL so they can be bookmarked.
- **Saved views** per person, and shared ones per project ("My open tickets", "v1.2.0 bugs").
- **Bulk edit** from the list (status, milestone, labels, assignee).

### Search
- Full-text search across titles, descriptions and comments (PostgreSQL full-text search), with the filters above, plus jump-to-key (`VCR-123`).

### Links to Git
- Tickets show linked **pull requests, commits and branches** from Forgejo and GitHub, received by **webhook** (signed, as in Halite CI/CD).
- Keys in branch names, commit messages and PR titles link automatically. "Closes VCR-123" in a merged PR moves the ticket to done.
- **Halite CI/CD**: when a release containing a ticket is deployed, the ticket shows "deployed to production in v1.2.0".

### People and notifications
- Sign-in through Halite ID only; app roles per project from Halite ID groups (e.g. viewer, member, maintainer), like CI/CD.
- **@mentions**, **watching** a ticket or project, and an in-app **inbox** of notifications.
- Email notifications: optional; needs mail sending (open question).
- Later: push notifications to the Halite app (its M3).

### For scripts and Claude sessions
- An **HTTP API with personal tokens** (scoped, revocable, audited), so sessions that manage the backlog through Forgejo's API today can use Projects instead.
- **Export** of a project (JSON plus Markdown) as a way out and an extra backup.

### Import
- A one-time importer from Forgejo (`vclubroom/vclubroom` first): issues, comments, labels (scoped labels kept), milestones, open/closed state, authors mapped to Halite ID accounts by login. Epic/story/task dependencies become parent/child; the remaining dependencies stay dependencies. Issue numbers are kept (`#57` → `VCR-57`). Idempotent, with a dry run, like the current importer.

### Quality bar (as for the other apps)
- axum + Maud + htmx, no build step; CSP as in halite-ui; works on a phone; keyboard shortcuts (`c` new ticket, `/` search, `g b` board).
- Audit log, backups, a runbook, a security review against its own threat table, a fuzzed Markdown and webhook-parsing surface.

## 3. Later (not M1)
Sprints/iterations with burndown; time tracking; custom fields; automation rules ("when the PR merges, move to review"); public or guest access (support tickets from club members: see open question 1); a Halite Docs link once Docs exists.

## 4. PostgreSQL
Projects runs on PostgreSQL, and Halite CI/CD and Halite ID move to it (D38). The plan for the whole suite is in [../suite/postgresql.md](../suite/postgresql.md).

## 5. Open questions for the owner
1. **Support tickets**: also import `vclubroom/support`, and should outside people (club members) ever file tickets in Projects (guest access), or does support stay in Forgejo?
2. **Ticket keys**: per-project keys like `VCR-123` (recommended), or plain numbers?
3. **After the import**: switch Forgejo issues off for `vclubroom/vclubroom` (read-only), so there's one source of truth?
4. **Email notifications** in M1 (needs an SMTP account), or in-app only at first?
5. **Order**: move CI/CD and ID to Postgres before building Projects (one stack from the start, recommended), or build Projects on Postgres first and move the other two afterwards?
