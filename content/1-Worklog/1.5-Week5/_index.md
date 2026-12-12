---
title: "Week 5 Worklog"
date: 2026-11-02
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives:

- Understand Serverless computing paradigms and AWS Lambda internals (Execution Roles, Layers, Cold Starts, Concurrency)
- Build RESTful/HTTP APIs with Amazon API Gateway
- Decouple distributed workloads using Amazon SQS, Dead-Letter Queues (DLQs), Amazon SNS, and Amazon EventBridge

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 1 | - Study AWS Lambda architecture: <br>&emsp; + Invocation models (Synchronous, Asynchronous, Event Source Mapping) <br>&emsp; + Lambda Execution Roles, Environment Variables, Layers & Timeout/Memory tuning | 02/11/2026 | 02/11/2026 | https://cloudjourney.awsfcaj.com/ |
| 2 | - **Practice (Event-Driven Lambda):** <br>&emsp; + Build a Python Lambda function triggered automatically on S3 object upload (`s3:ObjectCreated:*`) <br>&emsp; + Package external Python libraries into a reusable Lambda Layer | 03/11/2026 | 03/11/2026 | https://cloudjourney.awsfcaj.com/ |
| 3 | - Study Amazon API Gateway: <br>&emsp; + REST APIs vs. HTTP APIs <br>&emsp; + Lambda Proxy Integration, Request Validation, Throttling & CORS | 04/11/2026 | 04/11/2026 | https://cloudjourney.awsfcaj.com/ |
| 4 | - **Practice (Serverless CRUD API):** <br>&emsp; + Expose Lambda functions behind Amazon API Gateway backed by DynamoDB <br>&emsp; + Test API endpoints using `curl` and Postman | 05/11/2026 | 05/11/2026 | https://cloudjourney.awsfcaj.com/ |
| 5 | - Study Messaging & Event Routing: <br>&emsp; + Amazon SQS (Standard vs. FIFO, Visibility Timeout, Dead-Letter Queues) <br>&emsp; + Amazon SNS (Pub/Sub fan-out) & Amazon EventBridge | 06/11/2026 | 06/11/2026 | https://cloudjourney.awsfcaj.com/ |
| 6 | - **Practice (Fault-Tolerant Event Pipeline):** <br>&emsp; + Build an SNS -> SQS -> Lambda fan-out architecture with a Dead-Letter Queue (DLQ) for failed records <br>&emsp; + Route S3 events through Amazon EventBridge for rule-based filtering | 07/11/2026 | 07/11/2026 | https://cloudjourney.awsfcaj.com/ |

### Week 5 Achievements:

- Built event-driven Python Lambda functions triggered automatically by S3 file uploads and packaged dependencies via Lambda Layers.
- Deployed a serverless REST API using Amazon API Gateway, Lambda, and DynamoDB.
- Implemented decoupled messaging architectures with SQS Dead-Letter Queues and EventBridge rules to prevent silent data loss on processing failures.