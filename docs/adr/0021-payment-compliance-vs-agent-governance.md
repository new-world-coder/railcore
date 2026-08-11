# ADR-0021: Payment Compliance vs AI Agent Governance

- **Status:** Accepted
- **Date:** 2026-08-11
- **Relates to:** [ADR-0002](0002-scope-and-non-goals.md), [ADR-0007](0007-plugin-architecture.md), [ADR-0019](0019-governance-rfc.md), [ADR-0022](0022-governed-extension-patterns.md)

## Context

RailCore already designs **payment-domain compliance** as a sync gating SPI (`ComplianceProvider`) plus audit and events. Separately, agentic systems elsewhere use an **AI agent governance control plane** (agent registry, autonomy ladder, four-eyes tool approval, kill switch, hash-chained evidence packs mapped to AI-specific frameworks).

It is tempting to import that agent guardian into RailCore as an OSS differentiator. At Phase 0–3 RailCore has **no AI agents, LLM runtimes, or tool-calling loops**. Doing so would:

- Confuse “compliance” vocabulary (payment gating vs AI action authorization)
- Ship an unused control plane before orchestration SPIs exist
- Claim regulatory alignment (e.g. EU AI Act agent inventory) without agents to inventory
- Divert the project from its teachable payment-orchestration mission

## Decision

1. **Payment compliance stays in scope** as designed: `ComplianceProvider`, `ComplianceResult` (`pass|fail|manual`), sync pre/post-attempt hooks, and `compliance.check_completed` events. The differentiator is **pluggable regulatory gating + auditable orchestration decisions**, not a productized guardian service.

2. **AI agent governance is out of scope for Phases 1–3.** RailCore will not introduce an agent registry, autonomy modes (`OBSERVE`/`RECOMMEND`/`EXECUTE`), tool four-eyes approvals, AI model inventory, or AI-framework evidence packs into the core architecture.

3. **An agentic bounded context requires an RFC** (per ADR-0019) before any agent governance plane may be added. Until that RFC is accepted, agent guardians are an explicit non-goal.

4. **Portable control patterns** (fail-closed policy order, authorize-before-side-effect for plugins, optional hash-chained audit adapters, plugin pause/kill) may be adopted later for *plugins and audit*—see ADR-0022—without naming or requiring agents.

5. **OSS project governance** (maintainers, RFCs, `GOVERNANCE.md`) remains distinct from both payment compliance and AI agent governance (ADR-0019).

## Consequences

- Feature requests for a “compliant agent,” AI Act control plane, or similar as a core RailCore product are closed with reference to this ADR until an agentic RFC lands
- Docs must keep **Payment Compliance**, **AI Agent Governance**, and **OSS Governance** disambiguated (glossary + bounded contexts)
- Phase 3 reference compliance plugins teach payment hooks (sanctions/geo/amount stubs, `manual` → ops path)—not agent authorization
- If agents are ever in scope, map governance to **payment** tools and obligations; do not copy-paste an AIOps RCA guardian unchanged

## Alternatives considered

| Alternative | Why rejected |
|-------------|--------------|
| Port a full agent guardian service now as differentiator | No agents to govern; premature; vocabulary collision |
| Rename `ComplianceProvider` to avoid “compliance” | Breaks established FinTech language; SPI is correct for payment checks |
| Defer all compliance work until agents exist | Wrong: payment gating hooks are core to orchestration teaching |
| Soft-document agents as “future” without a hard non-goal | Leaves scope ambiguous during Phase 0 review |
