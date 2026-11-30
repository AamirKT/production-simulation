# production-simulation

## Architecture

The platform is built on AWS using Terraform, Amazon EKS, GitHub Actions and Argo CD.

![Architecture](images/architecture-linkly.png)


### Core Infrastructure

- **AWS VPC:** Custom VPC spanning three Availability Zones, with public and private subnets.
- **NAT Gateway:** One NAT Gateway providing outbound internet access for private subnets.
- **Amazon EKS:** Kubernetes cluster with managed node groups distributed across three Availability Zones.
- **Amazon ECR:** Container image repositories with immutable image promotion.
- **Amazon RDS:** Managed relational database for persistent application data.
- **Network Load Balancer:** Public entry point for incoming traffic.
- **Traefik:** Ingress controller routing traffic to application services.
- **cert-manager:** Automated TLS certificate issuance and renewal.
- **External DNS:** Automated DNS record management.
- **External Secrets:** Synchronises secrets from AWS Secrets Manager into Kubernetes.
- **Argo CD:** GitOps-based deployment and reconciliation.
- **Prometheus and Grafana:** Metrics collection, dashboards and alerting.

### Kubernetes Workloads

Development and production workloads run in separate Kubernetes namespaces within the shared EKS cluster.

```text
EKS Cluster
├── dev
│   ├── link-api
│   ├── redirector
│   ├── click-worker
│   └── other services
│
├── prod
│   ├── link-api
│   ├── redirector
│   ├── click-worker
│   └── other services
│
└── platform add-ons
    ├── Argo CD
    ├── Traefik
    ├── cert-manager
    ├── External DNS
    ├── External Secrets
    ├── Prometheus
    └── Grafana
```

RDS is provisioned separately from EKS within private database subnets.

## Infrastructure Management & Cost Control

### 1. Terraform Modules

Infrastructure is provisioned using reusable Terraform modules, with each module responsible for a specific component.

```text
terraform/
├── bootstrap/
│   ├── main.tf
│   ├── providers.tf
│   ├── variables.tf
│   ├── outputs.tf
│   ├── iam.tf
│   └── terraform.tfvars
│
├── modules/
│   ├── vpc/
│   ├── eks/
│   ├── iam/
│   ├── ecr/
│   ├── rds/
│   └── monitoring/
│
└── environments/
    ├── dev/
    └── prod/
```

**Module responsibilities:**

- **VPC:** VPC, public/private subnets, route tables, Internet Gateway and one NAT Gateway.
- **EKS:** EKS cluster and managed node groups across three Availability Zones.
- **IAM:** EKS cluster permissions, node roles, EKS Pod Identity roles and application-specific policies.
- **ECR:** Container image repositories.
- **RDS:** Relational database infrastructure.
- **Monitoring:** Supporting infrastructure for observability.

Modules are reused through configurable variables, reducing duplication and maintaining consistency.

### 2. Remote State

Terraform state is stored remotely in a dedicated Amazon S3 bucket.

- Server-side encryption enabled.
- Bucket versioning enabled.
- Public access blocked.
- IAM access restricted.
- Native S3 state locking enabled using `use_lockfile`.

A single S3 bucket stores separate state files for each Terraform configuration:

```text
linkly-terraform-state/
├── bootstrap/terraform.tfstate
├── dev/terraform.tfstate
└── prod/terraform.tfstate
```
The bootstrap configuration provisions the state bucket and protected Terraform execution IAM roles.

### 3. Development & Production Environments

Development and production are logically separated using Kubernetes namespaces within a shared EKS cluster.

```text
EKS Cluster
├── dev
│   ├── link-api
│   └── analytics-worker
│
└── prod
    ├── link-api
    └── analytics-worker
```

- Separate Kubernetes namespaces and environment-specific Helm values.
- Separate Argo CD Applications and deployment configurations.
- Environment-specific application configuration and secrets.
- Separate Terraform state files.
- The same container image is promoted between environments using its immutable image digest, without rebuilding.

The shared VPC and EKS infrastructure are provisioned once rather than duplicated across environments. The development configuration manages the shared cluster infrastructure, while production references the required shared infrastructure outputs through Terraform remote state.

A shared cluster reduces infrastructure costs while providing logical environment separation. It does not provide the same isolation as separate clusters or AWS accounts.

### 4. Resource Tagging

Mandatory tags are applied to AWS resources to support cost allocation and ownership tracking.

| Tag | Example |
|---|---|
| `Team` | Analytics |
| `Service` | click-worker |
| `Environment` | dev |
| `CostCentre` | engineering |
| `ManagedBy` | Terraform |

Terraform provider-level default tags are used where supported, with resource-specific tags applied where necessary.

Shared infrastructure, such as EKS, networking and NAT, receives platform-level ownership tags.

AWS Cost Explorer and activated cost allocation tags provide spending visibility. OpenCost can additionally help allocate shared Kubernetes costs between teams.

### 5. Budget Management

The project has a **total AWS budget of $200 over a one-month development period**.

Infrastructure is designed to demonstrate production-style architecture while keeping expenditure within this fixed budget.

Key cost contributors include:

- EKS control plane and EC2 worker nodes.
- NAT Gateway and data processing.
- Network Load Balancer.
- RDS.
- EBS storage and CloudWatch logs.

Cost optimisation measures include:

- Sharing one EKS cluster between development and production.
- Right-sizing EC2 worker nodes.
- Using one NAT Gateway across the VPC.
- Selecting appropriately sized RDS instances.
- Configuring log retention periods.
- Scaling down non-production workloads when not required.
- Automating infrastructure teardown between development sessions.

AWS Budgets monitors cumulative project expenditure, with alerts configured at 50%, 75%, 90% and 100% of the $200 allocation.

The AWS Pricing Calculator is used to estimate infrastructure costs before deployment, while Cost Explorer tracks actual expenditure throughout the project.

Budget alerts provide notifications rather than automatically enforcing a spending limit. Automated scaling and teardown provide additional cost controls.

### 6. Infrastructure Teardown

Automated scripts manage deployment, destruction and cleanup verification.

```text
scripts/
├── deploy.sh
├── destroy.sh
└── verify-cleanup.sh
```

The teardown process:

1. Removes Argo CD-managed applications and Kubernetes workloads.
2. Destroys environment-specific resources in the correct order.
3. Removes production workloads before destroying shared infrastructure.
4. Destroys the EKS cluster and managed node groups.
5. Removes load balancers and associated resources.
6. Destroys RDS and associated infrastructure.
7. Removes the NAT Gateway, Elastic IPs and networking resources.
8. Checks for remaining EBS volumes, snapshots and other billable resources.
9. Removes unnecessary ECR images and CloudWatch log groups.
10. Verifies that expected AWS resources have been removed.

The Terraform state bucket and bootstrap IAM resources are retained so the infrastructure can be recreated without rebuilding the backend.
