---
title: "Week 2 Worklog"
date: 2026-10-12
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Week 2 Objectives:

- Master Amazon VPC design (IPv4 CIDR planning, Public vs. Private Subnets, Internet Gateway, NAT Gateway)
- Understand stateful Security Groups vs. stateless Network ACLs (NACLs)
- Learn EC2 IAM Instance Profiles, User Data bootstrapping, and AWS Systems Manager (SSM) Session Manager
- Configure Elastic Load Balancing (ALB) and Auto Scaling Groups (ASG) for fault-tolerant architectures

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 1 | - Study Amazon VPC architecture: <br>&emsp; + IPv4 CIDR block planning <br>&emsp; + Public Subnets vs. Private Subnets <br>&emsp; + Route Tables, Internet Gateways (IGW), and NAT Gateways | 12/10/2026 | 12/10/2026 | https://cloudjourney.awsfcaj.com/ |
| 2 | - **Practice (Custom VPC):** <br>&emsp; + Design and build a multi-AZ VPC from scratch <br>&emsp; + Configure public/private route tables, Security Groups, and NACLs | 13/10/2026 | 13/10/2026 | https://cloudjourney.awsfcaj.com/ |
| 3 | - Study Amazon EC2 advanced operations: <br>&emsp; + EC2 User Data bootstrapping scripts <br>&emsp; + IAM Instance Profiles (attaching IAM Roles to EC2) <br>&emsp; + AWS Systems Manager (SSM) Session Manager | 14/10/2026 | 14/10/2026 | https://cloudjourney.awsfcaj.com/ |
| 4 | - **Practice (EC2 & IAM Role):** <br>&emsp; + Launch an EC2 instance in a private subnet <br>&emsp; + Attach an IAM Role to EC2 and access S3 via Python `boto3` without hardcoding Access Keys <br>&emsp; + Connect securely using SSM Session Manager without opening Port 22 | 15/10/2026 | 15/10/2026 | https://cloudjourney.awsfcaj.com/ |
| 5 | - Learn High Availability & Scalability: <br>&emsp; + Application Load Balancer (ALB), Listeners & Target Groups <br>&emsp; + Launch Templates & EC2 Auto Scaling Groups (ASG) | 16/10/2026 | 16/10/2026 | https://cloudjourney.awsfcaj.com/ |
| 6 | - **Practice (HA Architecture & Cost Hygiene):** <br>&emsp; + Deploy an ALB distributing traffic across EC2 instances in two Availability Zones <br>&emsp; + Audit and clean up unattached EBS volumes and Elastic IPs (`EC2-Other`) in Cost Explorer | 17/10/2026 | 17/10/2026 | https://cloudjourney.awsfcaj.com/ |

### Week 2 Achievements:

- Built a custom multi-AZ Amazon VPC with isolated public and private subnets, Internet Gateway, and NAT Gateway.
- Understood why attaching IAM Instance Profiles (IAM Roles) to EC2 is critical compared to hardcoding static credentials in Python scripts.
- Practiced secure shell access via AWS SSM Session Manager without exposing SSH Port 22 or Public IPs.
- Configured an Application Load Balancer with Auto Scaling and verified orphan resource cleanup in AWS Cost Explorer.