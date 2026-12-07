# 4. Roadmap and stories

Status: **planned**. This is the developer's engineering plan, reported on 2026-12-04 after the design handover and confirmed as current on 2026-12-06 ([README.md](README.md)). None of it is built. It was to start after halite-deploy #52 to #57 and halite-id #24 merged, which they did on 2026-12-06.

## 4.1 Epics

| Epic | Goal | Order |
|---|---|---|
| **F1 Halite Fleet** (D81–D84) | projects defined on the agent; a hub, Halite Fleet, that manages every agent for every app, with grants per app; Halite Deploy becomes one of its clients; existing setups move over | after halite-deploy #52 to #57 and halite-id #24 (merged on 2026-12-06) |

## 4.2 Stories

### F1 Halite Fleet (planned)
- **F1-S1 Projects on the agent** (*first part merged:* halite-deploy PR #62, below). The agent's `[[project]]` gains images (up to 10), a description and a display name, all reported in the hello. New commands `halite-agent project add|set|remove|list`: each checks first, writes atomically and reloads. SIGHUP reloads the config, checking it first and keeping the old one if the new one is invalid. Halite Deploy reads a project's images from the hello.
  - **F1-S1a** (merged on 2026-12-07 as halite-deploy PR #62, d571f42: 7e5ee86, and ed40037 for the audit; not yet released). Checked against the pull request:
    - the agent's `[[project]]` gains `images` (up to 10 registry repositories), `display_name` and `description`, checked when the config loads and reported in the hello as `definitions`, which carry only those fields and the project's name, never scripts, environments or flags;
    - the protocol leaves `definitions` out when empty, so v0.6.0 control planes still accept new agents that define nothing; upgrade the control plane before agents that use the new keys;
    - Halite Deploy keeps the definitions per agent (migration 0011), reads a project's versions from the agent's repositories when it lists any, and drops definitions for projects the agent doesn't also list; the project page shows the display name, the description and "Defined in <server>'s agent config.", and `/api/v1` projects carried `images_from: "agent" | "deploy"` (replaced by `pending_images` in PR #63, below);
    - every change to where a project's versions are read from is audited as `agent.images` (actor `agent:<name>`), with the old and new repositories.
    - **Security point (raised in the pull request):** registry credentials are stored per registry host, not per repository, so whoever controls a server's agent config can point a project at any repository those credentials can read, and its version tags then show on the project, to anyone who can see it. It doesn't widen what can be deployed (the server's own script decides that, and the same person controls it), and it's audited and shown. **Decided on 2026-12-07 (D97):** an admin approves. While an agent's list differs from the project's stored one, Deploy keeps reading the stored repositories, and the agent's list waits until an admin accepts it (on the project page or through the API), which is audited. Not part of #62: it's in review as halite-deploy PR #63 (b95a6f1, on main d571f42; not yet merged). Checked against that pull request:
      - an agent's list that differs from the project's own no longer replaces it: Deploy keeps reading the project's own repositories and shows the agent's list as pending, on the project page (with a note that its tags would be visible to everyone who can see the project) and in `/api/v1` as `pending_images`, which **replaces #62's `images_from`** (neither is in a release yet); the page's "Defined in <server>'s agent config." goes;
      - an admin accepts it with the project page's button (as built in #63's first version, an admin session and the CSRF token only; **decided on 2026-12-07 (D98):** a fresh second factor, as for revoking, now built as 01f3754 on #63; its page doesn't yet follow the approved CD-4 design, see D98) or `POST /api/v1/projects/{name}/images/accept` with `{"images": […]}`, signed with a device key; the list must match exactly what was shown, otherwise 409 `images_changed`; accepting is audited as `project.images.accept`, and each change to an agent's list stays audited as `agent.images`;
      - migration 0011 is unchanged, so databases that already applied it still start.
  - **F1-S1b** (in review as halite-deploy PR #64, b342689, stacked on PR #63, to be rebased onto D98's commit; not yet merged). Checked against the pull request:
    - on SIGHUP (`systemctl reload`) the agent loads its config again; if it's valid, it replaces its projects and says hello again with them, so Halite Deploy sees new projects, images, display names and descriptions without a restart; running jobs keep the settings they started with;
    - a config that doesn't load, or that changes `[server]` or `state_dir` (both need a restart), is refused: the reason is logged and the current projects stay;
    - the unit file's `ExecReload` runs `halite-agent check` on the same config as `ExecStart`, then sends SIGHUP, so a bad config makes `systemctl reload` fail visibly and changes nothing. Servers that install the new unit file need `systemctl daemon-reload` first; until then `systemctl reload` fails with "Job type reload is not applicable" and nothing changes;
    - with D97 (PR #63), images a reloaded config lists still wait for an admin to accept them.
    - *Next part:* F1-S1c, `halite-agent project add|set|remove|list`.
- **F1-S2 Changing a project from an app** (agent and protocol). A "change project" command, which the agent applies and reports back; refused while the agent is offline. Changing what runs needs the second factor on the web, or a device key on phones; the description and display name don't.
- **F1-S3 Halite Deploy's project editor (CD-9),** through Deploy's own agent listener, as far as `fleet.md` describes it: Deploy on its own (D44), or while Fleet is bypassed (the way back, D83), with the same rules as Fleet. Nothing beyond that is decided.
- **F1-S4 Shared crates in halite-common** for the agents' CA, enrolment, the agent listener and device keys, moved there from Halite Deploy.
- **F1-S5 The hub, in a new repository `halite-fleet`** (the owner creates it). It takes over `agents.halite.sh:7443` (D82, D83) and has the listener, enrolment, agents, certificates (a warning 14 days before expiry, and "expired while offline"), sign-in through Halite ID, and the screens FL-1 to FL-14 at `fleet.halite.sh`.
- **F1-S6 Grants and the API for apps.** Grants per app and per project (read, run, configure; none by default), and an API for apps, with Halite Deploy as a client of Fleet.
- **F1-S7 The move** (D83). Existing agents move to Fleet with their certificates kept, every server at once. Export and import, with hand-over markers both ways (decided on 2026-12-04, D83). The installer and the production cutover each need the owner's OK.
- **F1-S8 Device keys and phone notifications.** Fleet's own device-key registry (shared code, endpoints like Halite Deploy's, the verb "change servers"). Phone notifications as in DM21, with only Fleet notifying about agents when it's installed; push as a shared `halite-common` module; `GET /api/v1/summary`; the errors `agent_offline` (409) and `rejected_by_agent` (422) ([README.md](README.md), "Phones"). The phone app's design is done (the mobile design, DM21).

**Device keys:** each app has its own device-key registry, built on shared code, so every app stays standalone (D44).
