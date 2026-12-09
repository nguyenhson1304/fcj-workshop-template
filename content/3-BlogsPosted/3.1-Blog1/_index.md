---
title: "Blog 1"
date: 2026-11-23
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# Optimizing Data Lake Storage on Amazon S3: Storage Classes, Lifecycle Policies & Cost Traps

When building a multi-zone Data Lake on **Amazon S3** (`raw/`, `curated/`, `analytics/`), keeping all datasets in the default **S3 Standard** tier becomes expensive as historical logs and database dumps accumulate over time. Based on official AWS documentation, this post analyzes how to align S3 Storage Classes with data access patterns and avoid hidden billing pitfalls.

### Key Points Covered

- **Data Temperature Tiering:** Separating Data Lake objects into **Hot** (0–30 days, actively queried by AWS Glue and Amazon Athena), **Warm** (30–90 days, occasional ad-hoc validation), and **Cold** (90+ days, retained for compliance, auditing, or pipeline reprocessing).
- **Choosing the Right S3 Storage Class:**
  - **S3 Standard:** Millisecond retrieval with zero retrieval fees, ideal for active `curated/` and `analytics/` datasets.
  - **S3 Standard-IA:** Lower storage cost with per-GB retrieval fees and a 30-day minimum storage duration for infrequently accessed historical data.
  - **S3 Glacier Instant Retrieval:** Significant storage savings with millisecond access (90-day minimum duration), well-suited for long-term `raw/` data that may still require immediate Athena queries.
  - **S3 Glacier Deep Archive:** Lowest-cost storage for multi-year compliance archives (12–48 hour restore time, 180-day minimum duration).
  - **S3 Intelligent-Tiering:** Automated tier movement with zero retrieval fees when access patterns are unpredictable.
- **Automating Transitions with S3 Lifecycle Policies:** Applying prefix-based rules to transition `raw/` data to colder tiers after 30 days and automatically expire temporary staging or Athena query result folders after 7 days.
- **Four Billing Traps to Avoid:**
  1. **Small-File Transition Fees:** Transitioning millions of tiny files (<128 KB) incurs per-request transition charges that can exceed storage savings; compact files first or apply minimum object size filters.
  2. **Minimum Storage Duration Penalties:** Deleting objects before their 30-, 90-, or 180-day minimum period results in prorated early-deletion charges.
  3. **Incomplete Multipart Uploads:** Interrupted large uploads leave hidden, billable parts in the bucket unless cleaned up automatically via a 7-day lifecycle abort rule.
  4. **Unmanaged Noncurrent Versions:** Overwriting files in versioned buckets retains old versions indefinitely unless noncurrent expiration rules are configured.

### Post Link & References

- **Facebook Group Post:** [View Blog 1 on AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj) 
![Proof of Blog 1 posted in AWS Study Group](/images/3-blogposted/01.png)
- **Official AWS References:**
  - [Amazon S3 Storage Classes](https://aws.amazon.com/s3/storage-classes/)
  - [Managing Your Storage Lifecycle](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html)
  - [Amazon S3 Pricing](https://aws.amazon.com/s3/pricing/)