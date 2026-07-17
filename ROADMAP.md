# Roadmap

Status legend: `planned` · `in progress` · `done` · `deferred`

This roadmap tracks **repository maturity**, not commercial feature count. Prefer fewer, excellent modules over broad incomplete surfaces.

---

## Phase 0 — Architecture Freeze (current)

| Item | Status |
|------|--------|
| Vision & scope boundaries | done |
| ADR set (foundational) | done |
| Domain model & bounded contexts | done |
| Event catalog | done |
| OpenAPI design (v0) | done |
| Implementation plan | done |
| Community review gate | **in progress** |

**Exit criteria:** Maintainers approve architecture docs; no production application code until review sign-off.

---

## Phase 1 — Foundation Scaffolding

| Item | Status |
|------|--------|
| Monorepo layout (`core/`, `docs/`, `plugins/`, `sdk/`, `docker/`, …) | planned |
| Root README, CONTRIBUTING, GOVERNANCE, SECURITY, LICENSE | planned |
| Gradle multi-project build (Kotlin / Java 21 / Spring Boot 3) | planned |
| Core domain interfaces & plugin SPI | planned |
| OpenAPI published under `docs/architecture/openapi/` | planned |
| SDK skeletons (TS, Python, Java, C#, Go) | planned |
| Docker Compose (Postgres, Redis, Kafka) | planned |
| GitHub Actions CI (build, lint, test placeholders) | planned |
| Per-directory README stubs | planned |

**Exit criteria:** Empty/skeleton modules compile; CI green; docs navigable from README.

---

## Phase 2 — Core Orchestration Slice

| Item | Status |
|------|--------|
| API Gateway skeleton (auth, rate limit, idempotency headers) | planned |
| Payment Orchestration service (create / get / cancel intent) | planned |
| Routing engine + default strategy plugin | planned |
| In-memory / Kafka event bus adapter | planned |
| AuthN/Z (API keys + JWT resource server) | planned |
| Audit sink interface + Postgres reference sink | planned |
| Plugin loader lifecycle | planned |
| Dashboard skeleton (read-only ops UI) | planned |

**Exit criteria:** Happy-path payment intent flows end-to-end in sandbox with one mock provider.

---

## Phase 3 — Reference Ecosystem

| Item | Status |
|------|--------|
| Example provider / fraud / risk / compliance plugins | planned |
| Webhooks + retry policies | planned |
| Notification framework | planned |
| Observability (OpenTelemetry, Prometheus, Grafana) | planned |
| Developer portal / samples | planned |
| Contract tests, Testcontainers, WireMock | planned |
| Kubernetes + Terraform reference manifests | planned |
| GOOD_FIRST_ISSUES.md populated | planned |

**Exit criteria:** Documented tutorials; sample apps; measurable observability; contribution path clear.

---

## Beyond Phase 3 (deferred until demanded)

- Workflow engine beyond linear orchestration
- Tax / ERP connector reference plugins
- Multi-region deployment cookbook
- Formal threat-model tooling integration
- Additional language SDKs

---

## Non-Goals (permanent)

Wallets · stored balances · custody · lending · interest · money transmission as a product · credit · cloning commercial payment products

---

## Versioning Intent

| Version | Meaning |
|---------|---------|
| `0.x` | Architecture + scaffolding; APIs may change |
| `1.0` | Stable orchestration core contracts + OpenAPI compatibility guarantees |
| `1.x+` | Additive plugins, SDKs, and ops maturity |

See [docs/adr](docs/adr/README.md) for decision history. Update this file at the end of every phase.
