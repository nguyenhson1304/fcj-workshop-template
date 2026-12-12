---
title: "Week 12 Worklog"
date: 2026-12-21
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Week 12 Objectives:

- Orchestrate complex, multi-step Data Engineering workflows using **AWS Step Functions** and **Amazon MWAA (Managed Workflows for Apache Airflow)**
- Understand centralized Data Lake governance and fine-grained access control with **AWS Lake Formation**
- Consolidate Data Engineering **FinOps** (cost estimation, cost allocation tags, and Well-Architected Data Analytics Lens)
- Complete final internship review, bilingual documentation checks, and AWS account clean-up verification

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 1 | - Study Data Pipeline Orchestration on AWS: <br>&emsp; + AWS Step Functions (Standard vs. Express workflows, `Retry`, `Catch`, parallel branches, SDK integrations for Glue/Athena) <br>&emsp; + Overview of Amazon MWAA (Managed Apache Airflow DAGs) vs. Step Functions | 21/12/2026 | 21/12/2026 | https://docs.aws.amazon.com/step-functions/latest/dg/concepts-error-handling.html |
| 2 | - **Practice (Step Functions ETL State Machine):** <br>&emsp; + Build a Step Functions State Machine orchestrating Data Ingestion -> Glue Crawler -> Glue ETL Job -> SNS Alert on failure <br>&emsp; + Simulate a task failure to verify automated retry and SNS error notification | 23/12/2026 | 23/12/2026 | https://docs.aws.amazon.com/step-functions/latest/dg/connect-glue.html |
| 3 | - Study Data Governance & Security with AWS Lake Formation: <br>&emsp; + Centralized permissions model (table, column, and row-level security across Athena, Glue, and Redshift) <br>&emsp; + Data lineage, tagging (LF-Tags), and cross-account data sharing | 25/12/2026 | 25/12/2026 | https://docs.aws.amazon.com/lake-formation/latest/dg/what-is-lake-formation.html |
| 4 | - Study AWS Well-Architected Data Analytics Lens & FinOps: <br>&emsp; + Reviewing data pipelines across Operational Excellence, Security, Reliability, Performance, and Cost Optimization <br>&emsp; + Cost Allocation Tags, AWS Pricing Calculator, and AWS Cost Anomaly Detection | 28/12/2026 | 28/12/2026 | https://docs.aws.amazon.com/wellarchitected/latest/analytics-lens/analytics-lens.html |
| 5 | - Final Bilingual Documentation & Repository Verification: <br>&emsp; + Verify English and Vietnamese Markdown files, Hugo build, and GitHub Pages deployment <br>&emsp; + Audit all AWS regions in Cost Explorer & Billing Dashboard to ensure zero active billable resources | 30/12/2026 | 30/12/2026 | https://workshop-sample.awsfcaj.com/ |
| 6 | - Internship Wrap-up & Final Presentation: <br>&emsp; + Deliver final presentation and complete FCAJ internship wrap-up | 01/01/2027 | 01/01/2027 | https://cloudjourney.awsfcaj.com/ |

### Week 12 Achievements:

- Completed the 12-week learning curriculum spanning **AWS Cloud Foundations (Weeks 1–6)** and **AWS Data Engineering & Analytics (Weeks 7–12)**.
- Built a fault-tolerant orchestration workflow with AWS Step Functions integrating Glue jobs, error catching, and SNS alerts.
- Mastered fine-grained Data Lake governance concepts in AWS Lake Formation and Well-Architected FinOps principles for production data platforms.
- Verified complete AWS resource clean-up across all lab regions and finalized the bilingual Hugo documentation site.