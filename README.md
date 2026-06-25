# Cloud Engineer Junior Assessment
### Siddhan Intelligence — Technical Submission
**Stack:** Python · Terraform · AWS · GitHub Actions

---

## Overview

This project demonstrates cloud deployment of a Python Flask application using Infrastructure as Code (Terraform) and a CI/CD pipeline (GitHub Actions). The architecture follows AWS best practices including IAM role-based access, security group configuration, and EC2-based VM deployment.

---

## Architecture

```
Developer
    │
    │  git push
    ▼
GitHub Repository
(app/ · terraform/ · .github/)
    │
    │  triggers on push to main
    ▼
GitHub Actions (CI/CD Pipeline)
(checkout → install dependencies → smoke test → CI validated)
    │
    │  CI validated ✓
    ▼
Terraform (manual provisioning)
(terraform init → plan → apply)
    │
    │  provisions AWS infrastructure
    ▼
┌─────────────────────────────────────────────┐
│           AWS  (ap-south-1)                 │
│   ┌──────────────────────────────────────┐  │
│   │          VPC / Default Network       │  │
│   │                                      │  │
│   │  ┌────────────┐   ┌───────────────┐  │  │
│   │  │ Security   │   │  IAM Role     │  │  │
│   │  │ Group      │   │  (EC2 profile)│  │  │
│   │  │ Port 5000✓ │   └──────┬────────┘  │  │
│   │  │ Port 22 ✓  │          │           │  │
│   │  └─────┬──────┘          │           │  │
│   │        │        ┌────────▼─────────┐ │  │
│   │        └───────►│  EC2 (t2.micro)  │ │  │
│   │                 │  Flask · port 5000│ │  │
│   │                 └────────┬─────────┘ │  │
│   └──────────────────────────┼───────────┘  │
└──────────────────────────────┼──────────────┘
                               │
                    http://<EC2-public-ip>:5000
                         (public access)
```

---

## Project Structure

```
cloud-engineer-assessment/
│
├── app/
│   ├── app.py                  # Flask application
│   └── requirements.txt        # Python dependencies
│
├── terraform/
│   ├── provider.tf             # AWS provider configuration
│   ├── variables.tf            # Input variables
│   ├── main.tf                 # EC2, IAM role, security group
│   └── outputs.tf              # Public IP output
│
├── .github/
│   └── workflows/
│       └── deploy.yml          # CI/CD pipeline
│
├── architecture-diagram.png    # Architecture diagram
└── README.md                   # This file
```

---

## Setup Guide

### Prerequisites

- Python 3.12+
- Terraform >= 1.0
- AWS CLI configured (`aws configure`)
- GitHub account

---

### Step 1 — Clone the repository

```bash
git clone https://github.com/varalakshmikonjeti/cloud-engineer-assessment.git
cd cloud-engineer-assessment
```

---

### Step 2 — Run the Flask app locally

```bash
cd app
python -m venv venv
.\venv\Scripts\activate        # Windows
# source venv/bin/activate     # Linux/Mac
pip install -r requirements.txt
python app.py
```

Once started, Flask automatically prints the URLs in the terminal:

```
* Running on http://127.0.0.1:5000
* Running on http://192.168.x.x:5000
```

Click either URL or open it in your browser. You should see:

```
Hello from Siddhan Intelligence Cloud Engineer Assessment!
```

---

### Step 3 — Provision infrastructure with Terraform

```bash
cd terraform
terraform init
terraform plan
Terraform apply
```

Terraform will create:
- EC2 instance (`t2.micro`) with Ubuntu AMI
- Security group allowing ports 5000 and 22
- IAM role with EC2 instance profile
- Output: public IP of the instance

---

### Step 4 — Access the application

After `Terraform apply` completes:

```
Outputs:
public_ip = "X.X.X.X"
```

Visit: `http://<public_ip>:5000`

---

### Step 5 — CI/CD via GitHub Actions

Every `git push` to `main` triggers the pipeline automatically:

```yaml
on:
  push:
    branches: [main]
```

Pipeline steps:
1. Checkout code
2. Set up Python 3.12
3. Install dependencies
4. Validate app (smoke test — confirms app imports successfully)

> **Note:** The pipeline validates application integrity and ensures CI checks pass.
> Infrastructure provisioning is defined using Terraform but executed manually
> or via a controlled environment with AWS credentials configured.

---

## Infrastructure Details (Terraform)

### EC2 Instance

| Property | Value |
|---|---|
| AMI | Ubuntu 22.04 (ap-south-1) |
| Instance type | t2.micro (free tier eligible) |
| Region | ap-south-1 (Mumbai) |
| Public access | Yes (port 5000) |

### Security Group Rules

| Direction | Port | Protocol | Source | Note |
|---|---|---|---|---|
| Inbound | 5000 | TCP | 0.0.0.0/0 | Flask app |
| Inbound | 22 | TCP | 0.0.0.0/0 | SSH (restrict in production) |
| Outbound | All | All | 0.0.0.0/0 | |

> In production, SSH access (port 22) should be restricted using a bastion host
> or AWS Systems Manager (SSM) Session Manager to eliminate direct public exposure.

### IAM Role

- Role name: `cloud-engineer-role`
- Trust policy: `ec2.amazonaws.com`
- Instance profile: `cloud-engineer-profile`
- Follows AWS best practice — no hardcoded credentials

---

## Design Decisions

**Terraform for IaC**
Terraform was chosen because it provides reproducible, version-controlled infrastructure. Any environment can be recreated with a single `Terraform apply`.

**Flask for the application**
Flask was chosen for its lightweight nature and ease of deployment on EC2 instances without additional runtime overhead or package manager complexity.

**GitHub Actions for CI/CD**
Native to GitHub, zero additional setup, and free for public repositories. Triggers automatically on every push to `main` and validates application integrity before any deployment step.

**Single EC2 over Kubernetes**
For this assessment scope, a single EC2 instance avoids unnecessary orchestration overhead while still demonstrating VM provisioning, IAM, and security group concepts fully.

**IAM Role over Access Keys**
Attaching an IAM instance profile to EC2 is the AWS-recommended approach — avoids hardcoded credentials and reduces security risk significantly.

---

## Trade-offs Considered

| Decision | Trade-off |
|---|---|
| Single EC2 instance | No auto-scaling or high availability |
| t2.micro | Limited CPU/memory — not suitable for production workloads |
| SSH open to 0.0.0.0/0 | Should use bastion host or AWS SSM in production |
| No HTTPS | Production deployments should use ACM + ALB for TLS termination |
| No RDS | App is stateless; no database required for this assessment scope |
| Terraform run manually | In production, Terraform would run inside CI/CD with remote state (S3 + DynamoDB) |

---

## Cost Awareness

| Resource | Cost |
|---|---|
| EC2 t2.micro | Free (within AWS Free Tier, 750 hrs/month) |
| Security Group | Free |
| IAM Role | Free |
| Data transfer (minimal) | Near zero |
| **Estimated monthly cost** | **$0 (Free Tier) / ~$8–10 (post Free Tier)** |

> This architecture is intentionally minimal to stay within AWS Free Tier limits and avoid unnecessary spend.

---

## Limitations

- Live cloud deployment was not performed as part of this assessment submission.
- No HTTPS / custom domain mapping implemented
- No autoscaling or load balancing configured
- CI/CD pipeline performs validation only; infrastructure provisioning is not executed inside the pipeline in this setup
- SSH restricted to development use only; production would use AWS SSM

---

