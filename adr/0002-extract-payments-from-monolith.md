# ADR-0002: Extract payments from the monolith

- **Status:** Accepted
- **Date:** 2026-01-30
- **Deciders:** payments, platform-engineering

## Context

The [legacy monolith](https://github.com/shipit-ai-demo-org/legacy-monolith)
mixed card handling with orders and shipping in one deployable, putting the
entire codebase in PCI scope. Audits were slow, and unrelated deploys risked
the payment path.

## Decision

Extract card authorization and capture into
[payments-service](https://github.com/shipit-ai-demo-org/payments-service)
and invoicing into
[billing-engine](https://github.com/shipit-ai-demo-org/billing-engine),
using a strangler-fig migration: the monolith first proxied to the new
services, then traffic moved to direct integration, then the monolith paths
were removed. Only payments-service touches raw card data; everything else
sees tokens.

## Consequences

- PCI scope shrinks to payments-service and its infrastructure.
- The monolith is deprecated and kept read-only for reference.
- Cross-service refunds now require a saga (payments + billing + orders)
  instead of one database transaction.
