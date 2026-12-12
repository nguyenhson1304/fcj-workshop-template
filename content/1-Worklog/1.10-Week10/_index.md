---
title: "Week 10 Worklog"
date: 2026-12-07
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives:

- Understand real-time streaming vs. micro-batch ingestion paradigms in Data Engineering
- Master **Amazon Kinesis Data Streams** (Shards, Partition Keys, Provisioned vs. On-Demand mode, Retention)
- Master **Amazon Data Firehose** (Buffering hints, inline Lambda transformation, automatic Parquet conversion, S3/Redshift delivery)
- Explore **Amazon MSK (Managed Streaming for Apache Kafka)** use cases and trade-offs

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 1 | - Study Streaming Fundamentals & Amazon Kinesis Data Streams: <br>&emsp; + Producers, Consumers, Shards, Throughput limits & Partition Key design (avoiding Hot Shards) <br>&emsp; + On-Demand vs. Provisioned capacity modes & Enhanced Fan-Out | 07/12/2026 | 07/12/2026 | https://docs.aws.amazon.com/streams/latest/dev/introduction.html |
| 2 | - Study Amazon Data Firehose: <br>&emsp; + Zero-administration near-real-time delivery to S3, Redshift, and OpenSearch <br>&emsp; + Buffer Size vs. Buffer Interval tuning, dynamic partitioning, and on-the-fly JSON-to-Parquet conversion | 08/12/2026 | 08/12/2026 | https://docs.aws.amazon.com/firehose/latest/dev/what-is-this-service.html |
| 3 | - **Practice (Streaming Producer & Firehose Pipeline):** <br>&emsp; + Write a Python producer using `boto3` to stream simulated clickstream/IoT JSON events <br>&emsp; + Configure Amazon Data Firehose to buffer, transform via Lambda, and deliver partitioned Parquet files to S3 | 09/12/2026 | 09/12/2026 | https://docs.aws.amazon.com/firehose/latest/dev/basic-create.html |
| 4 | - Study Stream Processing & Real-Time Analytics: <br>&emsp; + Consuming Kinesis streams with AWS Lambda (Event Source Mapping, batch window, bisect-on-error) <br>&emsp; + Amazon Managed Service for Apache Flink (real-time tumbling/sliding window aggregations) | 10/12/2026 | 10/12/2026 | https://docs.aws.amazon.com/lambda/latest/dg/with-kinesis.html |
| 5 | - Compare Streaming Services on AWS: <br>&emsp; + Amazon Kinesis Data Streams vs. Amazon Data Firehose vs. Amazon MSK (Apache Kafka) | 11/12/2026 | 11/12/2026 | https://aws.amazon.com/streaming-data/ |
| 6 | - **Practice (Stream Monitoring & Cleanup):** <br>&emsp; + Monitor `IncomingRecords`, `WriteProvisionedThroughputExceeded`, and Firehose delivery freshness in CloudWatch <br>&emsp; + Delete Kinesis streams and Firehose delivery streams after testing | 12/12/2026 | 12/12/2026 | https://docs.aws.amazon.com/firehose/latest/dev/monitoring.html |

### Week 10 Achievements:

- Understood shard capacity planning, partition key distribution, and fault-tolerant stream consumption in Amazon Kinesis.
- Built an end-to-end streaming ingestion pipeline using a Python `boto3` producer and Amazon Data Firehose with automatic Parquet conversion into S3.
- Learned how to monitor streaming lag and throughput metrics in CloudWatch and compare Kinesis, Firehose, and Amazon MSK architectures.