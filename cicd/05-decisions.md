# 5. Decisions

Halite CI/CD's own decisions. Suite-wide ones (D3a personal project, D5 licence, D6 hosting and docs repository, D9 suite, D10 repositories, D11 Halite ID, D12 order of work, D13 CI access to halite-common) are in [../suite/decisions.md](../suite/decisions.md).

## Made (2026-11-28)

| # | Decision | Why |
|---|---|---|
| D1 | Build our own deployment manager (control plane + agent) instead of Coolify/Dokploy/Komodo | wanted as a project; agent-connects-out design avoids SSH keys to production |
| D2 | Everything in Rust; frontend axum + Maud + htmx, PPR-style streamed holes via our own `suspense()` helper | benchmark ([benchmark/language-comparison.md](benchmark/language-comparison.md)): Rust had the lowest private memory (≈ 1.6 MB), fastest startup and least CPU of C/Rust/Go; htmx keeps one binary and no JS build |
| D3 | Agents reach the control plane on a public port with mutual TLS, allowlisted to the agents' addresses | works on any provider: the host firewall (nftables) is the baseline everywhere; provider firewalls (OVH Edge Network Firewall, Hetzner/DigitalOcean Cloud Firewalls, AWS Security Groups, Azure NSGs…) are an optional extra layer. Cover IPv6 too; Docker-published ports bypass ufw (not an issue: halite-cicd runs under systemd) |
| D4 | The control plane runs on its **own OVH VPS-1** (2 vCores, 4 GB; €4.69/month with VAT), separate from the Forgejo VPS and its CI runners | removes threat T6 (CI runners next to control-plane secrets) entirely |
| D7 | Name: **Halite**; crates/binaries `halite-cicd-proto`, `halite-agent`, `halite-cicd` (names free on crates.io on 2026-11-28) | owner's choice |
| D8 | Agent ↔ control plane messages are **JSON** (serde, `deny_unknown_fields`) | readable in logs and captures; size and speed don't matter at a few tiny messages a minute; switching later is cheap (one crate, protocol version in `Hello`) |

## Open — need the owner's answer

| # | Question | Options |
|---|---|---|
| D14 | Cloudflare Access in front of the production dashboard? (raised 2026-11-28) | (a) none, as deployed: the dashboard's own sign-in (password, authenticator code, lockouts) is the only barrier and the sign-in page is internet-facing; (b) an Access application on the dashboard's hostname with a Bypass policy for `/hooks/*`, adding an identity check before the page loads while registry webhooks keep working |
