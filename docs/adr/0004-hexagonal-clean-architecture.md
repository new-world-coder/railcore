# ADR-0004: Hexagonal + Clean Architecture

- **Status:** Accepted
- **Date:** 2026-07-17

## Context

Payment orchestration must keep domain logic independent of HTTP, Kafka, SQL, and vendor SDKs so plugins and adapters remain replaceable.

## Decision

Structure each bounded context with:

1. **Domain** — entities, value objects, domain events, domain services (no framework imports)
2. **Application** — use cases / command & query handlers; ports (interfaces)
3. **Adapters** — inbound (REST, messaging) and outbound (DB, Kafka, plugins)

Dependency rule: adapters → application → domain. Never the reverse.

Align with Clean Architecture rings and Hexagonal ports/adapters terminology in docs and package names (`domain`, `application`, `adapters.in`, `adapters.out`).

## Consequences

- Higher initial package ceremony; better long-term testability
- Framework upgrades do not rewrite domain logic
- New contributors must learn the layering (mitigated by examples)
