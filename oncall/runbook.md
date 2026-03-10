# On-call Runbook

The single starting point for CargoCloud production incidents. On-call rotates
weekly per team; platform-engineering carries the infrastructure pager.

## First five minutes

1. Acknowledge the page in PagerDuty.
2. Open the platform dashboard (Grafana folder `cargocloud-prod`).
3. Check `#incidents` for an existing thread before starting a new one.
4. Declare severity (see [escalation policy](escalation.md)) and post a thread.

## Common scenarios

### orders-api error rate spike

- Check recent deploys: `kubectl rollout history deployment/prod-orders-api -n cargocloud`.
- Roll back first, debug second: `kubectl rollout undo deployment/prod-orders-api -n cargocloud`.
- If errors are Postgres timeouts, check RDS CPU/connections (infra-terraform
  provisions the instance; class changes go through that repo).

### Event bus consumer lag

- Identify the lagging consumer group on the `orders.lifecycle` topic.
- notifications-service lag is Tier 2: customers get late emails, not data loss.
- data-pipeline lag beyond 30 minutes breaches the analytics freshness SLO —
  page data-ml.

### Cluster capacity / pending pods

- Check node group headroom; the autoscaler caps at the `node_max_size` set in
  [infra-terraform](https://github.com/shipit-ai-demo-org/infra-terraform).
- Emergency capacity bumps to prod require @Mohamed-E review per CODEOWNERS.

### Payment authorization failures

- Treat as SEV-1 if sustained over 5 minutes — revenue path.
- Page the payments team directly; do not restart payments-service pods
  without their ack (in-flight captures).

## After the incident

- Write a postmortem within 3 business days for SEV-1/SEV-2.
- File follow-ups in the owning service repo, tagged `incident-followup`.
