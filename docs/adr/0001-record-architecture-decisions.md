# ADR-0001: Record Architecture Decisions

- **Status:** Accepted
- **Date:** 2026-07-17

## Context

RailCore is intended as a long-lived educational and reference OSS project. Without a durable decision log, contributors will re-litigate fundamentals and newcomers will not understand trade-offs.

## Decision

Adopt Architecture Decision Records (ADRs) in `docs/adr/`, numbered sequentially, using Context / Decision / Consequences. Foundational ADRs are accepted before production code.

## Consequences

- Every significant technical choice is reviewable in PRs
- Superseding requires a new ADR; history is preserved
- Slight documentation overhead on large changes
