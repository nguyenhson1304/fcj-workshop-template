
---
title: "Provision AWS Infrastructure with Terraform"
date: 2026-12-11
weight: 1
chapter: false
pre: "<b>5.4.1.</b>"
---

In this step, you will deploy the entire foundational AWS infrastructure declaratively using Terraform, ensuring reproducible networking, storage, security, compute, metadata cataloging, and workflow orchestration in us-east-1.

### 1. Review the Terraform Infrastructure Blueprint

Before running Terraform, inspect infrastructure/main.tf and infrastructure/variables.tf to verify the core resource blocks being provisioned:

- **Medallion S3 Storage (aws_s3_bucket):** Three dedicated buckets—laplaptech-bronze (raw landing zone), laplaptech-silver (cleansed Iceberg tables), and laplaptech-gold (dimensional Star Schema and Athena query results)—configured with server-side encryption (AES256) and public access blocks.
- **Multi-AZ VPC & Networking (aws_vpc, aws_subnet, aws_nat_gateway, aws_vpc_endpoint):** A custom 10.0.0.0/16 VPC spanning us-east-1a and us-east-1b with two public subnets, two private subnets, a single NAT Gateway for outbound ClickHouse queries, and a free S3 Gateway VPC Endpoint so Lambda-to-S3 traffic stays entirely within the AWS private backbone.
- **Secret Management (aws_secretsmanager_secret):** Creates the laplaptech/clickhouse-credentials secret container to store remote database connection details without hardcoding credentials in source code.
- **Serverless Ingestion Worker (aws_lambda_function & aws_iam_role):** Packages infrastructure/src/ingest.py and its Python dependencies into a deployment archive and assigns a least-privilege IAM execution role scoped to Secrets Manager, S3 Bronze writes, CloudWatch Logs, and VPC ENI management.
- **Metadata & Query Layer (aws_glue_catalog_database, aws_glue_crawler, aws_athena_workgroup):** Provisions the laplaptech_bronze, laplaptech_silver, and laplaptech_gold databases, configures laplaptech-bronze-crawler across all six table root folders, and sets up laplaptech-workgroup.
- **Orchestration & Scheduling (aws_sfn_state_machine & aws_cloudwatch_event_rule):** Deploys the laplaptech-ingestion-pipeline state machine and an EventBridge daily cron trigger at 17:00 UTC (00:00 AM UTC+7).

### 2. Initialize, Validate, and Apply Terraform

Open your terminal, navigate to the infrastructure directory, and execute the Terraform lifecycle commands:

```powershell
cd infrastructure
terraform init
terraform fmt -check
terraform validate
terraform plan -out=tfplan
terraform apply tfplan
```

Wait approximately 2–3 minutes for the NAT Gateway and VPC endpoints to finish provisioning. Confirm that Terraform outputs the created bucket names, Lambda function ARN, and Step Functions state machine ARN.

**[Image Placeholder 5.4.1-A: Terraform Apply Output]**

*Insert a screenshot of your terminal showing Apply complete! along with the Terraform output values.*

### 3. Store ClickHouse Credentials in AWS Secrets Manager

Populate the newly provisioned secret with your remote ClickHouse connection parameters using the AWS CLI:

```powershell
aws secretsmanager put-secret-value `
  --secret-id "laplaptech/clickhouse-credentials" `
  --secret-string '{"host":"applog.xomdata.com","port":443,"username":"<YOUR_CLICKHOUSE_USER>","password":"<YOUR_CLICKHOUSE_PASSWORD>","database":"laplaptech"}' `
  --region us-east-1
```

Verify that the secret was created successfully without exposing its value:

```powershell
aws secretsmanager describe-secret `
  --secret-id "laplaptech/clickhouse-credentials" `
  --region us-east-1
```

**[Image Placeholder 5.4.1-B: AWS Secrets Manager Console Verification]**

*Insert a screenshot of the laplaptech/clickhouse-credentials secret in the AWS Secrets Manager console. Do not expose the actual secret value or credentials in the screenshot.*
