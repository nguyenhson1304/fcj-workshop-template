---
title: "Proposal"
date: 2026-12-10
weight: 2
chapter: false
pre: "  2.  "
---

# Proposal

# LaplapTech Cloud Data Lakehouse Platform

## A Unified AWS Serverless & IaC Solution for Hardware Benchmarking and Clickstream Analytics

### 1. Executive Summary

The **LaplapTech Cloud Data Lakehouse Platform** is an end-to-end automated data engineering solution designed for the **LaplapTech** hardware review and benchmarking platform. Built on **AWS** and provisioned entirely via **Terraform (Infrastructure as Code)**, the platform ingests daily relational catalog snapshots, real-world lab benchmark metrics, and high-volume web clickstream logs from a remote ClickHouse database into a three-tier **Medallion Data Lakehouse (Bronze, Silver, Gold)** on Amazon S3. Using **AWS Lambda**, **AWS Step Functions**, **AWS Glue**, **Amazon Athena**, **dbt (dbt-athena)** with **Apache Iceberg**, and **Metabase**, the system automates data cleansing, semi-structured JSON flattening, Star Schema modeling, and BI reporting while maintaining minimal operational overhead.

### 2. Problem Statement

#### What’s the Problem?

LaplapTech generates heterogeneous datasets across its product catalog (brand, cpu_model, gpu_model, laptop_model), lab testing results (laptop_benchmark_result), and high-frequency user telemetry (user_event_tracking) stored in an on-premises ClickHouse server. Operating directly against raw production logs creates several bottlenecks:

* **Unstructured Clickstream Complexity:** User events contain deeply nested JSON payloads (event_data, device) and rapid autocomplete keystrokes that are difficult to query directly in BI tools.

* **Lack of Analytical Data Modeling:** Normalized source tables require complex multi-hop joins and lack pre-computed business KPIs (such as AC-vs-DC battery performance retention or demand-vs-benchmark coverage).

* **Manual & Fragile Workflows:** Running ad-hoc queries without automated daily ingestion, schema cataloging, or data quality testing risks data duplication, stale dashboards, and high query costs.

#### The Solution

We implement a **Serverless Medallion Data Lakehouse** on AWS managed via Terraform:

1. **Automated Ingestion & Orchestration:** Amazon EventBridge triggers an AWS Step Functions state machine daily at 12:00 AM (UTC+7), invoking an AWS Lambda function inside a Multi-AZ VPC to extract incremental clickstream logs and dimension snapshots from ClickHouse into Amazon S3 (laplaptech-bronze) as Gzip-compressed NDJSON.

2. **Schema Cataloging:** AWS Glue Crawlers automatically infer schemas and register Hive-style date partitions (year=/month=/day=) in the AWS Glue Data Catalog.

3. **Lakehouse Transformation (Silver & Gold):** Triggered via GitHub Actions, **dbt-athena** transforms raw data into **Apache Iceberg + Parquet** tables across laplaptech-silver (deduplicated, typed, and JSON-flattened entities) and laplaptech-gold (a 7-table Star Schema and business mart layer) validated by automated data quality tests.

4. **Self-Service BI:** Metabase connects directly to Amazon Athena (laplaptech_gold) to deliver interactive dashboards on product demand, hardware efficiency, and user search funnels.

#### Benefits and Return on Investment

* **Operational Automation:** Eliminates manual data extraction and transformation through scheduled daily pipelines (EventBridge + Step Functions + GitHub Actions) and reproducible 1-command infrastructure deployment (terraform apply).

* **Data-Driven Lab Prioritization:** Identifies high-demand laptops lacking lab benchmarks (currently only ~4% catalog coverage across active models), optimizing expensive hardware testing resources.

* **Cost & Query Efficiency:** Converting raw .json.gz logs into columnar **Apache Parquet / Iceberg** tables reduces Amazon Athena data scan volumes by ~80–90% while avoiding always-on data warehouse cluster costs.

### 3. Solution Architecture

The platform separates storage, metadata, and compute across a secure Multi-AZ AWS network and a three-tier Medallion Lakehouse:

![System architecture](/images/2-Proposal/system-architecture.png)

#### AWS Services & Open-Source Tools Used

* **Terraform (IaC):** Provisions and manages all AWS networking, security, storage, compute, catalog, and orchestration resources declaratively.

* **Amazon VPC (Multi-AZ) & S3 Gateway Endpoint:** Isolates Lambda workers in private subnets across two Availability Zones (us-east-1a, us-east-1b) with a NAT Gateway for outbound ClickHouse access and a free VPC Endpoint for private S3 traffic.

* **AWS Secrets Manager:** Securely stores remote ClickHouse connection credentials (host, port, username, password, database).

* **Amazon EventBridge & AWS Step Functions:** Schedules and orchestrates the daily ingestion workflow (Lambda → Glue Crawler) with built-in retry and error handling.

* **AWS Lambda (Python 3.11):** Runs clickhouse-connect to extract full catalog snapshots and 24-hour incremental event windows into S3.

* **Amazon S3 (Medallion Storage):** Three dedicated buckets (laplaptech-bronze, laplaptech-silver, laplaptech-gold) storing raw .json.gz files and transformed .parquet datasets.

* **AWS Glue Data Catalog & Crawler:** Registers table metadata and date partitions across Bronze, Silver, and Gold namespaces.

* **Amazon Athena & dbt (dbt-athena):** Serverless Trino/Presto SQL engine executing dbt transformations to build **Apache Iceberg** tables and run automated schema/integrity tests.

* **GitHub Actions & Metabase:** Automates daily dbt build runs and serves interactive executive dashboards.

#### Component Design

* **Bronze Layer (laplaptech-bronze):** Immutable landing zone storing daily partitioned raw NDJSON files (year=YYYY/month=MM/day=DD/) for 6 source tables.

* **Silver Layer (laplaptech-silver):** Cleansed Apache Iceberg tables deduplicating snapshot records via window functions, flattening nested event_data and device JSON attributes, filtering bot traffic, and standardizing data types.

* **Gold Layer (laplaptech-gold):** Dimensional Star Schema comprising 2 conformed dimensions (dim_laptop, dim_date), 2 fact tables (fact_laptop_benchmark, fact_user_events), and 3 business marts (mart_laptop_demand_vs_benchmark, mart_user_sessions, mart_search_intent).

### 4. Technical Implementation

#### Implementation Phases

1. **Discovery & Architecture Design (Week 1):** Analyze the 6 ClickHouse source schemas, define 5 core business problems, and design the Multi-AZ AWS Lakehouse architecture.

2. **Infrastructure as Code Provisioning (Week 2):** Write modular Terraform configurations (main.tf, variables.tf, outputs.tf) to deploy VPC networking, S3 buckets, IAM roles, Secrets Manager, Lambda, Glue, Athena, EventBridge, and Step Functions.

3. **Ingestion & Historical Backfill (Week 3):** Develop Python extraction scripts (ingest.py and backfill_events.py) to load ~793,000+ historical clickstream records and catalog tables into Bronze S3, cataloged by Glue Crawler.

4. **Lakehouse Modeling, Automation & BI (Week 4):** Implement Silver and Gold Iceberg models in dbt-athena, configure automated dbt data quality tests, schedule daily runs via GitHub Actions, and build Metabase dashboards.

#### Technical Requirements

* **Cloud & IaC Environment:** AWS Account (us-east-1), Terraform CLI, AWS CLI, and Python 3.11 with clickhouse-connect, dbt-core, and dbt-athena-community.

* **Data Volume & Formats:** Active laptop catalog models, benchmark test runs, and ~793,596 deduplicated user events across 89,864 sessions; transformed from Gzipped NDJSON to Snappy-compressed Parquet backed by Apache Iceberg metadata.

### 5. Timeline & Milestones

* **Week 1 — Planning & Schema Exploration:** Complete source data dictionary, business problem definition, and AWS architecture diagram.

* **Week 2 — Infrastructure Provisioning:** Deploy core AWS resources via terraform apply and verify VPC private subnet connectivity.

* **Week 3 — Bronze Ingestion & Cataloging:** Execute historical backfill (backfill_events.py), test daily incremental Lambda runs, and register metadata via Glue Crawler.

* **Week 4 — Silver/Gold Transformation, CI/CD & BI:** Build all 13 Silver/Gold Iceberg models, pass all dbt tests, enable EventBridge + GitHub Actions daily schedules, and publish Metabase dashboards.

### 6. Budget Estimation

#### Infrastructure & Operational Costs (Monthly Estimate)

*(Note: Costs reflect active development/demo usage in us-east-1; running terraform destroy when idle eliminates ongoing VPC NAT Gateway charges.)*

* **AWS Services:**

  * **Amazon S3 Standard:** ~$0.05/month (~1–2 GB across Bronze, Silver, Gold buckets).

  * **AWS Lambda:** $0.00/month (covered under AWS Free Tier: 1 daily invocation, 512–1024 MB memory).

  * **AWS Step Functions & EventBridge:** $0.00/month (covered under Free Tier: ~30 state transitions/month).

  * **AWS Glue Data Catalog & Crawler:** ~$0.15/month (first 1M catalog objects free; minimal daily crawler DPU runtime).

  * **Amazon Athena:** ~$0.10/month ($5.00/TB scanned; Parquet compression keeps daily dbt & BI scans under a few GBs).

  * **AWS Secrets Manager:** $0.40/month (1 secret storing ClickHouse credentials).

  * **Amazon VPC (NAT Gateway — 1 AZ):** ~$32.40/month (~$0.045/hour if kept running 24/7; ~$1.08/day during active workshop/demo days).

* **Third-Party / Open-Source Tools:**

  * **Terraform, dbt-athena, GitHub Actions, Metabase (Local/Docker):** $0.00/month.

**Estimated Total:** **~$0.70/month** (serverless data stack only) or **~$33.10/month** (with 24/7 single-AZ NAT Gateway active).

### 7. Risk Assessment

#### Risk Matrix

* **NAT Gateway Idle Cost Overruns:** High probability if left running continuously, medium budget impact.

* **Duplicate Clickstream Events from Overlapping Ingestion Windows:** Medium probability, high analytical accuracy impact.

* **Upstream ClickHouse Schema or JSON Key Changes:** Low probability, medium pipeline failure impact.

* **Remote ClickHouse Connection Timeout:** Low probability, medium daily freshness impact.

#### Mitigation Strategies

* **Cost Control:** Manage all infrastructure via Terraform so environments can be cleanly spun up for workshops/demos and torn down (terraform destroy) afterward, supported by AWS Billing alerts.

* **Idempotency & Deduplication:** Apply deterministic window-function deduplication (ROW_NUMBER()) and Apache Iceberg MERGE upserts by event_id in the Silver layer so re-runs never duplicate records.

* **Automated Data Quality Gates:** Enforce automated dbt test assertions (unique, not_null, accepted_values, relationships) in CI/CD before downstream BI consumption.

* **Fault-Tolerant Orchestration:** Configure AWS Step Functions retry policies with exponential backoff for transient network blips.

#### Contingency Plans

* **Pipeline Failure Recovery:** Because the Bronze layer stores immutable, date-partitioned raw snapshots in S3, any bug in Silver or Gold logic can be fixed and re-materialized cleanly via dbt build --full-refresh without re-querying the source database.

### 8. Expected Outcomes

#### Technical Improvements

* **End-to-End Automated Lakehouse:** Replaces ad-hoc SQL queries on raw logs with a fully automated, daily-refreshing Bronze → Silver → Gold pipeline backed by Apache Iceberg and Parquet.

* **Reproducible Cloud Infrastructure:** Entire AWS environment is version-controlled in Terraform, allowing rapid deployment or teardown in minutes.

#### Long-Term & Workshop Value

* **Actionable Product Analytics:** Delivers ready-to-use Metabase dashboards tracking hardware benchmark efficiency, search intent, and testing gaps.

* **Reusable Reference Blueprint:** Serves as a practical hands-on workshop template demonstrating modern Data Engineering best practices (IaC, Serverless ETL, Medallion Architecture, Open Table Formats, and Analytics Engineering).