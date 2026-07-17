# ADR-0013: Idempotency Strategy

- **Status:** Accepted
- **Date:** 2026-07-17

## Context

Clients retry under network failure. Duplicate payment creation is unacceptable for an orchestration reference.

## Decision

- Clients MAY send `Idempotency-Key` header on mutating payment endpoints
- Server stores key → request hash → response snapshot in **Redis** with TTL, backed by durable record for completed creates when required
- Same key + same payload → replay stored response
- Same key + different payload → `409 Conflict`
- Missing key → processing allowed but documented as non-idempotent for that call (discouraged)

Keys are scoped by `tenantId` + API principal.

## Consequences

- All SDK create helpers generate or accept idempotency keys
- Gateway and payments module share a common idempotency port
- Clock/TTL tuning documented in ops guides
