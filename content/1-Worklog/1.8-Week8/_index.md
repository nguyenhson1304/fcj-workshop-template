---
title: "Week 8 Worklog"
date: 2026-11-23
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives:

- Master the **AWS Glue Data Catalog** (Databases, Tables, Partitions, Schema Registry)
- Understand **AWS Glue Crawlers** (schema inference, classifiers, exclude patterns, and production trade-offs)
- Build scalable serverless ETL pipelines with **AWS Glue Jobs** (PySpark, DynamicFrames vs. Spark DataFrames)
- Optimize Glue cost and performance using **Job Bookmarks**, file grouping, and **Auto Scaling**

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 1 | - Study AWS Glue Architecture & Data Catalog: <br>&emsp; + Hive-compatible metadata store (Databases, Tables, Partition indexes) <br>&emsp; + AWS Glue Schema Registry for enforcing data contracts | 23/11/2026 | 23/11/2026 | https://docs.aws.amazon.com/glue/latest/dg/catalog-and-crawler.html |
| 2 | - Study AWS Glue Crawlers & Best Practices: <br>&emsp; + Built-in vs. Custom Classifiers <br>&emsp; + Preventing schema mismatch (`HIVE_BAD_DATA`) and table explosion using Exclude Patterns and explicit DDL definitions | 24/11/2026 | 24/11/2026 | https://docs.aws.amazon.com/glue/latest/dg/crawler-best-practices.html |
| 3 | - **Practice (Glue Catalog & Crawler):** <br>&emsp; + Ingest multi-table raw datasets into S3 `bronze/` <br>&emsp; + Configure a Glue Crawler with exclude patterns to populate the Glue Data Catalog and inspect inferred schemas | 25/11/2026 | 25/11/2026 | https://docs.aws.amazon.com/glue/latest/dg/crawler-best-practices.html |
| 4 | - Study AWS Glue ETL Programming (PySpark & DynamicFrames): <br>&emsp; + `DynamicFrame` (`ResolveChoice`, `ApplyMapping`, `DropNullFields`) vs. Apache Spark `DataFrame` <br>&emsp; + Choosing between Glue Spark Jobs and lightweight Python Shell Jobs | 26/11/2026 | 26/11/2026 | https://docs.aws.amazon.com/glue/latest/dg/aws-glue-programming-python.html |
| 5 | - Study Glue Cost & Performance Optimization: <br>&emsp; + Incremental data processing with **Job Bookmarks** <br>&emsp; + Solving small-file Driver OOM with `groupFiles` and enabling **Glue Auto Scaling** | 27/11/2026 | 27/11/2026 | https://docs.aws.amazon.com/glue/latest/dg/best-practices-optimize-cost-performance.html |
| 6 | - **Practice (Incremental Glue ETL Pipeline):** <br>&emsp; + Write a Glue PySpark script to clean, deduplicate, cast data types, and write partitioned Parquet to `silver/` <br>&emsp; + Enable Job Bookmarks and verify incremental processing on newly added S3 files | 28/11/2026 | 28/11/2026 | https://docs.aws.amazon.com/glue/latest/dg/monitor-continuations.html |

### Week 8 Achievements:

- Built an automated metadata layer using the AWS Glue Data Catalog and configured Glue Crawlers with proper exclude patterns.
- Developed a PySpark ETL job in AWS Glue to transform dirty raw records into clean, strongly-typed, partitioned Parquet tables.
- Implemented Glue Job Bookmarks and Auto Scaling to ensure incremental processing and eliminate wasted DPU compute costs.