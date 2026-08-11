# ADR-0002: Scope and Non-Goals

- **Status:** Accepted
- **Date:** 2026-07-17

## Context

Payment-related OSS projects often blur into wallets, banking, gateways, or commercial clones. Ambiguous scope destroys educational clarity and legal/compliance posture.

## Decision

RailCore is a **payment orchestration reference architecture** only.

**In scope:** orchestration of payment intents, routing, provider plugins, fraud/risk/**payment** compliance hooks, idempotency, webhooks, audit, events, observability, SDKs, sandbox DX.

**Out of scope (permanent):** wallets, stored balances, custody, lending, interest, money transmission as a product, credit, imitation of any specific commercial payment product.

**Out of scope until RFC (see [ADR-0021](0021-payment-compliance-vs-agent-governance.md)):** AI agent runtimes, agent registries, autonomy ladders, tool four-eyes approval planes, and AI-framework “compliant agent” control planes as core product surfaces.

## Consequences

- Feature requests in non-goal areas are closed with reference to this ADR
- Domain language stays about intents, attempts, routes, and plugins—not customer deposit accounts
- Legal messaging stays accurate: educational orchestration, not a regulated money service
- “Compliance” in RailCore means payment-flow gating via `ComplianceProvider`, not AI agent governance
