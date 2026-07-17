# ADR-0018: Testing Strategy

- **Status:** Accepted
- **Date:** 2026-07-17

## Context

A reference architecture without trustworthy tests teaches the wrong lessons.

## Decision

Layered testing:

| Layer | Tools | Focus |
|-------|-------|--------|
| Unit | JUnit 5, Kotlin test | Domain invariants, pure logic |
| Adapter | Spring tests, WireMock | HTTP/providers isolation |
| Integration | Testcontainers | Postgres, Redis, Kafka |
| Contract | OpenAPI / Pact-style | API & plugin contracts |
| Architecture | ArchUnit (or equivalent) | Layer dependency rules |

CI must run unit + architecture tests on every PR; integration on main and nightly as capacity allows.

## Consequences

- Plugins ship contract test fixtures
- Slower CI if all Testcontainers run always—use profiling/tags
- Documentation includes “how to run tests” as a first-class guide
