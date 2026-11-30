# Forgejo signing in through Halite ID

**A prepared plan, not applied** (2026-11-29). The owner approved preparing it; applying it to production needs the owner's OK at that point (decision D25), and Halite ID must be live at `halite-id.ensui.dev` first ([install.md](install.md)).

## Today (read-only check of `tickets.ensui.dev`)
Forgejo 15.0.11 (rootless), configuration in `/var/lib/gitea/custom/conf/app.ini`: `[service] DISABLE_REGISTRATION = true`; no `[oauth2_client]` section, so Forgejo's defaults apply (`ENABLE_AUTO_REGISTRATION = false`, `ACCOUNT_LINKING = login`); no authentication sources.

## 1. On Halite ID
As its service user (`sudo -u halite-id halite-id …`):
```sh
halite-id client add forgejo --name Forgejo --redirect https://tickets.ensui.dev/user/oauth2/halite-id/callback --first-party
halite-id group add forgejo-users
halite-id group join forgejo-users <login>        # for each team member
halite-id app role set forgejo user --group forgejo-users
```
The first command prints the client secret once. Only people with the `user` role for Forgejo get a token for it (decision D24), which keeps it to the team (D25).

## 2. On Forgejo
One command, no change to `app.ini`:
```sh
forgejo admin auth add-oauth --name halite-id --provider openidConnect \
  --key forgejo --secret <secret> \
  --auto-discover-url https://halite-id.ensui.dev/.well-known/openid-configuration \
  --scopes "openid profile email"
```

## How people sign in afterwards
- Forgejo shows "Sign in with Halite ID".
- **Linking an existing account:** with Forgejo's default `ACCOUNT_LINKING = login`, the first time someone comes from Halite ID they link by signing in once to their existing Forgejo account with its password. That's stricter than linking by matching login, and never by email (D25; Halite ID's security model).
- **New team members** need a Forgejo account created by an admin first, because registration stays disabled.
- People without the Forgejo role keep signing in with their Forgejo passwords.
