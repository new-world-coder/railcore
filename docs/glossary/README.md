# Glossary

| Term | Definition |
|------|------------|
| **Attempt** | One try to fulfill a payment intent through a provider plugin |
| **Bounded context** | Explicit linguistic and ownership boundary in the domain |
| **Destination** | Logical target category for orchestration/routing (not a wallet) |
| **Idempotency key** | Client key that makes a mutating request safely retryable |
| **Orchestration** | Coordinating route, hooks, and provider attempts for an intent |
| **Payment intent** | Client-requested payment outcome under orchestration |
| **Plugin / SPI** | Replaceable capability behind a stable interface |
| **Provider** | External payment rail adaptor reached via `PaymentProvider` |
| **Rail** | Metaphor for a payment pathway; RailCore does not own rails |
| **Routing strategy** | Plugin that selects and orders providers |
| **Tenant** | Isolation unit for config, credentials, and data |
| **Webhook** | HTTP callback delivering integration events to tenants |

See also [domain-model.md](../architecture/domain-model.md).
