# Legal-Tech Production DevOps Case Study

A sanitized production DevOps case study for a real legal-tech platform, focused on secure cloud architecture, Kubernetes workloads, CI/CD, GitOps, Cloudflare Tunnel, Zero Trust access, private AWS resources, secrets management, monitoring, and production operations.

> This repository is public and intentionally does not include real company names, real domains, IP addresses, secrets, database endpoints, private source code, internal repository names, or confidential business logic.

---

## Project Overview

This project documents the DevOps architecture and production setup of a sensitive legal-tech platform.

The platform was designed to support user-facing traffic, backend APIs, file uploads, internal operational tools, and private data. Because the platform deals with sensitive legal-related workflows, the DevOps goal was not only to deploy the system, but to make the production environment secure, traceable, observable, and maintainable.

The setup focuses on:

- User-facing traffic routed through Cloudflare
- Frontend and admin panel served separately through AWS Amplify
- Backend APIs running inside a Kubernetes cluster
- Cloudflare Tunnel to avoid direct public origin exposure
- Cloudflare Zero Trust for protected internal tools
- Private AWS RDS PostgreSQL database access
- AWS S3 for file storage
- AWS Secrets Manager integrated with Kubernetes through External Secrets Operator
- CI/CD pipelines connected to GitOps deployment control
- Argo CD for Kubernetes synchronization
- Prometheus and Grafana for monitoring and operational visibility

This case study is based on real production DevOps work, but all sensitive details have been removed or generalized.

---

## Public Video Walkthrough

I created a technical video walkthrough explaining this architecture and the reasoning behind the main DevOps decisions.

**Video link:**  
Coming soon.

The video covers:

- Production architecture overview
- Cloudflare Tunnel and Zero Trust access
- Kubernetes application services
- Private database and file storage design
- CI/CD and GitOps deployment flow
- Secrets management using AWS Secrets Manager and External Secrets Operator
- Monitoring with Prometheus and Grafana
- Main security, reliability, and operational lessons

---

## Architecture Diagrams

### 1. Production Architecture

![Production Architecture](./diagrams/01-production-architecture.png)

This diagram shows the full production architecture divided into three main zones:

- **Zone 1 — User-Facing Traffic**
- **Zone 2 — Kubernetes Cluster**
- **Zone 3 — AWS Managed Services / Private Resources**

It also shows the protected internal operations area for tools such as Grafana and Argo CD.

---

## Zone 1 — User-Facing Traffic

User-facing traffic starts from the application domain and passes through Cloudflare.

Cloudflare is responsible for:

- DNS
- Routing
- Access protection
- Public traffic entry point
- API traffic routing toward the backend through Cloudflare Tunnel

The frontend and admin panel are served separately using **AWS Amplify**. This keeps the client-side web application separate from the backend API services.

The frontend communicates with backend APIs through an API domain that routes through Cloudflare and then through the tunnel into the Kubernetes environment.

This design helps keep the public entry points controlled and avoids exposing backend infrastructure directly.

---

## Zone 2 — Kubernetes Cluster

The backend services run inside a Kubernetes cluster.

The cluster includes:

- Cloudflared pod
- Ingress Controller
- Backend services / microservices
- Kubernetes Secrets
- External Secrets Operator
- Monitoring-related components
- Application workloads

The **cloudflared pod** initiates an outbound tunnel to Cloudflare. This means the origin does not need to expose direct public inbound access for application traffic.

Traffic flow:

```text
Users
  → App Domain
  → Cloudflare
  → Cloudflare Tunnel
  → cloudflared pod
  → Ingress Controller
  → Backend Services
```

The Ingress Controller forwards traffic internally to the correct backend service.

This setup improves security because the backend origin is not directly exposed to the public internet.

---

## Backend Services

The backend layer is represented as multiple backend services or microservices.

These services are responsible for handling API requests, business logic, database access, file-related operations, and internal application workflows.

The services run as containerized Kubernetes workloads and consume configuration through Kubernetes Secrets.

The architecture supports separation between services, which makes the platform easier to manage, deploy, troubleshoot, and scale.

---

## Secrets Management

Secrets are not stored directly in the application code, Docker images, or public Git repositories.

The secrets flow is:

```text
AWS Secrets Manager
  → External Secrets Operator
  → Kubernetes Secret
  → Application Pods
```

AWS Secrets Manager stores the secret values.

External Secrets Operator pulls the required secret values and syncs them into Kubernetes as Kubernetes Secrets.

Application pods consume those Kubernetes Secrets as environment variables or mounted secret volumes.

This pattern keeps sensitive values outside the application image and outside the Git repository while still allowing Kubernetes workloads to access the configuration they need.

---

## Zone 3 — AWS Managed Services / Private Resources

The architecture uses AWS managed services for private data and storage.

Main components:

- **AWS RDS PostgreSQL — Private Subnet**
- **AWS S3 — File Storage**
- **AWS Secrets Manager**

The database is placed in a private subnet and is not directly exposed to the public internet.

Backend services connect to the private database through controlled infrastructure paths.

AWS S3 is used for file storage, supporting upload and object storage requirements without storing files directly inside application containers.

This separation makes the system more secure, more reliable, and easier to operate.

---

## Internal Tools and Operations

Internal operational tools are protected separately from normal user-facing traffic.

The protected tools include:

- Grafana
- Argo CD

These tools are accessed through Cloudflare Zero Trust and Cloudflare Tunnel.

The access flow is:

```text
Engineer / Internal User
  → Cloudflare Zero Trust Access
  → Identity / OTP verification
  → Cloudflare Tunnel
  → Grafana / Argo CD
```

The important security point is that these tools are not directly internet-exposed.

Even if a tool has its own login page, the better production pattern is to place an additional access layer in front of it. Cloudflare Zero Trust helps verify access before the user reaches the internal tool.

---

### 2. CI/CD + GitOps Deployment Flow

![CI/CD GitOps Deployment Flow](./diagrams/02-cicd-gitops-deployment-flow.png)

This diagram explains how code changes move from development to staging and then to production using CI/CD and GitOps.

The flow is divided into four zones:

- **Zone 1 — Application Code Repository**
- **Zone 2 — CI Pipelines**
- **Zone 3 — GitOps Control**
- **Zone 4 — Environments**

---

## Zone 1 — Application Code Repository

The application repository contains the source code and uses separate branches for staging and production workflows.

The staging branch is used for testing.

The main branch represents production.

The team can test code safely in staging before promoting approved changes to production.

This separation helps reduce the risk of untested code reaching production.

---

## Zone 2 — CI Pipelines

GitHub Actions is used for CI/CD automation.

The staging pipeline is triggered from the staging branch.

The production pipeline is triggered after approved changes are merged into the main branch.

The pipeline responsibilities include:

- Building Docker images
- Pushing images to a Docker image registry
- Updating Kubernetes manifests
- Separating staging and production deployment paths

The staging pipeline updates the staging manifest.

The production pipeline builds or promotes the production image and updates the production manifest.

This makes the deployment process repeatable and reduces manual deployment work.

---

## Docker Image Registry

The Docker image registry stores the built application images.

Instead of deploying source code directly to the cluster, the system deploys versioned Docker images.

This improves deployment consistency because the same image can be tracked, promoted, rolled back, and referenced from Kubernetes manifests.

---

## Zone 3 — GitOps Control

The GitOps repository stores the desired state of the Kubernetes environments.

It contains separate manifests for:

- Staging
- Production

Argo CD watches the GitOps repository and syncs the desired state into Kubernetes.

This means Git becomes the source of truth for what should be running in the cluster.

The main benefit of this approach is that production changes become:

- Traceable
- Reviewable
- Auditable
- Easier to roll back
- Easier to understand during handover

Instead of manually changing production resources directly, changes are represented as Git commits.

---

## Zone 4 — Environments

The Kubernetes cluster contains separate environments for staging and production.

The staging namespace is used by the team before production.

The production namespace receives approved changes only.

The flow is intentionally controlled:

```text
Code is tested on staging branch
  → Staging pipeline builds image
  → Staging manifest is updated
  → Argo CD syncs staging
  → Team validates staging environment
  → Approved release
  → Merge staging to main branch
  → Production pipeline runs
  → Production manifest is updated
  → Argo CD syncs production
```

Production is not updated directly from staging.

Production receives approved changes through the production branch and GitOps flow.

Rollback can be handled by reverting the GitOps manifest or returning to a previous image tag.

---

### 3. Monitoring and Secure Operations

![Monitoring and Secure Operations](./diagrams/03-monitoring-secure-operations.png)

This diagram explains how monitoring works and how access to monitoring dashboards is protected.

The monitoring setup includes:

- Kubernetes workloads
- Prometheus
- Grafana
- Cloudflare Tunnel
- Cloudflare Zero Trust

---

## Kubernetes Metrics Sources

The Kubernetes cluster generates metrics from multiple layers:

- Backend pods
- Services
- Ingress resources
- Nodes
- Cluster resources
- Staging namespace
- Production namespace
- Monitoring namespace

The staging and production namespaces contain application workloads.

The monitoring namespace contains monitoring tools such as Prometheus and Grafana.

Cluster-level resources are not namespace-scoped, but they still generate important metrics for understanding the health of the platform.

---

## Prometheus

Prometheus is responsible for collecting and storing metrics.

It collects metrics such as:

- Pod metrics
- Service metrics
- Node metrics
- Cluster health metrics

Prometheus helps the team understand what is happening inside the cluster.

It supports troubleshooting by making system behavior visible instead of relying only on manual checks or logs.

---

## Grafana

Grafana is used to visualize metrics through dashboards.

Grafana helps answer operational questions such as:

- Are the pods healthy?
- Are there failed or restarting workloads?
- Is resource usage normal?
- Is the cluster healthy?
- Did a deployment affect the environment?
- Are services behaving as expected?

The diagram shows a Grafana dashboard view, not a second Grafana deployment.

Grafana is the visualization layer that helps make Prometheus metrics understandable for engineers.

---

## Protected Monitoring Access

Grafana is protected using Cloudflare Zero Trust and Cloudflare Tunnel.

The access flow is:

```text
DevOps Engineer
  → Cloudflare Zero Trust verification
  → Cloudflare Tunnel
  → Grafana dashboard
```

This means Grafana is not publicly exposed.

Prometheus is also not publicly exposed.

This is important because monitoring tools can reveal sensitive infrastructure details. Even when dashboards are read-only, they may expose service names, resource usage, internal URLs, cluster behavior, and operational information.

Protecting monitoring access is part of securing the production environment.

---

## Key DevOps Decisions

### 1. Avoid Direct Public Origin Exposure

The backend origin is not directly exposed to the public internet.

Instead, traffic is routed through Cloudflare and reaches the Kubernetes cluster through Cloudflare Tunnel.

This reduces the public attack surface and gives better control over how traffic enters the system.

---

### 2. Separate Frontend from Backend Services

The frontend and admin panel are served through AWS Amplify.

Backend services run separately inside Kubernetes.

This separation allows the frontend and backend to be deployed, scaled, and managed independently.

It also keeps backend APIs behind a controlled routing and security layer.

---

### 3. Use Kubernetes for Backend Workloads

Kubernetes provides a structured way to run backend services as containerized workloads.

It supports:

- Service separation
- Health checks
- Rolling updates
- Namespace separation
- Internal service routing
- Repeatable deployment configuration

This helps make the backend environment easier to operate and troubleshoot.

---

### 4. Use GitOps for Production Control

GitOps makes Git the source of truth for Kubernetes desired state.

This improves production control because every infrastructure or deployment change can be reviewed and tracked.

It also improves handover quality because another engineer can understand the current production state by reviewing the GitOps repository.

---

### 5. Keep the Database Private

The PostgreSQL database is placed in a private subnet.

It is not directly reachable from the public internet.

Only approved application infrastructure can connect to it.

This is especially important for a legal platform because the database may contain sensitive user and business data.

---

### 6. Manage Secrets Outside Git

Secrets are stored in AWS Secrets Manager and synchronized into Kubernetes through External Secrets Operator.

This avoids storing secrets in:

- Application source code
- Docker images
- Kubernetes manifests in Git
- Public documentation
- Plain text configuration files

This improves security and reduces the risk of accidental exposure.

---

### 7. Protect Internal Tools with Zero Trust

Internal tools such as Grafana and Argo CD are not treated as normal public websites.

They are protected behind Cloudflare Zero Trust.

This adds an access verification layer before users can reach sensitive operational tools.

---

### 8. Add Monitoring for Production Visibility

Prometheus and Grafana provide visibility into the production environment.

Monitoring helps detect issues, validate deployments, understand cluster behavior, and improve operational confidence.

Without monitoring, production troubleshooting becomes slower and less reliable.

---

## Technology Stack

### Cloud and Infrastructure

- AWS
- AWS Amplify
- AWS RDS PostgreSQL
- AWS S3
- AWS Secrets Manager
- Private subnet design
- Controlled networking
- Cloudflare DNS
- Cloudflare Tunnel
- Cloudflare Zero Trust

### Containers and Orchestration

- Docker
- Kubernetes
- Kubernetes Deployments
- Kubernetes Services
- Kubernetes Ingress
- Kubernetes Secrets
- Namespaces
- Health checks

### CI/CD and GitOps

- GitHub Actions
- Docker image build workflow
- Docker image registry
- GitOps repository
- Argo CD
- Staging manifests
- Production manifests
- Versioned image deployment

### Secrets Management

- AWS Secrets Manager
- External Secrets Operator
- Kubernetes Secrets
- Environment variables
- Secret volumes

### Monitoring and Operations

- Prometheus
- Grafana
- Kubernetes metrics
- Pod metrics
- Service metrics
- Node metrics
- Cluster health metrics
- Protected dashboard access

---

## Production Flow Summary

The full production flow can be summarized as:

```text
Users access the app domain
  → Cloudflare handles DNS, routing, and protection
  → Frontend is served from AWS Amplify
  → API calls go through Cloudflare
  → Cloudflare Tunnel forwards traffic to the Kubernetes cluster
  → cloudflared pod receives tunnel traffic
  → Ingress Controller routes requests internally
  → Backend services process requests
  → Services access private RDS PostgreSQL when needed
  → Services use S3 for file storage
  → Secrets are pulled from AWS Secrets Manager through External Secrets Operator
  → Kubernetes Secrets are consumed by application pods
  → Prometheus collects metrics
  → Grafana visualizes dashboards
  → Grafana and Argo CD are protected by Cloudflare Zero Trust
```

---

## What I Worked On

My DevOps work in this project included:

- Supporting production Kubernetes deployment workflows
- Working with Dockerized backend application services
- Managing Kubernetes manifests for backend workloads
- Supporting CI/CD and GitOps-based deployment flow
- Working with staging and production deployment separation
- Supporting Argo CD synchronization with the GitOps repository
- Working with secure Cloudflare Tunnel access patterns
- Supporting Cloudflare Zero Trust protection for internal tools
- Supporting private database connectivity and configuration
- Working with AWS Secrets Manager and Kubernetes secret synchronization concepts
- Organizing monitoring stack components
- Supporting Prometheus and Grafana visibility
- Troubleshooting deployment and cluster issues
- Preparing handover-friendly infrastructure documentation
- Creating sanitized architecture diagrams and a technical video walkthrough

---

## Operational Areas Covered

This project involved several real DevOps operational areas:

### Deployment Operations

- Docker image build and deployment
- Staging and production separation
- Manifest updates
- GitOps synchronization
- Release validation
- Rollback planning

### Kubernetes Operations

- Workload deployment
- Service routing
- Ingress routing
- Namespace separation
- Health validation
- Pod and service troubleshooting

### Security Operations

- Public exposure reduction
- Private database access
- Secrets management
- Zero Trust access for internal tools
- Controlled access to monitoring and GitOps interfaces

### Monitoring Operations

- Metrics collection
- Dashboard visualization
- Cluster health visibility
- Application workload visibility
- Release confidence
- Troubleshooting support

### Handover and Documentation

- Architecture explanation
- Diagram creation
- Infrastructure documentation
- GitOps structure explanation
- Security decision documentation
- Operational reasoning

---

## Lessons Learned

This project reinforced several important DevOps lessons:

1. Good DevOps is not only about pushing code faster.
2. Production architecture should be secure by design.
3. Reducing direct public exposure is one of the strongest security improvements.
4. GitOps improves traceability, reviewability, and rollback confidence.
5. Secrets should never be treated as normal configuration.
6. Monitoring is not optional in production.
7. Internal tools should not be publicly reachable by default.
8. A private database design is critical for sensitive platforms.
9. Staging and production separation improves release safety.
10. Clear documentation is part of good engineering.
11. Handover quality matters in real production environments.
12. A system is easier to operate when its architecture is easy to explain.

---

## Confidentiality Notice

This repository is a sanitized public case study.

It does not include:

- Real company names
- Real client names
- Real domains
- Real IP addresses
- Real database endpoints
- Real credentials
- Real tokens
- Private source code
- Confidential business logic
- Production secrets
- Internal repository names
- Internal access details

The purpose of this repository is to demonstrate DevOps architecture understanding, production infrastructure thinking, and operational decision-making without exposing private information.

---

## About the Author

**Mohamed Adel Asar**  
DevOps Engineer focused on AWS, Kubernetes, Docker, CI/CD, GitOps, secure cloud architecture, monitoring, and production infrastructure.

I have experience across DevOps engineering, Linux server operations, cloud infrastructure, Kubernetes-based deployments, CI/CD workflows, GitOps practices, private database access, secrets management, and production monitoring.

I am currently open to DevOps, Cloud DevOps, Kubernetes, Platform Engineering, and Cloud Infrastructure opportunities, especially roles based in Saudi Arabia or remote international opportunities.

---

## Important Links

- **LinkedIn:** [Mohamed Adel Asar](https://www.linkedin.com/in/mohamed-adel-907100370/)
- **GitHub:** [mohamedadel-devops](https://github.com/mohamedadel-devops)
- **Portfolio:** [devops-eng.info](https://devops-eng.info)
- **Production DevOps Video Walkthrough:** Coming soon
- **CV / Resume:** Add resume link here

---

## Contact

For professional opportunities, DevOps roles, relocation opportunities, or project discussions, please reach out through LinkedIn.

