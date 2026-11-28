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
- `0003_audit`: the audit log, which must equal halite-audit's shared schema (a test enforces it);
- `0004_recovery_codes`: one-time recovery codes, stored as SHA-256 hashes.

## Accounts (E2-S2, E2-S3)
Built on halite-id branch `feat/E2-accounts` (6c5797d, 91ba28d, 8dc4f0b, ebd7648; 30 tests), not yet on GitHub on 2026-11-28 (the repository hasn't been created there yet).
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

## Recovery codes (E2-S4)
- 10 codes per user, each 12 symbols shaped `xxxx-xxxx-xxxx`, drawn from 31 symbols with no look-alikes (no `0`/`o`, no `1`/`l`/`i`): about 59 random bits each. Stored as SHA-256 only (a slow hash adds nothing at that strength). A new set replaces the old one.
- Shown once, on the page that completes account setup.
- The second sign-in step (`/login/code`) accepts either a 6-digit authenticator code or a recovery code; a recovery code can be typed in any case, with spaces or dashes. It's used up when it works, audited as `signin.recovery` (ok or denied), and subject to the same lockouts.

## Pages (E2-S5)
- **Your account** (`/account`):
  - Profile: name and email (they're sent to apps); audited `account.profile`.
  - Change password, new authenticator, sessions: as in Halite CI/CD.
  - Recovery codes: how many are unused, and "Make new recovery codes" (needs the current password and a code; shows the new set once; the old codes stop working; audited `account.recovery_codes`, ok or denied).
- **Users** (`/users`, admins): add a user (login, name, email, role member or admin), which shows the setup link; change role, reset, disable; admins can't act on themselves here, and the last enabled admin is protected.
- **Groups** (`/groups`, admins): the list with member counts and an add form (name and "What it's for"); each group's page (`/groups/<name>`) with "Add a member" (choosing among enabled users who aren't members), "Remove from group" and "Remove this group" (with a confirmation). Audited `group.add`, `group.join`, `group.leave`, `group.remove`.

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
The OpenID Connect provider (E3).
