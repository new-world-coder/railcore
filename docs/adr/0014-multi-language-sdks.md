# ADR-0014: Multi-Language SDKs

- **Status:** Accepted
- **Date:** 2026-07-17

## Context

Architects evaluate platforms partly via client ergonomics. Multiple SDKs also prove OpenAPI quality.

## Decision

Ship thin, elegant SDKs for:

- TypeScript
- Python
- Java
- C#
- Go

Public surface example:

```typescript
const client = new RailCoreClient({ apiKey: "..." });
await client.payments.create({
  amount: 100,
  currency: "USD",
  destination: "bank",
});
```

Prefer **OpenAPI Generator** (or equivalent) with hand-written facades for ergonomics. SDKs must not embed business logic belonging in the server.

## Consequences

- CI validates generation freshness against OpenAPI
- Language idioms may wrap generated clients
- Release versioning aligns SDK majors with OpenAPI majors where possible
