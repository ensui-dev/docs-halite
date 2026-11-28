# Halite ID

Single sign-on for the Halite suite. **Not started**: decisions made on 2026-11-28; requirements and design will be written here as it's built (phase 2, next after Halite CI/CD).

## Documents
- [Roadmap and stories](04-roadmap-and-stories.md) (draft)

## Decided so far ([../suite/decisions.md](../suite/decisions.md))
- **Scope v1 (D15):** sign-in for the Halite apps and for Forgejo (through Forgejo's built-in OpenID Connect support). Not yet a general provider for any app.
- **Hosting (D16):** the same OVH VPS as the CI/CD control plane, as its own service and system user, published as `halite-id.ensui.dev` through the same Cloudflare Tunnel; its own SQLite database, backed up like halite-cicd.
- **Factors v1 (D18):** authenticator codes (TOTP), passkeys and security keys (WebAuthn), recovery codes.
- **Fallback (D17):** Halite CI/CD keeps one local admin sign-in that works when Halite ID is down.
- **Starting point:** it reuses the account code built for Halite CI/CD (the halite-auth crate, which moves to halite-common when ID starts; suite decision D10 note).
