---
title: "Week 11 Worklog"
date: 2026-12-14
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives:

- Understand Cloud Data Warehousing architecture with **Amazon Redshift** and **Redshift Serverless**
- Master Redshift physical table design (**Distribution Styles**, **Sort Keys**, and column compression encodings)
- Practice high-speed bulk data loading from S3 (`COPY` command) and Data Lake querying via **Redshift Spectrum**
- Build interactive BI dashboards and KPI visualizations using **Amazon QuickSight**

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 1 | - Study Amazon Redshift Architecture: <br>&emsp; + Leader Node, Compute Nodes, Slices & Massively Parallel Processing (MPP) <br>&emsp; + Provisioned Clusters (RA3 nodes with Managed Storage) vs. **Amazon Redshift Serverless** (RPUs) | 14/12/2026 | 14/12/2026 | https://docs.aws.amazon.com/redshift/latest/mgmt/welcome.html |
| 2 | - Study Redshift Table Optimization: <br>&emsp; + Distribution Styles (`KEY`, `ALL`, `EVEN`, `AUTO`) to minimize inter-node data shuffling <br>&emsp; + Compound vs. Interleaved **Sort Keys** and Zone Maps for block skipping | 15/12/2026 | 15/12/2026 | https://docs.aws.amazon.com/redshift/latest/dg/t_Distributing_data.html |
| 3 | - **Practice (Redshift Serverless & `COPY` Ingestion):** <br>&emsp; + Provision a Redshift Serverless workgroup and namespace <br>&emsp; + Load curated Parquet datasets from S3 into Redshift Star Schema tables using the parallel `COPY` command with an IAM Role | 16/12/2026 | 16/12/2026 | https://docs.aws.amazon.com/redshift/latest/dg/r_COPY.html |
| 4 | - Study Redshift Spectrum & Lakehouse Integration: <br>&emsp; + Querying external S3 Data Lake tables directly from Redshift without loading data <br>&emsp; + `UNLOAD` command for exporting query results back to S3 Parquet | 17/12/2026 | 17/12/2026 | https://docs.aws.amazon.com/redshift/latest/dg/c-getting-started-using-spectrum.html |
| 5 | - Study Business Intelligence with Amazon QuickSight: <br>&emsp; + SPICE in-memory engine vs. Direct Query mode <br>&emsp; + Connecting QuickSight to Amazon Athena and Amazon Redshift | 18/12/2026 | 18/12/2026 | https://docs.aws.amazon.com/quicksight/latest/user/welcome.html |
| 6 | - **Practice (BI Dashboard & Cleanup):** <br>&emsp; + Connect QuickSight to Athena/Redshift Gold tables and build KPI charts and trend visuals <br>&emsp; + Delete Redshift Serverless resources and snapshots to avoid RPU/storage charges | 19/12/2026 | 19/12/2026 | https://docs.aws.amazon.com/quicksight/latest/user/create-a-data-set.html |

### Week 11 Achievements:

- Understood MPP warehousing internals and how Distribution Styles and Sort Keys directly govern query speed in Amazon Redshift.
- Loaded Parquet datasets from S3 into Redshift Serverless using the parallel `COPY` command and queried external Data Lake tables via Redshift Spectrum.
- Built interactive BI dashboards in Amazon QuickSight backed by SPICE and Athena/Redshift datasets.