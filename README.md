# Todo Application - DevOps Deployment Project

A hands-on DevOps project focused on containerizing and deploying a Todo application using Docker, Kubernetes, Terraform, and AWS.

## Project Overview

This project uses a React frontend and Node.js backend application, with MySQL as the intended database.

The objective is to build an end-to-end deployment workflow covering containerization, cloud infrastructure provisioning, Kubernetes orchestration, and CI/CD automation.

## Technologies

- Cloud: AWS
- Infrastructure as Code: Terraform
- Containerization: Docker
- Container Orchestration: Kubernetes / Amazon EKS
- CI/CD: Jenkins (planned)
- Version Control: Git and GitHub
- Frontend: React, Vite
- Backend: Node.js, Express
- Database: MySQL

## Repository Structure

- application/ - Todo application and Docker configuration
- kubernetes/ - Kubernetes deployment and service manifests
- terraform/ - AWS infrastructure configuration
- README.md - Project documentation

## Project Workflow

1. Test the application locally.
2. Build and run the application using Docker.
3. Publish the application source code to GitHub.
4. Build and publish the Docker image.
5. Provision AWS infrastructure using Terraform.
6. Deploy the application to Amazon EKS using Kubernetes.
7. Implement CI/CD automation using Jenkins.

## Project Status

In Progress

The project is being developed incrementally, with each stage tested before moving to the next.

## Original Application Attribution

The Todo application is based on Docker's Getting Started Todo App:

https://github.com/docker/getting-started-todo-app

The original Apache License 2.0 and applicable copyright notices are retained in the application directory.

This repository is an independent learning and deployment project.

## Disclaimer

This is a learning project, not a production deployment. AWS resources are managed with cost-conscious practice in mind.
