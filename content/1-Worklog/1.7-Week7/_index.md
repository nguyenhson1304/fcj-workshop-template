---
title: "Week 7 Worklog"
date: 2026-11-16
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives:

- Master Cloud Data Lake design patterns on Amazon S3 (Medallion Architecture: Bronze/Raw, Silver/Curated, Gold/Analytics)
- Understand columnar file formats (Apache Parquet, Apache ORC) vs. row-based formats (CSV, JSON) and compression (Snappy, GZIP)
- Optimize Data Lake storage costs using S3 Storage Classes and S3 Lifecycle Policies
- Understand modern open table formats on AWS (Apache Iceberg) for ACID transactions on S3

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 1 | - Study Cloud Data Lake & Medallion Architecture: <br>&emsp; + Designing isolated `bronze/` (raw), `silver/` (cleansed), and `gold/` (aggregated) zones on S3 <br>&emsp; + Data immutability, prefix naming conventions, and partition key selection (avoiding high-cardinality over-partitioning) | 16/11/2026 | 16/11/2026 | https://docs.aws.amazon.com/whitepapers/latest/building-data-lakes/building-data-lake-aws.html |
| 2 | - Study Columnar Storage & File Sizing: <br>&emsp; + Apache Parquet & ORC internal structure (row groups, column chunks, predicate pushdown) <br>&emsp; + Solving the "Small Files Problem" (compacting small JSON/CSV files into ~128 MB+ Parquet files) | 17/11/2026 | 17/11/2026 | https://docs.aws.amazon.com/athena/latest/ug/columnar-storage.html |
| 3 | - Study S3 Storage Classes & Lifecycle Automation for Data Lakes: <br>&emsp; + Hot (`S3 Standard`), Warm (`Standard-IA`), and Cold (`Glacier Instant Retrieval`, `Deep Archive`) data tiering <br>&emsp; + Avoiding Lifecycle traps (small-file transition fees, minimum storage durations, incomplete multipart uploads) | 18/11/2026 | 18/11/2026 | https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html |
| 4 | - **Practice (Data Lake Tiering & Compaction):** <br>&emsp; + Configure S3 Lifecycle rules transitioning `bronze/` objects after 30 days and aborting incomplete multipart uploads after 7 days <br>&emsp; + Write a Python `pyarrow`/`pandas` script to convert raw CSV/JSON records into partitioned Snappy-compressed Parquet | 19/11/2026 | 19/11/2026 | https://aws.amazon.com/blogs/storage/ |
| 5 | - Study Transactional Data Lakes (Apache Iceberg on AWS): <br>&emsp; + ACID transactions, schema evolution, partition evolution, and time-travel queries on Amazon S3 | 20/11/2026 | 20/11/2026 | https://docs.aws.amazon.com/athena/latest/ug/querying-iceberg.html |
| 6 | - **Practice (Iceberg Table Operations):** <br>&emsp; + Create an Apache Iceberg table backed by S3 and test `INSERT`, `UPDATE`, `MERGE INTO`, and time-travel reads | 21/11/2026 | 21/11/2026 | https://docs.aws.amazon.com/athena/latest/ug/querying-iceberg.html |

### Week 7 Achievements:

- Designed a multi-zone Medallion Data Lake structure on Amazon S3 with automated Lifecycle transitions and multipart upload cleanup rules.
- Converted raw row-based datasets into partitioned Apache Parquet files, achieving substantial storage compression and read efficiency.
- Explored transactional Data Lake capabilities using Apache Iceberg on AWS to support row-level updates and schema evolution.