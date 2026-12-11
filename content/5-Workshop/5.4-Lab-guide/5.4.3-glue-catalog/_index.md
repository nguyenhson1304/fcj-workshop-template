---
title: "Discover Schemas with AWS Glue Crawler"
date: 2026-12-11
weight: 3
chapter: false
pre: "<b>5.4.3.</b>"
---

After Step Functions finishes running laplaptech-bronze-crawler, verify that all six raw datasets and their Hive-style date partitions are registered in the AWS Glue Data Catalog and queryable via Amazon Athena.

### 1. Inspect Registered Tables in AWS Glue

1. Open the **AWS Glue** console in **us-east-1** and select **Data Catalog** → **Databases** → **laplaptech_bronze**.
2. Confirm that the crawler created all six external tables:
   - brand
   - cpu_model
   - gpu_model
   - laptop_model
   - laptop_benchmark_result
   - user_event_tracking
3. Click on **user_event_tracking** and inspect the **Schema** tab to confirm inferred column names and data types (including string fields for nested JSON columns event_data and device, plus partition keys year, month, and day).
4. Switch to the **Partitions** tab to verify that every ingested UTC date folder is automatically mapped as a queryable partition.

**[Image Placeholder 5.4.3-A: AWS Glue Data Catalog Bronze Tables]**

*Insert a screenshot of the laplaptech_bronze database in AWS Glue showing all six discovered tables.*

### 2. Validate Raw Bronze Data in Amazon Athena

1. Open the **Amazon Athena** console in **us-east-1** and click **Query editor**.
2. In the top-right **Workgroup** dropdown, select **laplaptech-workgroup** so query results write to s3://laplaptech-gold/athena-query-results/.
3. Select **laplaptech_bronze** from the **Database** dropdown on the left panel.
4. Run a validation query to verify partition pruning and record counts:

```sql
SELECT
    year,
    month,
    event_name,
    COUNT(*) AS raw_event_count
FROM laplaptech_bronze.user_event_tracking
GROUP BY year, month, event_name
ORDER BY year DESC, month DESC, raw_event_count DESC
LIMIT 15;
```

Confirm that Athena returns results in seconds without errors.

**[Image Placeholder 5.4.3-B: Amazon Athena Bronze Validation Query]**

*Insert a screenshot of the Amazon Athena Query Editor showing successful query execution against laplaptech_bronze.user_event_tracking.*