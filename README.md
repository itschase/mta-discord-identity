# MTA Discord Identity

[![Use: Link Discord accounts to MTA](https://img.shields.io/badge/Use-Link%20Discord%20accounts%20to%20MTA-176B70?style=for-the-badge&labelColor=24283B&logo=discord&logoColor=white)](#quick-start)
![Platform: Multi Theft Auto](https://img.shields.io/badge/Platform-Multi%20Theft%20Auto-6D4292?style=for-the-badge&labelColor=24283B)
[![Deployment: Self-hosted](https://img.shields.io/badge/Deployment-Self--hosted-176B70?style=for-the-badge&labelColor=24283B)](#quick-start)
[![kofi: buy me a coffee](https://img.shields.io/badge/kofi-buy%20me%20a%20coffee-blue?style=for-the-badge)](https://ko-fi.com/itschase)
![Identity: Discord OAuth](https://img.shields.io/badge/Identity-Discord%20OAuth-315CA8?style=for-the-badge&labelColor=24283B&logo=discord&logoColor=white)

A self-hosted identity and authorization bridge between Discord and any Multi Theft Auto gamemode.

The project keeps three boundaries explicit:

1. **Identity service** — owns Discord OAuth, guild policy, link challenges, one-use tickets, bounded sessions, revocation, rate limits, and append-only audit records.
2. **MTA adapter resource** — talks to the service asynchronously and exposes stable, provider-neutral grants to server-side Lua.
3. **Host adapter** — the small interface a gamemode implements to map a trusted MTA player session to its own internal account ID and capability decisions.

Discord roles and credentials never enter client Lua. Donor tiers are descriptive benefits, not staff authority. A gamemode remains responsible for target, faction, duty, ownership, proximity, payment, and other gameplay checks.

## Status

This repository includes a dependency-free vertical slice:

- an HTTP identity service with environment-injected installation authentication;
- Discord Authorization Code + PKCE, exact one-use state validation, bot-resolved current guild roles, link challenges, one-use ticket exchange, bounded sessions, heartbeat revocation, rate limits, and hash-chained audit output;
- configurable Discord-role-to-capability and donor-tier policy;
- a generic MTA resource using asynchronous `fetchRemote`, request generations, cache expiry, heartbeat refresh, revocation handling, and fail-closed capability checks;
- a distinct pre-authentication challenge for already-linked Discord identities, bound to an adapter-held connection token and generation; its one-use exchange returns the opaque host account reference plus a server-held activation ticket, and capability state is cached only after the host accepts local admission;
- a host-adapter example with no OwlMTA schema dependency;
- contract and conformance tests.

The development redemption endpoint is intentionally disabled unless `developmentProvider.enabled` is true and is rejected in production mode. Durable storage and optional Gateway-driven revocation remain later milestones; see [docs/MILESTONES.md](docs/MILESTONES.md).

The pre-authentication flow is a fail-closed source slice, not a production-durability claim. The process-local store loses links, challenges, and tickets on restart; M2 storage and real MTA conformance are required before deployment.

## Quick start

Requires Node.js 24+; no package install is needed.

```powershell
Copy-Item config/service.example.json config/service.local.json
# Fill only non-secret Discord IDs in service.local.json.
$env:MDI_INSTALLATION_SECRET = '<generate-at-least-24-random-characters>'
$env:MDI_DISCORD_CLIENT_SECRET = '<from-operator-secret-store>'
$env:MDI_DISCORD_BOT_TOKEN = '<from-operator-secret-store>'
$env:MDI_CONFIG = (Resolve-Path config/service.local.json)
node service/src/main.js
```

Run checks:

```powershell
node --test
node scripts/validate-config.js config/service.example.json
```

See [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) before exposing the service. The Discord protocol references used by the implementation are recorded in [docs/DISCORD_PROTOCOL_SOURCES.md](docs/DISCORD_PROTOCOL_SOURCES.md).

## Integrator checklist

| Layer | Verify before relying on it |
| :--- | :--- |
| **Identity service** | The local config validator and tests pass. Keep OAuth and installation secrets outside the checked-in config. |
| **MTA resource** | The source test suite passes, then validate the actual resource in a test MTA server. The service contracts alone do not prove host-runtime conformance. |
| **Host adapter** | A trusted server session maps to one opaque local account reference. Unlinked or stale grants do not grant permissions. |
| **Restart and revocation** | Exercise both in staging. The current process-local store does not preserve links, challenges, or tickets across a service restart. |

> [!IMPORTANT]
> Start with an isolated host adapter and test guild. For production prerequisites, follow the [deployment guide](docs/DEPLOYMENT.md) and check the [storage and conformance milestones](docs/MILESTONES.md).

## Design guarantees

- Provider credentials and installation secrets are server-only.
- API responses contain named capabilities and donor tier, never raw Discord roles.
- Capability sessions have a hard expiry and are cleared on unlink or revocation.
- Sensitive authorization fails closed when the service grant is absent, stale, or expired.
- Local login and ordinary gameplay need not depend on service availability.
- Account identity is supplied only by the MTA host adapter from trusted server state.

## License

Apache-2.0. See [LICENSE](LICENSE).
