# Troubleshooting Taskflow on EKS

## 1. Terraform Remote State Checksum Mismatch

**Problem**

Terraform failed with a remote state checksum mismatch between S3 and DynamoDB.

```bash
state data in S3 does not have the expected content
```

**Cause**

The Terraform state stored in S3 and the checksum digest stored in DynamoDB became inconsistent after a previous operation.

**Solution**

Only the related DynamoDB digest item was removed after verifying the S3 state file. Terraform was then able to refresh and continue using the remote backend correctly.

---

## 2. EKS Kubernetes Provider Unauthorized

**Problem**

Terraform and Kubernetes commands failed with:

```bash
Unauthorized
Kubernetes cluster unreachable
The server has asked for client credentials
```

**Cause**

The AWS IAM user had permission to access AWS resources, but it was not automatically mapped as a Kubernetes cluster administrator.

**Solution**

The kubeconfig was updated and proper EKS cluster admin access was added.

```bash
aws eks update-kubeconfig \
  --region eu-central-1 \
  --name taskflow-dev-eks
```

---

## 3. Argo CD Application Not Visible

**Problem**

Argo CD was installed successfully, but no applications were displayed.

**Cause**

The Argo CD `Application` manifest had not been applied.

**Solution**

Applied the Argo CD application manifest manually.

```bash
kubectl apply -f taskflow-dev-application.yaml
```

---

## 4. Helm Chart Not Detected Correctly

**Problem**

Argo CD treated the application as a plain directory instead of a Helm chart.

**Cause**

The Argo CD Application manifest was missing the correct Helm configuration.

**Solution**

Added the Helm value file configuration.

```yaml
helm:
  valueFiles:
    - values.yaml
```
---

## 5. Invalid Kubernetes Resource Names

**Problem**

Kubernetes rejected service names such as:

```bash
apiGateway is invalid
authService is invalid
```

**Cause**

Kubernetes resource names must follow DNS naming rules and should use lowercase letters with hyphens.

**Solution**

Renamed services using lowercase dash format:

```text
api-gateway
auth-service
user-service
task-service
project-service
notification-service
```
---

## 6. Invalid Service Port `0`

**Problem**

Kubernetes failed to create services because some ports were rendered as `0`.

```bash
Service port: Invalid value: 0
```

**Cause**

Required service port values were missing in `values.yaml`.

**Solution**

Added all required service ports.

```yaml
api-gateway: 4000
auth-service: 3001
user-service: 3002
task-service: 3003
project-service: 3004
notification-service: 3005
frontend: 80
```
---

## 7. External Secrets API Version Mismatch

**Problem**

ExternalSecret resources failed because the API version was not found.

```bash
external-secrets.io/v1beta1 not found
```

**Cause**

The installed External Secrets Operator CRDs supported `external-secrets.io/v1`, not `v1beta1`.

**Solution**

Updated ExternalSecret manifests:

```yaml
apiVersion: external-secrets.io/v1
```
---

## 8. External Secrets IAM Permission Denied

**Problem**

External Secrets Operator failed to read the RDS-managed secret.

```bash
AccessDeniedException: not authorized to perform secretsmanager:GetSecretValue
```

**Cause**

The IAM policy allowed only `taskflow/*` secrets, but the AWS-managed RDS secret used the `rds!db-*` naming pattern.

**Solution**

Added permission for RDS-managed secrets:

```json
"arn:aws:secretsmanager:${region}:${account}:secret:rds!*"
```
---

## 9. Missing Kubernetes Secrets

**Problem**

Pods failed with missing secret errors.

```bash
secret "taskflow-db-secret" not found
```

**Cause**

External Secrets Operator failed to sync secrets from AWS Secrets Manager due to IAM and secret mapping issues.

**Solution**

Fixed the ESO IAM policy and corrected the ExternalSecret definitions. After that, Kubernetes Secrets were created successfully and pods were able to start.

---

## 10. EKS Pod Scheduling Limit

**Problem**

Some pods stayed in `Pending` state.

```bash
Too many pods
```

**Cause**

The EKS node group had only two worker nodes, which did not provide enough pod capacity for application, monitoring, Argo CD, and ESO workloads.

**Solution**

Increased the node group desired size from 2 to 3.

```bash
aws eks update-nodegroup-config \
  --cluster-name taskflow-dev-eks \
  --nodegroup-name <nodegroup-name> \
  --scaling-config desiredSize=3
```

