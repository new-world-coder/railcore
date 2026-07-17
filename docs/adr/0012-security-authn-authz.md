# ADR-0012: Authentication & Authorization

- **Status:** Accepted
- **Date:** 2026-07-17

## Context

A payment orchestration API must demonstrate enterprise-grade edge security without becoming an IdP product.

## Decision

Support multiple auth mechanisms via pluggable `IdentityProvider` and Spring Security:

| Mechanism | Primary use |
|-----------|-------------|
| API Keys | Machine-to-machine sandbox & server apps |
| OAuth2 / JWT | User/service delegated access (resource server) |
| mTLS | Optional service-to-service in K8s profiles |

Authorization is **RBAC + scope-based** on resources (e.g., `payments:write`, `payments:read`, `webhooks:manage`). Tenancy is modeled as `tenantId` on principals and resources.

## Consequences

- Gateway validates credentials; services trust internal identity context
- Reference OAuth server is optional; JWT validation against configured JWKS is enough for Phase 2
- Security docs and threat model are mandatory deliverables (Phase 1–3)
