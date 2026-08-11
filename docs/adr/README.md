# Architecture Decision Records

ADRs capture **why** we chose a path, not only **what** we built.

## Format

Each ADR uses:

- **Status:** Proposed | Accepted | Deprecated | Superseded
- **Context → Decision → Consequences**
- Optional **Alternatives considered**

## Index

| ID | Title | Status |
|----|-------|--------|
| [ADR-0001](0001-record-architecture-decisions.md) | Record architecture decisions | Accepted |
| [ADR-0002](0002-scope-and-non-goals.md) | Scope and non-goals | Accepted |
| [ADR-0003](0003-monorepo-structure.md) | Monorepo structure | Accepted |
| [ADR-0004](0004-hexagonal-clean-architecture.md) | Hexagonal + Clean Architecture | Accepted |
| [ADR-0005](0005-ddd-bounded-contexts.md) | DDD bounded contexts | Accepted |
| [ADR-0006](0006-kotlin-spring-boot.md) | Kotlin, Spring Boot 3, Java 21 | Accepted |
| [ADR-0007](0007-plugin-architecture.md) | Plugin architecture (SPI) | Accepted |
| [ADR-0008](0008-event-driven-kafka.md) | Event-driven architecture with Kafka | Accepted |
| [ADR-0009](0009-cqrs-where-appropriate.md) | CQRS where appropriate | Accepted |
| [ADR-0010](0010-api-first-openapi.md) | API-first design with OpenAPI | Accepted |
| [ADR-0011](0011-persistence-postgres-redis.md) | PostgreSQL + Redis | Accepted |
| [ADR-0012](0012-security-authn-authz.md) | Authentication & authorization | Accepted |
| [ADR-0013](0013-idempotency.md) | Idempotency strategy | Accepted |
| [ADR-0014](0014-multi-language-sdks.md) | Multi-language SDKs | Accepted |
| [ADR-0015](0015-observability.md) | Observability stack | Accepted |
| [ADR-0016](0016-cloud-native-deployment.md) | Cloud-native deployment | Accepted |
| [ADR-0017](0017-apache-license.md) | Apache License 2.0 | Accepted |
| [ADR-0018](0018-testing-strategy.md) | Testing strategy | Accepted |
| [ADR-0019](0019-governance-rfc.md) | Governance & RFC process | Accepted |
| [ADR-0020](0020-gradle-build-system.md) | Gradle multi-project build | Accepted |
| [ADR-0021](0021-payment-compliance-vs-agent-governance.md) | Payment compliance vs AI agent governance | Accepted |
| [ADR-0022](0022-governed-extension-patterns.md) | Governed extension patterns (non-agent) | Accepted |

## Process

1. Open a PR titled `adr: <short title>`
2. Status starts as **Proposed**
3. After review, merge as **Accepted** (or reject)
4. Never delete ADRs; mark **Deprecated** / **Superseded** with a link to the replacement

New ADRs continue from `0023`.
