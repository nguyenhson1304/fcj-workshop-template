---
title: "Week 6 Worklog"
date: 2026-11-09
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives:

- Understand containerization on AWS: Amazon ECR, Amazon ECS (Fargate vs. EC2 launch types), and overview of Amazon EKS
- Master Monitoring, Logging, and Automated Alerting with Amazon CloudWatch and Amazon SNS
- Learn Infrastructure as Code (IaC) fundamentals using AWS CloudFormation and Terraform

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 1 | - Study Container Services on AWS: <br>&emsp; + Docker image packaging & Amazon Elastic Container Registry (ECR) <br>&emsp; + Amazon ECS Clusters, Task Definitions, Services & AWS Fargate | 09/11/2026 | 09/11/2026 | https://cloudjourney.awsfcaj.com/ |
| 2 | - **Practice (ECS Fargate):** <br>&emsp; + Containerize a Python data-processing script with Docker <br>&emsp; + Push the image to Amazon ECR and execute it as a serverless task on ECS Fargate | 10/11/2026 | 10/11/2026 | https://cloudjourney.awsfcaj.com/ |
| 3 | - Study Observability & Monitoring: <br>&emsp; + Amazon CloudWatch Logs, Log Retention Policies, Metric Filters, Dashboards & Alarms <br>&emsp; + Automated incident notifications via CloudWatch Alarms + Amazon SNS | 11/11/2026 | 11/11/2026 | https://cloudjourney.awsfcaj.com/ |
| 4 | - **Practice (CloudWatch Alerting):** <br>&emsp; + Configure CloudWatch Log Groups and Metric Filters to detect application errors <br>&emsp; + Create a CloudWatch Alarm triggering an SNS email alert on failure thresholds | 12/11/2026 | 12/11/2026 | https://cloudjourney.awsfcaj.com/ |
| 5 | - Study Infrastructure as Code (IaC): <br>&emsp; + Declarative provisioning concepts (AWS CloudFormation & Terraform) <br>&emsp; + State management, resource dependencies, and reproducible environments | 13/11/2026 | 13/11/2026 | https://cloudjourney.awsfcaj.com/ |
| 6 | - **Practice (IaC Provisioning):** <br>&emsp; + Provision an S3 bucket, IAM Role, and Lambda function declaratively using IaC <br>&emsp; + Verify clean stack destruction (`terraform destroy` / CloudFormation delete stack) | 14/11/2026 | 14/11/2026 | https://cloudjourney.awsfcaj.com/ |

### Week 6 Achievements:

- Completed the 6-week AWS Foundations phase across networking, compute, storage, databases, security, serverless, containers, observability, and IaC.
- Built and ran a containerized Python workload on Amazon ECR and ECS Fargate.
- Configured automated log monitoring and failure notifications using CloudWatch Metric Filters, Alarms, and SNS.
- Practiced declarative Infrastructure as Code provisioning and clean teardown.