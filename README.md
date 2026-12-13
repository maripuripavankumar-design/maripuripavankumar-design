<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0078D4,100:36BCF7&height=180&section=header&text=Pavan%20Kumar%20Maripuri&fontSize=38&fontColor=ffffff&fontAlignY=38&desc=Azure%20DevOps%20Engineer&descSize=18&descAlignY=60" alt="Banner" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=0078D4&center=true&vCenter=true&width=700&lines=CI%2FCD+pipelines+that+ship+safely;Kubernetes+on+Azure+(AKS);Infrastructure+as+code+with+Terraform;Monitoring%2C+security+and+cost+control" alt="Typing SVG" />

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/pavan-kumar-maripuri-072462306/)
[![Email](https://img.shields.io/badge/Email-Contact-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:maripuripavankumar@gmail.com)
![Profile](https://img.shields.io/badge/profile-v3.1.0-0078D4?style=for-the-badge)

</div>

---

## Snapshot

| | |
|---|---|
| **Role** | Azure DevOps Engineer |
| **Experience** | 3+ years |
| **Company** | Quantix Innovations Pvt Ltd (Jul 2023 to present) |
| **Education** | Bachelor of Computer Applications, 2021 to 2024 |
| **Focus** | CI/CD, AKS, Terraform, cloud security, monitoring |

I build and run delivery pipelines and Kubernetes platforms on Azure. My work centres on repeatable infrastructure, zero-downtime releases and keeping cloud costs under control.

---

## Tech stack

| | |
|---|---|
| **Cloud** | ![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white) ![AKS](https://img.shields.io/badge/AKS-326CE5?style=flat-square&logo=kubernetes&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white) |
| **IaC** | ![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white) ![Bicep](https://img.shields.io/badge/Bicep-0078D4?style=flat-square&logo=microsoftazure&logoColor=white) ![ARM](https://img.shields.io/badge/ARM_Templates-0078D4?style=flat-square&logo=microsoftazure&logoColor=white) |
| **CI/CD** | ![Azure DevOps](https://img.shields.io/badge/Azure_DevOps-0078D4?style=flat-square&logo=azuredevops&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white) ![GitLab](https://img.shields.io/badge/GitLab_CI-FC6D26?style=flat-square&logo=gitlab&logoColor=white) |
| **Containers** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white) ![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white) |
| **Monitoring** | ![Azure Monitor](https://img.shields.io/badge/Azure_Monitor-0078D4?style=flat-square&logo=microsoftazure&logoColor=white) ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white) |
| **Scripting** | ![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white) ![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white) ![YAML](https://img.shields.io/badge/YAML-CB171E?style=flat-square&logo=yaml&logoColor=white) |
| **Quality** | ![SonarQube](https://img.shields.io/badge/SonarQube-4E9BCD?style=flat-square&logo=sonarqube&logoColor=white) ![JFrog](https://img.shields.io/badge/JFrog-40BE46?style=flat-square&logo=jfrog&logoColor=white) ![Nexus](https://img.shields.io/badge/Nexus-1B1C30?style=flat-square&logo=sonatype&logoColor=white) |

---

## Experience

**DevOps Engineer, Quantix Innovations Pvt Ltd** · Jul 2023 to present

- Run CI/CD in Azure DevOps, GitHub Actions and Jenkins, from build and test through deployment
- Provision Azure with Terraform, ARM and Bicep, and deploy to AKS and App Services
- Secure workloads with Key Vault, RBAC, NSGs, Azure Firewall and Managed Identities
- Monitor with Azure Monitor, Log Analytics, Application Insights, Prometheus and Grafana, and handle L2/L3 support with RCA

| Result | Metric |
|---|---|
| Availability of AKS workloads | **99.9%** |
| Deployment risk with Blue-Green, Rolling and Canary releases | **down 45%** |
| Software reliability with security scanning in pipelines | **up 25%** |

---

## Work projects (company, private)

| Project | What I did |
|---|---|
| **Retail e-commerce CI/CD on AKS** | Azure DevOps YAML pipelines, Docker to ACR, Helm, Blue-Green and Rolling releases, Terraform-built AKS, HPA |
| **Enterprise infrastructure with Terraform** | Reusable modules, remote state, Dev/UAT/Prod, VNets, NSGs, Private Endpoints |
| **AKS production support** | P1/P2 incidents, RCA, hotfixes and rollbacks, scaling tuning, runbooks |

---

## Public project: `terraform-azure-aks`

An AKS platform built with Terraform, deployed through Azure DevOps pipelines, with a Helm sample app and a Prometheus and Grafana stack. Code is in [`projects/terraform-azure-aks`](projects/terraform-azure-aks).

```mermaid
flowchart TB
  subgraph Delivery
    GH[GitHub repo] --> GA[GitHub Actions<br/>validate, lint, build check]
    GH --> ADO1[Azure DevOps<br/>infrastructure pipeline]
    GH --> ADO2[Azure DevOps<br/>app pipeline]
  end
  subgraph Platform[Azure platform]
    ST[(Storage account<br/>Terraform state)]
    subgraph RG[Resource group per environment]
      subgraph VNet[VNet 10.0.0.0/16]
        AKS[AKS cluster<br/>autoscaler, Azure RBAC]
      end
      ACR[Container registry]
      LAW[Log Analytics]
    end
  end
  subgraph Runtime[Cluster workloads]
    APP[demo-app<br/>Deployment, Service, HPA]
    MON[Prometheus, Grafana,<br/>Alertmanager]
  end
  ADO1 -->|terraform apply| RG
  ADO1 -.->|state| ST
  ADO2 -->|az acr build| ACR
  ADO2 -->|helm upgrade| APP
  ACR -->|AcrPull| AKS
  AKS --> APP
  AKS --> MON
  AKS -->|logs| LAW
```

### Roadmap

**Legend:** 📝 drafted (not run) · ✅ verified (ran successfully) · 🚧 in progress · ⏳ planned

```mermaid
flowchart LR
  P0[Phase 0<br/>Foundation] --> P1[Phase 1<br/>Remote state] --> P2[Phase 2<br/>Deploy platform] --> P3[Phase 3<br/>App delivery] --> P4[Phase 4<br/>Observability] --> P5[Phase 5<br/>Hardening] --> P6[Phase 6<br/>Operations]
  classDef drafted fill:#fff4cc,stroke:#d4a72c,color:#000
  classDef planned fill:#eaeef2,stroke:#8c959f,color:#000
  class P0,P1,P3,P4 drafted
  class P2,P5,P6 planned
```

| Phase | Deliverable | Status |
|---|---|---|
| 0 Foundation | Terraform core, Dev/UAT/Prod variables, CI validation | 📝 Drafted |
| 1 Remote state | `bootstrap/` storage for Terraform state | 📝 Drafted |
| 2 Deploy platform | First pipeline apply with approval | ⏳ Planned |
| 3 App delivery | Dockerfile, app pipeline, Helm chart with HPA | 📝 Drafted |
| 4 Observability | Prometheus, Grafana, alert rules | 📝 Drafted |
| 5 Hardening | API restrictions, Key Vault, policies | ⏳ Planned |
| 6 Operations | Budgets, runbook rehearsal | ⏳ Planned |

Details and "done when" checks are in [`docs/roadmap.md`](projects/terraform-azure-aks/docs/roadmap.md). CI checks: ![tf](https://github.com/maripuripavankumar-design/maripuripavankumar-design/actions/workflows/terraform-validate.yml/badge.svg) ![app](https://github.com/maripuripavankumar-design/maripuripavankumar-design/actions/workflows/app-checks.yml/badge.svg) ![yaml](https://github.com/maripuripavankumar-design/maripuripavankumar-design/actions/workflows/yaml-lint.yml/badge.svg)

---

## Other repositories

| Repo | Description |
|---|---|
| [Pavan-Kumar](https://github.com/maripuripavankumar-design/Pavan-Kumar) | Personal repo |
| [azure_pkc_8](https://github.com/maripuripavankumar-design/azure_pkc_8) | Azure practice |
| [Azure_repo_pkc_DevOps](https://github.com/maripuripavankumar-design/Azure_repo_pkc_DevOps) | Azure DevOps practice |

---

## GitHub stats

<div align="center">

<img height="170" alt="GitHub stats" src="https://github-readme-stats.vercel.app/api?username=maripuripavankumar-design&show_icons=true&theme=tokyonight&hide_border=true" />
<img height="170" alt="Top languages" src="https://github-readme-stats.vercel.app/api/top-langs/?username=maripuripavankumar-design&layout=compact&theme=tokyonight&hide_border=true" />

</div>

---

## Contact

I'm open to DevOps and cloud roles. The best ways to reach me are [LinkedIn](https://www.linkedin.com/in/pavan-kumar-maripuri-072462306/) and [email](mailto:maripuripavankumar@gmail.com).

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0078D4,100:36BCF7&height=90&section=footer" alt="Footer" />
</div>
