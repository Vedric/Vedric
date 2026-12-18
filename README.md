![Védric Loïc Eboa Ebolo • Senior AI Platform Engineer in Paris, France](assets/vedric.svg)

I build AI platforms and the cloud infrastructure they run on. My work spans agent orchestration, secure access to tools and production observability. I’m particularly interested in how an engineer can trace an AI-generated diagnosis back to its sources.

👋 **Independent consultant** · [LinkedIn](https://www.linkedin.com/in/vedric/) · 🏅 [Credentials](https://www.credly.com/users/vedric-eboa-ebolo/badges) · ✉️ [Email](mailto:vedric@icloud.com)

## Selected projects

### 🧠 [AmbiCrafted](https://github.com/Vedric/ambicrafted-platform-workspace)  /  AI for SRE investigations

I built a private assistant that turns an alert into a proposed diagnosis. It retrieves runbook excerpts, cites its sources and waits for human approval. The public repository documents the local inference gateway, guardrails and architecture decisions.

**18** investigation templates · **15** read-only MCP tools · **6** observability dashboards

**Agents & inference**  `Python` `LangGraph` `MCP` `LiteLLM` `Ollama` `Qdrant` `Neo4j`  
**Runtime & tracing**  `FastAPI` `React` `PostgreSQL` `Docker Compose` `OpenTelemetry` `Tempo` `Grafana`

### 🍃 [MongoForge](https://github.com/Vedric/mongodb-k8s-dbaas-platform)  /  Self-service MongoDB

A product team can request a MongoDB cluster with a YAML manifest. I automated provisioning and backups, then tested failover and point-in-time recovery. In the test environment, I validated a **15-minute RPO** and a **30-minute RTO**.

**Provisioning**  `MongoDB` `Kubernetes` `Crossplane` `Percona Operator` `Helm` `Kustomize`  
**Streaming & monitoring**  `Debezium` `Kafka` `Go` `Prometheus` `Grafana` `Fluent Bit` `Loki`

### 🔐 [Vault on AKS](https://github.com/Vedric/vault-k8s-enterprise-secrets-platform)  /  Platform security

I built a shared secrets management platform with HashiCorp Vault on Azure Kubernetes Service. This project focuses on how Kubernetes workloads access sensitive configuration.

**Infrastructure**  `Azure Kubernetes Service` `Terraform` `Helm` `Shell` `Azure Key Vault`  
**Secrets & audit**  `HashiCorp Vault` `Raft` `Vault Agent` `External Secrets Operator` `Prometheus` `Loki` `Grafana`

## Engineering practice

| Focus | Tools, frameworks and platforms |
| :--- | :--- |
| **AI & APIs** | <img src="https://s3.dualstack.us-east-2.amazonaws.com/pythondotorg-assets/media/files/python-logo-only.svg" height="30" alt="Python" title="Python">&nbsp;&nbsp;<img src="https://avatars.githubusercontent.com/u/156354296?s=200&v=4" height="30" alt="FastAPI" title="FastAPI">&nbsp;&nbsp;<img src="https://avatars.githubusercontent.com/u/126733545?s=200&v=4" height="30" alt="LangChain" title="LangChain">&nbsp;&nbsp;<img src="https://avatars.githubusercontent.com/u/73504361?s=200&v=4" height="30" alt="Qdrant" title="Qdrant">&nbsp;&nbsp;<img src="https://avatars.githubusercontent.com/u/39938107?s=200&v=4" height="30" alt="MLflow" title="MLflow"> |
| **Cloud & infrastructure** | <img src="https://avatars.githubusercontent.com/u/2232217?s=200&v=4" height="30" alt="AWS" title="AWS">&nbsp;&nbsp;<img src="https://avatars.githubusercontent.com/u/6844498?s=200&v=4" height="30" alt="Azure" title="Azure">&nbsp;&nbsp;<img src="https://avatars.githubusercontent.com/u/2810941?s=200&v=4" height="30" alt="Google Cloud" title="Google Cloud">&nbsp;&nbsp;<img src="https://github.com/cncf/artwork/raw/main/projects/kubernetes/icon/color/kubernetes-icon-color.svg" height="30" alt="Kubernetes" title="Kubernetes">&nbsp;&nbsp;<img src="https://github.com/cncf/artwork/raw/main/projects/crossplane/icon/color/crossplane-icon-color.svg" height="30" alt="Crossplane" title="Crossplane">&nbsp;&nbsp;<img src="https://avatars.githubusercontent.com/u/761456?s=200&v=4" height="30" alt="HashiCorp" title="HashiCorp"> |
| **DevOps & GitOps** | <img src="https://avatars.githubusercontent.com/u/5429470?s=200&v=4" height="30" alt="Docker" title="Docker">&nbsp;&nbsp;<img src="https://avatars.githubusercontent.com/u/1086321?s=200&v=4" height="30" alt="GitLab" title="GitLab">&nbsp;&nbsp;<img src="https://avatars.githubusercontent.com/u/107424?s=200&v=4" height="30" alt="Jenkins" title="Jenkins">&nbsp;&nbsp;<img src="https://avatars.githubusercontent.com/u/30269780?s=200&v=4" height="30" alt="Argo" title="Argo">&nbsp;&nbsp;<img src="https://avatars.githubusercontent.com/u/1507452?s=200&v=4" height="30" alt="Ansible" title="Ansible"> |
| **Observability & SRE** | <img src="https://github.com/cncf/artwork/raw/main/projects/opentelemetry/icon/color/opentelemetry-icon-color.svg" height="30" alt="OpenTelemetry" title="OpenTelemetry">&nbsp;&nbsp;<img src="https://github.com/cncf/artwork/raw/main/projects/prometheus/icon/color/prometheus-icon-color.svg" height="30" alt="Prometheus" title="Prometheus">&nbsp;&nbsp;<img src="https://avatars.githubusercontent.com/u/7195757?s=200&v=4" height="30" alt="Grafana" title="Grafana">&nbsp;&nbsp;<img src="https://avatars.githubusercontent.com/u/365230?s=200&v=4" height="30" alt="Datadog" title="Datadog">&nbsp;&nbsp;<img src="https://avatars.githubusercontent.com/u/6764390?s=200&v=4" height="30" alt="Elastic" title="Elastic"> |

- **AI engineering** · I connect language models through Azure OpenAI and Amazon Bedrock, build streaming APIs with FastAPI and tune retrieval with Azure AI Search and Cohere Rerank.
- **Cloud platforms** · I use Terraform, Kubernetes and GitOps to make deployments repeatable across AWS, Azure and Google Cloud.
- **DevOps & GitOps** · I build CI/CD pipelines with GitHub Actions, GitLab CI and Jenkins. I scan container images before release and use Argo CD to keep Kubernetes deployments in sync with Git.
- **Reliability** · I trace requests across services with OpenTelemetry and use service-level objectives to decide which failures need attention first.

[Explore all repositories](https://github.com/Vedric?tab=repositories) · 💬 [Discuss a project](https://www.linkedin.com/in/vedric/)
