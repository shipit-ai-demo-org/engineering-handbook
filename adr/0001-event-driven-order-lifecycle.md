# ADR-0001: Event-driven order lifecycle

- **Status:** Accepted
- **Date:** 2026-01-14
- **Deciders:** platform-engineering, orders-fulfillment

## Context

In the monolith, order state changes triggered synchronous fan-out: billing,
notifications and analytics were all called inline in the request path. A slow
email provider could fail an order placement. As we extracted services, every
new consumer of order state added another synchronous coupling.

## Decision

`orders-api` is the single writer of order state and publishes every
transition (`order.created`, `order.packed`, `order.shipped`,
`order.delivered`, `order.cancelled`) to the `orders.lifecycle` topic.
Downstream consumers (notifications-service, billing-engine, data-pipeline,
ml-recommendations) subscribe independently. Events carry the full order
snapshot so consumers do not call back into orders-api on the hot path.

## Consequences

- Order placement latency no longer depends on any downstream consumer.
- Consumers must be idempotent — at-least-once delivery is the contract.
- Eventual consistency: the admin dashboard may briefly show stale states.
- Schema changes to lifecycle events require a versioned envelope and a
  deprecation window announced in #eng-announce.
