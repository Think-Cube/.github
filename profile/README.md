<div align="center">

# Think-Cube

**Cloud Technology Company – multi-cloud platform engineering, DevSecOps and hands-on training**

[![Azure](https://img.shields.io/badge/azure-%230072C6.svg?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://azure.microsoft.com)
[![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=white)](https://aws.amazon.com/)
[![Google Cloud](https://img.shields.io/badge/Google%20Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)](https://cloud.google.com/)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![Helm](https://img.shields.io/badge/Helm-0F1689?style=for-the-badge&logo=helm&logoColor=white)](https://helm.sh/)
[![Argo CD](https://img.shields.io/badge/Argo%20CD-EF7B4D?style=for-the-badge&logo=argo&logoColor=white)](https://argo-cd.readthedocs.io/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![Podman](https://img.shields.io/badge/Podman-BA0C2F?style=for-the-badge&logo=podman&logoColor=white)](https://podman.io/)
[![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)](https://www.terraform.io/)
[![Packer](https://img.shields.io/badge/Packer-1B58B8?style=for-the-badge&logo=packer&logoColor=white)](https://www.packer.io/)
[![Vagrant](https://img.shields.io/badge/Vagrant-1868F2?style=for-the-badge&logo=vagrant&logoColor=white)](https://www.vagrantup.com/)
[![HashiCorp Vault](https://img.shields.io/badge/HashiCorp%20Vault-7B65C7?style=for-the-badge&logo=vault&logoColor=white)](https://www.vaultproject.io/)
[![Azure DevOps](https://img.shields.io/badge/Azure%20DevOps-0078D7.svg?style=for-the-badge&logo=azuredevops&logoColor=white)](https://dev.azure.com/)
[![Jenkins](https://img.shields.io/badge/jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)](https://www.jenkins.io/)
[![Sonatype Nexus](https://img.shields.io/badge/Sonatype%20Nexus-0E8A16?style=for-the-badge&logo=sonatype&logoColor=white)](https://www.sonatype.com/nexus-repository-oss)
[![SonarQube](https://img.shields.io/badge/SonarQube-126ED3?style=for-the-badge&logo=sonarqubeserver&logoColor=white)](https://www.sonarsource.com/products/sonarqube/)
[![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)](https://grafana.com/)
[![Elasticsearch](https://img.shields.io/badge/Elasticsearch-005571?style=for-the-badge&logo=elasticsearch&logoColor=white)](https://www.elastic.co/elasticsearch)
[![Nginx](https://img.shields.io/badge/Nginx-269539?style=for-the-badge&logo=nginx&logoColor=white)](https://www.nginx.com/)
[![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white)](https://www.rabbitmq.com/)
[![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)](https://ubuntu.com/)
[![Red Hat](https://img.shields.io/badge/Red%20Hat-EE0000?style=for-the-badge&logo=red-hat&logoColor=white)](https://www.redhat.com/)
[![Windows](https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://www.microsoft.com/en-us/windows)
[![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnu-bash&logoColor=white)](https://www.gnu.org/software/bash/)
[![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white)](https://microsoft.com/powershell)
[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)](https://go.dev/)

</div>

Think-Cube helps engineering teams design, build, secure and operate cloud platforms on **Microsoft Azure, AWS and Google Cloud** – with Kubernetes, Infrastructure as Code and automated delivery at the core. This organization hosts the open-source building blocks we use in client projects and the labs from our technical trainings.

## What we do

| | |
|---|---|
| **Cloud platforms** | Landing zones and governance on Azure, AWS and GCP; managed Kubernetes (AKS, EKS, GKE) and on-premises clusters |
| **Infrastructure as Code** | Terraform modules, Packer images, Vagrant environments, configuration management with Ansible |
| **DevOps & delivery** | CI/CD with Azure DevOps, Jenkins and GitHub Actions, artifact management with Nexus, GitOps, self-hosted build agents |
| **Observability & operations** | Monitoring with Grafana, logging with Elasticsearch, messaging with RabbitMQ, operations automation in Bash, PowerShell and Python |
| **Security** | Secrets management with HashiCorp Vault, web server hardening, web application firewalls, security testing aligned with OWASP |
| **Linux & Windows** | Ubuntu, Red Hat and Windows Server platforms, container runtimes Docker and Podman |
| **Training** | Practical, lab-based courses for engineering teams – every lab is open source, see the [training catalog](https://trainings.thinkcube.dev/) |

## Repositories

### Kubernetes & Helm

Charts are published as signed OCI artifacts to `oci://ghcr.io/think-cube/charts` and listed on [Artifact Hub](https://artifacthub.io/packages/search?org=think-cube).

| Repository | Description |
|---|---|
| [allure-docker-service-chart](https://github.com/Think-Cube/allure-docker-service-chart) | Allure Docker Service with an optional UI, ingress and persistent results |
| [azure-pipelines-agent-chart](https://github.com/Think-Cube/azure-pipelines-agent-chart) | Self-hosted Azure Pipelines agents that KEDA starts one per queued job |
| [jmeter-chart](https://github.com/Think-Cube/jmeter-chart) | Distributed Apache JMeter load tests with scalable servers and a controller Job |
| [rabbitmq-stomp-chart](https://github.com/Think-Cube/rabbitmq-stomp-chart) | Single-node RabbitMQ with STOMP and Web STOMP |

### Terraform modules for Azure

Consumed straight from GitHub with a pinned `?ref=vX.Y.Z`, each exposing every argument of its resources, tested with `terraform test` on the oldest and newest supported provider versions.

| Repository | Description |
|---|---|
| [terraform-azurerm-resource-group](https://github.com/Think-Cube/terraform-azurerm-resource-group) | Resource group with an optional lock and role assignments |
| [terraform-azurerm-user-assigned-identity](https://github.com/Think-Cube/terraform-azurerm-user-assigned-identity) | User-assigned managed identity with federated credentials for GitHub Actions and AKS |
| [terraform-azurerm-log-analytics-workspace](https://github.com/Think-Cube/terraform-azurerm-log-analytics-workspace) | Log Analytics workspace, the destination for the diagnostic settings of the other modules |
| [terraform-azurerm-key-vault](https://github.com/Think-Cube/terraform-azurerm-key-vault) | Key Vault with Azure RBAC or access policies, network rules, private endpoints and diagnostic settings |
| [terraform-azurerm-storage-account](https://github.com/Think-Cube/terraform-azurerm-storage-account) | Storage account with containers, Data Lake, file shares, queues, tables and private endpoints |
| [terraform-azurerm-application-insights](https://github.com/Think-Cube/terraform-azurerm-application-insights) | Application Insights with availability tests, alerts, smart detection and workbooks |
| [terraform-azurerm-template](https://github.com/Think-Cube/terraform-azurerm-template) | Template for new modules with the shared CI and module interface |

### Infrastructure as Code & governance

| Repository | Description |
|---|---|
| [azure-governance-blueprint](https://github.com/Think-Cube/azure-governance-blueprint) | Azure governance blueprint: policies, standards and best practices for compliant environments |
| [packer-examples](https://github.com/Think-Cube/packer-examples) | Packer templates for Azure and VirtualBox images |
| [vagrant-labs](https://github.com/Think-Cube/vagrant-labs) | Vagrant environments for local development and proofs of concept (VirtualBox, VMware) |

### Container images

Images are published as signed multi-arch images (`linux/amd64`, `linux/arm64`) to `ghcr.io/think-cube`, run as non-root users and ship with an SBOM and build provenance.

| Repository | Description |
|---|---|
| [docker-cloud-tools](https://github.com/Think-Cube/docker-cloud-tools) | Azure, AWS and Google Cloud CLIs with Terraform, Kubernetes and security tools for DevOps and SRE work |
| [docker-debug-tools](https://github.com/Think-Cube/docker-debug-tools) | Network, DNS, TLS, process and database tools for `kubectl debug` in Kubernetes |
| [docker-azure-pipelines-agent](https://github.com/Think-Cube/docker-azure-pipelines-agent) | Self-hosted Azure Pipelines agent with the agent built in |
| [docker-jenkins-agent-node](https://github.com/Think-Cube/docker-jenkins-agent-node) | Jenkins SSH build agent with Java and Node.js LTS |
| [docker-ansible](https://github.com/Think-Cube/docker-ansible) | Ansible, ansible-lint and connection plugins for running playbooks |
| [docker-jmeter](https://github.com/Think-Cube/docker-jmeter) | Apache JMeter on Java 21 for non-GUI and distributed load tests |
| [docker-bash](https://github.com/Think-Cube/docker-bash) | Bash with GNU utilities on Alpine for scripting and automation |
| [docker-celery](https://github.com/Think-Cube/docker-celery) | Celery worker with the Redis transport |
| [docker-rabbitmq-stomp](https://github.com/Think-Cube/docker-rabbitmq-stomp) | RabbitMQ with the management, STOMP and Web STOMP plugins |
| [docker-whoami-id](https://github.com/Think-Cube/docker-whoami-id) | Tiny HTTP server that answers with the container's hostname, for load-balancing tests |

### CI/CD

| Repository | Description |
|---|---|
| [workflows](https://github.com/Think-Cube/workflows) | Reusable GitHub Actions workflows that build, test, sign and publish every image, chart and module here |

### Security

| Repository | Description |
|---|---|
| [docker-h2t](https://github.com/Think-Cube/docker-h2t) | HTTP hardening tool for web server configurations |
| [owasp-webapp-security-testing-checklist](https://github.com/Think-Cube/owasp-webapp-security-testing-checklist) | Web application security testing checklist aligned with OWASP WSTG |
| [metasploit-cheat-sheet](https://github.com/Think-Cube/metasploit-cheat-sheet) | Quick reference for msfconsole, msfvenom and Meterpreter |

### Operations & AI

| Repository | Description |
|---|---|
| [elasticsearch-scripts](https://github.com/Think-Cube/elasticsearch-scripts) | Elasticsearch 9.x operations: ILM, snapshot backup and restore, index management |
| [ai-toolkit](https://github.com/Think-Cube/ai-toolkit) | AI skills, agents and tools for Claude Code, GitHub Copilot and other assistants |

### Curated lists

[awesome-security](https://github.com/Think-Cube/awesome-security) · [awesome-sysops](https://github.com/Think-Cube/awesome-sysops) · [python-awesome](https://github.com/Think-Cube/python-awesome) · [ecommerce-awesome](https://github.com/Think-Cube/ecommerce-awesome)

Each list is also published as a searchable site: [security.thinkcube.dev](https://security.thinkcube.dev/) · [sysops.thinkcube.dev](https://sysops.thinkcube.dev/) · [python.thinkcube.dev](https://python.thinkcube.dev/) · [ecommerce.thinkcube.dev](https://ecommerce.thinkcube.dev/)

## Trainings

Hands-on courses for engineering teams. Each lab runs in an isolated environment, builds on one realistic scenario and is verified against current tool versions. Agendas and all lab instructions are published in the **[training catalog](https://trainings.thinkcube.dev/)**.

| Course | Duration | Topics | Labs |
|---|---|---|---|
| [Kubernetes on Microsoft Azure (AKS)](https://trainings.thinkcube.dev/courses/aks/) | 3 days | cluster design, Gateway API, Entra ID, workload identity, storage, monitoring, GitOps, CI/CD | [aks-labs](https://github.com/Think-Cube/aks-labs) |
| [Terraform on Microsoft Azure](https://trainings.thinkcube.dev/courses/terraform/) | 2 days | azurerm 5 & AzAPI 2, remote state, modules, import & drift, terraform test, ephemeral secrets, OIDC pipelines | [terraform-azure-labs](https://github.com/Think-Cube/terraform-azure-labs) |
| [NGINX in Practice](https://trainings.thinkcube.dev/courses/nginx/) | 2 days | reverse proxy, load balancing, caching, TLS & HTTP/3, rate limiting, WAF | [nginx-labs](https://github.com/Think-Cube/nginx-labs) |
| [SonarQube for DevOps](https://trainings.thinkcube.dev/courses/sonarqube/) | 2 days | quality gates, scanners, coverage, Jenkins / GitHub / Azure DevOps integration | [sonarqube-labs](https://github.com/Think-Cube/sonarqube-labs) |
| [GitOps with Argo CD](https://trainings.thinkcube.dev/courses/argocd/) | 2 days | Argo CD 3.5, Helm & Kustomize, RBAC, sealed secrets, ApplicationSets, multi-cluster, Argo Rollouts | [argocd-labs](https://github.com/Think-Cube/argocd-labs) |

[![Training catalog](https://img.shields.io/badge/Training%20catalog-trainings.thinkcube.dev-0A66C2?style=for-the-badge&logo=materialformkdocs&logoColor=white)](https://trainings.thinkcube.dev/)

Interested in a training for your team? Get in touch via [thinkcube.dev](https://thinkcube.dev).

## Open-source standards

- **License:** MIT unless stated otherwise in the repository
- **Supply chain:** images and charts are signed with keyless Cosign, and images ship with an SBOM and build provenance; images with fixable critical vulnerabilities are not published
- **Versions:** every dependency is pinned; Dependabot and a weekly version check propose updates, and every repository is rebuilt or tested against them in CI
- **Contributions:** issues and pull requests are welcome – please describe the use case and how you tested the change
- **Security:** please report vulnerabilities privately through GitHub security advisories of the affected repository, not in public issues

---

<div align="center">

[thinkcube.dev](https://thinkcube.dev) · [trainings.thinkcube.dev](https://trainings.thinkcube.dev/) · © Think-Cube

</div>
