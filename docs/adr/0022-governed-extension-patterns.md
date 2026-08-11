# ADR-0022: Governed Extension Patterns (Non-Agent)

- **Status:** Accepted
- **Date:** 2026-08-11
- **Relates to:** [ADR-0007](0007-plugin-architecture.md), [ADR-0021](0021-payment-compliance-vs-agent-governance.md)

## Context

RailCore’s extension model is SPI plugins (providers, fraud, risk, compliance, audit sinks, …). Mature regulated systems often need stronger **operational control** over extensions: clear identity of what is loaded, fail-closed behavior when misconfigured, ability to pause a bad plugin, and tamper-evident records of significant decisions.

Those needs overlap *patterns* used in AI agent guardians elsewhere, but in RailCore they apply to **plugins and payment decisions**, not autonomous agents (ADR-0021). Capturing the patterns now keeps Phase 1–3 designs honest without importing an agent runtime.

## Decision

Adopt the following **optional design patterns** for RailCore’s plugin runtime and audit story. They are architectural guidance for Phase 1+; they are **not** a mandate to ship a separate guardian microservice.

### 1. Authorize-don’t-execute at side-effect boundaries

Orchestration and the plugin runtime **decide and record**; provider plugins **execute** provider calls. Policy and gating (fraud/risk/compliance/routing) run through ports before side effects. No hidden “helper” that both authorizes and mutates money movement outside the orchestration flow.

### 2. Fail-closed, ordered evaluation

Sync gating evaluates in a documented order. Unknown, paused, or unhealthy plugins that are required for a check **fail closed** (deny / block the intent path) rather than silently skipping—unless a tenant policy explicitly allows soft-fail for a named check (documented in plugin config).

Suggested evaluation mindset (educational default):

1. Required plugin missing or unhealthy → block
2. Plugin paused / killed by operators → block
3. Capability not allowed for this tenant/environment → block
4. Fraud / risk / compliance results per orchestration policy
5. Otherwise proceed to provider attempt

Exact SPI signatures remain for Phase 1 contracts; this ADR fixes the *policy posture*.

### 3. Plugin identity & capability allowlists

Plugin Runtime owns descriptors: id, version, owner/maintainer, declared SPI capabilities, and environment applicability. A plugin may only be invoked for capabilities it registered. Misconfigured graphs fail at startup with clear diagnostics (already ADR-0007).

### 4. Operational pause / kill for plugins

Plugin Runtime supports **global** and **per-plugin** pause (and resume) so operators can stop a misbehaving reference or third-party plugin without redeploying the whole system. Paused plugins behave as fail-closed for required hooks. This is an ops safety control—not an AI kill switch product.

### 5. Optional hash-chained audit adapter

`AuditSink` remains the SPI. A **reference adapter** may implement append-only records with a SHA-256 hash chain and a verify API for teaching tamper-evident trails. Persistence can start as Postgres; WORM/object-lock is deferred. This adapter is optional at runtime and is not required for Phase 2 happy-path.

### 6. Evidence for payment cases, not AI catalogues

When exporting “evidence,” correlate by `intentId` / `correlationId`: gating results, attempts, audit records, and chain integrity if using the chained sink. Do **not** introduce AI-framework control enums or agent evidence packs in core.

### Explicitly not adopted (until ADR-0021 RFC)

- Agent registry / model inventory
- Autonomy ladder (`OBSERVE` → `EXECUTE`)
- Four-eyes approval of arbitrary *tools*
- Regulatory evidence packs mapped to EU AI Act / DORA AI clauses as a first-class product surface

Human oversight for payment flows remains the existing `ComplianceResult.status = manual` path (ops review), not a general agent approval plane.

## Consequences

- Phase 1 SPI and plugin-loader design should reserve hooks for pause/health/allowlist without blocking scaffolding
- Phase 2 can ship a simple Postgres `AuditSink`; hash-chain adapter is Phase 3+ educational depth
- Phase 3 compliance reference plugins demonstrate fail-closed gating + audit emission
- Contributors asking for a Pulse-Graph-style guardian are pointed to ADR-0021; reusable *patterns* live here

## Alternatives considered

| Alternative | Why rejected |
|-------------|--------------|
| Full guardian microservice in core | Violates ADR-0021; unused without agents |
| No operational controls beyond health checks | Weak teaching story for regulated FinTech ops |
| Mandate hash-chained audit in Phase 2 | Over-scopes the first vertical slice |
| Copy AI regulatory control catalogues | Wrong industry mapping; misleading for OSS claims |
