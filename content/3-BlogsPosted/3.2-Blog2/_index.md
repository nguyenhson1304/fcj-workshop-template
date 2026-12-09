---
title: "Blog 2"
date: 2026-11-27
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# AWS Glue Crawler & Glue ETL: Avoiding Schema Mismatches and Unexpected DPU Costs

**Amazon S3** and **AWS Glue** form the backbone of serverless Data Lakes on AWS. However, relying on default configurations in production environments often leads to broken **Amazon Athena** queries caused by schema drift or unexpectedly high Data Processing Unit (DPU) bills. This article summarizes architectural best practices from AWS documentation to keep Glue pipelines reliable and cost-efficient.

### Key Points Covered

- **Limitations of AWS Glue Crawlers in Production:**
  - **Type Inference Mismatches:** Crawlers infer data types from sample records (e.g., classifying numeric strings like phone numbers or ZIP codes as `bigint`). When subsequent files contain non-numeric characters, Athena queries fail with `HIVE_BAD_DATA` errors.
  - **Table Explosion:** Pointing a crawler at poorly isolated S3 prefixes or files with inconsistent headers can generate dozens of fragmented tables instead of a unified schema.
  - **Best Practice:** Use Crawlers primarily for initial data discovery; manage production schemas explicitly via DDL (`CREATE EXTERNAL TABLE`) or Infrastructure as Code, and disable automatic schema overwrites.
- **Controlling Glue ETL Cost & Performance:**
  - **Enable Job Bookmarks:** Track previously processed S3 objects so recurring ETL jobs process only newly arrived files rather than reprocessing the entire historical dataset on every run.
  - **Handle the Small Files Problem:** Enable S3 input file grouping (`groupFiles`) in Glue DynamicFrames to prevent driver Out-Of-Memory (OOM) errors when ingesting thousands of small JSON/CSV files.
  - **Right-Size Compute Resources:** Enable **Glue Auto Scaling** to dynamically adjust worker counts during execution, use **Python Shell** jobs instead of Spark clusters for lightweight transformations, and configure short idle timeouts on interactive development notebooks.

### Post Link & References

- **Facebook Group Post:** [View Blog 2 on AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj)
![Proof of Blog 2 posted in AWS Study Group](/images/3-blogposted/02.png)
- **Official AWS References:**
  - [Best Practices When Using AWS Glue Crawlers](https://docs.aws.amazon.com/glue/latest/dg/crawler-best-practices.html)
  - [Best Practices to Optimize Cost and Performance for AWS Glue](https://docs.aws.amazon.com/glue/latest/dg/best-practices-optimize-cost-performance.html)
  - [Tracking Processed Data Using Job Bookmarks](https://docs.aws.amazon.com/glue/latest/dg/monitor-continuations.html)