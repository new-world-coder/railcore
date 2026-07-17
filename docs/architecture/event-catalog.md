# Event Catalog

Events are the integration language of RailCore. Consumers must be **idempotent**. Prefer additive schema evolution.

## Envelope

Every event published to the bus uses:

```json
{
  "eventId": "01J…",
  "eventType": "payment_intent.created",
  "eventVersion": 1,
  "occurredAt": "2026-07-17T12:00:00Z",
  "tenantId": "ten_…",
  "correlationId": "corr_…",
  "causationId": "evt_or_req_…",
  "producer": "payments",
  "data": {}
}
```

- `eventId`: ULID/UUID, unique
- `eventVersion`: integer per `eventType`
- `correlationId`: end-to-end business/request correlation
- `causationId`: immediate cause (HTTP request id or parent event id)

## Topic Naming

```
railcore.<context>.<aggregate-or-stream>.v1
```

Examples:

- `railcore.payments.payment-intent.v1`
- `railcore.routing.decision.v1`
- `railcore.audit.record.v1`
- `railcore.notifications.webhook.v1`

## Catalog

### Payment Orchestration

| eventType | v | When | data (core fields) | Consumers |
|-----------|---|------|--------------------|-----------|
| `payment_intent.created` | 1 | Intent persisted | `intentId`, `amount`, `currency`, `destination` | routing, audit, analytics |
| `payment_intent.routing_requested` | 1 | Orchestrator asks for route | `intentId` | routing |
| `payment_intent.cancelled` | 1 | Cancelled before terminal success | `intentId`, `reason?` | audit, webhooks |
| `payment_attempt.started` | 1 | Provider call begins | `intentId`, `attemptId`, `providerId` | audit, obs |
| `payment_attempt.succeeded` | 1 | Provider success | `intentId`, `attemptId`, `providerReference?` | orchestration, webhooks |
| `payment_attempt.failed` | 1 | Provider failure | `intentId`, `attemptId`, `failureCode`, `failureMessage?` | orchestration, risk |
| `payment_intent.succeeded` | 1 | Intent terminal success | `intentId`, `finalAttemptId` | webhooks, audit, analytics |
| `payment_intent.failed` | 1 | Intent terminal failure | `intentId`, `reason` | webhooks, audit |

### Routing

| eventType | v | When | data | Consumers |
|-----------|---|------|------|-----------|
| `routing.decision_made` | 1 | Strategy selected providers | `intentId`, `decisionId`, `selectedProviderIds[]`, `strategyId`, `reasonCodes[]` | payments, audit |

### Fraud / Risk / Compliance

| eventType | v | When | data | Consumers |
|-----------|---|------|------|-----------|
| `fraud.assessment_completed` | 1 | Hook finished | `intentId`, `decision`, `reasons[]` | payments, audit |
| `risk.assessment_completed` | 1 | Hook finished | `intentId`, `level`, `reasons[]` | payments, audit |
| `compliance.check_completed` | 1 | Hook finished | `intentId`, `status`, `checks[]` | payments, audit |

### Notifications

| eventType | v | When | data | Consumers |
|-----------|---|------|------|-----------|
| `webhook.delivery_scheduled` | 1 | Outbound queued | `endpointId`, `payloadEventId` | obs |
| `webhook.delivery_succeeded` | 1 | HTTP 2xx | `endpointId`, `attempt` | audit |
| `webhook.delivery_failed` | 1 | Exhausted retries | `endpointId`, `attempt`, `error` | audit, ops |

### Audit / Platform

| eventType | v | When | data | Consumers |
|-----------|---|------|------|-----------|
| `audit.record_written` | 1 | Sink accepted record | `auditId`, `action`, `resourceType`, `resourceId` | analytics (optional) |
| `plugin.registered` | 1 | Plugin loaded | `pluginId`, `capabilities[]` | obs, dashboard |
| `plugin.health_changed` | 1 | Health status change | `pluginId`, `status` | obs, routing |

## Payment Happy Path (sequence)

```mermaid
sequenceDiagram
  participant C as Client
  participant G as Gateway
  participant P as Payments
  participant R as Routing
  participant F as Fraud/Risk/Compliance
  participant V as Provider Plugin
  participant E as Event Bus
  participant W as Webhooks

  C->>G: POST /v1/payments (Idempotency-Key)
  G->>P: CreatePaymentIntent
  P->>E: payment_intent.created
  P->>R: Request route
  R->>E: routing.decision_made
  P->>F: Sync assessments
  F->>E: *.assessment_completed / check_completed
  P->>V: Attempt payment
  P->>E: payment_attempt.started
  V-->>P: success
  P->>E: payment_attempt.succeeded
  P->>E: payment_intent.succeeded
  E->>W: deliver webhook
  P-->>G: 201 PaymentIntent
  G-->>C: 201
```

## Delivery Guarantees

- Producer: transactional outbox → at-least-once to Kafka
- Consumer: idempotent by `eventId` (processed-events store)
- Ordering: per `intentId` partition key on payment topics

## Versioning Rules

1. Add optional fields without bumping `eventVersion` when backward compatible
2. Breaking changes → new `eventVersion` and dual-publish period
3. Never reuse `eventType` strings for different meanings
