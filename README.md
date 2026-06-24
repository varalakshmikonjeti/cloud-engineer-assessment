# Cloud Engineer Junior Assessment

## Overview
This project demonstrates deployment of a simple Python Flask application using Infrastructure as Code (Terraform) and CI/CD automation using GitHub Actions.

---

## Architecture

Developer → GitHub → GitHub Actions → Terraform → AWS EC2 → Flask App

---

## Tech Stack
- Python (Flask)
- Terraform
- AWS EC2 (design level)
- IAM Roles
- GitHub Actions (CI/CD)
- Git & GitHub

---

## Infrastructure Design (Terraform)

- EC2 instance for hosting application
- Security Group allowing HTTP (80) and SSH (22)
- IAM Role attached to EC2 instance
- Outputs public IP for access

---

## CI/CD Pipeline

GitHub Actions pipeline performs:
- Code checkout
- Python setup
- Dependency installation
- Basic application validation

---

## Design Decisions

- Chose EC2 over Kubernetes to keep architecture simple and cost-efficient
- Used Flask due to lightweight nature
- Terraform used for Infrastructure as Code best practices
- GitHub Actions used for automation and CI pipeline

---

## Trade-offs

- No managed services used to reduce complexity
- Single EC2 instance used instead of autoscaling architecture
- No actual cloud deployment performed due to account limitation

---

## Cost Awareness

- Designed using minimal resources (single t2.micro instance)
- Avoids unnecessary managed services
- Suitable for low-cost deployment scenarios

---

## Limitation

Cloud deployment was not executed due to lack of AWS/GCP/Azure account access during assessment timeline. However, full infrastructure code and deployment pipeline are implemented.

---

