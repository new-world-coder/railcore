# Implementation Plan

**Gate:** No production application code until architecture review sign-off on this pack.

Source requirements: [SOURCE_PROMPT.md](../SOURCE_PROMPT.md)

---

## Principles for Implementation

1. Teach architecture through small, compiling modules
2. Contracts (SPI + OpenAPI) before adapters
3. One vertical slice before breadth
4. Update ADRs / ROADMAP at every phase exit
5. Never implement non-goals (wallets, custody, lending, etc.)

---

## Phase 0 — Architecture Freeze (this deliverable)

**Artifacts (done for review):**

- [x] VISION.md, ROADMAP.md
- [x] ADR-0001 … ADR-0022
- [x] Domain model, bounded contexts, event catalog
- [x] OpenAPI v0.1 design
- [x] This implementation plan
- [x] Scope lock: payment compliance vs AI agent governance (ADR-0021, ADR-0022)

**Review checklist for you:**

- [ ] Scope / non-goals acceptable (including ADR-0021 agent non-goal)
- [ ] Bounded contexts match your mental model
- [ ] Event names and payment lifecycle OK
- [ ] OpenAPI surface sufficient for Phase 2 slice
- [ ] Tech stack ADRs OK (Kotlin/Spring/Kafka/Postgres/Redis)
- [ ] Compliance differentiator understood as payment gating + audit—not an agent guardian
- [ ] Any ADRs to reject or supersede before coding?

**Exit:** Explicit “approve Phase 1” message in chat (or annotated markdown feedback).

---

## Phase 1 — Repository Scaffolding (after approval)

### 1.1 Community & docs skeleton

| Deliverable | Notes |
|-------------|--------|
| README.md | World-class; badges placeholders; architecture mermaid |
| CONTRIBUTING, GOVERNANCE, CODE_OF_CONDUCT, SECURITY, SUPPORT, LICENSE | Apache-2.0 |
| GOOD_FIRST_ISSUES, DISCUSSIONS | Starter content |
| docs/* guides stubs | developer, plugin, sdk, security, glossary |

### 1.2 Build & modules

| Deliverable | Notes |
|-------------|--------|
| Gradle multi-project | Empty modules mirroring monorepo map |
| `core` SPI interfaces | PaymentProvider, RoutingStrategy, … |
| Package READMEs | Every module |

### 1.3 Contracts & DX

| Deliverable | Notes |
|-------------|--------|
| OpenAPI committed + lint in CI | Spectral or equivalent |
| SDK skeletons | TS/Python/Java/C#/Go — thin facades |
| Docker Compose | Postgres, Redis, Kafka |
| GitHub Actions | build + unit test placeholders |

**Phase 1 exit:** `./gradlew build` green; Compose up documented; no full orchestration yet.

---

## Phase 2 — Vertical Slice

### Happy path

`POST /v1/payments` → persist intent → route (default strategy) → mock fraud allow → mock provider success → events → `GET /v1/payments/{id}`

### Work packages (suggested order)

1. **Identity + Gateway** — API key auth, rate limit stub, idempotency middleware
2. **Payments write model** — aggregates, Postgres, outbox
3. **Routing** — default `RoutingStrategy` plugin
4. **Event bus** — Kafka adapter + in-memory for tests
5. **Mock PaymentProvider** — deterministic sandbox success/fail
6. **AuditSink** — Postgres reference
7. **Plugin loader** — register reference plugins
8. **Dashboard skeleton** — list intents read-only

**Phase 2 exit:** Documented curl/SDK happy path; Testcontainers integration test green.

---

## Phase 3 — Ecosystem Hardening

1. Webhook publisher + retries
2. Fraud/risk/compliance example plugins
3. OTel + Prometheus + Grafana assets
4. Samples / developer portal
5. WireMock provider tests, contract tests
6. Kubernetes + Terraform references
7. Populate GOOD_FIRST_ISSUES

**Phase 3 exit:** Tutorial “build a plugin in 30 minutes”; observability demo; contribution path proven.

---

## Suggested First Code PR (after approval)

**Title:** `chore: phase 1 monorepo scaffold`

**Contains:** directory tree, Gradle skeleton, SPI interfaces only, Compose, CI, community markdown — **no** business orchestration logic yet.

**Does not contain:** real provider integrations, dashboard features, SDK generation pipelines beyond stubs.

---

## Risk Register

| Risk | Mitigation |
|------|------------|
| Scope creep into wallet/ledger | ADR-0002; PR template checklist |
| Kafka too heavy for newcomers | Compose profile + in-memory bus |
| SPI breakage churn | Freeze SPI at 1.0; RFC for breaks |
| Doc/code drift | CI link checks; ArchUnit; OpenAPI lint |
| Contributor overwhelm | GOOD_FIRST_ISSUES; module READMEs |

---

## Review Feedback Template

Paste into chat or a markdown file:

```markdown
## Architecture review

- Decision: approve Phase 1 | request changes
- Must-change:
  - …
- Nice-to-have:
  - …
- Open questions:
  - …
```
