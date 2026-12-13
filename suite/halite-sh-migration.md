# Moving to halite.sh and renaming Halite CI/CD to Halite Deploy

The plan for decisions D69 (the domain `halite.sh`) and D70 (the rename to Halite Deploy), written by the developer on 2026-12-03. **Status: the cutover was done on 2026-12-03, about 09:11–09:14 UTC** (sections 1 to 3, steps 1 to 3, by the developer with the owner's OK; the records are in [../id/deployments/production.md](../id/deployments/production.md) and [../deploy/deployments/production.md](../deploy/deployments/production.md)). The redirects (step 4), removing the old client and groups (step 5) and the phone app's client (step 6) followed the same day. **Still to do:** the Hetzner agent (step 7) and the cleanup (section 4). Each step on production needs the owner's OK at that moment. The DNSSEC and webhook steps were added at the documentation review's suggestion.

Done so far:
- The repositories `halite-cicd` → `halite-deploy` and `halite-cicd-mobile` → `halite-deploy-mobile` were renamed on 2026-12-03 (D70).
- The phone core points at the new names (halite-core-mobile PR #18, commit 5c1173f; [../mobile/01-core-plan.md](../mobile/01-core-plan.md)).

## What production has today
Checked read-only by the developer on 2026-12-03:
- **Halite ID clients:** one, `halite-cicd` (confidential, first-party).
- **Halite ID groups:** `cicd-admins` (1 member), `cicd-deployers` and `cicd-viewers` (0 each).
- **Passkeys:** none registered, so the change of relying party ID (D69) costs nothing.
- **Agents:** one, `vclubroom-prod` on Virtual Clubroom's Hetzner server.
- **Databases:** `halite_cicd` and `halite_id`.
- **Addresses:** Halite ID at `halite-id.ensui.dev`, Halite CI/CD at `halite-cicd.ensui.dev`, agents at `halite-agents.ensui.dev:7443`.

## 1. Code (no change to production)
**halite-deploy:** merged on 2026-12-03 as halite-deploy PR #50, after the E7 stack; released in v0.5.0, tagged on 2026-12-03 on bf797c1 (version bump PR #51) and published the same day with verified checksums.
- **Names:**
  - crates `halite-cicd` → `halite-deploy` and `halite-cicd-proto` → `halite-deploy-proto`; `halite-agent` keeps its name;
  - the binary `halite-deploy`, and "Halite Deploy" in the interface.
- **Packaging:**
  - the units `halite-deploy.service` and `halite-deploy-backup.service`/`.timer`;
  - the user and group `halite-deploy`;
  - `/etc/halite-deploy` and `/var/lib/halite-deploy`;
  - `install-deploy.sh`, with release archives named `halite-deploy-*`.
- **Database:** the default name `halite_deploy`, with the login role `halite-deploy` (the system user's name, for peer authentication) and the owner role `halite_deploy_owner` (in `db-setup-sql` and `db-protect-sql`).
- **Moving an existing install:** a one-time step in `install-deploy.sh`. It runs only when `/etc/halite-cicd` exists and `/etc/halite-deploy` doesn't. It:
  1. stops and disables the old units;
  2. takes a backup;
  3. closes the database's connections, then renames the database and both roles in a single transaction (`ALTER … RENAME`; fix a076b03, part of PR #50). The roles log in by peer authentication with no password, so a rename can't break one;
  4. renames the system user and group;
  5. moves `/etc` and `/var/lib`;
  6. rewrites `database_url` and `data_dir` in `config.toml`, keeping the old file as `config.toml.before-rename`;
  7. installs the new units.

  It was rehearsed in a throwaway Debian 13 container, never on production: a v0.4.0 install, then the new installer, with the users, the agent, the audit log and the backups intact afterwards, and a second run that changed nothing (reported by the developer).
- **Agent listener certificate:** a new optional setting, `[agents] aliases = ["halite-agents.ensui.dev"]`, adds extra names to the listener certificate. The CA stays the same, so agents keep their pinned CA and their certificates. Only each agent's `server.address` changes, at its own pace. The CA's common name ("Halite CI/CD agents CA …") stays as it is: it's inside the pinned CA and only cosmetic.
- **Halite ID groups in the config:** the role mapping follows the new names, `deploy-admins`, `deploy-deployers` and `deploy-viewers`.
- **Release:** Halite Deploy v0.5.0 holds E7-S1 to E7-S4a plus the rename.

**halite-id:** no code change, because the domain is configuration (`public_url`). Its doc comments, help text, example config, installer hint and test data use the Halite Deploy names (halite-id PR #23, merged on 2026-12-03, released in Halite ID v0.6.0 on 2026-12-06). Because the installer's closing hint changed, `install-id.sh` is no longer byte-identical to v0.5.0's; expect that difference at the next deploy's installer comparison.

**halite-common:** names in doc comments, examples and tests only (halite-common PR #11, merged on 2026-12-03); no release needed.

## 2. The owner's steps before the cutover
1. Add the `halite.sh` zone to Cloudflare, then switch its nameservers at Namecheap to the two Cloudflare names. Wait until the zone is "Active". If DNSSEC is on at Namecheap, turn it off before switching, or the zone stops resolving. Turn it on again in Cloudflare afterwards.
2. In the "halite" tunnel, add the public hostnames `id.halite.sh` → `http://127.0.0.1:8081` and `deploy.halite.sh` → `http://127.0.0.1:8080`. The old hostnames stay for now.
3. DNS: `agents.halite.sh`, A and AAAA records with the OVH server's addresses, **DNS only** (grey cloud: agents use mutual TLS directly, not through Cloudflare).
4. "Check now" (E7-S4a) holds a request open for up to 75 s, under Cloudflare's 100 s limit. That's the same on the new zone.

## 3. Cutover on OVH
One window, with about 15 minutes in which nobody can sign in. Before it, Halite ID v0.5.0 is already deployed under the old name (D66).
1. **Back up both apps** (`systemctl start halite-id-backup halite-cicd-backup`). *Done:* `20261203T091141Z` for both.
2. **Halite ID** (back up `config.toml` first):
   - Set `public_url = "https://id.halite.sh"` and restart.
   - The issuer changes, so every Halite ID session, refresh token and access token stops working, and everyone signs in again. The cookies are host-only, so they wouldn't carry over anyway.
   - New client: `client add halite-deploy --name "Halite Deploy" --redirect https://deploy.halite.sh/auth/callback --first-party`, then `client resource halite-deploy https://deploy.halite.sh`. Access tokens for Halite Deploy's API then have the audience `https://deploy.halite.sh`. The new secret goes into `/etc/halite-deploy/halite-id-secret` (0600) and is never printed.
   - New groups: `deploy-admins`, `deploy-deployers` and `deploy-viewers`. The owner joins `deploy-admins`, and `app role set halite-deploy admin|deployer|viewer --group …` maps them, with automatic approval.
3. **Halite Deploy v0.5.0:**
   - Download the release and verify its checksums. Compare the new installer with the copy already on the server before running it.
   - Run `sudo sh ./install-deploy.sh`, which moves the install (section 1).
   - Config: `public_url = "https://deploy.halite.sh"`; `[agents] address = "agents.halite.sh:7443"` and `aliases = ["halite-agents.ensui.dev"]`; `[halite_id] issuer = "https://id.halite.sh"`, `client_id = "halite-deploy"` and the new secret file.
   - Restart and check `/healthz`.
4. **Redirects** (owner; the `ensui.dev` zone; Single Redirect rules, 301, keeping path and query; *done on 2026-12-03*, see below): `halite-id.ensui.dev/*` → `https://id.halite.sh/*`, and `halite-cicd.ensui.dev/*` → `https://deploy.halite.sh/*`.
   - Browsers retry a POST as a GET after a 301. That's acceptable, because every form needs a fresh sign-in on the new host anyway.
   - Sign-ins on the old issuer don't survive the redirect, because tokens carry `iss`. The only clients are the suite's own, and they're all switched in this window.
   - `halite-agents.ensui.dev` keeps its DNS record, because agents don't go through Cloudflare.
   - **Gap (documentation review, 2026-12-03):** right after the cutover, `halite-id.ensui.dev` and `halite-cicd.ensui.dev` didn't resolve at all (NXDOMAIN on public DNS), although section 2 keeps the old tunnel hostnames. Redirect rules only act on a hostname with a proxied DNS record, so those records must exist again (the old tunnel hostnames, or proxied placeholder records) before the redirects can work. Until then, old links and bookmarks fail. *Resolved on 2026-12-03:* the owner put the rules in place (reported by the developer). Checked from outside by the documentation review: `https://halite-id.ensui.dev/some/path?x=1` answers 301 to `https://id.halite.sh/some/path?x=1`, and `https://halite-cicd.ensui.dev/account` answers 301 to `https://deploy.halite.sh/account`.
   - Registry and Git host webhooks (`/hooks/registry/<name>`) are POSTs from GitHub or Forgejo, which don't follow redirects. So each project's webhook URL must be changed to `https://deploy.halite.sh/hooks/registry/<name>` at the registry or Git host, or version-list refreshes (and, from E7-S3, auto-deploys) stop silently. The secrets stay the same.
5. **Check:**
   - signing in to `deploy.halite.sh` through `id.halite.sh`;
   - `/api/v1` with a token whose audience is `https://deploy.halite.sh`;
   - `vclubroom-prod` still connected, on the old name through the alias;
   - the audit logs.

   Then remove the `halite-cicd` client and the `cicd-*` groups. *Done on 2026-12-03:* the installation, the health check, `vclubroom-prod` reconnected on the old name, migrations at 6 and clean logs (reported by the developer). The registry webhooks needed no change: the `vclubroom` project has no webhook secret set. After the owner's check, the `halite-cicd` client and the `cicd-*` groups were removed on 2026-12-03 with the owner's OK (reported by the developer).
6. **Phone app** (the registration moved here from D66, D70; D67 still applies), on `id.halite.sh`; *done on 2026-12-03* with the owner's OK (reported by the developer):
   - `client add halite-deploy-android --name "Halite Deploy" --public --first-party --redirect https://id.halite.sh/app/deploy/callback`. No `client resource` for it: `client resource` names the client that *is* the API, here `halite-deploy` (step 2), and a resource belongs to one client only. A first-party client may ask for tokens for any API, so the phone app asks with `resource=https://deploy.halite.sh` (correction from the developer, 2026-12-03; it matches [../id/02-design.md](../id/02-design.md));
   - in Halite ID's config, `[[android_app]]` with `name = "Halite Deploy"`, `path = "deploy"`, `package = "dev.ensui.halite.deploy"` and the **debug** key's fingerprint until the release key exists (D67, a release blocker; see [../id/deployments/production.md](../id/deployments/production.md));
   - restart, then check `https://id.halite.sh/.well-known/assetlinks.json` and `/app/deploy/callback`. `assetlinks.json` now lives only on `id.halite.sh`; the old host only redirects. *Checked from outside* by the documentation review on 2026-12-03: `assetlinks.json` lists one app, `dev.ensui.halite.deploy`, with one fingerprint (the debug key, D67), and `/app/deploy/callback` answers 200;
   - optionally, `client device-keys-url halite-deploy https://deploy.halite.sh/account#phones --verb deploy` (D65). *Not reported as done.*
7. **The Hetzner agent** (a separate OK, because it's Virtual Clubroom's server): set `server.address = "agents.halite.sh:7443"`, restart, and check that it reconnects. *Done on 2026-12-06 at 23:12 UTC* with the owner's OK, together with the upgrade to agent 0.6.0; it reconnected within a second (reported by the developer; [../deploy/deployments/production.md](../deploy/deployments/production.md)). No agent uses `halite-agents.ensui.dev` now, so the alias can go in step 4. The CA and certificate are unchanged. Upgrading its binary, still a v0.2-era build, is a separate question.

## 4. About a month later (around 2027-01-05)
- Remove `aliases`; the listener certificate is reissued with one name on restart.
- Remove the `halite-agents.ensui.dev` DNS record, both redirect rules and the old tunnel hostnames.

## 5. Rollback
- **Before step 3:** putting the old `public_url` back and restarting Halite ID undoes everything.
- **After step 3:** restore from the step 1 backups, with the v0.4.0 binaries kept in `~debian/halite-v040`. The move keeps the old config as `config.toml.before-rename`. v0.5.0 itself can't restore a backup made before the rename ([../deploy/backup-restore.md](../deploy/backup-restore.md)), so this way back needs v0.4.0.
- **Halite ID:** its old config is kept as `/etc/halite-id/config.toml.before-halite-sh`.

## Documentation
Done on 2026-12-03: the `cicd/` folder is now `deploy/`, and the current pages say Halite Deploy. Records of earlier events keep the old name. Since v0.5.0 is installed (2026-12-03), the commands and paths on the current pages use `halite-deploy`.
