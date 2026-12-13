# Taskflow Microservices on AWS EKS

I built and deployed Taskflow, a task and project management application, on Amazon EKS with Terraform. Jenkins builds and publishes versioned images to Amazon ECR, and Argo CD rolls out those versions from a dedicated GitOps repository.

## Engineering highlights

- **Repeatable AWS infrastructure.** I split Terraform into bootstrap, infrastructure, and platform layers so remote state, the VPC and EKS cluster, and Kubernetes add-ons can be provisioned in dependency order. EKS workers run in private subnets, with an internet-facing ALB routing frontend and API requests.
- **Traceable releases.** Jenkins tags images with the build number, pushes them to ECR, and commits the new tags to GitOps. Argo CD reconciles the Helm configuration from Git, which records the version intended to run in EKS.
- **Centralized secrets.** I configured External Secrets Operator to read RDS and RabbitMQ credentials from AWS Secrets Manager through IAM Roles for Service Accounts (IRSA) and synchronize them into Kubernetes Secrets.
- **Application and cluster metrics.** I instrumented the Node.js services with `prom-client`, configured Prometheus to discover their `/metrics` endpoints through ServiceMonitors, and built Grafana dashboards for request latency, HTTP status codes, and Kubernetes resource usage.


## Architecture

![Taskflow architecture on AWS EKS](images/architecture.png)

**Diagram colors.** Pink identifies the user browser, blue shows ingress and application workloads, green shows data and messaging, purple shows CI/CD and GitOps, orange identifies Terraform, amber shows identity and secrets, and teal shows monitoring.

| Layer | Implementation |
| --- | --- |
| Frontend | An internet-facing AWS Application Load Balancer (ALB) routes page requests to the React frontend on Amazon EKS. |
| Application | The ALB routes API requests to the API Gateway, which forwards them to the Auth, User, Task, and Project services. EKS worker nodes run in private subnets. |
| Data and messaging | Backend services use Amazon RDS for PostgreSQL. Amazon MQ for RabbitMQ delivers asynchronous events to the Notification service. |
| Infrastructure | Terraform provisions the AWS infrastructure in three stages covering remote state, core infrastructure, and Kubernetes platform add-ons. |
| CI/CD and GitOps | Jenkins builds and pushes versioned images to Amazon ECR, then updates the image tags in the GitOps repository. Argo CD syncs the Helm configuration to EKS. |

The AWS Load Balancer Controller configures the ALB from Kubernetes Ingress rules. External Secrets Operator uses IAM Roles for Service Accounts (IRSA) to read credentials from AWS Secrets Manager and sync them into Kubernetes Secrets. Prometheus discovers the Node.js `/metrics` endpoints through ServiceMonitors, and Grafana displays application and cluster metrics.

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
