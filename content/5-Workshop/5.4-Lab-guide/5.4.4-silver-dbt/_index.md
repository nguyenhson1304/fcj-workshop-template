---
title: "Build Silver Iceberg Tables with dbt"
date: 2026-12-11
weight: 4
chapter: false
pre: "<b>5.4.4.</b>"
---

In this step, you will configure dbt-athena and execute the Silver transformation layer to cleanse raw Bronze logs, parse semi-structured JSON payloads, deduplicate snapshot records, and materialize Apache Iceberg tables in s3://laplaptech-silver/.

### 1. Configure Local dbt Profile and Verify Connection

Ensure your local dbt profile file (~/.dbt/profiles.yml) is configured to target Amazon Athena and the laplaptech-workgroup. Note that s3_data_naming is set to schema_table_unique because Apache Iceberg table swaps require unique UUID locations in S3:

```yaml
laplaptech:
  target: dev
  outputs:
    dev:
      type: athena
      s3_staging_dir: s3://laplaptech-gold/athena-query-results/
      s3_data_dir: s3://laplaptech-silver/
      s3_data_naming: schema_table_unique
      region_name: us-east-1
      schema: laplaptech_silver
      database: awsdatacatalog
      work_group: laplaptech-workgroup
      threads: 4
```

Verify that macros/generate_schema_name.sql is present in your dbt project so custom schema names (laplaptech_silver and laplaptech_gold) do not double-prefix, then test connectivity from the laplaptech/ dbt directory:

```powershell
cd laplaptech
dbt debug
```

Confirm that the output ends with **All checks passed!**.

![dbt debug checks](/images/5-Workshop/5.4-Lab-guide/5.4.4-silver-dbt/dbt-debug.png)

### 2. Review Silver Layer Modeling Logic

The Silver models located in laplaptech/models/silver/ preserve a 1:1 grain with the six source entities while materializing them as **Apache Iceberg** tables backed by **Snappy-compressed Parquet**:

- **Snapshot Deduplication (brand, cpu_model, gpu_model, laptop_model, laptop_benchmark_result):** Applies ROW_NUMBER() window functions partitioned by primary key to retain only the latest record per entity across daily snapshots.
- **Hardware Attribute Standardization (laptop_model):** Parses numeric wattages from text strings into cpu_tdp_w and gpu_tdp_w (DECIMAL(10, 2)).
- **Clickstream JSON Flattening & Incremental Upsert (user_event_tracking):** Extracts nested keys from event_data (page_name, target_laptop_model_id, page_url, referrer_url, pagination_page, trimmed/lowercased search_keyword, comparison_device_ids) and device (os_name, os_version, client_device_category, user_agent), converts Unix epoch timestamps to TIMESTAMP, flags crawlers (is_bot), and runs an incremental Apache Iceberg MERGE keyed on event_id.

### 3. Materialize Silver Models

Run dbt to build all six Silver Iceberg tables:

```powershell
dbt run --select silver
```

Confirm that all six models complete with **OK created sql table model** (and **OK created sql incremental model** for user_event_tracking) in laplaptech_silver.

**[Image Placeholder 5.4.4: dbt Run Silver Execution Output]**

![dbt Run Silver Execution Output](/images/5-Workshop/5.4-Lab-guide/5.4.4-silver-dbt/dbt-run-silver.png)