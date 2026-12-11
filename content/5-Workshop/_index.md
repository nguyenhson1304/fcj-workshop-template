---
title: "Workshop"
date: 2026-12-11
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

# Building the LaplapTech Serverless Data Lakehouse on AWS

#### Overview

Modern analytics platforms require reliable, cost-efficient pipelines that turn raw transactional catalogs and semi-structured clickstream logs into clean, query-ready business models without managing heavy server clusters.

In this hands-on workshop, you will build, automate, test, and tear down an end-to-end **Medallion Data Lakehouse (Bronze, Silver, Gold)** on AWS using **Terraform**, **AWS Lambda**, **AWS Step Functions**, **AWS Glue**, **Amazon Athena**, **dbt (dbt-athena)** with **Apache Iceberg**, **GitHub Actions**, and **Metabase**.

You will implement four core stages across the data lifecycle:
+ **Bronze Layer (Ingestion & Cataloging)** - Extract normalized hardware catalog snapshots and high-volume clickstream logs from an external ClickHouse database into Amazon S3 using AWS Lambda inside a Multi-AZ VPC, orchestrated by EventBridge and Step Functions and cataloged by AWS Glue.
+ **Silver Layer (Cleansing & Iceberg Normalization)** - Deduplicate daily snapshots, flatten nested JSON telemetry payloads, and materialize Apache Iceberg + Parquet tables via dbt-athena.
+ **Gold Layer (Star Schema & Business Marts)** - Build conformed dimensions, core fact tables, and pre-aggregated business marts to analyze hardware benchmark efficiency, testing coverage gaps, and user search intent.
+ **Automation, BI & Clean-Up** - Automate daily builds and 127+ data quality tests with GitHub Actions, visualize KPIs in Metabase, and cleanly destroy all cloud resources via Terraform.

#### Content

1. [Workshop Overview](5.1-Workshop-overview/)
2. [Prerequisites](5.2-Prerequisite/)
3. [Architecture & Data Flow](5.3-Architecture-data-flow/)
4. [Step-by-Step Lab Guide](5.4-Lab-guide/)
5. [Testing & Validation](5.5-Testing-validation/)
6. [Clean-Up](5.6-Cleanup/)
7. [Product Demo & Deliverables](5.7-Demo/)