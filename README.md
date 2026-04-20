# Legal-Tech Production DevOps Case Study

A sanitized production DevOps case study for a legal technology platform deployed at **PASS Technology**.

This repository presents the architecture, deployment workflow, security model, CI/CD process, GitOps setup, Kubernetes design, AWS integration, and operational practices used to run a production platform on AWS and Kubernetes.

> **Note:** This repository does not contain private source code, secrets, credentials, customer data, internal repository links, or confidential production manifests.

---

## Project Overview

This project represents a real production legal-tech platform hosted on AWS and Kubernetes.

The production environment was designed to support secure application delivery, automated deployments, managed database operations, private file storage, centralized secret management, GitOps-based release control, secure public routing, and production troubleshooting.

My role was to design and implement the DevOps architecture for the production environment.

---

## My Role

As the DevOps Engineer responsible for the production setup, I worked on:

- Designing the production DevOps architecture
- Building and operating the Kubernetes environment on AWS EC2
- Configuring production ingress and service routing
- Integrating backend services with AWS RDS PostgreSQL
- Configuring private AWS S3 upload storage
- Implementing secure secret management using AWS Secrets Manager and External Secrets Operator
- Building Docker-based CI/CD workflows using GitHub Actions
- Implementing GitOps deployments using Argo CD and Kustomize
- Configuring Cloudflare Tunnel for secure public access
- Protecting operational tools using Cloudflare Access
- Supporting production troubleshooting, deployment validation, logs, database operations, and release workflows

---

## Technology Stack

### Cloud Infrastructure

- AWS EC2
- AWS RDS PostgreSQL
- AWS S3
- AWS IAM
- AWS Secrets Manager
- AWS VPC

### Containers and Orchestration

- Docker
- Kubernetes
- k3s
- NGINX Ingress Controller

### CI/CD and GitOps

- GitHub Actions
- Docker Hub
- Argo CD
- Kustomize

### Security and Access

- AWS Secrets Manager
- External Secrets Operator
- Cloudflare Tunnel
- Cloudflare Access
- IAM least privilege
- Private infrastructure exposure

### Operations

- Linux server administration
- SSH access and tunneling
- Kubernetes logs and events
- Production rollout validation
- Database operation support
- Application troubleshooting

---

## High-Level Architecture

```text
Users
  |
  v
Cloudflare DNS / Edge
  |
  v
Cloudflare Tunnel
  |
  v
NGINX Ingress Controller
  |
  v
Kubernetes Services
  |
  v
Application Pods
  |
  +--> AWS RDS PostgreSQL
  |
  +--> AWS S3 Private Bucket
  |
  +--> AWS Secrets Manager via External Secrets Operator
```

---

## Architecture Explanation

The platform follows a cloud-native production architecture.

Public traffic is routed through Cloudflare, then forwarded securely through Cloudflare Tunnel into the Kubernetes cluster. Inside the cluster, NGINX Ingress Controller routes requests to the correct internal service based on hostname and path rules.

Application workloads run as Kubernetes Deployments. Kubernetes Services expose workloads internally. External dependencies such as database, storage, and secrets are handled through managed AWS services.

This design keeps the application environment modular, secure, and maintainable.

---

## Production Components

### Kubernetes Cluster

The application runs on a k3s Kubernetes cluster hosted on AWS EC2.

The cluster includes:

- Control plane node
- Worker nodes
- Application namespaces
- NGINX Ingress Controller
- External Secrets Operator
- Argo CD
- Kubernetes Deployments
- Kubernetes Services
- Kubernetes Ingress resources
- Kubernetes Secrets and ConfigMaps

The cluster was designed to host production workloads while remaining simple, cost-aware, and maintainable.

---

### AWS RDS PostgreSQL

AWS RDS PostgreSQL is used as the managed production database.

Using RDS provides:

- Managed PostgreSQL hosting
- Better reliability than running the database inside Kubernetes
- Clear separation between application and database workloads
- Easier backup and maintenance planning
- Production-grade database operations

Application pods connect to RDS using credentials delivered securely through Kubernetes Secrets synced from AWS Secrets Manager.

---

### AWS S3 Private Upload Storage

AWS S3 is used for private application uploads.

The storage design focuses on:

- Keeping uploaded files outside application containers
- Keeping the bucket private by default
- Allowing the backend to control access
- Supporting scalable object storage
- Avoiding local filesystem dependency inside pods

Upload troubleshooting also included checking application limits, backend limits, ingress limits, Cloudflare behavior, S3 CORS configuration, and IAM permissions.

---

### AWS Secrets Manager and External Secrets

Production secrets are stored in AWS Secrets Manager.

Kubernetes receives the required secret values through External Secrets Operator.

```text
AWS Secrets Manager
  |
  v
External Secrets Operator
  |
  v
Kubernetes Secret
  |
  v
Application Pod Environment Variables
```

This avoids storing secrets in Git, Kubernetes manifests, application code, or public documentation.

Managed secrets include examples such as:

- Database credentials
- JWT secrets
- Email provider keys
- S3 configuration
- Third-party integration keys
- GitOps repository credentials

---

### Ingress and Routing

NGINX Ingress Controller handles routing inside Kubernetes.

Cloudflare Tunnel exposes required services securely without directly exposing the infrastructure to the public internet.

Example routing model:

```text
Application Domain      -> Frontend / Application Entry
API Domain              -> Backend API
Admin Domain            -> Admin Panel
Service Domain          -> Additional Internal Service
Operations Domain       -> Argo CD UI protected by Cloudflare Access
```

This model allows production services to be exposed cleanly while keeping infrastructure exposure controlled.

---

## CI/CD Workflow

The application delivery process uses GitHub Actions and Docker images.

General flow:

```text
Developer Push
  |
  v
GitHub Actions
  |
  v
Build Docker Image
  |
  v
Push Image to Registry
  |
  v
Update GitOps Repository Image Tag
  |
  v
Argo CD Detects Change
  |
  v
Argo CD Syncs Kubernetes
  |
  v
New Version Runs in Production
```

GitHub Actions is responsible for building the application image and publishing it to the container registry.

The pipeline then updates the GitOps repository with the new image tag so that production deployment remains controlled through Git.

---

## GitOps Deployment with Argo CD

Argo CD is used to manage production deployments through GitOps.

The GitOps repository stores the desired Kubernetes state. Argo CD continuously compares the desired state in Git with the live state in the cluster.

Kustomize is used to manage production overlays and image tag updates.

This makes production deployments:

- Version-controlled
- Auditable
- Repeatable
- Easier to review
- Easier to roll back
- Less dependent on manual `kubectl` commands

---

## Security Model

The production setup was designed with a strong focus on limiting exposure and keeping secrets out of source control.

Security decisions included:

- No secrets stored in Git
- AWS Secrets Manager as the source of truth
- External Secrets Operator for Kubernetes secret sync
- Cloudflare Tunnel instead of direct public infrastructure exposure
- Cloudflare Access protection for operational tools
- IAM roles and least-privilege access
- Private S3 bucket access
- Controlled production database access
- Sanitized documentation and no exposure of confidential project details

---

## Operational Work

Production DevOps work included:

- Monitoring pod health
- Checking Kubernetes logs and events
- Validating backend readiness
- Troubleshooting ingress and routing issues
- Updating production environment variables
- Refreshing External Secrets
- Restarting deployments after configuration changes
- Supporting backend database operations
- Validating file upload behavior
- Supporting frontend/backend production integration
- Improving operational access for developers without giving full infrastructure access

---

## Key Outcomes

- Production Kubernetes environment deployed and operational
- Backend services connected successfully to AWS RDS PostgreSQL
- Private upload storage configured using AWS S3
- Secrets centralized in AWS Secrets Manager
- Kubernetes secret delivery automated using External Secrets Operator
- Secure public access configured through Cloudflare Tunnel
- CI/CD pipeline implemented with GitHub Actions and Docker
- GitOps deployment implemented using Argo CD and Kustomize
- Operational access improved with Cloudflare Access
- Production troubleshooting workflow improved for the team

---

## Production Lessons Learned

### 1. Managed Databases Are Better for Production

Using AWS RDS PostgreSQL provides better operational reliability than running PostgreSQL directly inside the Kubernetes cluster for this type of workload.

### 2. Secrets Should Not Live in Git

AWS Secrets Manager and External Secrets Operator create a cleaner and safer secret management workflow.

### 3. GitOps Improves Deployment Control

Argo CD makes production deployments more traceable, repeatable, and easier to validate.

### 4. Ingress Limits Matter

Large file uploads can fail because of ingress controller body size limits, even when the backend and storage are configured correctly.

### 5. Cloudflare Tunnel Reduces Infrastructure Exposure

Cloudflare Tunnel allows services to be exposed publicly without directly exposing cluster nodes.

### 6. Operational Tools Need Extra Protection

Tools like Argo CD should be protected with an additional access layer such as Cloudflare Access.

### 7. Production DevOps Requires Architecture and Troubleshooting

The work is not only about deploying services. It also includes routing, logs, secrets, database connectivity, uploads, access control, CI/CD, GitOps, release validation, and team support.

---

## Repository Purpose

This repository is intended to demonstrate real production DevOps capability while keeping company and project information protected.

It focuses on:

- Architecture thinking
- Production deployment design
- Secure secret management
- Kubernetes operations
- AWS integration
- CI/CD automation
- GitOps workflow
- Production troubleshooting

---

## About Me

I am **Mohamed Adel Asar**, a DevOps Engineer focused on AWS, Kubernetes, Docker, CI/CD, GitOps, Linux, and production cloud infrastructure.

- Website: https://devops-eng.info
- GitHub: https://github.com/mohamedadel-devops
- LinkedIn: https://www.linkedin.com/in/mohamed-adel-907100370/
- Email: mohamed@devops-eng.info
