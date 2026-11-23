# Cloud-Native PDF Processing Platform

**A Scalable PDF Utility Application with Cloud Infrastructure, Containerization and DevOps Automation**

## Project Overview

The Cloud-Native PDF Processing Platform is a web-based application designed to provide document processing utilities through a modern React frontend and Node.js backend.

The platform supports PDF operations such as merging, splitting, rotating, converting, protecting and managing PDF documents.

The project is designed around cloud-native architecture and DevOps engineering practices, focusing on application containerization, infrastructure provisioning, deployment automation, cloud networking, security and scalability.

AWS serves as the primary cloud platform, with Azure networking and Google Cloud services incorporated as additional infrastructure integrations.

## Key Application Features

- Merge multiple PDF documents.
- Split PDF documents into individual pages.
- Rotate PDF pages.
- Convert JPG images to PDF.
- Convert PDF pages to JPG.
- Protect and unlock PDF documents.
- Office document to PDF conversion.
- Client-side document processing.
- Backend-assisted document processing.

## Technology Stack

### Cloud Platforms

- Amazon Web Services (AWS)
- Microsoft Azure
- Google Cloud Platform (GCP)

### AWS Infrastructure

- Amazon EC2
- Amazon S3
- Amazon CloudFront
- Amazon VPC
- Application Load Balancer
- AWS IAM
- Amazon ECR
- Amazon RDS
- Amazon CloudWatch

### Azure Networking

- Azure Virtual Network (VNet)
- Subnets and Route Tables
- Network Security Groups
- Azure VPN Gateway
- Virtual Network Peering

### Google Cloud

- Google Cloud Run
- Google Cloud Storage
- Google Cloud Monitoring
- Google Cloud IAM
- Service Accounts

### Containerization & Orchestration

- Docker
- Docker Compose
- Kubernetes
- Amazon EKS
- Helm

### Infrastructure as Code & Configuration Management

- Terraform
- Ansible
- Infrastructure Provisioning
- Configuration Management
- Linux Automation

### CI/CD & Version Control

- Jenkins
- GitHub Actions
- Git
- GitHub
- Automated Build and Deployment Pipelines

### Networking & Security

- TCP/IP
- DNS
- VPN
- Load Balancing
- Routing and Subnetting
- Security Groups
- IAM
- RBAC
- Firewall Configuration
- Network Security

### Programming & Development

- JavaScript
- Python
- Node.js
- Express.js
- React.js
- Vite
- REST APIs
- HTML5
- CSS3

## System Architecture

The platform follows a modular architecture consisting of:

1. **Frontend Layer:** React and Vite provide the user interface and PDF utility features.
2. **API Layer:** Node.js handles API requests, application logic and document processing requests.
3. **Processing Layer:** Dedicated PDF workers handle asynchronous document processing tasks.
4. **Storage Layer:** Amazon S3 provides object storage for uploaded and processed documents.
5. **Database Layer:** Relational database storage manages application metadata and job information.
6. **Infrastructure Layer:** AWS provides compute, networking, security and content delivery services.
7. **Automation Layer:** Terraform and Ansible support infrastructure provisioning and configuration management.

## Containerization

The application is designed using a multi-container architecture.

- Frontend container for the React application.
- Backend container for Node.js API services.
- PDF processing worker container.
- Redis container for background job management.

Docker Compose is used for local multi-container orchestration and initial deployment.

Kubernetes is the planned orchestration environment for the next deployment stage.

## Cloud Infrastructure & Deployment

AWS is the primary hosting environment.

The planned AWS deployment architecture includes:

- EC2 for application hosting.
- S3 for document and static asset storage.
- CloudFront for content delivery.
- VPC for network isolation.
- Public and private subnets for infrastructure segmentation.
- Application Load Balancer for traffic distribution.
- IAM roles and Security Groups for access control.
- ECR for container image management.

## Infrastructure Automation

### Terraform

Infrastructure as Code is used to define and provision cloud resources.

Planned infrastructure modules include:

- VPC and subnet configuration.
- Internet Gateway and route tables.
- EC2 instances.
- Security Groups.
- S3 buckets.
- Application Load Balancer.
- IAM roles and policies.

### Ansible

Ansible is used to automate Linux server configuration and application deployment.

Automation tasks include:

- Package installation.
- Docker installation and configuration.
- Application environment configuration.
- Service management.
- Deployment and health checks.

## CI/CD Pipeline

The project uses two complementary automation workflows.

### GitHub Actions

Used for continuous integration:

- Source code validation.
- Linting and automated tests.
- Pull request checks.
- Build validation.
- Security and dependency checks.

### Jenkins

Used for deployment automation:

- Application build.
- Docker image creation.
- Container image tagging.
- Image publishing to Amazon ECR.
- Deployment to AWS infrastructure.
- Post-deployment verification.

## Networking & Security

The infrastructure is designed with network segmentation and controlled access.

- VPC and subnet architecture.
- Public and private network separation.
- Route table configuration.
- Application Load Balancer.
- VPN connectivity concepts.
- Security Group rules.
- IAM-based permissions.
- Kubernetes RBAC.
- Secure application configuration.
- Secrets management.

Azure networking is used as an additional environment for VNet, routing and VPN configuration exercises.

## Google Cloud Integration

Google Cloud services are incorporated as an additional processing and archival environment.

- Cloud Run for an independent PDF processing service.
- Cloud Storage for document archival.
- Service Accounts for application authentication.
- Cloud Monitoring for service observability.

## Monitoring & Automation

- Application health checks.
- Container status monitoring.
- Deployment verification.
- Infrastructure monitoring.
- Python-based automation scripts.
- Centralized application logging.

## Local Development

### Prerequisites

- Node.js
- npm
- Docker
- Docker Compose

### Installation

```bash
npm install
```

### Start Frontend

```bash
npm run dev
```

### Start Frontend and Backend

```bash
npm run dev:full
```

### Start Backend Only

```bash
npm run dev:server
```

### Build Production Application

```bash
npm run build
```

### Run Containerized Application

```bash
docker compose up --build -d
```

### Stop Containers

```bash
docker compose down
```

## Project Objectives

- Design and deploy a cloud-hosted web application.
- Implement container-based application deployment.
- Automate infrastructure provisioning using Terraform.
- Automate server configuration using Ansible.
- Establish CI/CD workflows using GitHub Actions and Jenkins.
- Implement cloud networking and security practices.
- Explore multi-cloud integration using AWS, Azure and GCP.
- Develop scalable deployment architecture using Kubernetes.

## Future Enhancements

- Kubernetes deployment using Amazon EKS.
- Horizontal Pod Autoscaling.
- Helm-based application deployment.
- Centralized logging and observability.
- Advanced security scanning.
- Automated disaster recovery.
- Cross-cloud backup and archival.
- Production-grade monitoring and alerting.

