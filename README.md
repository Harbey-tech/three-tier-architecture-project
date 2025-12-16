# Three Tier Architecture Deployment on AWS EKS

This project uses GitHub Actions to automate build, test, and deployment workflows for the microservices application deployed on AWS EKS.

## 🛠  Tools & Technologies
- Cloud: AWS (EKS, EC2, IAM, VPC)
- IaC: Terraform
- CI/CD: GitHub Actions, Argo CD
- Containers: Docker, Kubernetes, Helm
- Monitoring: Prometheus, Instana
- Testing: Locust
- Datastores: MongoDB, MySQL, Redis, RabbitMQ
🔧 Pipeline Overview

The CI/CD pipeline is triggered on:

push to the main branch

pull_request events

 Pipeline Stages

Source Code Checkout

Pulls the latest code from the GitHub repository

Build & Package

Builds Docker images for microservices

Tags images with commit SHA for traceability

Container Registry Push

Pushes images to a container registry (Docker Hub / ECR)

Uses GitHub Secrets for secure authentication

Kubernetes Deployment

Deploys updated images to AWS EKS

Uses Helm for Kubernetes resource management

Post-Deployment Validation

Verifies pod health and service availability
ecrets Management

GitHub Secrets used for:

Registry credentials

AWS access keys

No sensitive information committed to source control
Container Registry Push

Pushes images to a container registry (Docker Hub / ECR)

Uses GitHub Secrets for secure authentication

Kubernetes Deployment

Deploys updated images to AWS EKS

Uses Helm for Kubernetes resource management

Post-Deployment Validation

Verifies pod health and service availability
ecrets Management

GitHub Secrets used for:

Registry credentials

AWS access keys

No sensitive information committed to source control
