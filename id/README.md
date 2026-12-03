# Halite ID

Single sign-on for the Halite suite. **Moving to `https://id.halite.sh`** (owner's decision on 2026-12-03, D69; plan: [../suite/halite-sh-migration.md](../suite/halite-sh-migration.md); passkeys must be registered again there, but none are registered in production today). **In production since 2026-11-29** (`https://halite-id.ensui.dev`, on PostgreSQL since 2026-12-01, v0.5.0 since 2026-12-03; [deployments/production.md](deployments/production.md)); Halite Deploy signs in through it; next: Forgejo.

## Documents
- [Requirements](01-requirements.md) (draft for review)
- [Design](02-design.md) (written as it's built)
- [Security model](03-security-model.md) (started)
- [Roadmap and stories](04-roadmap-and-stories.md) (draft)
- [Installing Halite ID](install.md)
- [Runbook](runbook.md): upgrades, accounts, the owner, app access, keys, backups and restore
- [Forgejo signing in through Halite ID](forgejo.md) (prepared, not applied)
- [Security review, first pass](security-review-2026-11-29.md)

## Decided so far ([../suite/decisions.md](../suite/decisions.md))
- **Scope v1 (D15):** sign-in for the Halite apps and for Forgejo (through Forgejo's built-in OpenID Connect support). Not yet a general provider for any app.
- **Hosting (D16):** the same OVH VPS as the CI/CD control plane, as its own service and system user, published as `halite-id.ensui.dev` through the same Cloudflare Tunnel; its own SQLite database, backed up like halite-cicd.
- **Factors v1 (D18):** authenticator codes (TOTP), passkeys and security keys (WebAuthn), recovery codes.
- **Fallback (D17):** Halite Deploy keeps one local admin sign-in that works when Halite ID is down.
- **Starting point:** it reuses the account code built for Halite Deploy (the halite-auth crate, which moves to halite-common when ID starts; suite decision D10 note).

## Releases
| Tag | Contents |
|---|---|
| `v0.1.0` | the first release, in production since 2026-11-29: accounts, OpenID Connect provider, passkeys, app access, `amr`, production packaging (PRs #1–#4, #6, #7), the security review fixes (#8) and passkey re-authentication (#9). The installer fix (#10) came after the tag |
| `v0.2.0` | tagged 2026-12-01: the installer fix (#10), the owner role (#11, D34), redirects after form posts (#12), sha2 0.11.3 (#13, a dependency update so CI's cargo-deny passes), a reset clears every second factor and revokes app tokens (#14) |
| `v0.3.0` | PostgreSQL (D38, D47) and the audit log protected from the app's own role (D48): PR #15, on halite-common `v0.4.0`; tagged 2026-12-01, **in production 2026-12-01 to 2026-12-02** (production went from v0.1.0 straight to v0.3.0) |
| `v0.4.0` | ID-A for the Halite app: JWT access tokens for an API, `/revoke`, `[android_app]` (D39, D41): PR #16; tagged 2026-12-01, **in production 2026-12-02 to 2026-12-03** ([deployments/production.md](deployments/production.md)) |
| 0.5.0, in production since 2026-12-03 | a password or authenticator change also signs out apps and phones (#18, D65); a replacement authenticator is labelled Halite ID, not Halite CI/CD (#17); the link to the phones that can deploy (#19); App Links for several phone apps (#20); all merged. On halite-common `v0.5.0`. The version bump (#21) and a dependency fix (#22, pin-project-lite 0.2.19, replacing a yanked release) merged on 2026-12-03, and `v0.5.0` was tagged on cc77542 and deployed the same day ([deployments/production.md](deployments/production.md)). The owner approved releasing and deploying it (D66) |
