# Architecture Overview

CargoCloud is a parcel-logistics platform built as an event-driven
microservices architecture running on EKS. Services communicate through an
event bus (order lifecycle events on `orders.lifecycle`) and synchronous REST
where a request/response shape is genuinely needed.

```
 web-storefront ─┐
 mobile-app ─────┼──► orders-api ──► orders.lifecycle (event bus)
 admin-dashboard ┘        │                 │
                          ▼                 ├──► notifications-service
                  inventory-service         ├──► billing-engine
                          │                 ├──► data-pipeline
                          ▼                 └──► ml-recommendations
                  warehouse-scanner
                          
 payments-service ◄── orders-api (sync)     shipping-rates-service ◄── web-storefront (sync)
```

## Service tiers

- **Tier 1** — customer-facing critical path; pages on-call immediately.
- **Tier 2** — important but degradable; business-hours response.
- **Tier 3** — internal / reference; best effort.

## Service inventory

| Repository | Owning team | Tier | Notes |
|------------|-------------|------|-------|
| [orders-api](https://github.com/shipit-ai-demo-org/orders-api) | orders-fulfillment | 1 | Order lifecycle source of truth, emits `orders.lifecycle` |
| [inventory-service](https://github.com/shipit-ai-demo-org/inventory-service) | orders-fulfillment | 1 | Stock levels and reservations |
| [shipping-rates-service](https://github.com/shipit-ai-demo-org/shipping-rates-service) | orders-fulfillment | 1 | Carrier rate quoting |
| [warehouse-scanner](https://github.com/shipit-ai-demo-org/warehouse-scanner) | orders-fulfillment | 2 | Handheld scanning app for warehouse floor |
| [legacy-monolith](https://github.com/shipit-ai-demo-org/legacy-monolith) | platform-engineering | 3 | Deprecated; reference only |
| [notifications-service](https://github.com/shipit-ai-demo-org/notifications-service) | orders-fulfillment | 2 | Email/SMS on order lifecycle events |
| [payments-service](https://github.com/shipit-ai-demo-org/payments-service) | payments | 1 | Card authorization and capture |
| [billing-engine](https://github.com/shipit-ai-demo-org/billing-engine) | payments | 2 | Invoicing and reconciliation |
| [web-storefront](https://github.com/shipit-ai-demo-org/web-storefront) | frontend-web | 1 | Customer-facing web app |
| [mobile-app](https://github.com/shipit-ai-demo-org/mobile-app) | frontend-web | 1 | iOS/Android customer app |
| [admin-dashboard](https://github.com/shipit-ai-demo-org/admin-dashboard) | frontend-web | 2 | Internal ops console |
| [data-pipeline](https://github.com/shipit-ai-demo-org/data-pipeline) | data-ml | 2 | Event ingestion into the warehouse; 30-min freshness SLO |
| [ml-recommendations](https://github.com/shipit-ai-demo-org/ml-recommendations) | data-ml | 3 | Delivery-window and upsell recommendations |
| [infra-terraform](https://github.com/shipit-ai-demo-org/infra-terraform) | platform-engineering | 1 | EKS, RDS, networking, IAM |
| [platform-helm-charts](https://github.com/shipit-ai-demo-org/platform-helm-charts) | platform-engineering | 1 | Deployment charts for all services |
| [engineering-handbook](https://github.com/shipit-ai-demo-org/engineering-handbook) | platform-engineering | 3 | This handbook |
| [.github](https://github.com/shipit-ai-demo-org/.github) | platform-engineering | 3 | Org profile and community health files |
