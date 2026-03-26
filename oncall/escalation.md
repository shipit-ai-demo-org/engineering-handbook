# Escalation Policy

## Severity levels

| Severity | Definition | Examples | Response |
|----------|------------|----------|----------|
| SEV-1 | Customer-facing outage or revenue path down | Checkout failing, payments declining, orders-api down | Page immediately, incident commander assigned, exec update hourly |
| SEV-2 | Major degradation with workaround | Notifications delayed > 1h, admin dashboard down | Page on-call, fix within business day |
| SEV-3 | Minor degradation | Single-region latency, Tier 3 service down | Ticket, next sprint |

## Escalation path

1. **Service on-call** (owning team, see [teams.md](../teams.md)) — 15 minutes to ack.
2. **Team lead** — auto-escalation if unacked.
3. **Platform on-call** — for anything infrastructure-shaped (cluster, DB, networking, deploys).
4. **Engineering lead (@Mohamed-E)** — SEV-1 longer than 1 hour, or any data-loss risk.

## Rules of thumb

- When in doubt, escalate — a false SEV-1 costs minutes, a missed one costs hours.
- Tier 1 services page 24/7; Tier 2 pages business hours only; Tier 3 never pages.
- Cross-team incidents get an incident commander from the team that owns the
  most-affected Tier 1 service.
