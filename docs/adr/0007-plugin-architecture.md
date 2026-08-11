# ADR-0007: Plugin Architecture (SPI)

- **Status:** Accepted
- **Date:** 2026-07-17

## Context

Everything beyond the orchestration core must be replaceable: providers, routing strategies, fraud, risk, compliance, identity, notifications, audit sinks, webhooks, tax, ERP, analytics.

## Decision

Define a **Service Provider Interface (SPI)** in `core` contracts. Each capability is an interface, for example:

- `PaymentProvider`
- `RoutingStrategy`
- `FraudProvider`
- `RiskProvider`
- `ComplianceProvider`
- `IdentityProvider`
- `NotificationProvider`
- `AuditSink`
- `WebhookPublisher`
- `TaxProvider`
- `ERPConnector`
- `AnalyticsProvider`

Rules:

1. No implementation depends on another implementation
2. Communication is via contracts + events
3. Plugins are discovered via Spring factories / ServiceLoader-style registration documented in the plugin guide
4. Reference plugins live under `plugins/` and are optional at runtime

Operational posture for plugins and gating (fail-closed, allowlists, pause/kill, optional hash-chained audit) is specified in [ADR-0022](0022-governed-extension-patterns.md). Payment compliance vs AI agent governance is scoped in [ADR-0021](0021-payment-compliance-vs-agent-governance.md).

## Consequences

- Core stays small and teachable
- Versioning SPI carefully is mandatory for 1.0 stability
- Misconfigured plugin graphs fail fast at startup with clear diagnostics
- Plugin runtime should reserve health / allowlist / pause hooks without requiring an agent control plane
