# ADR-0020: Gradle Multi-Project Build

- **Status:** Accepted
- **Date:** 2026-07-17

## Context

Independent modules must compile in isolation where practical while sharing dependency versions and quality plugins.

## Decision

Use **Gradle** with Kotlin DSL:

- Version catalog (`libs.versions.toml`) for dependency alignment
- Multi-project modules mirroring bounded contexts / deployables
- Consistent Kotlin + Java toolchain (21)
- Spotless / detekt (or equivalent) for formatting and static analysis in Phase 1

Composite builds for SDKs only if language ecosystems require it; JVM modules stay in one Gradle build.

## Consequences

- Single `./gradlew build` for core platform
- Non-JVM SDKs use their native tooling invoked from CI
- Learning curve for contributors new to Gradle—mitigated by docs
