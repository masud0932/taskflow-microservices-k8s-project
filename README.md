# Taskflow Microservices on AWS EKS

I built and deployed Taskflow, a task and project management application, on Amazon EKS with Terraform. Jenkins builds and publishes versioned images to Amazon ECR, and Argo CD rolls out those versions from a dedicated GitOps repository.

## Architecture

Blue shows request routing, green shows data and messaging, purple shows delivery, amber shows secrets, and teal shows monitoring.

```mermaid
flowchart TB
    Browser["User browser"] --> ALB["AWS Application Load Balancer"]

    subgraph EKS["Amazon EKS · private worker nodes"]
        Web["React frontend"]
        API["API Gateway"]
        Services["Node.js services<br/>Auth · User · Task · Project"]
        Notify["Notification service"]
        Argo["Argo CD"]
        ESO["External Secrets Operator"]
        Prom["Prometheus · ServiceMonitor"]
        Grafana["Grafana"]
        API --> Services
        Prom --> Grafana
        Prom -->|Scrapes /metrics| Services
        Prom -->|Scrapes /metrics| Notify
    end

    ALB -->|Frontend traffic| Web
    ALB -->|API traffic| API
    Services -->|Database queries| DB[("Amazon RDS PostgreSQL")]
    Services -->|Publishes events| MQ["Amazon MQ · RabbitMQ"]
    MQ -->|Delivers events| Notify

    Source["Source repository"] -->|GitHub webhook| CI["Jenkins CI"]
    CI -->|Pushes versioned images| ECR["Amazon ECR"]
    ECR -->|Image pulls| EKS
    CI -->|Commits image tags| GitOps["GitOps repository"]
    GitOps -->|Desired state| Argo
    Argo -.->|Syncs Helm resources| EKS

    Vault["AWS Secrets Manager"]
    ESO -->|Reads through IRSA| Vault
    ESO -.->|Syncs Kubernetes Secrets| EKS

    classDef traffic fill:#DBEAFE,stroke:#2563EB,color:#172554
    classDef data fill:#D1FAE5,stroke:#059669,color:#022C22
    classDef delivery fill:#EDE9FE,stroke:#7C3AED,color:#2E1065
    classDef security fill:#FEF3C7,stroke:#D97706,color:#451A03
    classDef monitoring fill:#CFFAFE,stroke:#0891B2,color:#083344
    class Browser,ALB,Web,API,Services,Notify traffic
    class DB,MQ data
    class Source,CI,ECR,GitOps,Argo delivery
    class Vault,ESO security
    class Prom,Grafana monitoring
    style EKS fill:#F8FAFC,stroke:#64748B,color:#0F172A
```

The PostgreSQL and RabbitMQ publishing arrows represent the backend collectively.

## Engineering highlights

- **Repeatable AWS infrastructure.** I split Terraform into bootstrap, infrastructure, and platform layers so remote state, the VPC and EKS cluster, and Kubernetes add-ons can be provisioned in dependency order. EKS workers run in private subnets, with an internet-facing ALB routing frontend and API requests.
- **Traceable releases.** Jenkins tags images with the build number, pushes them to ECR, and commits the new tags to GitOps. Argo CD reconciles the Helm configuration from Git, which records the version intended to run in EKS.
- **Centralized secrets.** I configured External Secrets Operator to read RDS and RabbitMQ credentials from AWS Secrets Manager through IAM Roles for Service Accounts (IRSA) and synchronize them into Kubernetes Secrets.
- **Application and cluster metrics.** I instrumented the Node.js services with `prom-client`, configured Prometheus to discover their `/metrics` endpoints through ServiceMonitors, and built Grafana dashboards for request latency, HTTP status codes, and Kubernetes resource usage.

## Troubleshooting example

Application pods failed to start because their database Secret was missing. I traced the failure to an AWS Secrets Manager access error in External Secrets Operator. Its IAM policy covered `taskflow/*`, while the RDS-managed secret used the `rds!db-*` naming pattern. I corrected the IAM policy and ExternalSecret mapping, then verified that the Kubernetes Secret was created and the pods could start.

## Run locally

Install Git, Docker, and the Docker Compose plugin.

```bash
git clone https://github.com/masud0932/taskflow-microservices-project.git
cd taskflow-microservices-project/taskflow-microservices-app
docker compose up --build
```

Open the [frontend](http://localhost:3000), use the [API gateway](http://localhost:4000), or inspect queues in the [RabbitMQ console](http://localhost:15672).

## Explore the project

| Resource | What it contains |
| --- | --- |
| [Application source](taskflow-microservices-app/) | React frontend, Node.js services, and Docker Compose |
| [Terraform code](taskflow-infra-terraform/) | AWS bootstrap, infrastructure, and platform configuration |
| [Jenkinsfile](Jenkinsfile) | Image build, publishing, and GitOps updates |
| [GitOps repository](https://github.com/masud0932/taskflow-gitops-manifests) | Helm charts, Argo CD applications, and monitoring manifests |
| [Deployment guide](docs/deployment.md) | AWS setup, CI/CD, GitOps, verification, secrets, and monitoring |
| [Troubleshooting guide](docs/troubleshooting.md) | Ten issues encountered during implementation and how they were resolved |
