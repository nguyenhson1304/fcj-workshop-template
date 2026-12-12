---
title: "Build Gold Star Schema & Marts"
date: 2026-12-11
weight: 5
chapter: false
pre: "<b>5.4.5.</b>"
---

With the cleansed Silver layer in place, you will build the Gold dimensional Star Schema and pre-aggregated business marts in laplaptech_gold to power self-service BI dashboards.

### 1. Verify Gold Configuration in dbt_project.yml

Before running the Gold models, confirm that dbt_project.yml overrides the target schema and S3 bucket for models/gold/ so Gold tables materialize as Apache Iceberg + Parquet inside s3://laplaptech-gold/ and register under laplaptech_gold:

```yaml
models:
  laplaptech:
    silver:
      +materialized: table
      +schema: laplaptech_silver
      +table_type: iceberg
      +format: parquet
    gold:
      +materialized: table
      +schema: laplaptech_gold
      +table_type: iceberg
      +format: parquet
      +s3_data_dir: s3://laplaptech-gold/
```



### 2. Review the 7-Table Gold Star Schema Architecture

The models in laplaptech/models/gold/ are structured into three analytical tiers:

- **Conformed Dimensions:**
  - **dim_date:** Calendar dimension spanning 2020-01-01 to 2030-12-31 with year, quarter, month, week_of_year, day_of_week, and is_weekend attributes.
  - **dim_laptop:** Master product dimension denormalizing laptop_model with OEM brand, CPU model/brand, GPU model/brand, derived product_segment (Gaming, Workstation, Ultraportable, Standard), total_carry_weight, and has_active_benchmark flags.
- **Core Fact Tables:**
  - **fact_laptop_benchmark:** Active lab benchmark runs enriched with pre-computed KPIs including office_battery_hours, office_battery_min_per_whr (battery efficiency), gb6_multicore_battery_retention_pct (AC vs. DC unplugged performance retention), and gb6_multicore_per_kg (power-to-weight ratio).
  - **fact_user_events:** Deduplicated clickstream event fact table linked to dim_laptop and dim_date, including ingestion_latency_seconds and authenticated vs. guest flags.
- **Pre-Aggregated Business Marts:**
  - **mart_laptop_demand_vs_benchmark:** Combines human pageviews, comparison selections, and benchmark coverage to assign each laptop a testing_priority_tier for editorial lab planning.
  - **mart_user_sessions:** Session-level engagement and funnel aggregation (session duration, distinct laptops viewed, search/compare conversion flags).
  - **mart_search_intent:** Uses window functions (LEAD) to collapse rapid autocomplete keystroke prefixes into final search queries and tracks downstream device click-through rates.

### 3. Materialize Gold Models

Execute dbt to build all seven Gold Apache Iceberg tables in s3://laplaptech-gold/:

```powershell
dbt run --select gold
```

Confirm that all seven models complete with **OK created sql table model** in laplaptech_gold.

![dbt Run Gold Execution Output](/images/5-Workshop/5.4-Lab-guide/5.4.5-gold-dbt/dbt-run-gold.png)

### 4. Generate and Inspect the Interactive Lineage Graph

Compile the project metadata catalog and serve the interactive dbt documentation site locally:

```powershell
dbt docs generate
dbt docs serve
```

Open http://localhost:8080 in your browser and click the blue **Lineage Graph** icon in the bottom-right corner to inspect the complete Bronze → Silver → Gold dependency DAG. Press Ctrl + C in the terminal when finished inspecting.

**[Image Placeholder 5.4.5: Interactive dbt Lineage Graph]**

![dbt Run Gold Execution Output](/images/5-Workshop/5.4-Lab-guide/5.4.5-gold-dbt/lineage-graph.png)