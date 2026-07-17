# ADR-0006: Kotlin, Spring Boot 3, Java 21

- **Status:** Accepted
- **Date:** 2026-07-17

## Context

The backend needs a mature ecosystem for DI, security, observability, and enterprise patterns while remaining approachable to contributors.

## Decision

- **Language:** Kotlin (primary) on **JVM 21**
- **Framework:** Spring Boot 3.x
- **Build:** Gradle (Kotlin DSL) multi-project — see ADR-0020

Java interop remains first-class so Java-only contributors can work in adapters and plugins.

## Alternatives considered

- Go microservices — excellent ops story, weaker teaching alignment with enterprise Spring ecosystems
- Node/TypeScript monolith — weaker for multi-module JVM plugin demos
- Quarkus / Micronaut — valid; Spring chosen for familiarity and ecosystem breadth for the target audience

## Consequences

- Strong Spring Security / Actuator / OTel integration
- JVM memory footprint higher than Go; acceptable for reference architecture
- Contributors need JDK 21 toolchain
