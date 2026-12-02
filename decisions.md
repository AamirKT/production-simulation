# Architecture Decisions

This document records the key architectural decisions behind Linkly's Internal Developer Platform (IDP). It explains why the approaches were chosen, the alternatives considered and the trade-offs involved.

## 1. Developer Self-Service: GitHub Actions Instead of Backstage

**Decision:** Use GitHub Actions as the developer front door, supported by repository templates and reusable workflows.

Developers trigger a service creation workflow and provide the service name, owning team, programming language and workload type. The workflow generates a repository containing starter code, a Dockerfile, configuration and references to reusable CI/CD workflows.

**Why:**
- Developers already use GitHub.
- Avoids introducing and maintaining a separate developer portal.
- Automates service creation without requiring Kubernetes knowledge.

**Alternative considered:** Backstage provides a dedicated developer portal, service catalogue and service discoverability.

**Trade-off:** GitHub provides a simpler starting point but lacks Backstage's portal and catalogue experience.

## 2. Golden Paths: Supporting Different Workload Types

**Decision:** Provide standardised Golden Paths for HTTP applications and background workers using repository templates, reusable workflows and one shared Helm chart.

The chart supports different deployment requirements:

- **HTTP applications:** Kubernetes Deployments, Services and Ingress resources where external access is required, with health checks and resource limits.
- **Background workers:** Kubernetes Deployments without public Ingress, configured to process messages or background jobs independently of HTTP requests.

**Why:**
- Provides consistent deployment standards.
- Avoids maintaining separate charts for individual services.
- Hides Kubernetes complexity from developers.
- Supports different application architectures.

**Trade-off:** A shared chart reduces duplication but must remain flexible. Services with requirements outside the standard paths may need approved extensions.

## 3. Repository Structure: Separating Application and Platform Configuration

**Decision:** Keep application code and deployment configuration in separate repositories.

Application teams maintain their service repositories, while a central GitOps repository stores the desired deployment configuration for each service and environment.

**Why:**
- Developers can focus on application code.
- Platform configuration remains centrally managed and reviewable.
- Deployment changes are tracked independently.
- Argo CD has a clear source of truth.

**Trade-off:** Developers need to understand which repository controls application code and which controls deployment configuration. Templates and automation should make this distinction straightforward.

## 4. Environment Separation: Shared EKS Cluster

**Decision:** Use separate development and production namespaces within one shared EKS cluster.

**Why:**
- Reduces the cost of operating separate clusters.
- Allows platform services and tooling to be shared.
- Provides logical separation between environments.

RBAC, NetworkPolicies, resource quotas and environment-specific permissions strengthen separation.

**Trade-off:** Namespaces do not provide the same security or failure isolation as separate clusters. Cluster-level failures, resource contention or security incidents can affect both environments.

## 5. GitOps: Argo CD and Environment-Specific Deployments

**Decision:** Use Argo CD ApplicationSets to manage deployments from the central GitOps repository.

GitHub Actions builds, tests and publishes container images. Argo CD handles deployment by continuously reconciling the cluster against the desired configuration in Git.

Development and production have separate deployment configurations and access boundaries.

Changes to deployment configuration are reviewed and merged into Git before Argo CD applies them.

**Why:**
- Makes Git the source of truth for deployments.
- Detects and corrects configuration drift.
- Removes the need for manual deployments.
- Provides an auditable deployment history.
- Allows changes to be rolled back through Git.

**Alternative considered:** Deploying directly from GitHub Actions using commands such as `kubectl apply`.

**Trade-off:** GitOps introduces additional repository and configuration management, but separates image building from deployment and provides a consistent release process.

## 6. Package Promotion: Build Once, Promote Between Environments

**Decision:** Build each Docker image once and promote the same immutable image from development to production.

GitHub Actions builds and scans the image before publishing it to Amazon ECR. Deployment configurations reference the image by its immutable digest.

**Why:**
- Ensures production runs the image tested in development.
- Avoids differences caused by rebuilding.
- Improves release traceability.
- Makes rollbacks more predictable.

**Alternative considered:** Building separate images for each environment.

**Trade-off:** Environment-specific settings must be supplied through deployment configuration rather than baked into the image.

## 7. Service Identity: Per-Service AWS Permissions

**Decision:** Use EKS Pod Identity to associate individual Kubernetes ServiceAccounts with dedicated IAM roles.

Each service receives permissions scoped to the AWS resources it needs.

For example, the Analytics squad's click-worker can consume messages from its assigned SQS queue without accessing unrelated resources.

**Why:**
- Avoids broad shared permissions.
- Reduces the impact of compromised workloads.
- Separates application permissions from CI/CD permissions.
- Allows access to be managed independently for each service.

**Alternative considered:** Shared IAM roles or broad node-level permissions.

**Trade-off:** Per-service identity requires additional IAM and ServiceAccount configuration but provides stronger access control.

## 8. Asynchronous Processing: Amazon SQS

**Decision:** Use Amazon SQS to decouple services that produce work from background workers that process it.

For the Analytics squad's click-processing workflow:

1. The click API receives a click event.
2. It publishes the event to an SQS queue.
3. The API responds without waiting for processing.
4. The click-worker retrieves and processes the message independently.

**Why:**
- Buffers messages during traffic spikes.
- Allows workers to process jobs at their own pace.
- Prevents slow background processing from delaying API responses.
- Allows worker capacity to be managed independently.

Development and production use separate queues. Failed messages can be retried, with dead-letter queues handling repeated failures.

Workers must handle duplicate message delivery through idempotent processing because SQS provides at-least-once delivery.

**Trade-off:** SQS introduces additional infrastructure and requires workers to handle retries, duplicate messages and failed processing safely.

## 9. Relational Database: Amazon RDS

**Decision:** Provide Amazon RDS as an optional managed relational database capability for services requiring persistent, structured data.

For example, Links squad APIs may need to store users, links and ownership records. A relational database supports structured tables, relationships and transactional queries.

**Why:**
- Provides persistent storage for application data.
- Supports SQL, relationships and transactions.
- AWS manages the underlying database infrastructure and routine maintenance.
- Reduces the operational burden on application teams.

**Alternative considered:** Running databases inside Kubernetes or requiring each team to manage its own database infrastructure.

**Trade-off:** RDS introduces ongoing costs and requires database configuration, access management and capacity planning. However, it reduces the burden of operating database servers.

**How the IDP supports it:**
- Developers request database infrastructure through a self-service infrastructure pull request.
- Terraform provisions approved RDS resources.
- Credentials are stored in AWS Secrets Manager.
- External Secrets Operator makes credentials available to authorised applications.
- Security groups restrict network access, while database credentials are securely distributed through Secrets Manager and External Secrets Operator.
- Resource tags identify the owning team, service, environment and cost centre.

Database provisioning is optional and based on each service's requirements. The platform does not automatically create a database for every new service.

## 10. Self-Service AWS Resources: Controlled Provisioning

**Decision:** Allow developers to request additional AWS resources through pull requests rather than granting unrestricted AWS access.

For example, a team needing an SQS queue or S3 bucket submits a request through the infrastructure repository.

The process is:

1. Developer submits a pull request.
2. GitHub Actions runs Terraform plan.
3. The proposed changes are posted to the pull request.
4. An authorised person independently reviews and approves the changes.
5. Merging triggers Terraform apply.

The provisioning role uses a permissions boundary to limit the maximum permissions that can be granted to IAM identities it creates. This prevents newly created IAM roles from receiving permissions beyond the approved boundary.

**Why:**
- Provides a controlled self-service process.
- Reduces manual provisioning tickets.
- Makes infrastructure changes auditable.
- Requires review before changes are applied.
- Restricts the permissions that can be granted.

**Trade-off:** Requests still require review, so this is controlled self-service rather than unrestricted provisioning. The approval process provides an important security safeguard.

## 11. Supply Chain Security: Trustworthy Container Images

**Decision:** Integrate security checks into CI/CD before images are deployed.

The pipeline:
- Scans container images for known vulnerabilities.
- Blocks deployment when critical vulnerabilities are detected.
- Generates a Software Bill of Materials (SBOM) for each image.
- Pins third-party GitHub Actions to immutable commit SHAs.

**Why:**
- Identifies vulnerable dependencies before deployment.
- Provides visibility into image components.
- Reduces the risk of third-party actions changing unexpectedly.
- Improves release traceability.

**Trade-off:** Security checks can slow pipelines or block releases. Teams need a process for investigating findings and addressing legitimate exceptions.

## 12. Observability: Shared Monitoring and Alerting

**Decision:** Use Prometheus, Grafana and Alertmanager to provide shared monitoring capabilities.

- Prometheus collects application and infrastructure metrics.
- Grafana provides dashboards.
- Alertmanager handles alert routing.
- ServiceMonitor and PodMonitor resources configure metric collection from compatible services and workloads.
- CloudWatch metrics for AWS services such as SQS are made available to Prometheus through an exporter.

Each service should have appropriate dashboards and alerting rules.

**Why:**
- Gives developers visibility into service health.
- Helps on-call engineers investigate incidents.
- Provides visibility across applications and supporting infrastructure.
- Helps identify issues such as growing SQS backlogs or unhealthy workers.

**Trade-off:** Applications must expose useful metrics, and alert thresholds need to be maintained to avoid unnecessary noise.

## 13. Cost Governance and Resource Lifecycle

**Decision:** Use resource tagging, budget monitoring and automated teardown to control infrastructure spending.

AWS resources are tagged by:
- Owning team
- Service
- Environment
- Cost centre

AWS budget alerts provide visibility into unexpected spending.

A teardown script removes project infrastructure between sessions and verifies that resources have been removed.

**Why:**
- Attributes costs to teams and services.
- Helps Finance identify infrastructure spending.
- Makes unused resources easier to identify.
- Reduces unnecessary ongoing charges.

**Trade-off:** Teardown must account for resource dependencies and persistent data. Resources that need to survive between sessions must be handled deliberately.

## 14. Supporting Linkly's Teams

| Team / Stakeholder | Requirement | IDP capability |
|---|---|---|
| **Priya – Links squad** | Create and deploy services without waiting for platform engineers or learning Kubernetes. | GitHub service templates, reusable workflows, shared Helm chart and managed AWS services. |
| **Analytics squad** | Process click events asynchronously. | SQS queues, background worker Golden Path and per-service IAM permissions. |
| **Tom – Senior developer** | Flexibility across programming languages and workload types. | Python and Go templates, HTTP and worker paths, configurable Helm values and approved extensions. |
| **Amara – Security** | Control infrastructure changes and restrict permissions. | OIDC, Pod Identity, reviewed infrastructure PRs, permissions boundaries and image security checks. |
| **Dan – Finance** | Understand and control infrastructure spending. | Resource tagging, budget alerts, resource limits and teardown automation. |
| **Jas – On-call engineer** | Monitor services and investigate incidents. | Prometheus metrics, Grafana dashboards, Alertmanager and deployment history in Git. |

## 15. New Service Developer Journey

The following illustrates how a developer uses the IDP from service creation to production.

### Step 1 – Request a Service

The developer triggers the GitHub Actions service creation workflow and provides:
- Service name and owning team.
- Programming language.
- Workload type: HTTP application or background worker.

### Step 2 – Generate the Repository

The workflow creates a repository from the appropriate template, including starter code, a Dockerfile, configuration and reusable CI/CD workflow references.

### Step 3 – Build and Test

When code is pushed, GitHub Actions runs tests and validation, builds the Docker image, scans it, generates an SBOM and publishes it to Amazon ECR.

### Step 4 – Deploy to Development

The deployment configuration is added to the GitOps repository. Argo CD detects the change and deploys the service into the development namespace using the shared Helm chart.

### Step 5 – Request AWS Resources

The service can use existing platform capabilities or request additional resources through a reviewed infrastructure pull request.

For example:
- An HTTP application may need RDS.
- A background worker may need an SQS queue.
- A service may need credentials from Secrets Manager.

Pod Identity restricts each workload to its authorised AWS resources.

### Step 6 – Promote to Production

After testing and approval, the same immutable image is promoted to production by updating the production deployment configuration.

Argo CD reconciles the change. The image is not rebuilt.

### Step 7 – Monitor and Operate

Developers use Grafana dashboards and Prometheus alerts to monitor their services.

Application teams remain responsible for their application code and behaviour, while the platform team maintains shared infrastructure and platform services.

## 16. Expected Outcome

The IDP provides Linkly developers with a consistent self-service way to create, build, deploy and operate services.

Whether building an HTTP application or background worker, developers receive standardised templates, deployment automation, appropriate AWS permissions and shared operational capabilities.

Developers retain ownership of their applications while the platform team maintains the underlying infrastructure, security controls and platform tooling.

The intended outcome is faster service onboarding, less manual work, consistent deployments and greater developer independence without sacrificing security, reliability or cost control.
