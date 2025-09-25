# Task 3: Infrastructure as Code (IaC) with Terraform

## Objective
Provision a Docker container using Terraform on an Amazon Linux EC2 instance.

## Tools Used
- Terraform v1.13.3
- Docker
- Amazon Linux 2023 EC2

## Steps Performed
1. Installed Terraform and Docker on EC2
2. Wrote Terraform config using Docker provider
3. Pulled the `nginx` Docker image
4. Exposed container on port 8080
5. Accessed NGINX via `http://54.86.98.88:8080`
6. Saved logs and destroyed the infra

## Files
- `main.tf` — Terraform configuration
- `logs/` — Contains logs for init, plan, apply, destroy

## Outcome
Provisioned and managed Docker container infrastructure using Terraform successfully.

