---
title: "Clean-Up"
date: 2026-12-11
weight: 6
chapter: false
pre: "<b>5.6.</b>"
---

To avoid ongoing hourly AWS charges—particularly from the VPC NAT Gateway (~$0.045/hour)—follow these steps in order to cleanly tear down all local and cloud resources once your workshop or demo is complete.

### 1. Stop and Remove Local Metabase Containers

From the directory containing docker-compose.yml, stop the running Metabase Docker container:

```powershell
docker compose down
```

### 2. Empty All Amazon S3 Medallion Buckets

AWS prevents Terraform from deleting S3 buckets that still contain objects. Empty all three buckets (including Athena query logs inside laplaptech-gold/athena-query-results/) using the AWS CLI:

```powershell
aws s3 rm s3://laplaptech-bronze --recursive
aws s3 rm s3://laplaptech-silver --recursive
aws s3 rm s3://laplaptech-gold --recursive
```

### 3. Destroy AWS Infrastructure with Terraform

Navigate to the infrastructure directory and run terraform destroy:

```powershell
cd infrastructure
terraform destroy -auto-approve
```

*(Note: AWS takes approximately 15–20 minutes to detach and delete the Elastic Network Interfaces (ENIs) associated with the private-subnet Lambda function before destroying the VPC.)*

### 4. Final Verification in the AWS Console

Once Terraform prints **Destroy complete!**, perform a quick check in **us-east-1** to confirm zero residual billable resources remain:

- **VPC Console → NAT Gateways:** Confirm state shows **Deleted** (no Available NAT Gateways).
- **S3 Console:** Confirm laplaptech-bronze, laplaptech-silver, and laplaptech-gold are removed.
- **Secrets Manager:** Confirm laplaptech/clickhouse-credentials is deleted.

**[Image Placeholder 5.6: Terraform Destroy Completion Output]**

*Insert a screenshot of your terminal showing Destroy complete! with all AWS resources cleanly removed.*