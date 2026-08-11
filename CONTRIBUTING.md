# Contributing to RailCore

Thank you for helping build RailCore—an open-source reference architecture for modular, cloud-native payment orchestration.

RailCore prioritizes clarity, architectural education, and maintainability over feature count. Contributions should make the project easier to understand, extend, test, or operate.

## Before You Start

Please read:

- [Project vision](VISION.md)
- [Architecture handbook](docs/architecture/README.md)
- [Architecture decisions](docs/adr/README.md)
- [Roadmap](ROADMAP.md)

RailCore models **payment orchestration only**. Wallets, stored balances, custody, lending, interest, money transmission, credit, and imitations of commercial payment products are out of scope. AI agent runtimes and “compliant agent” control planes are out of scope for Phases 1–3 ([ADR-0021](docs/adr/0021-payment-compliance-vs-agent-governance.md)).

The project is currently in **Phase 0: architecture review**. Until Phase 1 is approved, documentation, design feedback, and architecture reviews are welcome, but production implementation PRs are premature.

## Ways to Contribute

- Report a documentation error or ambiguity
- Review an ADR, bounded context, event, or API contract
- Propose an architecture change through an RFC or ADR
- Improve examples, diagrams, guides, or accessibility
- Implement a scoped roadmap item after its phase is approved
- Add tests or improve developer tooling
- Help triage issues and review pull requests

For larger work, open an issue before implementation so maintainers and contributors can align on scope.

## Development Workflow

1. Fork the repository.
2. Create a focused branch from the current default branch:

   ```bash
   git switch main
   git pull --ff-only
   git switch -c docs/improve-plugin-guide
   ```

3. Make one cohesive change.
4. Add or update tests and documentation where applicable.
5. Run the relevant checks locally.
6. Commit using the conventions below.
7. Push your branch and open a pull request.

Do not mix refactoring, formatting, dependency upgrades, and feature work in one PR unless they are inseparable.

## Branch and Commit Conventions

Use short, descriptive branch names:

- `docs/improve-event-catalog`
- `feat/add-routing-spi`
- `fix/idempotency-key-validation`
- `test/payment-intent-invariants`
- `chore/update-gradle-wrapper`

Use concise Conventional Commit-style messages:

```text
docs: clarify payment intent lifecycle
feat(routing): add routing strategy contract
fix(api): reject conflicting idempotency payloads
test(payments): cover terminal state invariants
```

Commits should explain a single logical change and remain reviewable.

## Coding Standards

RailCore follows these preferences:

- Interfaces over inheritance
- Composition over coupling
- Explicitness over cleverness
- Small modules over a monolith
- Contracts over implementations
- Examples alongside public APIs

For backend code:

- Target Java 21 and use idiomatic Kotlin
- Keep domain code free of Spring and infrastructure dependencies
- Follow the dependency direction: adapters → application → domain
- Depend on ports and plugin contracts, never concrete implementations
- Avoid sensitive data in logs, events, metadata, or exceptions
- Prefer immutable types and explicit domain value objects
- Document public APIs and non-obvious architectural constraints

Formatting and static-analysis commands will be documented when the Phase 1 build is introduced. Do not perform unrelated manual reformatting.

## Architecture and RFC Workflow

An issue or small PR is sufficient for local, reversible changes. Start an RFC discussion before work that:

- Introduces or changes a bounded context
- Adds a cross-cutting dependency or infrastructure component
- Breaks a public API, event schema, or plugin SPI
- Alters security, tenancy, persistence, or delivery guarantees
- Changes project scope, governance, licensing, or compatibility policy
- Introduces AI agents, agent tool authorization, or an agent governance plane ([ADR-0021](docs/adr/0021-payment-compliance-vs-agent-governance.md))

Significant accepted decisions require an ADR:

1. Copy the structure of an existing file in [`docs/adr`](docs/adr/).
2. Use the next available four-digit number.
3. Set the initial status to `Proposed`.
4. Describe the context, decision, alternatives, and consequences.
5. Add the ADR to the index.

Never delete an accepted ADR. Supersede it with a new record and link both decisions.

## Plugin Contributions

Plugins must:

- Implement a published RailCore SPI
- Avoid dependencies on other plugin implementations
- Isolate provider-specific models behind an anti-corruption layer
- Declare capabilities, configuration, version compatibility, and health behavior
- Include contract tests, failure-path tests, and usage documentation
- Never commit credentials, live account identifiers, or proprietary provider material

Reference plugins should be educational and deterministic where possible. A plugin must not imply endorsement of or compatibility with a commercial product without permission and maintainers' review.

## API and Event Changes

The OpenAPI document and event catalog are contracts.

When changing the HTTP API:

- Update [`openapi.yaml`](docs/architecture/openapi/openapi.yaml) first
- Include request, response, and error examples
- Preserve backward compatibility unless an approved ADR allows a break
- Consider all generated SDKs

When changing an event:

- Update the [event catalog](docs/architecture/event-catalog.md)
- Keep consumers idempotent
- Prefer additive optional fields
- Define a versioning and migration plan for breaking changes
- Preserve correlation, causation, tenant, and event identifiers

## Testing Expectations

Every behavioral change should be covered at the lowest useful level:

- Unit tests for domain rules and invariants
- Adapter tests for serialization and external boundaries
- Contract tests for APIs and plugins
- Testcontainers integration tests for PostgreSQL, Redis, or Kafka behavior
- Architecture tests for module dependency rules

Bug fixes should include a regression test when practical. Tests must be deterministic and must not require paid services or production credentials.

## Documentation Standards

- Use plain language and define domain-specific terms
- Add runnable examples for public APIs
- Keep diagrams in Mermaid where practical
- Update related indexes, links, ADRs, and roadmap status
- Explain why a design exists, not only how it works
- Add a README to every new top-level module or substantial directory

## Pull Request Checklist

Before requesting review, confirm that:

- [ ] The change has one clear purpose
- [ ] An issue or RFC exists when the scope warrants it
- [ ] The change respects RailCore's scope and non-goals
- [ ] Tests cover new or changed behavior
- [ ] Documentation and examples are updated
- [ ] API, event, and plugin compatibility were considered
- [ ] No credentials, personal data, or sensitive payment data are included
- [ ] Relevant local checks pass
- [ ] The PR description explains the motivation, approach, and trade-offs

Draft PRs are encouraged for early architectural feedback.

## Review Process

Maintainers review contributions for:

- Scope and architectural fit
- Correctness and security
- Contract compatibility
- Test quality
- Documentation and contributor readability
- Operational impact

Authors are expected to respond to feedback and keep the branch current. Maintainers may request that an oversized PR be split. Approval does not imply immediate merge if a release or architecture freeze is active.

## Issues and Security Reports

Search existing issues before opening a new one. Include expected behavior, actual behavior, reproduction steps, environment details, and relevant logs with sensitive values removed.

Do **not** disclose vulnerabilities in public issues. Follow [`SECURITY.md`](SECURITY.md) once it is published. Until then, use GitHub's private vulnerability reporting feature if enabled.

## Community Expectations

Be respectful, constructive, and patient with contributors of all experience levels. Critique ideas and code, not people. Assume good intent while being precise about technical risks.

Participation will be governed by the project's `CODE_OF_CONDUCT.md` when it is added during Phase 1.

## Licensing

By contributing, you agree that your contributions will be licensed under the project's Apache License 2.0 once the root license file is added in Phase 1. A Developer Certificate of Origin or other contribution attestation may be introduced before code contributions are accepted.

Questions are welcome in a GitHub issue or discussion.
