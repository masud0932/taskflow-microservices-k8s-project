# AWS Deployment and Operations

## Phase 1: AWS Infrastructure Provisioning with Terraform

This phase provisions the complete AWS infrastructure for the Taskflow Microservices Platform using Terraform. The environment follows a modular Infrastructure as Code (IaC) approach, with resources deployed in dependency order through separate Terraform stages.

### Infrastructure Structure

```text
taskflow-infra-terraform/
├── bootstrap/
├── infra/
└── platform/
```

The infrastructure is divided into three stages:

* **Bootstrap** – Creates the Terraform backend resources (S3 and DynamoDB) required for remote state management.
* **Infrastructure** – Provisions the core AWS services, including VPC, EKS, RDS PostgreSQL, Amazon MQ RabbitMQ, ECR, and AWS Secrets Manager.
* **Platform** – Installs and configures Kubernetes add-ons and operational components on the EKS cluster.

```text
Bootstrap
    ↓
Infrastructure
    ↓
Platform
```

This deployment model ensures that prerequisite resources are available before dependent components are provisioned, while keeping the infrastructure modular and easier to manage.

### Step 1: Bootstrap Infrastructure

The bootstrap layer provisions the resources required to manage Terraform itself.

#### Implemented Resources

* S3 Remote State Backend
* DynamoDB State Lock Table
* Terraform Backend Configuration

#### Run

```bash
cd taskflow-infra-terraform/bootstrap
terraform init
terraform apply
```

#### State Management Flow

```text
Terraform
      ↓
S3 Backend
      ↓
Terraform State File
      ↓
DynamoDB State Lock
```

#### Outcome

A production-ready Terraform backend is established using Amazon S3 for remote state storage and DynamoDB for state locking. This ensures secure state management, prevents concurrent infrastructure changes, supports team collaboration, and provides a reliable foundation for provisioning and maintaining AWS resources through Terraform.

### Step 2: Core Infrastructure

The infrastructure layer provisions the foundational AWS resources required to run the application platform.

#### Networking

Implemented resources:

* VPC
* Public Subnets
* Private Subnets
* Internet Gateway
* NAT Gateway
* Route Tables
* Security Groups

#### Amazon EKS

Implemented resources:

* Amazon EKS Cluster
* Managed Node Groups
* IAM Roles and Policies
* OIDC Provider
* IRSA Configuration

#### Data & Messaging Services

Implemented resources:

* Amazon RDS PostgreSQL
* Amazon MQ RabbitMQ
* AWS Secrets Manager
* Amazon ECR Repositories

#### Run Infrastructure Layer

```bash
cd taskflow-infra-terraform/infra
terraform init
terraform plan
terraform apply
```

#### Infrastructure Deployment Flow

```text
Terraform Apply
      ↓
VPC & Networking
      ↓
Amazon EKS
      ↓
OIDC & IRSA
      ↓
RDS PostgreSQL
      ↓
Amazon MQ RabbitMQ
      ↓
AWS Secrets Manager
      ↓
Amazon ECR
```

#### Outcome

A fully automated AWS platform is provisioned using Terraform, delivering a secure networking layer, managed Kubernetes environment, database services, messaging infrastructure, container registry, and centralized secret management. This infrastructure serves as the foundation for GitOps-based application deployment, monitoring, and operational automation on Amazon EKS.


### Step 3: Platform Add-ons

The add-ons layer installs and configures Kubernetes platform components on the EKS cluster using Terraform and Helm.

The platform layer prepares the cluster for secure application deployment, GitOps, ingress management, monitoring, and secret synchronization.

#### Implemented Components

* AWS Load Balancer Controller
* EBS CSI Driver
* External Secrets Operator
* Argo CD
* kube-prometheus-stack

#### Run Platform Layer

```bash
cd taskflow-infra-terraform/platform
terraform init
terraform plan
terraform apply
```

#### Add-on Deployment Flow

```text
EKS Cluster
      ↓
OIDC & IRSA
      ↓
AWS Load Balancer Controller
      ↓
EBS CSI Driver
      ↓
External Secrets Operator
      ↓
Argo CD
      ↓
Prometheus
      ↓
Grafana & Alertmanager
```
#### Outcome

A fully operational Kubernetes platform is established on Amazon EKS, integrating AWS-native networking, persistent storage, secret management, GitOps automation, and observability. This platform serves as the foundation for automated application delivery, secure workload deployment, and real-time monitoring of the Taskflow microservices environment.

### Platform Verification

After provisioning the platform layer, the Kubernetes add-ons were validated to ensure the operational components were successfully deployed and functional on the EKS cluster.

#### Verification Checks

* Argo CD server and application controller running
* Prometheus and Grafana pods healthy
* AWS Load Balancer Controller operational
* External Secrets Operator synchronized successfully
* EBS CSI Driver available for persistent storage provisioning
* Kubernetes namespaces and services created correctly

#### Validation Commands

```bash id="ym34bw"
kubectl get pods -n argocd
kubectl get pods -n monitoring
kubectl get pods -n external-secrets

kubectl get svc -n monitoring
kubectl get applications -n argocd
```

#### Result

All platform components were successfully deployed and verified on Amazon EKS, providing GitOps deployment automation, AWS-native ingress management, secret synchronization, persistent storage integration, and full monitoring capabilities for the Kubernetes platform.


### Phase 2: CI/CD Pipeline

#### Jenkins Server Setup

Jenkins was deployed on an EC2 instance and configured as the CI automation server for the Taskflow platform. The server is responsible for building Docker images, pushing images to Amazon ECR, and updating the GitOps repository for automated Kubernetes deployments.

##### Access Jenkins UI

```text
http://<jenkins-public-ip>:8080
```

The Jenkins public endpoint can be retrieved from Terraform outputs:

```bash
terraform output jenkins_url
```

##### Required Jenkins Plugins

* Git
* Pipeline
* GitHub Integration
* Docker Pipeline
* Credentials Binding
* SSH Agent

##### Jenkins Credentials Configuration

The following credentials were configured in Jenkins:

* AWS credentials for Amazon ECR authentication
* GitHub access token for repository access
* SSH private key for updating the GitOps repository

#### Step 1: CI/CD Automation with Jenkins

A Jenkins pipeline was implemented to automate the build and delivery process of all microservices. GitHub webhooks trigger the pipeline whenever code is pushed to the repository.

##### Pipeline Workflow

```text
Developer
    ↓
GitHub Repository
    ↓
GitHub Webhook
    ↓
Jenkins Pipeline
    ↓
Build & Test
    ↓
Docker Image Build
    ↓
Push Images to Amazon ECR
    ↓
Update GitOps Manifests
    ↓
Commit & Push Changes
    ↓
GitOps Repository
```

1. Jenkins checks out the latest source code from GitHub.
2. Docker images are built for all microservices using their respective Dockerfiles.
3. Images are tagged with the Jenkins build number.
4. Built images are pushed to Amazon ECR.
5. Kubernetes deployment manifests in the GitOps repository are automatically updated with the new image tags.
6. Updated manifests are committed and pushed back to the GitOps repository.

##### CI/CD Components

- Jenkins Server
- GitHub Webhook Integration
- Docker Build Automation
- Amazon ECR Integration
- Multi-Service Image Versioning
- Automated GitOps Manifest Updates
- SSH-based Git Repository Updates

#### Outcome

A fully automated CI pipeline is established for the Taskflow microservices platform. Every code change triggers an end-to-end workflow that builds, versions, and publishes container images to Amazon ECR while automatically updating deployment manifests in the GitOps repository. This eliminates manual image management and provides a consistent, repeatable release process across all microservices.

#### Step 2: GitOps Continuous Deployment with Argo CD

Argo CD was deployed on Amazon EKS and configured to continuously synchronize Kubernetes manifests and Helm releases from a dedicated GitOps repository.

All Kubernetes manifests and Helm configurations are stored in a dedicated GitOps repository, enabling automated deployment, synchronization, and self-healing.

##### Deployment Workflow

```bash
Jenkins Pipeline
      ↓
Update Image Tags
      ↓
GitOps Repository
      ↓
Argo CD
      ↓
Application Sync
      ↓
Amazon EKS Cluster
      ↓
Kubernetes Deployments
      ↓
Rolling Update
```

1. Jenkins updates image tags in the GitOps repository.
2. Changes are pushed to the GitOps repository.
3. Argo CD continuously monitors the repository.
4. When a new commit is detected, Argo CD compares the desired state with the current cluster state.
5. Argo CD automatically synchronizes the changes.
6. Kubernetes performs a rolling update of the affected deployments.
7. Kubernetes reports rollout status for the affected deployments.

#### GitOps Components

- Argo CD
- GitOps Repository
- Helm-based Kubernetes Manifests
- Automated Synchronization
- Kubernetes Rolling Updates
- Self-Healing Configuration Management
- Drift Detection

#### Access Argo CD UI

Argo CD was accessed using port forwarding to verify application synchronization, deployment status, and GitOps reconciliation.

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Argo CD UI:

```text
https://localhost:8080
```

Get Argo CD admin password:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
-o jsonpath="{.data.password}" | base64 -d
```

#### Outcome

A fully automated GitOps workflow is implemented using Argo CD and Helm. Deployment manifests are continuously synchronized from the GitOps repository to Amazon EKS, enabling version-controlled releases, automated rolling updates, configuration drift correction, and reliable application delivery across the Kubernetes platform.

### Deployment Verification

After Argo CD synchronization, the deployment status was verified using Kubernetes and Argo CD to ensure all application components reached the desired state.

#### Verification Checks

- Argo CD applications synchronized successfully
- All Kubernetes deployments reached Ready status
- Application pods became healthy
- Services and ingress routes were accessible
- Rolling updates completed successfully
- Cluster state matched the GitOps repository

#### Validation Commands

```bash
kubectl get pods -n dev
kubectl get svc -n dev
kubectl get ingress -n dev
kubectl get applications -n argocd
```

## Phase 3: Monitoring & Observability

Implemented a observability stack on Amazon EKS using **kube-prometheus-stack (Prometheus, Grafana, Alertmanager, Node Exporter, and kube-state-metrics)**, managed through Argo CD.

Prometheus collects metrics from Kubernetes workloads, nodes, namespaces, and application services.

Grafana visualizes infrastructure and application metrics through operational dashboards.

### What Was Implemented

* Deployed Prometheus and Grafana using Helm on EKS.
* Instrumented all Node.js microservices using the **prom-client** library.
* Exposed custom `/metrics` endpoints for Prometheus scraping.
* Configured ServiceMonitors for automatic service discovery.
* Exposed Grafana through an AWS Application Load Balancer (ALB).
* Created dashboards for both Kubernetes infrastructure and application-level metrics.

### Metrics Collected

**Infrastructure & Kubernetes**

* Node CPU and memory utilization
* Pod resource consumption
* Container restarts
* Deployment availability
* Cluster health and capacity

**Application Metrics**

* HTTP request count
* Request latency and response times
* HTTP status code distribution
* Service uptime
* Process CPU and memory usage

### Access Monitoring UIs

#### Access Prometheus UI

```bash
kubectl port-forward svc/monitoring-kube-prometheus-prometheus -n monitoring 9090:9090
```

Prometheus UI:

```text
http://localhost:9090
```

#### Access Grafana UI

```bash
kubectl port-forward svc/monitoring-grafana -n monitoring 3000:80
```

Grafana UI:

```text
http://localhost:3000
```

Get Grafana admin password:

```bash
kubectl get secret monitoring-grafana -n monitoring \
-o jsonpath="{.data.admin-password}" | base64 -d
```

### Outcome

The monitoring solution provides end-to-end visibility across the EKS cluster and Node.js microservices, enabling proactive monitoring, faster troubleshooting, performance analysis, and real-time operational insights.


## Secret Management

Sensitive application credentials are centrally managed using AWS Secrets Manager and automatically synchronized into Kubernetes through the External Secrets Operator (ESO). This approach eliminates hardcoded credentials from source code, container images, and Kubernetes manifests while providing a secure and scalable secret management solution.

### Secret Management Flow

```text
AWS Secrets Manager
        ↓
External Secrets Operator
        ↓
Kubernetes Secrets
        ↓
Application Pods
```

### Database Credential Flow

```text
Amazon RDS PostgreSQL
        ↓
AWS Secrets Manager
        ↓
External Secrets Operator
        ↓
taskflow-db-secret
        ↓
Backend Services
```

#### Implementation Details

* Amazon RDS master credentials are stored in AWS Secrets Manager.
* External Secrets Operator continuously synchronizes secrets into the Kubernetes cluster.
* Kubernetes Secrets are automatically created and updated.
* Backend services consume database credentials through environment variables.
* No credentials are stored in Git repositories or container images.

### RabbitMQ Credential Flow

```text
Amazon MQ RabbitMQ
        ↓
AWS Secrets Manager
        ↓
External Secrets Operator
        ↓
taskflow-rabbitmq-secret
        ↓
Task Service / Notification Service
```

#### Implementation Details

* RabbitMQ broker credentials are securely stored in AWS Secrets Manager.
* External Secrets Operator synchronizes credentials into Kubernetes Secrets.
* Microservices access RabbitMQ credentials through Kubernetes Secret references.
* Secret updates can be propagated without modifying application code.

### Components Used

* AWS Secrets Manager
* External Secrets Operator (ESO)
* IAM Roles for Service Accounts (IRSA)
* Kubernetes Secrets
* Amazon RDS PostgreSQL
* Amazon MQ RabbitMQ

### Benefits

* Centralized secret management
* No hardcoded credentials
* GitOps-compatible secret synchronization
* Secure integration with AWS services
* Automated secret distribution to Kubernetes workloads

## Local API smoke tests

#### Signup

```bash
curl -X POST http://localhost:4000/auth/signup \
  -H "Content-Type: application/json" \
  -d '{"name":"<USER_NAME>","email":"<USER_EMAIL>","password":"<USER_PASSWORD>"}'
```

#### Login

```bash
curl -X POST http://localhost:4000/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"<USER_EMAIL>","password":"<USER_PASSWORD>"}'
```

