---
title: "Workshop Overview"
date: 2026-12-11
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

# 5.1. Workshop Overview

This section outlines the learning objectives, target audience, estimated timeline, and four-stage Medallion Lakehouse roadmap for the **LaplapTech Cloud Data Lakehouse Platform** workshop.

#### 5.1.1. Workshop Objectives & Key Takeaways

By completing this hands-on lab, you will build and validate four core Data Engineering capabilities on AWS:

+ **Infrastructure as Code (IaC) on AWS:** Provision a secure Multi-AZ VPC, private subnets, S3 Gateway VPC Endpoint, AWS Secrets Manager, AWS Lambda, AWS Step Functions, Amazon EventBridge, AWS Glue Data Catalog, and Amazon Athena using modular Terraform configurations.
+ **Serverless Ingestion & Medallion Storage:** Implement hybrid extraction patterns—combining full daily snapshots for normalized hardware dimensions with incremental 24-hour extractions for high-volume clickstream logs—stored as Gzipped NDJSON in Amazon S3.
+ **Lakehouse Modeling with Apache Iceberg & dbt-athena:** Cleanse raw logs, flatten nested JSON attributes (event_data and device), apply idempotent MERGE upserts, and build a 7-table dimensional Star Schema and business mart layer backed by Snappy-compressed Parquet and Apache Iceberg.
+ **CI/CD Automation & Self-Service BI:** Automate daily data builds and 24+ automated data quality tests via GitHub Actions, and connect Metabase to Amazon Athena to visualize hardware benchmark coverage and user search behavior.

#### 5.1.2. Target Audience & Estimated Duration

+ **Target Audience:** Data Engineers, Analytics Engineers, Cloud Architects, and developers looking to transition from local SQL exercises to production-grade AWS Lakehouse architectures.
+ **Recommended Background:** Basic familiarity with SQL, Python, Git, and foundational AWS concepts (IAM, S3, VPC).
+ **Estimated Duration:** Approximately 2.5 to 3 hours total:
  + **Part 1 — Prerequisites & Terraform Provisioning:** 30 minutes
  + **Part 2 — Historical Backfill, Step Functions Ingestion & Glue Cataloging:** 45 minutes
  + **Part 3 — Silver & Gold Apache Iceberg Modeling + dbt Data Tests:** 60 minutes
  + **Part 4 — GitHub Actions CI/CD, Metabase BI & Clean-Up:** 45 minutes

#### 5.1.3. End-to-End Lab Roadmap (Bronze → Silver → Gold → BI)

The workshop progresses sequentially through four architectural stages:

1. **Stage 1 — Bronze Layer (Raw Ingestion & Cataloging):** Extract 6 source tables from ClickHouse (brand, cpu_model, gpu_model, laptop_model, laptop_benchmark_result, user_event_tracking) into s3://laplaptech-bronze/ using AWS Lambda orchestrated by EventBridge and Step Functions, then register schemas and Hive-style date partitions (year=/month=/day=) in AWS Glue Data Catalog.
2. **Stage 2 — Silver Layer (Cleansing & Iceberg Normalization):** Run dbt-athena models to deduplicate snapshot records, standardize data types, filter bot traffic, flatten nested JSON strings, and materialize 6 Apache Iceberg + Parquet tables in s3://laplaptech-silver/.
3. **Stage 3 — Gold Layer (Star Schema & Business Marts):** Build 2 conformed dimensions (dim_laptop, dim_date), 2 core fact tables (fact_laptop_benchmark, fact_user_events), and 3 analytical marts (mart_laptop_demand_vs_benchmark, mart_user_sessions, mart_search_intent) in s3://laplaptech-gold/.
4. **Stage 4 — Serving, Automation & Clean-Up:** Schedule daily builds in GitHub Actions, publish interactive executive dashboards in Metabase connected to Amazon Athena, and run terraform destroy to eliminate ongoing cloud costs.

> **[Image Placeholder 5.1: End-to-End Workshop Roadmap & Medallion Data Flow Diagram]**  
> *Insert your high-level architecture diagram illustrating ClickHouse Source → AWS Lambda / Step Functions → S3 Bronze → S3 Silver (Apache Iceberg) → S3 Gold (Star Schema) → Metabase BI.*