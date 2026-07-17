# ADR-0011: Persistence — PostgreSQL + Redis

- **Status:** Accepted
- **Date:** 2026-07-17

## Context

Orchestration needs durable transactional storage for intents/attempts and fast ephemeral storage for idempotency keys, rate limits, and short-lived locks.

## Decision

- **PostgreSQL** — system of record for payment intents, attempts, routing decisions, audit (reference sink), plugin metadata
- **Redis** — idempotency key store, rate limiting counters, optional cache for hot reads
- Use transactional **outbox** pattern in Postgres for reliable event publication to Kafka

## Consequences

- Compose stack includes both services
- Clear ownership: never use Redis as sole source of truth for payment state
- Contributors learn a common FinTech persistence split
