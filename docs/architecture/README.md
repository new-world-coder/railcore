# Architecture Handbook

RailCore is a **payment orchestration** reference architecture. Start here, then dive into linked artifacts.

## Quick Links

| Document | Purpose |
|----------|---------|
| [VISION.md](../../VISION.md) | Why RailCore exists; what it is / is not |
| [ROADMAP.md](../../ROADMAP.md) | Phased delivery |
| [Domain model](domain-model.md) | Aggregates, invariants, language |
| [Bounded contexts](bounded-contexts.md) | Context map and ownership |
| [Event catalog](event-catalog.md) | Integration events & flows |
| [OpenAPI](openapi/openapi.yaml) | Public HTTP contract v0.1 |
| [Implementation plan](implementation-plan.md) | Phased build plan + review gate |
| [ADR index](../adr/README.md) | Architecture decisions |
| [Glossary](../glossary/README.md) | Terms |
| [Source prompt](../SOURCE_PROMPT.md) | Original project brief |

## Architecture Overview

```mermaid
flowchart TB
  Client[Clients / SDKs]
  GW[API Gateway]
  Pay[Payment Orchestration]
  Route[Routing]
  Hooks[Fraud / Risk / Compliance]
  Plugins[Plugin SPI]
  Bus[Event Bus]
  Data[(PostgreSQL)]
  Cache[(Redis)]
  Audit[Audit]
  Hook[Webhooks]

  Client --> GW --> Pay
  Pay --> Route
  Pay --> Hooks
  Route --> Plugins
  Pay --> Plugins
  Hooks --> Plugins
  Pay --> Data
  GW --> Cache
  Pay --> Bus
  Bus --> Audit
  Bus --> Hook
```

## Style Constraints

- Hexagonal / Clean / DDD / SOLID
- Plugins for all non-core capabilities
- API-first OpenAPI
- CQRS where list/query shapes diverge
- Cloud-native, Twelve-Factor, OTel

## Status

**Phase 0 — awaiting human review.** Production code is intentionally not started.
