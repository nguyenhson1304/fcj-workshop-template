---
title: "Blog 3"
date: 2026-11-29
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# Observability and Fault Tolerance in Serverless Data Pipelines

Event-driven serverless pipelines on AWS—where **Amazon S3** uploads trigger **AWS Lambda** or **AWS Glue** transformations—run smoothly with clean test data, but real-world production feeds frequently contain malformed schemas, missing fields, or transient connection timeouts. Without proper orchestration and monitoring, pipelines suffer from silent failures and unrecoverable data drops.

### Key Points Covered

- **Risks of Direct Event Triggers:**
  - **Default Asynchronous Retry Limits:** When S3 invokes Lambda asynchronously, failed executions are retried up to two times and then discarded permanently unless an on-failure destination is configured.
  - **Fragmented Multi-Step Chaining:** Chaining multiple independent S3-to-Lambda triggers makes it difficult to trace where a multi-stage ETL pipeline stalled or to replay only the failed step.
- **Designing Fault-Tolerant Orchestration:**
  - **Isolate Failed Events with Dead-Letter Queues (DLQs):** Attach an SQS DLQ or failure destination to asynchronous invocations so failed payloads are preserved for inspection and replay rather than dropped.
  - **Centralize Workflows with AWS Step Functions:** Coordinate multi-stage pipelines (Ingestion $\rightarrow$ Validation $\rightarrow$ Glue ETL $\rightarrow$ Catalog Update) using state machines with per-step exponential backoff retries, `Catch` error routing, and visual execution tracking.
  - **Route Events Flexibly with Amazon EventBridge:** Forward S3 events to EventBridge for fine-grained prefix/suffix filtering and multi-target fan-out (e.g., triggering both ETL orchestration and audit logging).
- **Proactive Monitoring & Automated Alerting:**
  - **Centralized Logging:** Enforce structured logging with explicit retention policies in **Amazon CloudWatch Logs** across Lambda, Glue, and Step Functions.
  - **Automated Failure Notifications:** Configure **CloudWatch Alarms** on key failure metrics (`Errors`, `ExecutionsFailed`, and DLQ message visibility) connected to **Amazon SNS** to alert engineers immediately when anomalies occur.

### Post Link & References

- **Facebook Group Post:** [View Blog 3 on AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj)
![Proof of Blog 3 posted in AWS Study Group](/images/3-blogposted/03.png)
- **Official AWS References:**
  - [Error Handling and Automatic Retries in AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/invocation-retries.html)
  - [Error Handling in AWS Step Functions](https://docs.aws.amazon.com/step-functions/latest/dg/concepts-error-handling.html)
  - [Using Amazon EventBridge with Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/EventBridge.html)
  - [Using Amazon CloudWatch Alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html)