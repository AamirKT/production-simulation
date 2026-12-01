# Architecture Decisions

This document records the key architectural decisions made when designing Linkly's Internal Developer Platform (IDP), including the reasoning, alternatives considered and trade-offs.

## 1. Shared EKS Cluster for Development and Production

**Decision:** Use one EKS cluster with separate `dev` and `prod` namespaces.

**Reasoning:**
- Reduces infrastructure costs compared with running separate clusters.
- Allows both environments to use the same platform tooling.
- Makes it easier to standardise deployments across squads.

**Alternatives considered:**
- Separate EKS clusters for development and production.
- Separate clusters for each engineering squad.

**Trade-offs:**
- Lower cost and less operational overhead.
- Namespaces provide logical separation, not complete isolation.
- A cluster-level failure can affect both environments.
- RBAC, network policies and resource quotas are needed to strengthen separation.

## 2. GitHub as the Developer Front Door

**Decision:** Use GitHub repository templates and GitHub Actions to provide self-service service creation instead of deploying Backstage.

**Reasoning:**
- Developers can create new services from standardised templates.
- Templates provide the initial repository structure, Dockerfile, CI workflow, Helm values and documentation.
- GitHub Actions automates repository setup.
- Avoids the hosting, database and maintenance costs of a dedicated developer portal.

**Alternatives considered:**
- Backstage developer portal.
- Manually creating repositories and configuring services.

**Trade-offs:**
- Lower cost and simpler to operate.
- Less polished than a dedicated developer portal.
- Does not provide Backstage's full service catalogue and plugin ecosystem.
- Templates must remain flexible enough to support different service types and languages.

## 3. Separate Platform, Development and Production Terraform State

**Decision:** Use separate Terraform state files for shared platform infrastructure, development and production.

**Reasoning:**
- Shared infrastructure should not be owned by either application environment.
- Prevents destroying development infrastructure from accidentally affecting shared platform components.
- Allows environments to be managed independently.
- Makes infrastructure ownership clearer.

**Alternatives considered:**
- One state file for the entire infrastructure.
- Development owning both shared and development infrastructure.

**Trade-offs:**
- Better separation and reduced risk of accidental changes.
- More Terraform configurations and state files to maintain.
- Dependencies between states must be managed carefully.

## 4. Managed Node Groups

**Decision:** Use EKS managed node groups for Kubernetes worker nodes.

**Reasoning:**
- AWS manages the underlying EC2 instance lifecycle and node group integration.
- Reduces the operational burden of managing worker nodes manually.
- Supports distributing worker nodes across the three Availability Zones.

**Alternatives considered:**
- Self-managed EC2 worker nodes.
- EKS Fargate profiles.

**Trade-offs:**
- Simpler node management and integration with EKS.
- Less control over the underlying node lifecycle than self-managed nodes.
- Worker nodes still require capacity planning, upgrades and monitoring.

## 5. AWS Network Load Balancer in Front of Traefik

**Decision:** Use an AWS Network Load Balancer as the external entry point, forwarding traffic to Traefik inside EKS.

**Reasoning:**
- Provides a single public entry point for application traffic.
- Traefik handles routing to individual Kubernetes services.
- Avoids provisioning a separate public load balancer for every application.
- Keeps external traffic handling separate from Kubernetes ingress routing.

**Alternatives considered:**
- AWS Application Load Balancer with AWS Load Balancer Controller.
- Separate load balancers for individual services.

**Trade-offs:**
- Clear separation between AWS-level traffic distribution and Kubernetes routing.
- Requires maintaining Traefik as an additional cluster component.
- Introduces another layer to troubleshoot.

## 6. Prometheus for Metrics Collection

**Decision:** Use Prometheus alongside Grafana for application and infrastructure metrics.

**Reasoning:**
- Provides a consistent metrics collection approach across services.
- Integrates naturally with Kubernetes.
- Supports service-level dashboards and alerting.
- Gives on-call engineers visibility into application health and performance.

**Alternatives considered:**
- AWS CloudWatch as the primary metrics platform.
- Separate monitoring solutions for each squad.

**Trade-offs:**
- Flexible and integrates well with Kubernetes.
- Requires maintaining Prometheus, storage and retention settings.
- Metrics storage and resource consumption can increase costs.

## 7. AWS Secrets Manager for Application Secrets

**Decision:** Use AWS Secrets Manager to store application secrets and make them available to workloads through External Secrets Operator.

**Reasoning:**
- Keeps sensitive values out of Git repositories and container images.
- Provides centralised secret storage.
- Supports per-service access through individual IAM permissions.
- Allows Kubernetes secrets to be synchronised from AWS.

**Alternatives considered:**
- Storing secrets directly in Kubernetes Secrets.
- Using encrypted secrets committed to Git.

**Trade-offs:**
- Centralised management and access control.
- Additional AWS service costs and configuration.
- Secret rotation and synchronisation need to be managed.

## 8. Amazon SQS for Asynchronous Processing

**Decision:** Use Amazon Simple Queue Service (SQS) to decouple background processing from application services.

**Reasoning:**
- The `click-worker` service needs to consume queued click events.
- SQS allows services to send messages without waiting for background processing to finish.
- Decouples message producers from consumers.
- Automatically manages the underlying queue infrastructure.
- Supports independent scaling of background workers.

**Alternatives considered:**
- Redis as a message broker.
- RabbitMQ running inside EKS.
- Synchronous processing directly within the application.

**Trade-offs:**
- Managed service reduces infrastructure maintenance.
- Messages can be processed asynchronously, improving resilience during traffic spikes.
- SQS introduces additional AWS costs, although it is usage-based.
- Consumers must handle retries, duplicate message delivery and failed messages.
- A dead-letter queue (DLQ) should capture messages that repeatedly fail processing.
