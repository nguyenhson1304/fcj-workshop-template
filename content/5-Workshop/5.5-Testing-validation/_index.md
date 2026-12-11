---
title: "Testing & Validation"
date: 2026-12-11
weight: 5
chapter: false
pre: "<b>5.5.</b>"
---

To ensure production reliability, data accuracy, and cost governance across the LaplapTech Lakehouse, execute the following four validation checks across AWS observability logs, dbt quality assertions, Athena SQL queries, and AWS Billing[cite: 3, 4, 5, 6].

### 1. Ingestion & Orchestration Logs (Step Functions & CloudWatch)

- **AWS Step Functions Execution History:** Open **AWS Step Functions** → **laplaptech-ingestion-pipeline** → **Executions** and inspect the latest execution. Verify that RunClickHouseIngest, StartBronzeCrawler, CheckCrawlerStatus, and PipelineSucceeded all completed without retries or task failures.
- **Amazon CloudWatch Logs:** Open **CloudWatch** → **Log groups** → **/aws/lambda/laplaptech-clickhouse-ingest** and inspect the latest log stream. Confirm that all six tables logged row counts exported to s3://laplaptech-bronze/ and that execution duration remained well below the 300-second timeout (~2–5 seconds for daily incremental runs)[cite: 4, 7].

**[Image Placeholder 5.5-A: CloudWatch Lambda Execution Logs]**

*Insert a screenshot of CloudWatch Logs showing successful row exports for all six tables and the REPORT duration/memory summary.*

### 2. Automated Data Quality Gates (dbt test)

Run the full dbt test suite from the laplaptech/ directory to validate primary key uniqueness, non-null constraints, accepted categorical values, and referential integrity across Silver and Gold models[cite: 6, 7]:

```powershell
cd laplaptech
dbt test
```

Confirm that all 127 schema and custom data tests pass (**PASS=127** with **ERROR=0**)[cite: 6, 7].

**[Image Placeholder 5.5-B: dbt Test Quality Suite Results]**

*Insert a screenshot of your terminal showing dbt test passing all 127 data quality checks with zero errors.*

### 3. End-to-End KPI & Row-Count Reconciliation in Amazon Athena

Run a cross-layer validation query in **Amazon Athena** (laplaptech-workgroup) to verify row counts across Bronze, Silver, and Gold and confirm business KPIs are populated:

```sql
SELECT 'bronze_events' AS layer, COUNT(*) AS row_count FROM laplaptech_bronze.user_event_tracking
UNION ALL
SELECT 'silver_events' AS layer, COUNT(*) AS row_count FROM laplaptech_silver.user_event_tracking
UNION ALL
SELECT 'gold_human_events' AS layer, COUNT(*) AS row_count FROM laplaptech_gold.fact_user_events
UNION ALL
SELECT 'gold_sessions' AS layer, COUNT(*) AS row_count FROM laplaptech_gold.mart_user_sessions;
```

**[Image Placeholder 5.5-C: Amazon Athena Cross-Layer Reconciliation]**

*Insert a screenshot of Amazon Athena returning verified row counts across Bronze, Silver, and Gold.*

### 4. Cost Monitoring & AWS Budgets Alerting

- Open **AWS Billing and Cost Management** → **Budgets** and verify that a monthly cost budget alert (e.g., $10.00 threshold) is active so email notifications trigger automatically if a NAT Gateway is accidentally left running idle[cite: 4, 7].