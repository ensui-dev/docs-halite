# Halite ID: requirements

Status: **draft for the owner's review**, 2026-11-28. Each requirement says where it comes from: an owner's decision (suite decisions D15–D18, [../suite/decisions.md](../suite/decisions.md)), the developer's design, or a developer's **proposal** that the owner hasn't confirmed.

## What Halite ID guarantees to apps
| # | Requirement | Source |
|---|---|---|
| R1 | An OpenID Connect provider for the Halite apps and Forgejo: authorization code flow with PKCE (S256, required for public clients), a discovery document, JWKS | D15; protocol details from the developer's design |
| R2 | Stable subject identifiers: a user's `sub` never changes and is never reused | developer's design |
| R3 | Claims: `sub`, `preferred_username` (the login), `name`, `email`, `email_verified`, `groups`, and `roles`: the person's roles in the requesting app, defined per app in Halite ID and granted by groups, automatically or after an admin's approval | developer's design; `roles` per decision D24 (which replaced "apps map groups to their own roles") |
| R4 | ID tokens signed with ES256; signing keys rotate, and old public keys stay in the JWKS until no token signed with them can still be valid | developer's design |
| R5 | Refresh tokens rotate on every use; reusing an old refresh token revokes the whole chain | **proposed** (built in E3-S4 ahead of confirmation) |
| R6 | Disabling a user stops new sign-ins and token refreshes at once; apps holding an access token see it rejected at the userinfo endpoint, with short-lived access tokens (10 minutes) | **proposed** (built in E3-S4 ahead of confirmation) |
| R7 | Clients are registered by an admin from the command line; first-party clients skip the consent screen; redirect URIs must match exactly | developer's design |

## What Halite ID guarantees to people
| # | Requirement | Source |
|---|---|---|
| R8 | Every account has a second factor: an authenticator (TOTP) is mandatory at setup; passkeys and security keys can be added later; recovery codes | D18 |
| R9 | All sign-in failures look the same; lockouts per login-and-address pair and per address; unknown logins take the same time | developer's design (as built in Halite Deploy) |
| R10 | Users see and end their own sessions; changing the password or authenticator signs them out everywhere else | developer's design (as built in Halite Deploy) |
| R11 | Admins manage users and groups; the last enabled admin can't be demoted or disabled | developer's design (as built in Halite Deploy) |

## Operations
| # | Requirement | Source |
|---|---|---|
| N1 | Runs on the OVH VPS as its own service and user at `halite-id.ensui.dev`, with SQLite and daily backups like Halite Deploy; small footprint, target under 20 MB RSS | D16; the footprint target from the developer's design |
| N2 | Halite Deploy keeps one local admin sign-in for when Halite ID is down | D17 |
| N3 | Everything security-relevant goes to the append-only audit log (halite-audit) | developer's design |
