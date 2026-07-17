# Vision

**RailCore** is an open-source reference architecture for building modular, cloud-native **payment orchestration** systems.

## Why RailCore Exists

Enterprise payment systems are often understood only through vendor marketing or opaque production codebases. Architects and engineers need a **teachable, production-inspired** reference that shows how orchestration platforms are structured—without becoming a bank, a wallet, or a money transmitter.

RailCore exists to:

- Teach hexagonal / clean / DDD architecture through a realistic FinTech domain
- Demonstrate plugin-based extensibility for providers, risk, fraud, and compliance
- Provide API-first contracts and multi-language SDK skeletons
- Serve as a contribution-friendly flagship OSS project for learning and reuse

## What RailCore Is

- A **payment orchestration** reference: route, attempt, observe, and reconcile payment intents across pluggable providers
- An **educational platform**: every module is independently understandable
- A **contract-first** system: interfaces and OpenAPI before implementations
- A **cloud-native** blueprint: Twelve-Factor, containers, Kubernetes, observability

## What RailCore Is Not

| Not this | Why |
|----------|-----|
| A Stripe clone | No commercial product imitation |
| A banking platform | No ledgers of customer deposits as a product |
| A payment gateway | Orchestrates; does not own rails |
| A wallet / custody system | Explicit non-goal |
| Money transmission / lending / credit | Explicit non-goal |

RailCore models **orchestration only**.

## Success Criteria

1. A new contributor can understand the architecture from docs alone in under an hour
2. Every subsystem is independently replaceable via contracts
3. The repository builds and tests cleanly at the end of each phase
4. ADRs justify every major technical choice
5. The project feels comparable in maturity to Spring Boot, OpenTelemetry, Dapr, or Apache-style OSS

## Guiding Preferences

Interfaces over inheritance · Composition over coupling · Explicitness over cleverness · Examples over explanations · Small modules over monoliths · Contracts over implementations · Architecture over features · Teaching over abstraction
