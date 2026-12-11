---
title: "Run Historical Backfill & Daily Ingestion"
date: 2026-12-11
weight: 2
chapter: false
pre: "<b>5.4.2.</b>"
---

With the Bronze S3 bucket, Lambda worker, and Step Functions state machine deployed, you will load historical clickstream records into S3 and trigger the orchestrated daily ingestion workflow.

### 1. Understand the Hybrid Ingestion Strategy

The ingestion worker (infrastructure/src/ingest.py) uses two extraction patterns tailored to the source data characteristics:

- **Full Daily Snapshots (5 Catalog & Benchmark Tables):** Extracts complete snapshots of brand, cpu_model, gpu_model, laptop_model, and laptop_benchmark_result into s3://laplaptech-bronze/{table}/year=YYYY/month=MM/day=DD/{table}.json.gz.
- **24-Hour Incremental Windows (Clickstream Table):** Filters user_event_tracking using elton_created_at for the preceding UTC day to avoid scanning the entire historical log table during daily runs.

### 2. Run Historical Clickstream Backfill

To populate historical clickstream data across prior months before relying on daily incremental runs, execute the local backfill utility from the repository root:

```powershell
cd ..
python infrastructure/src/backfill_events.py
```

The script groups historical records by UTC event date, compresses each daily batch using Gzipped NDJSON (.json.gz), and uploads files directly into Hive-style partition paths (s3://laplaptech-bronze/user_event_tracking/year=YYYY/month=MM/day=DD/).

**[Image Placeholder 5.4.2-A: Historical Backfill Terminal Progress]**

*Insert a screenshot of the terminal showing backfill_events.py uploading daily Gzipped NDJSON partitions to s3://laplaptech-bronze/.*

### 3. Trigger the Daily Ingestion Pipeline in AWS Step Functions

1. Sign in to the **AWS Management Console**, confirm your region is set to **us-east-1**, and open **AWS Step Functions**.
2. Click **State machines** on the left navigation menu and select **laplaptech-ingestion-pipeline**.
3. Click **Start execution**, keep the default empty JSON input ({}), and click **Start execution**.
4. Monitor the visual state machine graph as execution flows through:
   - **RunClickHouseIngest:** Invokes the Lambda function inside the private VPC subnet to extract the six source tables into s3://laplaptech-bronze/.
   - **StartBronzeCrawler:** Triggers laplaptech-bronze-crawler to scan new S3 prefixes.
   - **WaitForCrawler & CheckCrawlerStatus:** Polls the crawler status every 20 seconds until state transitions from RUNNING to READY.
   - **PipelineSucceeded:** Completes the workflow with status Succeeded.

**[Image Placeholder 5.4.2-B: AWS Step Functions Execution Graph]**

*Insert a screenshot of the AWS Step Functions execution graph showing all states in green (Succeeded).*