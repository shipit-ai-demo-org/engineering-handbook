# ADR-0003: Go for high-throughput services

- **Status:** Accepted
- **Date:** 2026-02-18
- **Deciders:** platform-engineering, orders-fulfillment

## Context

shipping-rates-service and inventory-service sit on the storefront hot path
and see the highest request rates in the platform. Their original
implementations showed GC pauses and high per-request memory under Black
Friday load tests.

## Decision

High-throughput, latency-sensitive backend services are written in Go.
Criteria: p99 latency budget under 50ms, sustained > 1k RPS, or event-bus
consumers with strict lag SLOs. Teams keep their existing stacks for
everything else (TypeScript for frontends and BFFs, Python for data/ML).

## Consequences

- Polyglot estate: platform-engineering maintains Go and TypeScript service
  templates with shared observability and deploy tooling.
- Hiring and on-call require Go familiarity in orders-fulfillment.
- Rewrites are justified only when a service hits the throughput criteria,
  not by preference.
