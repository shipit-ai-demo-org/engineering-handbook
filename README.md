# CargoCloud Engineering Handbook

How we build, run and operate the CargoCloud parcel-logistics platform.

## Contents

- [Architecture overview](architecture/overview.md) — system diagram, service inventory, tiers
- Architecture Decision Records
  - [ADR-0001: Event-driven order lifecycle](adr/0001-event-driven-order-lifecycle.md)
  - [ADR-0002: Extract payments from the monolith](adr/0002-extract-payments-from-monolith.md)
  - [ADR-0003: Go for high-throughput services](adr/0003-go-for-high-throughput-services.md)
- On-call
  - [Runbook](oncall/runbook.md)
  - [Escalation policy](oncall/escalation.md)
- [Teams and ownership](teams.md)

## Conventions

- New architectural decisions get an ADR (copy the format of an existing one,
  next sequential number, PR reviewed by @Mohamed-E per CODEOWNERS).
- Every service repo links back to this handbook from its README.
- Runbooks live here, not in service repos, so on-call has one place to look.
