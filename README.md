# Legal-Tech Production DevOps Case Study

A sanitized production DevOps case study for a legal technology platform deployed at **PASS Technology**.

This repository presents the production DevOps architecture, AWS infrastructure, Kubernetes backend deployment, AWS Amplify frontend hosting, CI/CD workflows, GitOps setup, security model, and operational practices used to run a real legal-tech platform in production.

> **Note:** This repository does not contain private source code, secrets, credentials, customer data, internal repository links, or confidential production manifests.

---

## Project Overview

This project represents a real production legal-tech platform built with separate frontend, backend, admin, database, storage, and supporting service components.

The production environment was designed to support:

- Secure application delivery
- AWS-hosted frontend deployment
- Kubernetes-based backend and service workloads
- Managed database operations
- Private file upload storage
- Centralized secret management
- CI/CD automation
- GitOps-based backend deployment
- Secure public routing
- Protected operational access
- Production troubleshooting and support

My role was to design and implement the DevOps architecture for the production environment.

---

## My Role

As the DevOps Engineer responsible for the production setup, I worked on:

- Designing the production DevOps architecture
- Building and operating the Kubernetes environment on AWS EC2
- Deploying backend and service workloads on k3s Kubernetes
- Supporting frontend production hosting through AWS Amplify
- Configuring production ingress and service routing
- Integrating backend services with AWS RDS PostgreSQL
- Configuring private AWS S3 upload storage
- Implementing secure secret management using AWS Secrets Manager and External Secrets Operator
- Building Docker-based CI/CD workflows using GitHub Actions
- Implementing GitOps deployments using Argo CD and Kustomize
- Configuring Cloudflare Tunnel for secure backend/service access
- Protecting operational tools using Cloudflare Access
- Supporting production troubleshooting, deployment validation, logs, database operations, and release workflows

---

## Technology Stack

### Frontend Hosting

- AWS Amplify
- GitHub-connected frontend deployment
- Environment variables for frontend configuration
- Custom domain routing through Cloudflare DNS

### Cloud Infrastructure

- AWS EC2
- AWS RDS PostgreSQL
- AWS S3
- AWS IAM
- AWS Secrets Manager
- AWS VPC
- AWS Amplify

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
- AWS Amplify build/deploy pipeline

### Security and Access

- AWS Secrets Manager
- External Secrets Operator
- Cloudflare Tunnel
- Cloudflare Access
- IAM least privilege
- Private infrastructure exposure
- Read-only operational access for selected team members

### Operations

- Linux server administration
- SSH access and tunneling
- Kubernetes logs and events
- Amplify build log troubleshooting
- Production rollout validation
- Database operation support
- Application troubleshooting

---

## High-Level Production Architecture

```text
Users
  |
  v
Cloudflare DNS / Edge
  |
  +----------------------------+
  |                            |
  v                            v
AWS Amplify Frontend        Cloudflare Tunnel
  |                            |
  |                            v
  |                     NGINX Ingress Controller
  |                            |
  |                            v
  |                     Kubernetes Services
  |                            |
  |                            v
  |                     Application Pods
  |                            |
  |                            +--> AWS RDS PostgreSQL
  |                            |
  |                            +--> AWS S3 Private Bucket
  |                            |
  |                            +--> AWS Secrets Manager via External Secrets Operator
  |
  v
Browser calls backend API through the public API domain
```

---

## Architecture Explanation

The platform uses a split production architecture.

The frontend is hosted on **AWS Amplify**, connected to the frontend source repository and deployed through Amplify's managed build and hosting workflow.

Backend and supporting services run on a **k3s Kubernetes cluster** hosted on AWS EC2. Public API and service traffic is routed through Cloudflare, then securely forwarded using Cloudflare Tunnel into the Kubernetes cluster. Inside the cluster, NGINX Ingress Controller routes requests to the correct internal Kubernetes service.

Managed AWS services are used for production data, storage, and secrets:

- AWS RDS PostgreSQL for the production database
- AWS S3 for private upload storage
- AWS Secrets Manager for production secrets
- External Secrets Operator for syncing secrets into Kubernetes

This design separates frontend hosting from backend infrastructure while keeping backend services secure, maintainable, and controlled through Kubernetes and GitOps.

---

## Production Components

### AWS Amplify Frontend Hosting

The frontend is hosted on AWS Amplify.

Amplify provides:

- Managed frontend hosting
- GitHub-connected deployment workflow
- Build logs for frontend troubleshooting
- Environment variable configuration
- Custom domain support
- Fast frontend delivery through managed AWS hosting

The frontend communicates with backend APIs through public API endpoints routed to the Kubernetes backend environment.

Frontend production work included:

- Supporting frontend deployment through Amplify
- Reviewing Amplify build logs
- Coordinating environment variable configuration
- Supporting custom domain/DNS setup
- Troubleshooting build and runtime configuration issues
- Supporting frontend/backend integration through correct API URLs and CORS configuration

---

### Kubernetes Backend Environment

Backend and supporting services run on a k3s Kubernetes cluster hosted on AWS EC2.

The cluster includes:

- Control plane node
- Worker nodes
- Application namespaces
- NGINX Ingress Controller
- External Secrets Operator
- Argo CD
- Backend API deployments
- Supporting service deployments
- Kubernetes Services
- Kubernetes Ingress resources
- Kubernetes Secrets and ConfigMaps

The Kubernetes environment was designed to host backend workloads while keeping operations simple, cost-aware, and maintainable.

---

### Admin and Supporting Services

In addition to the main backend API, the production environment also supports additional application components such as admin and internal service workloads.

These services are deployed as separate workloads and routed through Kubernetes Services and Ingress rules.

This allows the platform to support multiple production components while keeping routing, access, and deployment responsibilities organized.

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

Upload troubleshooting included checking:

- Application file size validation
- Backend limits
- NGINX Ingress body size limits
- Cloudflare behavior
- S3 CORS configuration
- IAM permissions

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
- Payment provider configuration
- Third-party integration keys
- GitOps repository credentials

---

### Ingress and Routing

NGINX Ingress Controller handles backend and service routing inside Kubernetes.

Cloudflare Tunnel exposes required backend/service endpoints securely without directly exposing the Kubernetes infrastructure to the public internet.

Example routing model:

```text
Frontend Domain         -> AWS Amplify Frontend
API Domain              -> Cloudflare Tunnel -> NGINX Ingress -> Backend API
Admin Domain            -> Cloudflare Tunnel -> NGINX Ingress -> Admin Service
Service Domain          -> Cloudflare Tunnel -> NGINX Ingress -> Supporting Service
Operations Domain       -> Cloudflare Tunnel -> NGINX Ingress -> Argo CD protected by Cloudflare Access
```

This model allows the frontend to be hosted through Amplify while backend and operational services remain controlled through Kubernetes and Cloudflare Tunnel.

---

## CI/CD Workflow

The platform uses multiple deployment workflows depending on the component.

### Frontend Deployment Flow

The frontend is deployed through AWS Amplify.

```text
Frontend Code Push
  |
  v
GitHub Repository
  |
  v
AWS Amplify Build
  |
  v
Amplify Hosting Deployment
  |
  v
Frontend Available on Production Domain
```

Amplify provides managed build logs and deployment visibility, which helps frontend developers troubleshoot build and runtime issues.

### Backend Deployment Flow

The backend deployment flow uses GitHub Actions, Docker images, a GitOps repository, and Argo CD.

```text
Backend Code Push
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
New Backend Version Runs in Production
```

GitHub Actions is responsible for building the backend application image and publishing it to the container registry.

The pipeline then updates the GitOps repository with the new image tag so production deployment remains controlled through Git.

---

## GitOps Deployment with Argo CD

Argo CD is used to manage backend and Kubernetes-based production deployments through GitOps.

The GitOps repository stores the desired Kubernetes state. Argo CD continuously compares the desired state in Git with the live state in the cluster.

Kustomize is used to manage production overlays and image tag updates.

This makes backend/service deployments:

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
- Cloudflare Tunnel instead of direct public Kubernetes node exposure
- Cloudflare Access protection for operational tools
- IAM roles and least-privilege access
- Private S3 bucket access
- Controlled production database access
- Read-only access for selected team members where appropriate
- Sanitized documentation and no exposure of confidential project details

---

## Operational Work

Production DevOps work included:

- Monitoring Kubernetes pod health
- Checking Kubernetes logs and events
- Validating backend readiness
- Troubleshooting ingress and routing issues
- Updating production environment variables
- Refreshing External Secrets
- Restarting deployments after configuration changes
- Supporting backend database operations
- Validating file upload behavior
- Supporting frontend/backend production integration
- Reviewing AWS Amplify build logs
- Supporting frontend deployment troubleshooting
- Supporting CORS and API URL configuration
- Improving operational access for developers without giving full infrastructure access

---

## Key Outcomes

- Production frontend deployed through AWS Amplify
- Backend services deployed on k3s Kubernetes
- Production Kubernetes environment deployed and operational on AWS EC2
- Backend services connected successfully to AWS RDS PostgreSQL
- Private upload storage configured using AWS S3
- Secrets centralized in AWS Secrets Manager
- Kubernetes secret delivery automated using External Secrets Operator
- Secure backend/service access configured through Cloudflare Tunnel
- CI/CD pipeline implemented with GitHub Actions and Docker
- GitOps deployment implemented using Argo CD and Kustomize
- Operational access improved with Cloudflare Access
- Frontend build visibility improved through AWS Amplify logs
- Production troubleshooting workflow improved for the team

---

## Production Lessons Learned

### 1. Split Hosting Can Be a Strong Production Choice

Hosting the frontend on AWS Amplify while running backend services on Kubernetes creates a clean separation between frontend delivery and backend infrastructure operations.

### 2. Managed Databases Are Better for Production

Using AWS RDS PostgreSQL provides better operational reliability than running PostgreSQL directly inside the Kubernetes cluster for this type of workload.

### 3. Secrets Should Not Live in Git

AWS Secrets Manager and External Secrets Operator create a cleaner and safer secret management workflow.

### 4. GitOps Improves Deployment Control

Argo CD makes Kubernetes deployments more traceable, repeatable, and easier to validate.

### 5. Ingress Limits Matter

Large file uploads can fail because of ingress controller body size limits, even when the backend and storage are configured correctly.

### 6. Cloudflare Tunnel Reduces Infrastructure Exposure

Cloudflare Tunnel allows backend and operational services to be exposed publicly without directly exposing Kubernetes nodes.

### 7. Operational Tools Need Extra Protection

Tools like Argo CD should be protected with an additional access layer such as Cloudflare Access.

### 8. Frontend Build Logs Matter

AWS Amplify build logs provide important visibility for frontend deployment troubleshooting and help frontend developers diagnose build errors safely.

### 9. Production DevOps Requires Architecture and Troubleshooting

The work is not only about deploying services. It also includes routing, logs, secrets, database connectivity, uploads, CORS, DNS, CI/CD, GitOps, release validation, and team support.

---

## Repository Purpose

This repository is intended to demonstrate real production DevOps capability while keeping company and project information protected.

It focuses on:

- Architecture thinking
- Frontend/backend production separation
- AWS Amplify frontend hosting
- Kubernetes backend deployment
- Secure secret management
- AWS service integration
- CI/CD automation
- GitOps workflow
- Production troubleshooting
- Secure operational access

---

## About Me

I am **Mohamed Adel Asar**, a DevOps Engineer focused on AWS, Kubernetes, Docker, CI/CD, GitOps, Linux, and production cloud infrastructure.

- Website: https://devops-eng.info
- GitHub: https://github.com/mohamedadel-devops
- LinkedIn: https://www.linkedin.com/in/mohamed-adel-907100370/
- Email: mohamed@devops-eng.info
