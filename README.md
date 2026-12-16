# Todo Application – End-to-End DevOps Project

An end-to-end DevOps project focused on containerizing, deploying, and managing a Todo application on AWS using Docker, Terraform, Kubernetes, and Amazon EKS.

The project covers cloud infrastructure provisioning, containerization, Kubernetes orchestration, application configuration, secrets management, and persistent database storage.

## Project Overview

The Todo application consists of a React frontend and Node.js/Express backend, with MySQL as its database.

The application is containerized using Docker and deployed on Amazon EKS. AWS infrastructure is provisioned using Terraform, while Kubernetes manifests manage application deployments, services, configuration, secrets, and persistent storage.

## Technologies Used

| Category | Technologies |
|---|---|
| Cloud Platform | AWS |
| Infrastructure as Code | Terraform |
| Containerization | Docker |
| Container Orchestration | Kubernetes, Amazon EKS |
| CI/CD | Jenkins |
| Version Control | Git, GitHub |
| Frontend | React, Vite |
| Backend | Node.js, Express |
| Database | MySQL |
| Persistent Storage | AWS EBS, Kubernetes Persistent Volumes |
| Configuration Management | Kubernetes ConfigMaps and Secrets |

## Repository Structure

```text
eks-application/
│
├── application/
│   ├── Dockerfile
│   └── Todo application source code
│
├── kubernetes/
│   ├── configmap.yml
│   ├── mysql-deployment.yml
│   ├── mysql-pvc.yml
│   ├── mysql-service.yml
│   ├── storageclass.yml
│   ├── todo-deployment.yml
│   └── todo-service.yml
│
├── terraform/
│   ├── EKS infrastructure configuration
│   └── IAM configuration
│
├── .gitignore
└── README.md
```

## Implementation

### 1. Application Containerization

- Used a Todo application as the project workload.
- Created a Dockerfile to containerize the application.
- Built and tested the Docker image locally.
- Published the Docker image to Docker Hub.

### 2. AWS Infrastructure Provisioning

- Provisioned AWS infrastructure using Terraform.
- Configured VPC and networking resources.
- Created an Amazon EKS cluster.
- Configured IAM roles and permissions.
- Configured OIDC integration for the EBS CSI Driver.

### 3. Kubernetes Application Deployment

- Deployed the Todo application on Amazon EKS.
- Deployed MySQL as the backend database.
- Created Kubernetes Deployments and Services.
- Configured application-to-database communication.
- Exposed the Todo application using a NodePort Service.

### 4. Kubernetes ConfigMaps and Secrets

- Created a ConfigMap to manage non-sensitive application configuration.
- Created Kubernetes Secrets to manage database credentials.
- Injected configuration using `envFrom` and `configMapRef`.
- Injected sensitive values using `secretKeyRef`.
- Kept actual database credentials out of the Git repository.

### 5. Persistent Storage

- Configured a Kubernetes StorageClass using AWS EBS gp3.
- Created a PersistentVolumeClaim for MySQL.
- Integrated the AWS EBS CSI Driver.
- Verified dynamic EBS volume provisioning.
- Tested database persistence by adding Todo items and refreshing the application.

## Upcoming Implementations

- Jenkins CI/CD for automated application builds and deployments.
- Kubernetes Ingress Controller for application routing.
- Helm Charts for Kubernetes application packaging and deployment.
- Monitoring and observability using Prometheus and Grafana.
- Further improvements to deployment automation and security.

## Project Workflow

1. Develop and test the application locally.
2. Containerize the application using Docker.
3. Push source code to GitHub.
4. Build and publish the Docker image.
5. Provision AWS infrastructure using Terraform.
6. Deploy the application and database on Amazon EKS.
7. Configure ConfigMaps, Secrets, and persistent storage.
8. Implement Jenkins CI/CD automation.
9. Configure Ingress and Helm-based deployments.
10. Implement monitoring and observability.

## Project Status

**Status: In Progress**

The application is deployed successfully on Amazon EKS. Database connectivity, Kubernetes configuration management, secrets management, and persistent storage have been implemented and verified.

Additional DevOps automation and Kubernetes capabilities are being developed.

## Acknowledgements

The application is based on Docker's Getting Started Todo App.

Source: https://github.com/docker/getting-started-todo-app

Original license and copyright notices are retained.