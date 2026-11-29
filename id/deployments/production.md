# Production deployment (Halite ID)

The owner's live installation. Specific to this deployment; the general procedure is [../install.md](../install.md).

| | |
|---|---|
| Live since | 2026-11-29, installed by the developer with the owner's approval |
| Version | v0.1.0, from the x86_64 release tarball (checksum verified locally and on the server; packaging files identical to the tag) |
| Server | the same OVH VPS-1 as the Halite CI/CD control plane (decision D16) |
| Service | `halite-id`, on `127.0.0.1:8081`, as the system user `halite-id`; daily `halite-id-backup.timer` |
| Address | `https://halite-id.ensui.dev` (the issuer), a tunnel route to `http://127.0.0.1:8081` added by the owner in Cloudflare |
| First admin | `ensui` (setup link handed to the owner) |

**Checked from outside** (by the developer, and again by the documentation session on 2026-11-29): `/healthz` reports ok (`halite-id` 0.1.0); the discovery document names the issuer `https://halite-id.ensui.dev`, lists `amr` and `roles` among its claims and offers only S256 PKCE; the sign-in page sends the Content Security Policy, HSTS, `X-Frame-Options: DENY` and `Referrer-Policy: same-origin`.

**Found during the install:** `install-id.sh` started the service before creating the first admin, so both applied the database migrations at once and `user add` failed ("duplicate column name: email_verified" on migration 9); the running service was unaffected and running `user add` again worked. Fixed in halite-id 5517297 (pull request to come): the admin is created before the service starts.

## Next
1. Register the `halite-cicd` client and its roles at Halite ID ([../install.md](../install.md), step 4).
2. Merge Halite CI/CD's sign-in through Halite ID (halite-cicd PR #34) and deploy a Halite CI/CD release with it.
3. Enable `[halite_id]` in Halite CI/CD's config, with `local_admin` set to the existing local admin (decision D17).
4. Later, with the owner's OK: Forgejo ([../forgejo.md](../forgejo.md)).
