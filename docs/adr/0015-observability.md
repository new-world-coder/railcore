# ADR-0015: Observability Stack

- **Status:** Accepted
- **Date:** 2026-07-17

## Context

Orchestration systems fail in the gaps between services. Teaching cloud-native ops requires first-class telemetry.

## Decision

- **OpenTelemetry** for traces, metrics, and (where practical) logs correlation
- **Prometheus** scrape / OTLP export
- **Grafana** dashboards as reference assets
- Propagate `traceId` / `correlationId` across HTTP, Kafka, and audit records

Golden signals for payments: intent create latency, attempt success/failure rates, routing decision latency, webhook delivery lag, consumer lag.

## Consequences

- Every service module includes instrumentation hooks
- Local Compose profile for observability stack
- Avoid proprietary APM lock-in in core
