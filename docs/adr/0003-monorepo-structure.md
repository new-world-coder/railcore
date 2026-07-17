# ADR-0003: Monorepo Structure

- **Status:** Accepted
- **Date:** 2026-07-17

## Context

RailCore spans core services, plugins, SDKs, infra, and docs. Multi-repo splits increase contribution friction and version skew for a teaching project.

## Decision

Use a single **monorepo** with top-level areas:

```
railcore/
  docs/           # architecture, ADRs, guides
  core/           # orchestration domain & application services
  api/            # HTTP adapters / OpenAPI-facing modules
  gateway/        # edge concerns
  payments/       # payment orchestration module
  routing/        # routing engine
  events/         # event contracts & bus adapters
  audit/ fraud/ risk/ compliance/ notifications/
  dashboard/      # ops UI skeleton
  plugins/        # reference plugins
  sdk/            # language SDKs
  terraform/ kubernetes/ docker/
  tests/          # cross-cutting integration/contract tests
  examples/ samples/
```

Each directory ships a `README.md` explaining purpose and boundaries.

## Alternatives considered

- Polyrepo per service — rejected for contributor and versioning complexity
- Single mega-module — rejected; undermines modular teaching goals

## Consequences

- One CI pipeline can enforce contracts across modules
- Clear ownership via CODEOWNERS later
- Requires disciplined module boundaries (enforced by Gradle + packaging)
