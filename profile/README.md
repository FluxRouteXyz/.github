<div align="center">

# FluxRoute

**Solana-native MCP routing for AI agents and paid microservices.**

[![Website](https://img.shields.io/badge/website-fluxroute.xyz-0f766e?style=flat-square)](https://fluxroute.xyz)
[![Docs](https://img.shields.io/badge/docs-fluxroute.xyz-0f766e?style=flat-square)](https://fluxroute.xyz/docs)
[![Dashboard](https://img.shields.io/badge/dashboard-dashboard.fluxroute.xyz-0f766e?style=flat-square)](https://dashboard.fluxroute.xyz)
[![API Health](https://img.shields.io/badge/api%20health-api.fluxroute.xyz-0f766e?style=flat-square)](https://api.fluxroute.xyz/api/health)
[![X](https://img.shields.io/badge/x-%40FluxRoutexyz-000000?style=flat-square)](https://x.com/FluxRoutexyz)

FluxRoute is building one MCP connection for AI agents to discover, price, and access Solana-native services.

</div>

---

## What is FluxRoute?

AI agents increasingly need external services — image generation, text processing, data queries, compute, storage, custom tool execution. Today, every provider requires its own API key, billing integration, authentication model, and payment setup. This fragmentation makes it expensive to connect agents to more than a handful of services.

FluxRoute is being built as a routing and payment layer that gives AI agents a single MCP interface to discover services, understand pricing, handle payment requirements, verify Solana transactions, and route paid calls to provider endpoints. Payment support is designed around Solana-native per-call settlement in SOL or USDC-SPL, with on-chain verification and replay protection.

The project is in active development. The API, dashboard, MCP server, and documentation are deployed and functional. The payment flow — negotiation, on-chain verification, provider proxying, and ledger recording — is fully implemented and ready for integration testing.

## Why it matters

- **One connection** — A single MCP integration replaces dozens of per-provider API setups
- **Solana-native settlement** — Pay-per-call in SOL or USDC-SPL without intermediary billing
- **MCP-compatible interface** — AI agents connect via the standard Model Context Protocol
- **Provider registry** — Discover available services, their pricing, and endpoint schemas
- **Payment verification** — On-chain validation of recipient, amount, memo, and signature replay protection
- **Provider proxying** — Verified requests are forwarded to provider endpoints with bounded payloads and timeouts
- **Usage records** — Spend and earnings ledgers with per-day and per-call granularity
- **Dashboard** — API key management, service browsing, wallet tracking, and analytics

## Architecture

```text
  ┌─────────────────────────────────────────────┐
  │              AI Agent / MCP Client           │
  └───────────────────┬─────────────────────────┘
                      │  MCP stdio / HTTP
                      ▼
  ┌─────────────────────────────────────────────┐
  │              FluxRoute Gateway               │
  │─────────────────────────────────────────────│
  │  ┌──────────┐ ┌──────────┐ ┌─────────────┐  │
  │  │ Registry │ │ Payment  │ │   Proxy     │  │
  │  │ Auth     │ │ Verify   │ │  Execute    │  │
  │  │ Wallet   │ │ Status   │ │  Provider   │  │
  │  └────┬─────┘ └────┬─────┘ └──────┬──────┘  │
  └───────┼─────────────┼──────────────┼─────────┘
          │             │              │
          ▼             ▼              ▼
    ┌────────────┐ ┌──────────┐ ┌──────────────┐
    │ PostgreSQL │ │  Redis   │ │ Provider API │
    │ Services   │ │  Cache   │ │  (outbound)  │
    │ Users      │ └──────────┘ └──────────────┘
    │ Ledgers    │
    │ Call Logs  │
    └──────┬─────┘
           │
           ▼
    ┌──────────────┐
    │  Solana RPC  │
    │  On-chain    │
    │  Verification│
    └──────────────┘
```

## Core components

| Component | Purpose | Status |
|---|---|---|
| Landing / Docs | Public product site and developer documentation | Live |
| Dashboard | User, provider, and API key management UI | Live |
| API Gateway | Registry, auth, payment, and proxy API endpoints | Live |
| MCP Server | Agent-facing MCP stdio server using the Model Context Protocol SDK | Active |
| Database Package | Drizzle ORM schema, migrations, seed scripts, typed access | Active |
| Provider SDK | x402 payment helpers and middleware for service providers | Active |
| Payment Verification | On-chain SOL and USDC-SPL transaction validation with replay protection | Active |
| Analytics / Budgets | Spend analytics, earnings tracking, and budget controls | In progress |

## Repository map

| Repository | Description |
|---|---|
| [fluxroute](https://github.com/FluxRouteXyz/fluxroute) | Monorepo containing all FluxRoute services — API, dashboard, MCP server, shared packages, database, provider SDK, landing site, and deployment configuration |

## Tech stack

| Layer | Technology |
|---|---|
| Language | TypeScript |
| API framework | Fastify |
| Frontend | Next.js, React, Tailwind CSS |
| Database | PostgreSQL, Drizzle ORM |
| Cache | Redis |
| Solana | @solana/web3.js, tweetnacl |
| Agent protocol | Model Context Protocol SDK |
| CI/CD | GitHub Actions |
| Hosting | Railway (API), Vercel (frontends) |

## Development quick start

```bash
git clone https://github.com/FluxRouteXyz/fluxroute.git
cd fluxroute
cp .env.example .env.local
npm install
cd fluxroute-landing && npm install && cd ..

# Generate JWT keys (never commit these)
mkdir -p apps/api/keys
openssl genrsa -out apps/api/keys/private.pem 2048
openssl rsa -in apps/api/keys/private.pem -pubout -out apps/api/keys/public.pem

# Start dependencies
docker compose up -d postgres redis
npm run build:packages
npm run migrate
npm run seed

# Run services (each in its own terminal)
npm run dev:api
npm run dev:dashboard
npm run dev:mcp
cd fluxroute-landing && npm run dev
```

See the [fluxroute](https://github.com/FluxRouteXyz/fluxroute) repository for detailed setup, deployment, and operational documentation.

## Contributing

Contributions are welcome. Please read [CONTRIBUTING.md](https://github.com/FluxRouteXyz/fluxroute/blob/main/CONTRIBUTING.md) for local setup, code standards, and the PR process.

## Security

Found a vulnerability? See [SECURITY.md](https://github.com/FluxRouteXyz/fluxroute/blob/main/SECURITY.md) for our security practices and how to report issues responsibly.

Do not commit secrets, API keys, wallet private keys, or credentials to any repository.

## License

This project does not currently have a license. All rights reserved.

## Acknowledgments

Built with Fastify, Next.js, Drizzle ORM, PostgreSQL, Redis, and the Solana Web3.js ecosystem. The MCP integration uses the official Model Context Protocol SDK from Anthropic.

---

<div align="center">

[fluxroute.xyz](https://fluxroute.xyz) · [Docs](https://fluxroute.xyz/docs) · [Dashboard](https://dashboard.fluxroute.xyz) · [API](https://api.fluxroute.xyz) · [X](https://x.com/FluxRoutexyz)

</div>