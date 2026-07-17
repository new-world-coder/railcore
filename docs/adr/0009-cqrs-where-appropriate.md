# ADR-0009: CQRS Where Appropriate

- **Status:** Accepted
- **Date:** 2026-07-17

## Context

Write-side orchestration (intents, attempts, routing decisions) has different consistency and indexing needs than read-side dashboards and developer queries.

## Decision

Apply **CQRS selectively**:

- **Commands:** create/cancel payment intents, record attempt outcomes, admin plugin config
- **Queries:** get intent by id, list intents with filters, dashboard projections

Use separate read models / projections where list/query performance or shape differs from the write aggregate. Do **not** force event-sourced aggregates for everything—start with state-stored aggregates + projected reads.

## Consequences

- Clear handler packages (`command` / `query`)
- Slight duplication between write tables and read projections
- Avoids premature full event sourcing complexity
