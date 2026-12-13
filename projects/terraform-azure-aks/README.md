# terraform-azure-aks

AKS platform on Azure: Terraform infrastructure, Azure DevOps pipelines, and a Helm sample app with autoscaling. The Prometheus and Grafana stack is planned (phase 4).

## Layout

- terraform/ - resource group, VNet, AKS, Log Analytics, ACR (azurerm provider)
- helm/demo-app/ - Deployment, Service and HPA
- app/ - Dockerfile and a static page
- docs/roadmap.md - phases and "done when" checks

## CI

Workflows live in the repository root (.github/workflows): terraform-validate, app-checks and yaml-lint.

## Status

Drafted, not yet deployed to Azure. See docs/roadmap.md.
