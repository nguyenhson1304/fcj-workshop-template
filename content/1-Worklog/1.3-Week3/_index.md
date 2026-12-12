---
title: "Week 3 Worklog"
date: 2026-10-19
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 Objectives:

- Compare AWS Storage services: Object Storage (Amazon S3), Block Storage (Amazon EBS), and File Storage (Amazon EFS)
- Master Amazon S3 capabilities: Versioning, Bucket Policies, Pre-signed URLs, and Encryption
- Understand Relational Databases (Amazon RDS / Aurora) vs. NoSQL Databases (Amazon DynamoDB)
- Deploy and troubleshoot a backend CRUD application on EC2 connected to a private Amazon RDS instance

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 1 | - Study Amazon S3 fundamentals: <br>&emsp; + Buckets, Objects, Prefixes & Key naming <br>&emsp; + Block Public Access, Bucket Policies & Pre-signed URLs <br>&emsp; + Server-Side Encryption (SSE-S3, SSE-KMS) | 19/10/2026 | 19/10/2026 | https://cloudjourney.awsfcaj.com/ |
| 2 | - **Practice (Storage):** <br>&emsp; + Create S3 buckets, enable Versioning, and test object uploads via `boto3` <br>&emsp; + Create EBS Snapshots and mount a shared Amazon EFS file system across two EC2 instances | 20/10/2026 | 20/10/2026 | https://cloudjourney.awsfcaj.com/ |
| 3 | - Study Relational Databases (Amazon RDS & Aurora): <br>&emsp; + DB Subnet Groups, Multi-AZ deployments vs. Read Replicas <br>&emsp; + Automated Backups, Snapshots & Security Group chaining | 21/10/2026 | 21/10/2026 | https://cloudjourney.awsfcaj.com/ |
| 4 | - **Practice (EC2 + RDS Full-Stack Lab):** <br>&emsp; + Provision an Amazon RDS database in a private subnet <br>&emsp; + Deploy a Node.js CRUD app on EC2 managed by `pm2` <br>&emsp; + Configure `.env` with the RDS endpoint and verify database connectivity | 22/10/2026 | 22/10/2026 | https://cloudjourney.awsfcaj.com/ |
| 5 | - Study NoSQL Databases (Amazon DynamoDB) & Caching (ElastiCache): <br>&emsp; + Partition Keys, Sort Keys, GSI & LSI <br>&emsp; + Provisioned vs. On-Demand Capacity & DynamoDB Streams | 23/10/2026 | 23/10/2026 | https://cloudjourney.awsfcaj.com/ |
| 6 | - **Practice (DynamoDB & Cleanup):** <br>&emsp; + Create a DynamoDB table and perform CRUD queries using Python `boto3` <br>&emsp; + Terminate RDS and EC2 lab resources to stay within Free Tier limits | 24/10/2026 | 24/10/2026 | https://cloudjourney.awsfcaj.com/ |

### Week 3 Achievements:

- Understood the architectural differences between S3, EBS, and EFS and practiced programmatic S3 operations with `boto3`.
- Deployed a Node.js application on EC2 using `pm2`, connected it to a private Amazon RDS instance, and resolved DNS/environment variable configuration issues (`ENOTFOUND`).
- Learned NoSQL data modeling concepts in Amazon DynamoDB (Partition/Sort keys, GSIs) and executed queries via AWS CLI and Python.