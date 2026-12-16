# Todo Application – End-to-End DevOps Project

An end-to-end DevOps project focused on containerizing, deploying, and managing a Todo application on AWS using Docker, Terraform, Kubernetes, and Amazon EKS.

The project covers cloud infrastructure provisioning, containerization, Kubernetes orchestration, application configuration, secrets management, persistent database storage, and Ingress-based application routing.

## Project Overview

The Todo application consists of a React frontend and Node.js/Express backend, with MySQL as its database.

The application is containerized using Docker and deployed on Amazon EKS. AWS infrastructure is provisioned using Terraform, while Kubernetes manifests manage application deployments, services, configuration, secrets, persistent storage, and networking.

Additional Kubernetes practicals include deploying Nginx and Apache HTTPD applications and configuring host-based routing using the F5 NGINX Ingress Controller.

## Technologies Used

| Category | Technologies |
|---|---|
| Cloud Platform | AWS |
| Infrastructure as Code | Terraform |
| Containerization | Docker |
| Container Orchestration | Kubernetes, Amazon EKS |
| CI/CD | Jenkins (planned) |
| Version Control | Git, GitHub |
| Frontend | React, Vite |
| Backend | Node.js, Express |
| Database | MySQL |
| Persistent Storage | AWS EBS, Kubernetes Persistent Volumes |
| Configuration Management | Kubernetes ConfigMaps and Secrets |
| Ingress | F5 NGINX Ingress Controller |

## Repository Structure

```text
eks-application/
│
├── application/
│   ├── Dockerfile
│   └── Todo application source code
│
├── kubernetes/
│   ├── ingress-demo/
│   │   ├── nginx.yml
│   │   ├── httpd.yml
│   │   └── ingress.yml
│   │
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

### 6. Kubernetes Ingress Configuration

- Installed and configured the F5 NGINX Ingress Controller on Amazon EKS.
- Created a dedicated `ingress-demo` namespace.
- Deployed Nginx and Apache HTTPD applications.
- Created ClusterIP Services for both applications.
- Configured an Ingress resource using host-based routing.
- Routed requests to the respective backend Services based on hostnames.
- Verified application accessibility using curl and a web browser.
- Confirmed successful HTTP 200 OK responses from both applications.

**Routing Configuration:**

| Hostname | Backend Service | Application |
|---|---|---|
| nginx.13.232.51.78.sslip.io | nginx-service | Nginx |
| httpd.13.232.51.78.sslip.io | httpd-service | Apache HTTPD |

Ingress practical manifests are available in `kubernetes/ingress-demo/`.

## Upcoming Implementations

- Jenkins CI/CD for automated application builds and deployments.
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
8. Configure Kubernetes Ingress for application routing.
9. Implement Jenkins CI/CD automation.
10. Implement Helm-based deployments and monitoring.

## Project Status

**Status: In Progress**

The Todo application has been deployed successfully on Amazon EKS. Database connectivity, Kubernetes configuration management, secrets management, and persistent storage have been implemented and verified.

Kubernetes Ingress has also been configured and tested using the F5 NGINX Ingress Controller with Nginx and Apache HTTPD applications.

Additional DevOps automation and Kubernetes capabilities are being developed.

## GitHub Repository

**Repository:** https://github.com/DivyaVura/eks-application

## Acknowledgements

The application is based on Docker's Getting Started Todo App.

Source: https://github.com/docker/getting-started-todo-app

Original license and copyright notices are retained.