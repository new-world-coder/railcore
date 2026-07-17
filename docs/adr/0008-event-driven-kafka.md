# ADR-0008: Event-Driven Architecture with Kafka

- **Status:** Accepted
- **Date:** 2026-07-17

## Context

Orchestration, audit, webhooks, and analytics need asynchronous, durable fan-out without coupling producers to consumers.

## Decision

- Adopt **event-driven integration** between bounded contexts
- Use **Apache Kafka** as the default production-style broker
- Provide an **in-memory / local bus adapter** for unit tests and lightweight demos
- Events are versioned, typed, and catalogued (see [event-catalog.md](../architecture/event-catalog.md))
- Prefer **at-least-once** delivery with idempotent consumers

## Alternatives considered

- RabbitMQ — fine for queues; Kafka preferred for log/event teaching and replay
- Outbox-only without broker — insufficient for multi-consumer reference

## Consequences

- Local Docker Compose includes Kafka (or Redpanda-compatible API if substituted later via ADR)
- Schema evolution rules required (additive fields preferred)
- Operational complexity for newcomers; mitigated by Compose profiles
