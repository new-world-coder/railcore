# ADR-0019: Governance & RFC Process

- **Status:** Accepted
- **Date:** 2026-07-17

## Context

Mature OSS projects need clear maintainer roles and a path for large changes beyond drive-by PRs.

## Decision

Model governance after CNCF/Apache-style norms (detailed in root `GOVERNANCE.md` during Phase 1):

- **Maintainers** merge to protected branches
- **RFC process** for cross-cutting changes (new bounded context, SPI breakage, license, security model)
- **ADRs** for architectural decisions; RFCs may produce ADRs
- **Plugin ownership** documented per plugin README
- **Release managers** cut versions and changelogs

Community roles: Contributor → Reviewer → Maintainer (criteria in GOVERNANCE).

## Consequences

- Slower but clearer large changes
- Attracts serious contributors who expect process
- Requires staffing maintainers as the project grows
