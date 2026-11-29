# Minecraft Server

AI-native, Vietnamese-first Minecraft Survival SMP project.

## Product direction

The first release is a Java + Bedrock crossplay Survival SMP with economy, lightweight RPG progression, quests, PvE encounters, cosmetics and recurring live content. The MVP deliberately avoids splitting the community across multiple game modes.

## Documentation

- [`docs/PRODUCT.md`](docs/PRODUCT.md) — product thesis, audience, MVP scope, monetization and success metrics.
- [`docs/GAME_DESIGN.md`](docs/GAME_DESIGN.md) — core loop, progression, economy and PvE design principles.
- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) — technical architecture, persistence, reliability, observability and AI boundaries.
- [`docs/ROADMAP.md`](docs/ROADMAP.md) — authoritative phased delivery status and exit gates.
- [`docs/PHASE4D_FREEZE.md`](docs/PHASE4D_FREEZE.md) — verified Stone Vault freeze and gameplay regression evidence.
- [`docs/PHASE5A_COMMERCE_DESIGN.md`](docs/PHASE5A_COMMERCE_DESIGN.md) — commerce proposal, **design only**.
- [`docs/PHASE5A_FLOODGATE_STAGING_ARTIFACT.md`](docs/PHASE5A_FLOODGATE_STAGING_ARTIFACT.md) — source-pinned Floodgate backend artifact, **not deployed**.
- [`docs/LOCAL_DEV.md`](docs/LOCAL_DEV.md) — reproducible local stack and smoke tests.
- [`AGENTS.md`](AGENTS.md) — operating rules for coding and automation agents.

## Current status (2026-11-29)

**Phases 0–4 are complete; Phase 4D Stone Vault is frozen. Phase 5A commerce and trusted-identity readiness remains in progress. The server is NOT production-ready.**

The implemented local stack uses Paper 26.3 / Java 25, Velocity, Geyser/Floodgate, PostgreSQL, Docker Compose and GitHub Actions. The verified gameplay foundations include onboarding, land claiming, COINS ledger, item marketplace, Stone Warden boss and Stone Vault party PvE with durable rewards/recovery. See [the roadmap](docs/ROADMAP.md) and [Phase 4D freeze receipt](docs/PHASE4D_FREEZE.md) for the exact tested scope rather than assuming all planned content is live.

### What Phase 5A does and does not prove

- Public-facing cosmetic/shop policies, supporter-title UX, order/refund/entitlement state machines and Java/Bedrock identity trust are **design specifications**, not an operating shop.
- Development proxy/backend isolation and synthetic loopback E2E guards are automated; these do **not** establish public-host firewall assurance.
- A pinned Floodgate-Spigot backend jar is **built and checked as a staging artifact only**; it is not installed on Paper or verified against genuine authenticated Java/Bedrock sessions.
- Live payment acceptance, verified purchase ownership, identity migration, entitlement grant runtime and production deployment are **not enabled**.

Implementation remains blocked by the explicit review gates in [#41](https://github.com/thedusk4203/Minecraft_Server/issues/41), [#42](https://github.com/thedusk4203/Minecraft_Server/issues/42) and [#47](https://github.com/thedusk4203/Minecraft_Server/issues/47). A real authenticated staging test with Java and Bedrock accounts, approved credentials handling, redacted evidence and explicit security/product signoff is required before paid entitlements. **Do not use offline Mineflayer test accounts as proof of paid-player identity.**

### Start locally on Windows

```powershell
.\scripts\dev-up.ps1
.\scripts\dev-check.ps1
```

Java connects to `localhost:25565`; Bedrock connects to `localhost:19132` in the configured local stack. These are **development instructions**, not a public deployment guide.

## Principles

1. Retention before feature count.
2. Player density before additional game modes.
3. Fair monetization before short-term revenue extraction.
4. Data durability and observability before scale.
5. AI agents implement and automate; consequential product and production decisions remain explicitly controlled.
