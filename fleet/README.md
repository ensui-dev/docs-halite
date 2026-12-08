# Halite Fleet

One hub for every server, for every app that runs work there. The owner decided on the app on 2026-12-03 as Halite Agent (D81) and named it **Halite Fleet** (D82):
- the web app is at `fleet.halite.sh`;
- the program on each server kept its name, `halite-agent`, at first; it has since been renamed `halite-host` (D106);
- the listener stays where it is, now named `hosts.halite.sh:7443` (formerly `agents.halite.sh`, D106), DNS only.

Fleet takes over Halite Deploy's listener and hosts CA, every server at once, with a way back (D83), and it gets a phone app (D84). Decisions: [../suite/decisions.md](../suite/decisions.md); design: DS32 and DS33 in [../suite/design-system.md](../suite/design-system.md).

**Status (2026-12-07): designed and approved; F1-S1 to F1-S3 are merged, nothing is released yet.** The design handover is `reviews/fleet-handover.md` in the design workspace (fb63678); the owner approved the design on 2026-12-04 (design D32, DS32). Building was to start after halite-deploy #52 to #57 and halite-id #24 merged (D81; reported by the developer); they merged on 2026-12-06 and are in production. **Building has started:** F1-S1 merged on 2026-12-07 as halite-deploy PRs #62 to #65, and F1-S2 merged as PRs #67 and #68 ([04-roadmap-and-stories.md](04-roadmap-and-stories.md)). Fleet comes after the small Halite Deploy API additions and before changelogs (D94). The engineering plan is epic F1: [04-roadmap-and-stories.md](04-roadmap-and-stories.md).

## What the design settles
Checked against the handover and `web/apps/fleet.md` in the design workspace's main:
- **The hub:** Fleet takes over `hosts.halite.sh:7443` and Halite Deploy's hosts CA (D83, D106). Halite Deploy keeps its own listener for setups without Fleet, turned off in production; it's also the way back (`fleet.md`, §1a).
- **Grants,** per app and per project, none by default: "See" (`read`: the server's state and the project's definition, with secrets shown only as "set"), "Run jobs" (`run`: deploy, roll back, status, data copies, the app's own jobs) and "Change the project" (`configure`: that app's admins may change the project's definition). Only Fleet's admins grant, and an app's admins can't widen their own app's grants. Apps are Halite ID clients with Fleet as an audience; Fleet lists them and manages their grants but doesn't create them. No operator role for now.
- **Who changes a project:** by default only Fleet's admins; an app with "Change the project" lets its admins change it too (for example Halite Deploy's admins, in its project editor CD-9). That's the owner's "configurable", with the developer's default.
- **Changing a project:** sent to the server as a signed command, which the server applies and reports back; refused while the server is offline (409 `host_offline`), and a change the server refuses keeps the form (422 `rejected_by_host`). Changes to **what runs** (the script, registry repositories, environment, timeout, the major and by flags, release candidates, data refresh) need a fresh second factor on the web (D100 since narrows what apps can change to the display name, description, images and timeout; the rest of what runs stays on the server), a confirmation that counts for 5 minutes (D99, amending the design's "every time"); on phones, Fleet's app signs the same changes, and revokes, with its device key instead. The description and display name need neither.
- **On the server, root decides:** `halite-host project …` and hand edits of the config file need root, so they need no second factor, and there's no switch to forbid them. Every change is audited, including "Changed on the server by lee (root, command line)" and "Changed in the config file on the server".
- **One central web page,** `fleet.halite.sh`, plus the command line on each server; no port is opened on the servers.
- **Certificates:** an offline server within 14 days of its certificate's expiry is a warning; after it, "Certificate expired while offline".
- **Device keys:** Fleet's own registry on shared code, with endpoints like Halite Deploy's and the verb "change servers" for Halite ID's review link.
- **Accent:** Halite Deploy's teal, with the mark "fl" (DS33).

## Phones
The phone app is designed by the mobile design (`mobile/apps/fleet.md`, a75ba4a) and approved by the owner on 2026-12-04 (the mobile design's DM22, with DS32): parity with every web screen except the move and role changes, which stay on the web; the enrolment command can be copied but not shared; changes to what runs and revokes are signed with the device key; a "Fleet status" widget and quick actions. Halite Deploy's phone app makes no project changes (`fleet.md` §5, ba0971d).

**Notifications (DM21):**
- a server goes offline: to people with "See" on that server; off by default;
- a certificate expires within 14 days: to admins; on by default;
- a project's definition was changed on the server: to that project's admins; on by default;
- a server was revoked: to admins; on by default.

When Fleet is installed, only Fleet notifies about servers. Halite Deploy then shows server states without notifying ("Agent alerts come from Halite Fleet."); without Fleet, it notifies as before.

**Server side** (the developer's answers, recorded in the design workspace's `web/api-notes.md`, 8fdd8cd; planned with F1-S6 and F1-S8):
- push tokens per user and device (FCM and APNs), and a push with no content (`{type, id}`) for each DM21 event, after which the app fetches the details; push sending becomes a shared `halite-common` module, Fleet first;
- Halite Deploy asks Fleet whether a user has a phone registered for Fleet push, keeps the answer about 5 minutes, and skips server alerts for that user while it's true; if it can't reach Fleet, Deploy notifies;
- `GET /api/v1/summary`: servers online, offline, revoked, not enrolled and expiring, filtered to what the caller may see;
- signed actions as Halite Deploy's (nonce, `halite-signed-request-v1`, idempotency key) for revoking, grant changes and what-runs changes.

## Documents
- [Roadmap and stories](04-roadmap-and-stories.md): epic F1, the developer's engineering plan (planned)
