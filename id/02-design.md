# Halite ID: design

Status: started 2026-11-28, written as Halite ID is built. Scope and hosting: suite decisions D15–D18 ([../suite/decisions.md](../suite/decisions.md)). Roadmap: [04-roadmap-and-stories.md](04-roadmap-and-stories.md) (draft).

Halite ID shares its foundations with Halite CI/CD through halite-common (halite-core, halite-auth, halite-ui, halite-audit; [../common/README.md](../common/README.md)), so sign-in, sessions, lockouts, security headers and the audit log behave the same way in both. Where a behaviour is the same as in CI/CD, this document says so and points to [CI/CD's design](../cicd/02-design.md) instead of repeating it.

## Configuration (E1-S2)
`/etc/halite-id/config.toml` by default; unknown keys are refused.
```toml
data_dir = "/var/lib/halite-id"            # optional; this is the default
[web]
listen = "127.0.0.1:8081"                  # socket address (example)
public_url = "https://halite-id.ensui.dev" # also the OpenID Connect issuer; https (or http://localhost); no trailing slash
client_ip_header = "CF-Connecting-IP"      # optional
```

## Database
SQLite in `<data_dir>/halite.db`, with the same settings and file modes as halite-cicd. Migrations:
- `0001_settings`: the settings table;
- `0002_accounts`: `users`, `user_setups`, `sessions`, `groups`, `group_members`;
- `0003_audit`: the audit log, which must equal halite-audit's shared schema (a test enforces it).

## Accounts (E2-S2, E2-S3)
Built on halite-id branch `feat/E2-accounts` (6c5797d, 91ba28d), not yet on GitHub on 2026-11-28 (the repository hasn't been created there yet).
- **Users:** login (`a-z`, `0-9`, `-`, 1–39 characters; becomes the `preferred_username` claim), display name (1–100 characters, no control characters), email (unique, compared case-insensitively, basic validation), role.
- **Roles:** `admin` manages Halite ID itself; `member` can only sign in. What someone may do in each app comes from their **groups**, which each app maps to its own roles.
- **Groups:** name (`a-z`, `0-9`, `-`, 1–39; sent to apps as is) and a description. Removing a group removes its memberships. A user's group names will become the `groups` claim.
- **Setup links, reset, disable and sessions** work as in Halite CI/CD.

## Sign-in
Ported from Halite CI/CD:
- the setup page sets a password and an authenticator (the QR code and `otpauth://` link name the issuer "Halite ID");
- two-step sign-in (`/login`, then `/login/code`), with single-use codes;
- lockouts per login-and-address pair and per address;
- sessions expire after 12 hours idle or 7 days at most;
- the same-origin rule on POSTs and CSRF tokens on signed-in forms;
- every change and sign-in recorded through halite-audit.

The cookie is `__Host-halite-id` over HTTPS and `halite_id` over plain HTTP (local testing), so it never collides with Halite CI/CD's.

The home page greets the signed-in user; signed-out visitors are sent to `/login`. Navigation: Home, plus Users and Groups for admins, and the account link.

## Command line
Run as the owner of the data directory; every change is recorded in the audit log.

| Command | Does |
|---|---|
| `halite-id user add <login> --email E --name N [--admin]` | creates a user and prints a setup link `<public_url>/setup/hs1_…`, valid 1 hour |
| `halite-id user reset <login>`, `user disable <login>`, `user list` | as in Halite CI/CD |
| `halite-id group add <name> [--description T]`, `group remove <name>`, `group list` | manage groups |
| `halite-id group join <group> <login>`, `group leave <group> <login>`, `group members <group>` | manage memberships |
| `halite-id audit [--limit N]` | read the audit log |
| `halite-id --version`, `check`, `serve` | as in Halite CI/CD |

## Next
Recovery codes (E2-S4), then account pages (password, authenticator, sessions, profile) and admin pages for users and groups (E2-S5).
