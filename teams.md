# Teams and Ownership

Five engineering teams own the CargoCloud estate. Ownership means: review
authority (CODEOWNERS), on-call, and the roadmap for those repos.

| Team | Charter | Repositories |
|------|---------|--------------|
| **platform-engineering** | Clusters, infra, deploy tooling, developer experience | [infra-terraform](https://github.com/shipit-ai-demo-org/infra-terraform), [platform-helm-charts](https://github.com/shipit-ai-demo-org/platform-helm-charts), [legacy-monolith](https://github.com/shipit-ai-demo-org/legacy-monolith) (caretaker), [engineering-handbook](https://github.com/shipit-ai-demo-org/engineering-handbook), [.github](https://github.com/shipit-ai-demo-org/.github) |
| **orders-fulfillment** | Order lifecycle from placement to doorstep | [orders-api](https://github.com/shipit-ai-demo-org/orders-api), [inventory-service](https://github.com/shipit-ai-demo-org/inventory-service), [shipping-rates-service](https://github.com/shipit-ai-demo-org/shipping-rates-service), [warehouse-scanner](https://github.com/shipit-ai-demo-org/warehouse-scanner), [notifications-service](https://github.com/shipit-ai-demo-org/notifications-service) |
| **payments** | Money movement, PCI scope | [payments-service](https://github.com/shipit-ai-demo-org/payments-service), [billing-engine](https://github.com/shipit-ai-demo-org/billing-engine) |
| **frontend-web** | Customer and ops-facing surfaces | [web-storefront](https://github.com/shipit-ai-demo-org/web-storefront), [mobile-app](https://github.com/shipit-ai-demo-org/mobile-app), [admin-dashboard](https://github.com/shipit-ai-demo-org/admin-dashboard) |
| **data-ml** | Analytics warehouse and ML products | [data-pipeline](https://github.com/shipit-ai-demo-org/data-pipeline), [ml-recommendations](https://github.com/shipit-ai-demo-org/ml-recommendations) |

Tier assignments per repo live in the
[service inventory](architecture/overview.md#service-inventory).
