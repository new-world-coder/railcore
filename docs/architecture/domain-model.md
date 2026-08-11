# Domain Model

RailCore’s domain models **payment orchestration**, not banking ledgers or wallets.

## Ubiquitous Language (core)

| Term | Meaning |
|------|---------|
| **Tenant** | Isolation boundary for configuration, keys, and data |
| **Payment Intent** | Desired payment outcome requested by a client; orchestrated, not settled by RailCore itself |
| **Payment Attempt** | Single try to fulfill an intent via a provider |
| **Route / Routing Decision** | Choice of provider(s) and strategy outcome for an intent |
| **Provider** | External rail/adaptor reached through `PaymentProvider` plugin |
| **Destination** | Logical sink type for funds movement instruction (e.g., `bank`, `card_rail`)—opaque to core beyond routing attributes |
| **Money** | Amount + ISO-4217 currency (minor units integer) |
| **Idempotency Key** | Client-supplied key scoping safe retries |
| **Correlation ID** | Cross-service trace of a business operation |
| **Webhook Endpoint** | Tenant-registered callback URL for event delivery |
| **Audit Record** | Immutable security/business trail entry |

## Aggregates & Entities

### Payment Intent (aggregate root) — Payments context

```
PaymentIntent
  id: PaymentIntentId
  tenantId: TenantId
  status: PaymentIntentStatus
  amount: Money
  destination: DestinationRef
  metadata: Map<string,string>   # non-sensitive bag
  createdAt / updatedAt
  attempts: list<PaymentAttempt>  # or referenced by id
  routingDecisionId?: RoutingDecisionId
```

**Statuses:** `created` → `routing` → `processing` → `succeeded` | `failed` | `cancelled`  
(Intermediate: `requires_action` reserved for future plugin-driven flows; not a wallet top-up.)

**Invariants:**

- Amount must be > 0
- Currency must be supported by tenant config
- Terminal statuses are immutable
- At most one “in-flight” attempt unless strategy explicitly allows parallel attempts (default: sequential)

### Payment Attempt (entity)

```
PaymentAttempt
  id: PaymentAttemptId
  intentId: PaymentIntentId
  providerId: PluginId
  status: AttemptStatus
  providerReference?: string
  failureCode?: string
  failureMessage?: string
  startedAt / completedAt
```

**Statuses:** `pending` → `succeeded` | `failed` | `timed_out`

### Routing Decision (aggregate) — Routing context

```
RoutingDecision
  id: RoutingDecisionId
  intentId: PaymentIntentId
  strategyId: PluginId
  candidates: list<ProviderCandidate>
  selected: list<ProviderCandidate>  # ordered
  reasonCodes: list<string>
  decidedAt
```

### Tenant (aggregate) — Identity / Platform

```
Tenant
  id: TenantId
  name
  status: active|suspended
  authConfigRef
```

### Webhook Endpoint (entity) — Notifications / Platform

```
WebhookEndpoint
  id
  tenantId
  url
  secretRef
  eventTypes: set<EventType>
  status: active|disabled
```

### Audit Record (entity) — Audit context

```
AuditRecord
  id
  tenantId
  actor
  action
  resourceType / resourceId
  correlationId
  payloadHash
  occurredAt
```

### Assessments (value objects / records) — Fraud / Risk / Compliance

```
FraudAssessment { intentId, providerId, score?, decision: allow|deny|review, reasons[] }
RiskAssessment  { intentId, providerId, level: low|medium|high, reasons[] }
ComplianceResult { intentId, providerId, status: pass|fail|manual, checks[] }
```

`manual` is the payment-domain human-oversight path (ops review), not a general AI tool-approval plane. See [ADR-0021](../adr/0021-payment-compliance-vs-agent-governance.md).

These are **hooks**, not underwriting products. Core stores results for orchestration gating.

## Value Objects

- `Money(amountMinor: Long, currency: Currency)`
- `PaymentIntentId`, `TenantId`, … (typed IDs)
- `DestinationRef(type: String, attributes: Map)`
- `PluginId(name: String, version: String)`

## Domain Services

- `OrchestrationPolicy` — when to route, attempt, retry, mark terminal
- `AttemptSequencer` — sequential vs parallel attempts (default sequential)
- `IdempotencyGuard` — application-level; storage via port

## Domain Events (raised by aggregates)

See [event-catalog.md](event-catalog.md). Examples:

- `PaymentIntentCreated`
- `PaymentIntentRouted`
- `PaymentAttemptStarted`
- `PaymentAttemptCompleted`
- `PaymentIntentSucceeded`
- `PaymentIntentFailed`
- `PaymentIntentCancelled`

## Explicit Non-Entities

RailCore does **not** model as first-class domain:

- Customer wallet balance
- Ledger accounts for custody
- Loan / credit line
- Interest accrual

## Relationship Sketch

```mermaid
erDiagram
  Tenant ||--o{ PaymentIntent : owns
  PaymentIntent ||--o{ PaymentAttempt : has
  PaymentIntent ||--o| RoutingDecision : uses
  RoutingDecision }o--|| RoutingStrategy : via_plugin
  PaymentAttempt }o--|| PaymentProvider : via_plugin
  PaymentIntent ||--o| FraudAssessment : gated_by
  PaymentIntent ||--o| RiskAssessment : gated_by
  PaymentIntent ||--o| ComplianceResult : gated_by
  Tenant ||--o{ WebhookEndpoint : registers
```
