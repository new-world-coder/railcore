# ADR-0010: API-First Design with OpenAPI

- **Status:** Accepted
- **Date:** 2026-07-17

## Context

SDKs, gateway, and external integrators need a single contract source. Code-first APIs drift; teaching projects benefit from explicit contracts.

## Decision

- Design HTTP APIs in **OpenAPI 3.1** under `docs/architecture/openapi/`
- Treat the OpenAPI document as the source of truth for public HTTP surface
- Generate server stubs / client SDKs where practical
- Version the API as `/v1` with compatibility rules documented in the API style guide (Phase 1)

## Consequences

- Design review happens on YAML/JSON before Kotlin controllers stabilize
- Breaking changes require major version or explicit deprecation ADR
- Internal admin endpoints may lag public OpenAPI initially (documented separately)
