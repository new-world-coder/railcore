# Bounded Contexts

Each context is independently deployable *in principle*. In Phase 1–2 they may share a process for simplicity, but **module and package boundaries** still apply.

## Context Map

```mermaid
flowchart LR
  subgraph Edge
    GW[API Gateway]
    IAM[Identity and Access]
  end

  subgraph Core
    PAY[Payment Orchestration]
    RT[Routing]
    EVT[Event Platform]
  end

  subgraph Hooks
    FR[Fraud]
    RK[Risk]
    CMP[Compliance]
  end

  subgraph Platform
    AUD[Audit]
    NTF[Notifications / Webhooks]
    OBS[Observability]
  end

  subgraph Ext
    PLG[Plugin Runtime]
  end

  GW --> IAM
  GW --> PAY
  PAY --> RT
  PAY --> FR
  PAY --> RK
  PAY --> CMP
  PAY --> EVT
  RT --> PLG
  FR --> PLG
  RK --> PLG
  CMP --> PLG
  PAY --> PLG
  EVT --> NTF
  EVT --> AUD
  GW --> OBS
  PAY --> OBS
```

## Context Catalog

### 1. Identity & Access

- **Responsibility:** principals, API keys, JWT validation, scopes, tenant binding
- **Owns:** `Tenant` auth views, API key digests, role/scope grants
- **Publishes:** `PrincipalAuthenticated` (optional), never payment facts
- **Consumes:** —
- **SPI:** `IdentityProvider`

### 2. API Gateway / Edge

- **Responsibility:** TLS termination patterns, rate limiting, request validation, idempotency header capture, routing to services
- **Owns:** rate-limit policies, edge middleware config
- **Publishes:** edge access logs / metrics
- **Consumes:** Identity decisions

### 3. Payment Orchestration

- **Responsibility:** lifecycle of `PaymentIntent` and `PaymentAttempt`
- **Owns:** intent aggregate, attempt entities, orchestration policy
- **Publishes:** payment domain events
- **Consumes:** routing decisions, fraud/risk/compliance results, provider outcomes
- **SPI consumers:** `PaymentProvider`, hook providers

### 4. Routing

- **Responsibility:** select provider candidates and order
- **Owns:** `RoutingDecision`
- **Publishes:** `PaymentIntentRouted` / routing events
- **Consumes:** intent created / routing requested
- **SPI:** `RoutingStrategy`

### 5. Fraud

- **Responsibility:** allow/deny/review signals for intents/attempts
- **Owns:** `FraudAssessment` records
- **SPI:** `FraudProvider`

### 6. Risk

- **Responsibility:** risk level signals for policy thresholds
- **Owns:** `RiskAssessment`
- **SPI:** `RiskProvider`

### 7. Compliance

- **Responsibility:** **payment-domain** pass/fail/manual checks before or after attempts (sanctions/geo/policy-style hooks via plugins)
- **Owns:** `ComplianceResult`
- **SPI:** `ComplianceProvider`
- **Not this context:** AI agent authorization, model inventory, or tool four-eyes planes ([ADR-0021](../adr/0021-payment-compliance-vs-agent-governance.md)). Those require a future RFC if agents ever enter scope.
- **Differentiator:** teachable, replaceable regulatory *gating* on the payment path—not a standalone “compliant agent” product

### 8. Event Platform

- **Responsibility:** event envelope, outbox relay, topic naming, consumer utilities
- **Owns:** outbox schema, event serialization conventions
- **Publishes:** integration events to Kafka (and local bus)

### 9. Audit

- **Responsibility:** immutable trail of security and business-significant actions
- **Owns:** `AuditRecord`
- **SPI:** `AuditSink`
- **Optional pattern:** hash-chained reference adapter for tamper-evident teaching demos ([ADR-0022](../adr/0022-governed-extension-patterns.md))

### 10. Notifications

- **Responsibility:** webhook delivery, retries, notification channels
- **Owns:** `WebhookEndpoint`, delivery attempts
- **SPI:** `NotificationProvider`, `WebhookPublisher`

### 11. Observability

- **Responsibility:** telemetry conventions, dashboards-as-code
- **Owns:** metric/trace naming standards (not business data)

### 12. Developer Experience

- **Responsibility:** sandbox, samples, developer portal, SDK docs
- **Owns:** sample apps, portal content (not production money movement)

### 13. Plugin Runtime

- **Responsibility:** discovery, lifecycle, health, version negotiation; capability allowlists; optional pause/kill ([ADR-0022](../adr/0022-governed-extension-patterns.md))
- **Owns:** plugin descriptors, load order, pause state
- **Cross-cutting:** used by all SPI consumers

## Integration Rules

1. **No shared mutable entities** across contexts—share IDs and events
2. **ACL (anti-corruption layer)** at every plugin boundary
3. Prefer **async events** for cross-context fan-out; sync calls only for in-request gating (fraud/risk/compliance/routing)
4. Sync gating calls go through ports, never concrete plugins
5. Required gating plugins **fail closed** when missing, unhealthy, or paused unless tenant policy explicitly soft-fails a named check (ADR-0022)

## Team / Module Alignment (suggested)

| Context | Module path |
|---------|-------------|
| Identity & Access | `core/identity` or `gateway` + security |
| Gateway | `gateway/` |
| Payments | `payments/` |
| Routing | `routing/` |
| Fraud / Risk / Compliance | `fraud/`, `risk/`, `compliance/` |
| Events | `events/` |
| Audit | `audit/` |
| Notifications | `notifications/` |
| Plugins | `plugins/` |
| Dashboard / DX | `dashboard/`, `examples/`, `samples/` |

## Vocabulary note

| Phrase | Means in RailCore |
|--------|-------------------|
| Compliance | Payment-flow `ComplianceProvider` gating |
| Governance | OSS process (ADR-0019), unless qualified |
| AI agent governance | Out of scope until RFC (ADR-0021) |