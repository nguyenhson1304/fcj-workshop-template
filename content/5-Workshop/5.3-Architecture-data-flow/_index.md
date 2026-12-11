---
title: "Architecture & Data Flow"
date: 2026-12-11
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

The LaplapTech Cloud Data Lakehouse Platform decouples storage, metadata, and compute across a secure Multi-AZ AWS network and a three-tier Medallion Lakehouse (Bronze, Silver, Gold).

> **[Image Placeholder 5.3.1: End-to-End AWS Serverless Lakehouse Architecture Diagram]**  
> *Insert your AWS Architecture Diagram showing Remote ClickHouse → Multi-AZ VPC (Private Subnets, NAT Gateway, S3 VPC Endpoint) → EventBridge & Step Functions → Lambda & Glue Crawler → S3 Bronze/Silver/Gold → dbt-athena & Athena → Metabase.*

#### 1. Multi-AZ VPC Networking & Security Layer
* **Virtual Private Cloud:** Provisioned across two Availability Zones (us-east-1a and us-east-1b) with CIDR 10.0.0.0/16, two public subnets (10.0.1.0/24, 10.0.2.0/24), and two private subnets (10.0.11.0/24, 10.0.12.0/24).
* **Outbound Connectivity (NAT Gateway):** The AWS Lambda ingestion worker runs inside the private subnets and routes outbound HTTPS requests through a single NAT Gateway in Public Subnet 1 to query the external ClickHouse server.
* **Private S3 Traffic (Gateway VPC Endpoint):** An AWS Gateway VPC Endpoint routes all Lambda-to-S3 traffic privately inside the AWS backbone, avoiding NAT Gateway data processing fees.
* **Credential Security (AWS Secrets Manager):** Database credentials are stored in Secrets Manager (laplaptech/clickhouse-credentials) and retrieved dynamically at runtime.

#### 2. Automated Ingestion & Cataloging Flow
1. **Trigger:** Amazon EventBridge fires a daily cron rule at 17:00 UTC (00:00 AM UTC+7).
2. **Orchestration:** AWS Step Functions (laplaptech-ingestion-pipeline) invokes the AWS Lambda function (laplaptech-clickhouse-ingest).
3. **Hybrid Extraction:** Lambda pulls full daily snapshots of 5 smaller reference/benchmark tables and a 24-hour incremental window of user_event_tracking, writing Gzipped NDJSON files into s3://laplaptech-bronze/{table}/year=YYYY/month=MM/day=DD/.
4. **Schema Discovery:** Once Lambda succeeds, Step Functions triggers the AWS Glue Crawler (laplaptech-bronze-crawler) and polls until status reaches READY, registering schemas and Hive date partitions in the laplaptech_bronze Glue database.

#### 3. Transformation, Data Quality & Gold Star Schema Flow
* **Silver Layer (laplaptech_silver):** Triggered at 17:15 UTC (00:15 AM UTC+7) via GitHub Actions, dbt-athena reads from laplaptech_bronze, deduplicates snapshot rows using window functions, flattens nested event_data and device JSON payloads, filters bot traffic, and materializes 6 Apache Iceberg + Snappy Parquet tables in s3://laplaptech-silver/.
* **Gold Layer (laplaptech_gold):** dbt builds a 7-table dimensional Star Schema and business mart layer in s3://laplaptech-gold/ comprising 2 dimensions (dim_laptop, dim_date), 2 facts (fact_laptop_benchmark, fact_user_events), and 3 analytical marts (mart_laptop_demand_vs_benchmark, mart_user_sessions, mart_search_intent), validated by 127 automated dbt tests.

> **[Image Placeholder 5.3.2: Gold Layer Dimensional Star Schema & dbt Lineage DAG]**  
> *Insert your dbt Docs Lineage Graph screenshot showing the flow from 6 Bronze sources → 6 Silver Iceberg tables → 7 Gold Star Schema & Mart tables.*