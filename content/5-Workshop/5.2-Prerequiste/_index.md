---
title: "Prerequisites"
date: 2026-12-11
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

Before starting the hands-on deployment, ensure you have the required AWS account permissions, source database credentials, and local development tools installed.

#### 1. AWS Account & IAM Permissions
* **AWS Account & Region:** An active AWS account configured to deploy resources in **us-east-1** (N. Virginia).
* **IAM User / Role Permissions:** Administrative or scoped permissions to create and manage Amazon VPC, EC2 (Security Groups, NAT Gateway, VPC Endpoints), Amazon S3, AWS Secrets Manager, AWS Lambda, IAM Roles/Policies, AWS Step Functions, Amazon EventBridge, AWS Glue Data Catalog/Crawlers, and Amazon Athena.
* **Local AWS CLI Profile:** Configured via aws configure with your AWS Access Key ID, Secret Access Key, and default region set to us-east-1.

#### 2. Source ClickHouse Database Credentials
* **Remote Host:** applog.xomdata.com (HTTPS port 443, SSL/TLS enabled).
* **Database Name:** laplaptech.
* **Credentials:** Read-only username and password to extract the 6 source tables (brand, cpu_model, gpu_model, laptop_model, laptop_benchmark_result, and user_event_tracking).

#### 3. Local Development Tools
Install the following command-line tools on your workstation:
* **Terraform CLI (v1.14+):** For provisioning and destroying AWS cloud infrastructure declaratively.
* **AWS CLI (v2):** For authenticating locally and interacting with S3, Step Functions, and Secrets Manager.
* **Python (3.11) & uv (or pip):** For running historical backfill scripts and executing dbt-athena transformations locally.
* **Docker Desktop:** For running the self-hosted Metabase BI container locally.
* **Git:** For cloning the project repository and triggering GitHub Actions CI/CD workflows.

#### 4. Repository Structure Overview
Clone the project repository and verify the top-level directory layout:
* **infrastructure/:** Contains Terraform configuration files (main.tf, variables.tf, outputs.tf) and the AWS Lambda ingestion code (src/ingest.py, src/requirements.txt).
* **laplaptech/:** Contains the dbt-athena project (dbt_project.yml, models/sources.yml, models/silver/, models/gold/, macros/generate_schema_name.sql).
* **.github/workflows/:** Contains dbt_daily.yml for automated daily CI/CD execution.
* **docker-compose.yml:** Defines the local Metabase BI service with persistent H2 metadata storage.