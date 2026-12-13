# Taskflow Microservices on AWS EKS

I built and deployed Taskflow, a task and project management application, on Amazon EKS with Terraform. Jenkins builds and publishes versioned images to Amazon ECR, and Argo CD rolls out those versions from a dedicated GitOps repository.

## Engineering highlights

- **Repeatable AWS infrastructure.** I split Terraform into bootstrap, infrastructure, and platform layers so remote state, the VPC and EKS cluster, and Kubernetes add-ons can be provisioned in dependency order. EKS workers run in private subnets, with an internet-facing ALB routing frontend and API requests.
- **Traceable releases.** Jenkins tags images with the build number, pushes them to ECR, and commits the new tags to GitOps. Argo CD reconciles the Helm configuration from Git, which records the version intended to run in EKS.
- **Centralized secrets.** I configured External Secrets Operator to read RDS and RabbitMQ credentials from AWS Secrets Manager through IAM Roles for Service Accounts (IRSA) and synchronize them into Kubernetes Secrets.
- **Application and cluster metrics.** I instrumented the Node.js services with `prom-client`, configured Prometheus to discover their `/metrics` endpoints through ServiceMonitors, and built Grafana dashboards for request latency, HTTP status codes, and Kubernetes resource usage.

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

    classDef actor fill:#FCE7F3,stroke:#BE185D,color:#831843,stroke-width:2px
    classDef ingress fill:#DBEAFE,stroke:#2563EB,color:#172554,stroke-width:2px
    classDef workload fill:#E0F2FE,stroke:#0284C7,color:#082F49
    classDef data fill:#D1FAE5,stroke:#059669,color:#022C22,stroke-width:2px
    classDef deployment fill:#EDE9FE,stroke:#7C3AED,color:#2E1065,stroke-width:2px
    classDef infrastructure fill:#FFEDD5,stroke:#C2410C,color:#7C2D12,stroke-width:2px
    classDef security fill:#FEF9C3,stroke:#A16207,color:#422006
    classDef monitoring fill:#CCFBF1,stroke:#0F766E,color:#134E4A

    class Browser actor
    class ALB,Ingress,Controller ingress
    class Web,API,Auth,User,Task,Project,Notify workload
    class RDS,MQ data
    class Repo,Jenkins,ECR,GitOps,Argo deployment
    class Terraform infrastructure
    class Secrets,IAM,ESO,KSecret security
    class Monitor,Prom,Grafana monitoring

    style AWS fill:#F8FAFC,stroke:#64748B,color:#0F172A,stroke-width:2px
    style EKS fill:#FFFFFF,stroke:#94A3B8,color:#0F172A
    style IngressLayer fill:#EFF6FF,stroke:#93C5FD,color:#172554
    style App fill:#F0F9FF,stroke:#7DD3FC,color:#082F49
    style Services fill:#F8FAFC,stroke:#BAE6FD,color:#082F49
    style Delivery fill:#F5F3FF,stroke:#A78BFA,color:#2E1065,stroke-width:2px
    style Platform fill:#F8FAFC,stroke:#CBD5E1,color:#0F172A
    style Observability fill:#F0FDFA,stroke:#5EEAD4,color:#134E4A
```

The PostgreSQL and RabbitMQ publishing arrows represent the backend collectively.
```mermaid
flowchart TB
    Browser["User browser"]

    subgraph AWS["AWS deployment"]
        direction TB
        ALB["Internet-facing Application Load Balancer"]
        RDS[("Amazon RDS PostgreSQL")]
        MQ["Amazon MQ · RabbitMQ"]
        Secrets["AWS Secrets Manager"]
        IAM["IAM roles for service accounts · EKS OIDC"]

        subgraph EKS["Amazon EKS · worker nodes in private subnets"]
            direction TB

            subgraph IngressLayer["Ingress control"]
                Ingress["Kubernetes Ingress"]
                Controller["AWS Load Balancer Controller"]
                Controller -.->|Watches| Ingress
            end

            subgraph App["Taskflow · dev namespace"]
                direction TB
                Web["React frontend"]
                API["API Gateway · 4000"]

                subgraph Services["Backend microservices"]
                    Auth["Auth · 3001"]
                    User["User · 3002"]
                    Task["Task · 3003"]
                    Project["Project · 3004"]
                    Notify["Notification · 3005"]
                end

                API --> Auth
                API --> User
                API --> Task
                API --> Project
            end

            subgraph Platform["Platform services"]
                Argo["Argo CD"]
                ESO["External Secrets Operator"]
                KSecret["Kubernetes Secrets"]
                ESO -->|Syncs secrets| KSecret
            end

            subgraph Observability["Observability · kube-prometheus-stack"]
                Monitor["ServiceMonitor"]
                Prom["Prometheus"]
                Grafana["Grafana"]
                Monitor -.->|Defines scrape targets| Prom
                Grafana -->|Queries metrics| Prom
            end
        end
    end

    subgraph Delivery["Build and deployment"]
        direction TB
        Repo["Application Git repository"]
        Jenkins["Jenkins CI"]
        ECR["Amazon ECR"]
        GitOps["GitOps repository · Taskflow Helm chart and environment values"]

        Repo -->|Triggers pipeline| Jenkins
        Jenkins -->|Pushes versioned images| ECR
        Jenkins -->|Commits updated image tags| GitOps
    end

    Terraform["Terraform"]

    Browser -->|Page and API requests| ALB
    ALB -->|Frontend route| Web
    ALB -->|API route| API
    Controller -.->|Configures| ALB

    Services -->|Application queries| RDS
    Services -->|Publishes events| MQ
    MQ -->|Delivers events| Notify

    Argo -->|Reads desired state| GitOps
    Argo -.->|Syncs Helm resources| App
    App -->|Pulls container images| ECR

    ESO -->|Reads credentials| Secrets
    IAM -.->|Grants AWS access| ESO
    IAM -.->|Grants AWS access| Controller
    KSecret -->|Supplies runtime configuration| App

    Prom -->|Scrapes application metrics| App
    Terraform -.->|Provisions infrastructure| AWS

    classDef actor fill:#FCE7F3,stroke:#BE185D,color:#831843,stroke-width:2px
    classDef ingress fill:#DBEAFE,stroke:#2563EB,color:#172554,stroke-width:2px
    classDef workload fill:#E0F2FE,stroke:#0284C7,color:#082F49
    classDef data fill:#D1FAE5,stroke:#059669,color:#022C22,stroke-width:2px
    classDef deployment fill:#EDE9FE,stroke:#7C3AED,color:#2E1065,stroke-width:2px
    classDef infrastructure fill:#FFEDD5,stroke:#C2410C,color:#7C2D12,stroke-width:2px
    classDef security fill:#FEF9C3,stroke:#A16207,color:#422006
    classDef monitoring fill:#CCFBF1,stroke:#0F766E,color:#134E4A

    class Browser actor
    class ALB,Ingress,Controller ingress
    class Web,API,Auth,User,Task,Project,Notify workload
    class RDS,MQ data
    class Repo,Jenkins,ECR,GitOps,Argo deployment
    class Terraform infrastructure
    class Secrets,IAM,ESO,KSecret security
    class Monitor,Prom,Grafana monitoring

    style AWS fill:#F8FAFC,stroke:#64748B,color:#0F172A,stroke-width:2px
    style EKS fill:#FFFFFF,stroke:#94A3B8,color:#0F172A
    style IngressLayer fill:#EFF6FF,stroke:#93C5FD,color:#172554
    style App fill:#F0F9FF,stroke:#7DD3FC,color:#082F49
    style Services fill:#F8FAFC,stroke:#BAE6FD,color:#082F49
    style Delivery fill:#F5F3FF,stroke:#A78BFA,color:#2E1065,stroke-width:2px
    style Platform fill:#F8FAFC,stroke:#CBD5E1,color:#0F172A
    style Observability fill:#F0FDFA,stroke:#5EEAD4,color:#134E4A
```

```mermaid
    flowchart TB
    Browser["User browser"]

    subgraph AWS["AWS deployment"]
        direction TB
        ALB["Internet-facing Application Load Balancer"]
        RDS[("Amazon RDS<br/>PostgreSQL")]
        MQ["Amazon MQ<br/>RabbitMQ"]
        Secrets["AWS Secrets Manager"]
        IAM["IAM roles for service accounts<br/>EKS OIDC · IRSA"]

        subgraph EKS["Amazon EKS · worker nodes in private subnets"]
            direction TB

            subgraph IngressLayer["Ingress control"]
                Ingress["Kubernetes Ingress"]
                Controller["AWS Load Balancer Controller"]
                Ingress -.->|Watched by| Controller
            end

            subgraph App["Taskflow · dev namespace"]
                direction TB
                Web["React frontend"]
                API["API Gateway · 4000"]

                subgraph Services["Backend microservices"]
                    Auth["Auth · 3001"]
                    User["User · 3002"]
                    Task["Task · 3003"]
                    Project["Project · 3004"]
                    Notify["Notification · 3005"]
                end

                API --> Auth
                API --> User
                API --> Task
                API --> Project
            end

            subgraph Platform["Platform services"]
                Argo["Argo CD"]
                ESO["External Secrets Operator"]
                KSecret["Kubernetes Secrets"]
                ESO -->|Syncs secrets| KSecret
            end

            subgraph Observability["Observability · kube-prometheus-stack"]
                Monitor["ServiceMonitor"]
                Prom["Prometheus"]
                Grafana["Grafana"]
                Monitor -.->|Defines scrape targets| Prom
                Prom -->|Supplies metrics| Grafana
            end
        end
    end

    subgraph Delivery["Build and deployment"]
        direction TB
        Repo["Application Git repository"]
        Jenkins["Jenkins CI"]
        ECR["Amazon ECR"]
        GitOps["GitOps repository<br/>Taskflow Helm chart and environment values"]
        Repo -->|Code change| Jenkins
        Jenkins -->|Builds and pushes images| ECR
        Jenkins -->|Updates image tags| GitOps
    end

    Terraform["Terraform"]

    Browser -->|Page and API requests| ALB
    ALB -->|Frontend route| Web
    ALB -->|API route| API
    Controller -.->|Configures| ALB

    Services -->|Application queries| RDS
    Services -->|Publishes events| MQ
    MQ -->|Delivers events| Notify

    GitOps -->|Watches desired state| Argo
    Argo -.->|Syncs Helm resources| App
    ECR -->|Image pulls| App

    ESO -->|Reads secrets| Secrets
    IAM -.->|Grants AWS access| ESO
    IAM -.->|Grants AWS access| Controller
    KSecret -->|Supplies runtime configuration| App

    Prom -->|Scrapes application metrics| App
    Terraform -.->|Provisions infrastructure| AWS

    classDef actor fill:#FCE7F3,stroke:#BE185D,color:#831843,stroke-width:2px
    classDef traffic fill:#DBEAFE,stroke:#2563EB,color:#172554,stroke-width:2px
    classDef workload fill:#E0F2FE,stroke:#0284C7,color:#082F49
    classDef data fill:#D1FAE5,stroke:#059669,color:#022C22,stroke-width:2px
    classDef delivery fill:#EDE9FE,stroke:#7C3AED,color:#2E1065
    classDef infrastructure fill:#FFEDD5,stroke:#C2410C,color:#7C2D12,stroke-width:2px
    classDef security fill:#FEF3C7,stroke:#D97706,color:#451A03
    classDef monitoring fill:#CFFAFE,stroke:#0891B2,color:#083344

    class Browser actor
    class ALB,Ingress,Controller traffic
    class Web,API,Auth,User,Task,Project,Notify workload
    class RDS,MQ data
    class Repo,Jenkins,ECR,GitOps,Argo delivery
    class Terraform infrastructure
    class Secrets,IAM,ESO,KSecret security
    class Monitor,Prom,Grafana monitoring

    style AWS fill:#F8FAFC,stroke:#64748B,color:#0F172A,stroke-width:2px
    style EKS fill:#FFFFFF,stroke:#94A3B8,color:#0F172A
    style IngressLayer fill:#EFF6FF,stroke:#93C5FD,color:#172554
    style App fill:#F0F9FF,stroke:#7DD3FC,color:#082F49
    style Services fill:#F8FAFC,stroke:#BAE6FD,color:#082F49
    style Delivery fill:#F5F3FF,stroke:#C4B5FD,color:#2E1065
    style Platform fill:#FFFBEB,stroke:#FCD34D,color:#451A03
    style Observability fill:#ECFEFF,stroke:#67E8F9,color:#083344
```
```mermaid
flowchart TB
    Browser["User browser"]

    subgraph AWS["AWS deployment"]
        direction TB
        ALB["Internet-facing Application Load Balancer"]
        RDS[("Amazon RDS<br/>PostgreSQL")]
        MQ["Amazon MQ<br/>RabbitMQ"]
        Secrets["AWS Secrets Manager"]
        IAM["IAM roles for service accounts<br/>EKS OIDC · IRSA"]

        subgraph EKS["Amazon EKS · worker nodes in private subnets"]
            direction TB

            subgraph IngressLayer["Ingress control"]
                Ingress["Kubernetes Ingress"]
                Controller["AWS Load Balancer Controller"]
                Ingress -.->|Watched by| Controller
            end

            subgraph App["Taskflow · dev namespace"]
                direction TB
                Web["React frontend"]
                API["API Gateway · 4000"]

                subgraph Services["Backend microservices"]
                    Auth["Auth · 3001"]
                    User["User · 3002"]
                    Task["Task · 3003"]
                    Project["Project · 3004"]
                    Notify["Notification · 3005"]
                end

                API --> Auth
                API --> User
                API --> Task
                API --> Project
            end

            subgraph Platform["Platform services"]
                Argo["Argo CD"]
                ESO["External Secrets Operator"]
                KSecret["Kubernetes Secrets"]
                ESO -->|Syncs secrets| KSecret
            end

            subgraph Observability["Observability · kube-prometheus-stack"]
                Monitor["ServiceMonitor"]
                Prom["Prometheus"]
                Grafana["Grafana"]
                Monitor -.->|Defines scrape targets| Prom
                Prom -->|Supplies metrics| Grafana
            end
        end
    end

    subgraph Delivery["Build and deployment"]
        direction TB
        Repo["Application Git repository"]
        Jenkins["Jenkins CI"]
        ECR["Amazon ECR"]
        GitOps["GitOps repository<br/>Taskflow Helm chart and environment values"]
        Repo -->|Code change| Jenkins
        Jenkins -->|Builds and pushes images| ECR
        Jenkins -->|Updates image tags| GitOps
    end

    Terraform["Terraform"]

    Browser -->|Page and API requests| ALB
    ALB -->|Frontend route| Web
    ALB -->|API route| API
    Controller -.->|Configures| ALB

    Services -->|Application queries| RDS
    Services -->|Publishes events| MQ
    MQ -->|Delivers events| Notify

    GitOps -->|Watches desired state| Argo
    Argo -.->|Syncs Helm resources| App
    ECR -->|Image pulls| App

    ESO -->|Reads secrets| Secrets
    IAM -.->|Grants AWS access| ESO
    IAM -.->|Grants AWS access| Controller
    KSecret -->|Supplies runtime configuration| App

    Prom -->|Scrapes application metrics| App
    Terraform -.->|Provisions infrastructure| AWS

    classDef actor fill:#FCE7F3,stroke:#BE185D,color:#831843,stroke-width:2px
    classDef traffic fill:#DBEAFE,stroke:#2563EB,color:#172554,stroke-width:2px
    classDef workload fill:#E0F2FE,stroke:#0284C7,color:#082F49
    classDef data fill:#D1FAE5,stroke:#059669,color:#022C22,stroke-width:2px
    classDef delivery fill:#EDE9FE,stroke:#7C3AED,color:#2E1065
    classDef infrastructure fill:#FFEDD5,stroke:#C2410C,color:#7C2D12,stroke-width:2px
    classDef security fill:#FEF3C7,stroke:#D97706,color:#451A03
    classDef monitoring fill:#CFFAFE,stroke:#0891B2,color:#083344

    class Browser actor
    class ALB,Ingress,Controller traffic
    class Web,API,Auth,User,Task,Project,Notify workload
    class RDS,MQ data
    class Repo,Jenkins,ECR,GitOps,Argo delivery
    class Terraform infrastructure
    class Secrets,IAM,ESO,KSecret security
    class Monitor,Prom,Grafana monitoring

    style AWS fill:#F8FAFC,stroke:#64748B,color:#0F172A,stroke-width:2px
    style EKS fill:#FFFFFF,stroke:#94A3B8,color:#0F172A
    style IngressLayer fill:#EFF6FF,stroke:#93C5FD,color:#172554
    style App fill:#F0F9FF,stroke:#7DD3FC,color:#082F49
    style Services fill:#F8FAFC,stroke:#BAE6FD,color:#082F49
    style Delivery fill:#F5F3FF,stroke:#C4B5FD,color:#2E1065
    style Platform fill:#FFFBEB,stroke:#FCD34D,color:#451A03
    style Observability fill:#ECFEFF,stroke:#67E8F9,color:#083344
  ```  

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
| [GitOps repository](taskflow-gitops-manifests/) | Helm charts, Argo CD applications, and monitoring manifests |
| [Deployment guide](docs/deployment.md) | AWS setup, CI/CD, GitOps, verification, secrets, and monitoring |
| [Troubleshooting guide](docs/troubleshooting.md) | Ten issues encountered during implementation and how they were resolved |
