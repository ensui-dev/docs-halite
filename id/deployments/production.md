# Production deployment (Halite ID)

The owner's live installation. Specific to this deployment; the general procedure is [../install.md](../install.md).

| | |
|---|---|
| Live since | 2026-11-29, installed by the developer with the owner's approval |
| Version | **v0.6.0** since 2026-12-06 (v0.3.0 with PostgreSQL from 2026-12-01, v0.4.0 from 2026-12-02, v0.5.0 from 2026-12-03; below), from the releases; before that, v0.1.0 from the x86_64 release tarball (checksum verified locally and on the server; packaging files identical to the tag) |
| Server | the same OVH VPS-1 as the Halite Deploy control plane (decision D16) |
| Service | `halite-id`, on `127.0.0.1:8081`, as the system user `halite-id`; daily `halite-id-backup.timer` |
| Address | `https://id.halite.sh` (the issuer) since 2026-12-03, a tunnel route to `http://127.0.0.1:8081`; `https://halite-id.ensui.dev` before |
| First admin | `ensui` (setup link handed to the owner) |

**Checked from outside** (by the developer, and again by the documentation review on 2026-11-29): `/healthz` reports ok (`halite-id` 0.1.0); the discovery document names the issuer `https://halite-id.ensui.dev`, lists `amr` and `roles` among its claims and offers only S256 PKCE; the sign-in page sends the Content Security Policy, HSTS, `X-Frame-Options: DENY` and `Referrer-Policy: same-origin`.

**Found during the install:** `install-id.sh` started the service before creating the first admin, so both applied the database migrations at once and `user add` failed ("duplicate column name: email_verified" on migration 9); the running service was unaffected and running `user add` again worked. Fixed in halite-id PR #10: the admin is created before the service starts.

## Admin and first app (2026-11-29)
- The owner completed setting up the admin account `ensui` (from a reissued link; the first expired unused).
- Halite CI/CD is connected: client `halite-cicd`, groups `cicd-admins`, `cicd-deployers`, `cicd-viewers` mapped to its roles, and Halite CI/CD v0.2.0 signing in through Halite ID ([../../deploy/deployments/production.md](../../deploy/deployments/production.md)).

## Known issues in v0.1.0 (fixed in production by v0.3.0 on 2026-12-01)
- **Signing in to an app from scratch fails in Chromium-based browsers** (Chrome, Edge, Brave…; Firefox not checked): if you aren't already signed in to Halite ID, the redirect back to the app after the sign-in form is blocked by the browser. *Workaround:* sign in at `https://halite-id.ensui.dev` first, then use "Sign in with Halite ID" in the app. Consent pages (third-party apps only; none registered yet) are affected the same way. Fixed by halite-id PR #12.
- **Any admin can demote, disable or reset another admin.** Fixed by the owner role (D34, halite-id PR #11).

## Next
- Later, with the owner's OK: Forgejo ([../forgejo.md](../forgejo.md)).
- *Done 2026-12-01:* v0.3.0 is deployed, with the installer fix (#10), the owner role (#11), the sign-in redirect fix (#12) and the reset fix (#14), on PostgreSQL.
- Next: ID-A (tokens for the Halite app), once its pull request is merged and released.

## v0.3.0 and PostgreSQL (2026-12-01)
- **Moved:** both apps upgraded to v0.3.0 from the GitHub releases, on halite-common `v0.4.0`. Halite CI/CD and Halite ID moved between 19:33 and 19:35 UTC.
- **PostgreSQL 17** on the same server: the Unix socket for the apps, and TCP on loopback only (`127.0.0.1:5432` and `[::1]:5432`, Debian's default `listen_addresses = 'localhost'`); nftables doesn't open 5432. The apps connect over the socket with peer authentication, so there's no database password.
- **Data:** copied over from SQLite by the installer's one-time move. The old file is kept as `halite.db.pre-postgres`; it can be deleted once everything is confirmed well.
- **Audit log protected (D48):** it's owned by `halite_id_owner` and the app can only add rows.
- **Backups:** the daily backup now writes a PostgreSQL dump (format 2). Restores run as root ([../../deploy/backup-restore.md](../../deploy/backup-restore.md), "From 0.3.0").
- **Checked from outside** (by the documentation review, 2026-12-01): `/healthz` reports `halite-id` 0.3.0, `core_version` 0.4.0, status ok, with the `database` check ok.
- **Approval:** done by the developer with the owner's OK, given on 2026-12-01 ("yes for tagging, merging, and the move").
- **Owner (D34):** `ensui` became the owner on upgrade; `user list` shows "ensui: admin (owner)".
- The two known issues above are gone: fresh app sign-ins work in Chromium-based browsers (#12), and only the owner can change admins (#11).

## v0.4.0 (2026-12-02)
- **Deployed:** Halite ID v0.4.0 and Halite CI/CD v0.4.0 from the GitHub releases, between 02:59 and 03:01 UTC, by the developer with the owner's OK. The checksums were verified; the installers and systemd units are identical to v0.3.0's.
- **Backups first:** each app took a backup before the upgrade (`20261202T025949Z`).
- **Migrations:** at version 3 in both apps.
- **Halite CI/CD is an API:** `halite-id client resource halite-cicd https://halite-cicd.ensui.dev`, so first-party apps can get access tokens for Halite CI/CD's JSON API (ID-A).
- **Dropped (owner's decision on 2026-12-03, D70):** registering the CI/CD phone app here. It's registered once on `id.halite.sh` after the move (D69), as `halite-deploy-android` with package `dev.ensui.halite.deploy` and redirect `/app/deploy/callback`. What follows is the earlier plan, kept for the security note, which still applies: registering the CI/CD phone app's client and its `[[android_app]]` table (App Links). The owner approved doing it after v0.5.0 is released and deployed (D66), which needs halite-id PR #20 (merged; see [../02-design.md](../02-design.md)). The app's developer has sent the values: client `halite-cicd-android`, redirect `https://halite-id.ensui.dev/app/cicd/callback`, package `dev.ensui.halite.cicd`, and the fingerprint of the **debug** signing key. *From the documentation review:* App Links verified with the debug key's fingerprint are fine for testing, but the release key's fingerprint must replace it (or be added) before the app is used for real (the owner's decision, D67; it's a release blocker for the CI/CD phone app), because anyone with that debug keystore could build an app that poses as the CI/CD app and receives its sign-ins (PKCE doesn't help when that app started the sign-in itself). The old `halite-app` client retires with the all-in-one app.
- **Not in production yet:** halite-id #17, #18, #19 and #20, merged after the v0.4.0 tag. They went out in v0.5.0 (below).
- **Checked from outside** (by the documentation review, 2026-12-02): `/healthz` reports `halite-id` 0.4.0, `core_version` 0.4.0, status ok, with the `database` check ok.

## v0.5.0 (2026-12-03)
- **Deployed:** Halite ID v0.5.0 at 03:08 UTC, by the developer under the owner's earlier OK (D66). From the GitHub release (tag `v0.5.0` on cc77542). The x86_64 archive's SHA-256 was verified locally and on the server, and it matches the release's `SHA256SUMS` (checked by the documentation review). `install-id.sh` and the three systemd units are byte-identical to v0.4.0's and to the installed copies. The release files are kept in `~debian/halite-id-v050`.
- **Backup first:** `20261203T030847Z`.
- **Migrations:** 1–4 applied; 4 adds `device_keys_url` and `device_keys_verb` (halite-id PR #19).
- **What's new in production:**
  - A password or authenticator change signs out every app and phone too (D65; #18).
  - The confirmation reads "… signed out within 10 minutes." (DS26; #19).
  - A replacement authenticator is labelled Halite ID (#17).
  - Several phone apps can have App Links (#20), though none is configured yet.
  - The "Review phones that can deploy" link appears only once an app registers its list, which waits for the move.
- **Not done, per D70:** the CI/CD phone app's client and its `[[android_app]]` table. They're registered after the move, on `id.halite.sh`, as `halite-deploy-android` with path `deploy`. `client device-keys-url halite-cicd …` waits for the move too.
- **Checked from outside** (by the documentation review, 2026-12-03): `/healthz` reports `halite-id` 0.5.0, `core_version` 0.5.0, status ok, with the `database` check ok. Halite CI/CD's `/healthz` still answers 200.

## On id.halite.sh (2026-12-03, about 09:11–09:14 UTC)
The move (D69), done by the developer with the owner's OK, following [../../suite/halite-sh-migration.md](../../suite/halite-sh-migration.md), section 3. As reported by the developer:
- **Backup first:** `20261203T091141Z`.
- **`public_url = "https://id.halite.sh"`**, so the issuer is `https://id.halite.sh` and everyone signs in again. The old config is kept as `/etc/halite-id/config.toml.before-halite-sh`.
- **New client `halite-deploy`:** confidential, first-party, redirect `https://deploy.halite.sh/auth/callback`, resource `https://deploy.halite.sh`. Its secret is in Halite Deploy's config directory and was never printed.
- **New groups:** `deploy-admins` (the owner, `ensui`), `deploy-deployers` and `deploy-viewers`, mapped to Halite Deploy's admin, deployer and viewer roles, with automatic approval.
- **Checked from outside** (by the documentation review, 2026-12-03): `https://id.halite.sh/.well-known/openid-configuration` answers with the issuer `https://id.halite.sh`.
- **Gap (documentation review, 2026-12-03):** right after the cutover, `halite-id.ensui.dev` and `halite-cicd.ensui.dev` didn't resolve at all (NXDOMAIN on public DNS), although the plan keeps the old tunnel hostnames for about a month. Old links and bookmarks therefore fail instead of redirecting, and Cloudflare's redirect rules only act on a hostname that has a proxied DNS record. The redirects need those records (the old tunnel hostnames again, or proxied placeholder records).
- *Resolved on 2026-12-03:* the owner's redirect rules are in place (below).

## After the move (2026-12-03)
Done by the developer with the owner's OK, as reported by the developer:
- **The old client and groups:** the `halite-cicd` client and the `cicd-admins`, `cicd-deployers` and `cicd-viewers` groups are removed.
- **The phone app's client `halite-deploy-android`:** public, first-party, redirect `https://id.halite.sh/app/deploy/callback`. It has no resource of its own: `halite-deploy` is the API, and a first-party client may ask for tokens for it.
- **`[[android_app]]`:** name "Halite Deploy", path `deploy`, package `dev.ensui.halite.deploy`, with the **debug** key's fingerprint. Under D67 the release key's fingerprint must replace it before the app is used for real; that's a release blocker.
- **Redirects** (the owner, the `ensui.dev` zone): `halite-id.ensui.dev` → `id.halite.sh` and `halite-cicd.ensui.dev` → `deploy.halite.sh`, both 301, keeping path and query.
- **Checked from outside** (by the documentation review, 2026-12-03):
  - `assetlinks.json` lists one app, `dev.ensui.halite.deploy`, with one fingerprint;
  - `/app/deploy/callback` answers 200 and the old `/app/cicd/callback` answers 404;
  - `https://halite-id.ensui.dev/some/path?x=1` answers 301 to `https://id.halite.sh/some/path?x=1`.
- *Not checked by the documentation review:* the removal of the old client and groups, which can only be seen on the server.
- **Still to do:** `client device-keys-url halite-deploy …` (D65), which is optional; the release key's fingerprint (D67); the cleanup around 2027-01-05.

## v0.6.0 (2026-12-06)
- **Deployed:** Halite ID v0.6.0 at 22:51 UTC on 2026-12-06, by the developer (as reported by the developer). From the GitHub release, tag `v0.6.0` on 30953df: halite-id #25, the release bump, on top of #24 (signing in again with `prompt=login` and `max_age`, [../02-design.md](../02-design.md)) and #23 (examples and tests say Halite Deploy).
- **Backup first:** `20261206T225150Z`. **Migrations:** none new.
- **Why it mattered:** Halite Deploy's gate bypass needs a fresh second factor (D77, halite-deploy #53), which relies on #24, so Halite ID had to be in production first. That's now done; Halite Deploy 0.6.0 is next ([../../deploy/deployments/production.md](../../deploy/deployments/production.md)).
- **Checked from outside** (by the documentation review, 2026-12-06): `/healthz` reports `halite-id` 0.6.0, `core_version` 0.5.0, status ok, with the `database` check ok; the release `Halite ID v0.6.0` and its tag (on 30953df) are on GitHub; the discovery document lists `prompt_values_supported` `["none", "login"]`.
- **Checked by the developer:** the archive's SHA-256, locally and again on the server after copying it with scp (the repository is private): `halite-id-v0.6.0-linux-x86_64.tar.gz: OK`. The installer differs from v0.5.0's only in wording, and the systemd units are identical.
- *Not tested in production:* `prompt=login` end to end. halite-id #24's tests cover it, and it will first be used for real when Halite Deploy 0.6.0 asks for a fresh sign-in.

## serde_json 1.0.157 (RUSTSEC-2026-0649 and -0650; merged on 2026-12-07)

*Security note:* serde_json is updated to 1.0.157 for the advisories RUSTSEC-2026-0649 and RUSTSEC-2026-0650, merged as halite-id PR #27 (b99f5e2; checked: `Cargo.lock` on main has 1.0.157). Released and deployed in v0.6.1, below.

## v0.6.1: serde_json (2026-12-07, 11:58 UTC)

**Released:** the annotated tag "halite-id v0.6.1" on 14902f0 (halite-id PR #28, "Release Halite ID 0.6.1: serde_json 1.0.157"; after main's CI passed; on the owner's word, given directly to the repository workflow; checked). The GitHub release, published at 11:57 UTC, has archives for linux aarch64 and x86_64, and `SHA256SUMS` (checked).

**Deployed** at 11:58 UTC, on the owner's OK given to the developer (as reported by the developer).

- **Checked from outside** (by the documentation review): `https://id.halite.sh/healthz` reports `halite-id` 0.6.1, `core_version` 0.5.0, status ok, with the `database` check ok.
- This closes RUSTSEC-2026-0649 and -0650 in Halite ID's production.
