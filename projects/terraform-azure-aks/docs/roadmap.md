# Roadmap

Status meanings: **Drafted** = files written, not yet run against Azure. **Verified** = ran successfully. **Planned** = not started.

| Phase | Deliverable | Done when | Status |
|---|---|---|---|
| 0 Foundation | Terraform core in terraform/, Dev/UAT/Prod variables, CI validation | terraform-validate passes on main | Drafted |
| 1 Remote state | Azure Storage backend (backend block is in place; bootstrap/ not yet added) | terraform init succeeds against remote state with locking | Drafted |
| 2 Deploy platform | First pipeline apply with approval | Cluster is created by the pipeline and az aks get-credentials works | Planned |
| 3 App delivery | Dockerfile in app/, Helm chart in helm/demo-app/ with HPA | helm lint and docker build pass; app-checks green | Drafted |
| 4 Observability | Prometheus, Grafana, alert rules | Alerts fire in a test scenario | Drafted |
| 5 Hardening | API server restrictions, Key Vault, Azure Policy | Policy compliance report is clean | Planned |
| 6 Operations | Budgets, runbook rehearsal | A rehearsed runbook and a cost alert exist | Planned |
