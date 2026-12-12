---
title: "Week 9 Worklog"
date: 2026-11-30
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives:

- Master serverless SQL analytics on Amazon S3 using **Amazon Athena** (Presto/Trino engine)
- Configure **Athena Workgroups** for query result isolation, per-query data scan limits, and team cost governance
- Optimize SQL query performance and reduce data scanned using partitioning, Partition Projection, and columnar pruning
- Build dimensional Star Schema views (`gold/` layer) and perform Federated Queries across external data sources

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 1 | - Study Amazon Athena Architecture & Workgroups: <br>&emsp; + Serverless query execution model & data-scanned pricing <br>&emsp; + Configuring Athena Workgroups, query result encryption, and per-query scan cutoffs | 30/11/2026 | 30/11/2026 | https://docs.aws.amazon.com/athena/latest/ug/workgroups-procedure.html |
| 2 | - Study Athena Query Tuning & Partition Management: <br>&emsp; + Partition pruning (`WHERE` clause filtering), `MSCK REPAIR TABLE` vs. `ALTER TABLE ADD PARTITION` <br>&emsp; + Eliminating `GetPartitions` metadata latency using **Athena Partition Projection** | 01/12/2026 | 01/12/2026 | https://docs.aws.amazon.com/athena/latest/ug/partition-projection.html |
| 3 | - **Practice (Query Optimization Benchmark):** <br>&emsp; + Run identical analytical queries against unpartitioned CSV vs. partitioned Apache Parquet tables in Athena <br>&emsp; + Compare execution time and `Data scanned` metrics in Athena Query History | 02/12/2026 | 02/12/2026 | https://docs.aws.amazon.com/athena/latest/ug/performance-tuning.html |
| 4 | - Study Dimensional Modeling & CTAS in Athena: <br>&emsp; + Building `gold/` Star Schema tables (Fact & Dimension tables) using `CREATE TABLE AS SELECT` (CTAS) <br>&emsp; + Writing advanced analytical SQL (Window functions, CTEs, `UNNEST` for nested JSON arrays) | 03/12/2026 | 03/12/2026 | https://docs.aws.amazon.com/athena/latest/ug/ctas.html |
| 5 | - Study Athena Federated Queries & Data Connectors: <br>&emsp; + Querying data across Amazon RDS, DynamoDB, and S3 in a single SQL statement via Lambda connectors | 04/12/2026 | 04/12/2026 | https://docs.aws.amazon.com/athena/latest/ug/connect-to-a-data-source.html |
| 6 | - **Practice (Gold Layer Analytical Views):** <br>&emsp; + Build curated Star Schema tables and analytical views in an isolated Athena Workgroup <br>&emsp; + Verify query governance limits and clean up temporary query artifacts | 05/12/2026 | 05/12/2026 | https://docs.aws.amazon.com/athena/latest/ug/performance-tuning.html |

### Week 9 Achievements:

- Configured dedicated Amazon Athena Workgroups with data-scan guardrails to control analytics costs.
- Benchmarked raw CSV against partitioned Parquet tables in Athena, demonstrating dramatic reductions in data scanned and query latency.
- Built dimensional Star Schema tables (`gold/` layer) using CTAS and advanced Trino SQL functions, and explored Partition Projection.