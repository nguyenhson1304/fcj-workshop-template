---
title: "Week 4 Worklog"
date: 2026-10-26
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives:

- Master AWS IAM policy evaluation logic and the Principle of Least Privilege
- Protect sensitive data at rest and in transit using AWS KMS (Key Management Service)
- Eliminate hardcoded secrets using AWS Secrets Manager and SSM Parameter Store
- Keep internal AWS traffic off the public internet using VPC Gateway & Interface Endpoints

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 1 | - Deep dive into AWS IAM: <br>&emsp; + Identity-based vs. Resource-based Policies <br>&emsp; + Policy JSON structure (`Effect`, `Action`, `Resource`, `Condition`) <br>&emsp; + Cross-account access & STS `AssumeRole` | 26/10/2026 | 26/10/2026 | https://cloudjourney.awsfcaj.com/ |
| 2 | - **Practice (Least Privilege IAM):** <br>&emsp; + Write custom JSON IAM policies restricting access to specific S3 bucket prefixes <br>&emsp; + Validate permissions using the IAM Policy Simulator | 27/10/2026 | 27/10/2026 | https://cloudjourney.awsfcaj.com/ |
| 3 | - Study Cryptography & Secrets Management: <br>&emsp; + AWS KMS (Customer Managed Keys vs. AWS Managed Keys, Envelope Encryption) <br>&emsp; + AWS Secrets Manager (automatic rotation) vs. SSM Parameter Store | 28/10/2026 | 28/10/2026 | https://cloudjourney.awsfcaj.com/ |
| 4 | - **Practice (KMS & Secrets Manager):** <br>&emsp; + Create a KMS CMK and enforce default SSE-KMS encryption on an S3 bucket <br>&emsp; + Store database credentials in Secrets Manager and retrieve them dynamically via Python `boto3` | 29/10/2026 | 29/10/2026 | https://cloudjourney.awsfcaj.com/ |
| 5 | - Study Private Connectivity & Security Auditing: <br>&emsp; + VPC Gateway Endpoints (S3, DynamoDB) vs. Interface Endpoints (PrivateLink) <br>&emsp; + AWS CloudTrail, AWS Config, and Amazon GuardDuty | 30/10/2026 | 30/10/2026 | https://cloudjourney.awsfcaj.com/ |
| 6 | - **Practice (VPC Gateway Endpoint):** <br>&emsp; + Configure an S3 Gateway VPC Endpoint on a Private Route Table so private EC2/Lambda workloads access S3 with zero NAT Gateway data processing fees <br>&emsp; + Restrict S3 Bucket Policy using `aws:SourceVpce` | 31/10/2026 | 31/10/2026 | https://cloudjourney.awsfcaj.com/ |

### Week 4 Achievements:

- Crafted fine-grained, least-privilege IAM policies in JSON and verified access boundaries with the IAM Policy Simulator.
- Integrated AWS Secrets Manager and KMS encryption into Python workflows to keep credentials out of source code.
- Configured an S3 Gateway VPC Endpoint, eliminating NAT Gateway data processing charges for intra-region S3 traffic while keeping data on the AWS private backbone.