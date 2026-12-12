---
title: "Deploy BI Dashboards with Metabase"
date: 2026-12-11
weight: 7
chapter: false
pre: "<b>5.4.7.</b>"
---

In the final implementation step, you will launch a self-hosted Metabase BI instance via Docker Compose, connect it to the laplaptech_gold schema in Amazon Athena, and build interactive executive dashboards.

### 1. Start the Local Metabase Service

Return to the repository root directory where docker-compose.yml is located and launch the container in detached mode:

```powershell
cd ..
docker compose up -d
```

Wait approximately 45 seconds for the Metabase server to initialize, then navigate to http://localhost:3000 in your browser and complete the initial admin account setup.

### 2. Connect Metabase to Amazon Athena (laplaptech_gold)

1. Click the **Settings gear icon** in the top-right corner → **Admin settings** → **Databases** → **Add database**.
2. Fill in the connection parameters:
   - **Database type:** Amazon Athena
   - **Display name:** LaplapTech Gold
   - **Region:** us-east-1
   - **Workgroup:** laplaptech-workgroup
   - **S3 staging directory:** s3://laplaptech-gold/athena-query-results/
   - **Catalog:** AwsDataCatalog
   - **AWS Access Key ID:** Your IAM Access Key ID
   - **AWS Secret Access Key:** Your IAM Secret Access Key
   - **Schemas:** Select **Only these...** and enter laplaptech_gold
3. Click **Save** and wait for Metabase to sync the seven Gold tables.

**[Image Placeholder 5.4.7-A: Metabase Amazon Athena Database Connection]**

![Metabase Amazon Athena Database Connection](/images/5-Workshop/5.4-Lab-guide/5.4.7-metabase-bi/add-athena.png)

### 3. Build Analytical Dashboards

Create two interactive dashboards inside **Our analytics**:

- **Dashboard 1 — Product Demand & Benchmark Coverage:**
  - Queries mart_laptop_demand_vs_benchmark and dim_laptop to highlight overall benchmark coverage (percentage of active catalog models tested), rank top unbenchmarked laptops by user pageviews and comparison selections, and break down demand by OEM brand and product segment.
- **Dashboard 2 — User Discovery Funnel & Search Intent:**
  - Queries mart_user_sessions and mart_search_intent to display human vs. bot traffic share, visualize the 4-stage user discovery funnel (Session → Search → Device Detail View → Comparison), compare Desktop vs. Mobile engagement, and identify high-volume search queries with low click-through rates.

**[Image Placeholder 5.4.7-B: Metabase Executive Analytics Dashboards]**

![Metabase Amazon Athena Database Connection](/images/5-Workshop/5.4-Lab-guide/5.4.7-metabase-bi/dashboard-01.png)

![Metabase Amazon Athena Database Connection](/images/5-Workshop/5.4-Lab-guide/5.4.7-metabase-bi/dashboard-02.png)
