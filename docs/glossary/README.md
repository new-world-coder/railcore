# Glossary

| Term | Definition |
|------|------------|
| **AI agent governance** | Control plane for authorizing autonomous agent *actions* (registry, autonomy limits, tool approvals, kill switch, AI evidence packs). **Out of scope** for RailCore Phases 1–3; requires RFC per [ADR-0021](../adr/0021-payment-compliance-vs-agent-governance.md). Not the same as payment compliance. |
| **Attempt** | One try to fulfill a payment intent through a provider plugin |
| **Audit record** | Immutable security/business trail entry; written via `AuditSink` |
| **Bounded context** | Explicit linguistic and ownership boundary in the domain |
| **Compliance (payment)** | Sync gating checks on a payment intent/attempt (`ComplianceProvider` → `pass\|fail\|manual`). Educational hooks for regulated payment flows—not a legal compliance guarantee and not AI agent governance. |
| **Destination** | Logical target category for orchestration/routing (not a wallet) |
| **Governance (OSS)** | Maintainer roles, RFC process, and project norms ([ADR-0019](../adr/0019-governance-rfc.md)). Distinct from payment compliance and AI agent governance. |
| **Idempotency key** | Client key that makes a mutating request safely retryable |
| **Orchestration** | Coordinating route, hooks, and provider attempts for an intent |
| **Payment intent** | Client-requested payment outcome under orchestration |
| **Plugin / SPI** | Replaceable capability behind a stable interface |
| **Provider** | External payment rail adaptor reached via `PaymentProvider` |
| **Rail** | Metaphor for a payment pathway; RailCore does not own rails |
| **Routing strategy** | Plugin that selects and orders providers |
| **Tenant** | Isolation unit for config, credentials, and data |
| **Webhook** | HTTP callback delivering integration events to tenants |

See also [domain-model.md](../architecture/domain-model.md), [ADR-0021](../adr/0021-payment-compliance-vs-agent-governance.md), and [ADR-0022](../adr/0022-governed-extension-patterns.md).
