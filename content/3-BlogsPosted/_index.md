---
title: "Blogs Posted"
date: 2026-11-20
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

This section lists and summarizes the three technical blog posts our group prepared and published to the [AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj) community during our internship, focusing on AWS Data Engineering architecture, cost optimization, and pipeline reliability.

### [Blog 1 - Optimizing Data Lake Storage on Amazon S3 with S3 Storage Classes & Lifecycle Policies](3.1-Blog1/)
This blog examines why storing all Data Lake zones (`raw/`, `curated/`, `analytics/`) indefinitely in **S3 Standard** silently inflates storage bills. It compares S3 Storage Classes across hot, warm, and cold data tiers, demonstrates how to automate transitions with **S3 Lifecycle Policies**, and highlights four common billing traps—including small-file transition request fees, minimum storage durations, incomplete multipart uploads, and noncurrent object versions.

### [Blog 2 - AWS Glue Crawler & Glue ETL: Avoiding Schema Mismatches and Unexpected DPU Costs](3.2-Blog2/)
This blog breaks down the internal mechanics of **AWS Glue Crawlers** and **Glue ETL Jobs** in serverless Data Lakes. It explains why relying blindly on automated schema inference can trigger `HIVE_BAD_DATA` errors in Amazon Athena or duplicate catalog tables, and outlines architectural best practices such as explicit DDL schema management, exclude patterns, **Job Bookmarks** for incremental processing, file grouping, and Auto Scaling to prevent unnecessary DPU consumption.

### [Blog 3 - Observability and Fault Tolerance in Serverless Data Pipelines](3.3-Blog3/)
This blog addresses the risk of silent failures and data loss in event-driven serverless pipelines when malformed inputs or downstream bottlenecks occur. It covers default asynchronous retry limits, isolating failed records using **Dead-Letter Queues (DLQs)**, orchestrating multi-step ETL workflows with **AWS Step Functions** and **Amazon EventBridge**, and configuring proactive failure alerts through **Amazon CloudWatch Alarms** and **Amazon SNS**.