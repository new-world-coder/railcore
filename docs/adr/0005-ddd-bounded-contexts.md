# ADR-0005: DDD Bounded Contexts

- **Status:** Accepted
- **Date:** 2026-07-17

## Context

A single “payments” model will conflate identity, routing, fraud, compliance, and delivery concerns. DDD bounded contexts keep language and ownership clear for teaching and plugins.

## Decision

Organize the system into explicit bounded contexts (see [bounded-contexts.md](../architecture/bounded-contexts.md)). Cross-context integration uses:

- Published **domain/integration events**
- **Anti-corruption layers** at plugin boundaries
- Shared kernel limited to primitive IDs, money, and correlation types—not rich shared entities

Ubiquitous language is defined in the [glossary](../glossary/README.md) and domain model docs.

## Consequences

- Clear ownership and plugin surfaces per context
- Some duplication of read models across contexts (accepted under CQRS)
- Requires event catalog discipline
