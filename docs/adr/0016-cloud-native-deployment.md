# ADR-0016: Cloud-Native Deployment

- **Status:** Accepted
- **Date:** 2026-07-17

## Context

RailCore must demonstrate Twelve-Factor and portable deployment without prescribing a single cloud vendor.

## Decision

- **Docker** images per deployable
- **Docker Compose** for local sandbox
- **Kubernetes** manifests / Helm-like structure under `kubernetes/`
- **Terraform** modules for reference infra (networks, managed DB/Kafka placeholders)—cloud-agnostic interfaces where possible
- Config via environment variables and mounted secrets; no baked-in credentials

## Consequences

- Contributors can run the stack locally without cloud accounts
- K8s/Terraform remain reference-quality, not a full platform product
- Twelve-Factor checklist included in developer guide
