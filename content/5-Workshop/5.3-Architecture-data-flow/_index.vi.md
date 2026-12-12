---
title: "Kiến trúc và luồng dữ liệu"
date: 2026-12-11
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

Nền tảng Cloud Data Lakehouse LaplapTech tách biệt lớp lưu trữ, metadata và compute trên mạng AWS Multi-AZ an toàn cùng Lakehouse Medallion ba tầng (Bronze, Silver, Gold).

> **[Vị trí ảnh 5.3.1: Sơ đồ kiến trúc AWS Serverless Lakehouse từ đầu đến cuối]**
![Kiến trúc AWS Serverless Lakehouse từ đầu đến cuối](/images/5-Workshop/5.3-Architecture-data-flow/system.png)

#### 1. Lớp mạng và bảo mật VPC Multi-AZ
* **Virtual Private Cloud:** Triển khai trên hai Availability Zone (us-east-1a và us-east-1b), CIDR 10.0.0.0/16, hai public subnet (10.0.1.0/24, 10.0.2.0/24) và hai private subnet (10.0.11.0/24, 10.0.12.0/24).
* **Kết nối outbound (NAT Gateway):** Worker tiếp nhận AWS Lambda chạy trong private subnet và định tuyến HTTPS outbound qua một NAT Gateway ở Public Subnet 1 để truy vấn máy chủ ClickHouse bên ngoài.
* **Lưu lượng riêng tư đến S3 (Gateway VPC Endpoint):** AWS Gateway VPC Endpoint định tuyến toàn bộ traffic Lambda đến S3 trong mạng backbone AWS, tránh phí xử lý dữ liệu của NAT Gateway.
* **Bảo mật thông tin xác thực (AWS Secrets Manager):** Thông tin database được lưu trong Secrets Manager (laplaptech/clickhouse-credentials) và truy xuất động trong thời gian chạy.

#### 2. Luồng tiếp nhận và lập catalog tự động
1. **Kích hoạt:** Amazon EventBridge chạy quy tắc cron hằng ngày lúc 17:00 UTC (00:00 UTC+7).
2. **Điều phối:** AWS Step Functions (laplaptech-ingestion-pipeline) gọi AWS Lambda function (laplaptech-clickhouse-ingest).
3. **Trích xuất kết hợp:** Lambda lấy snapshot hằng ngày đầy đủ của 5 bảng tham chiếu/benchmark nhỏ hơn và cửa sổ tăng dần 24 giờ của user_event_tracking, ghi file NDJSON nén Gzip vào s3://laplaptech-bronze/{table}/year=YYYY/month=MM/day=DD/.
4. **Khám phá schema:** Khi Lambda chạy thành công, Step Functions kích hoạt AWS Glue Crawler (laplaptech-bronze-crawler) và thăm dò đến khi trạng thái là READY, sau đó đăng ký schema và phân vùng ngày kiểu Hive trong Glue database laplaptech_bronze.

#### 3. Luồng chuyển đổi, chất lượng dữ liệu và Gold Star Schema
* **Tầng Silver (laplaptech_silver):** Được kích hoạt bằng GitHub Actions lúc 17:15 UTC (00:15 UTC+7), dbt-athena đọc từ laplaptech_bronze, loại trùng snapshot bằng window function, làm phẳng payload JSON event_data và device, lọc bot traffic và tạo 6 bảng Apache Iceberg + Parquet nén Snappy trong s3://laplaptech-silver/.
* **Tầng Gold (laplaptech_gold):** dbt xây Star Schema chiều gồm 7 bảng và lớp business mart tại s3://laplaptech-gold/: 2 dimension (dim_laptop, dim_date), 2 fact (fact_laptop_benchmark, fact_user_events) và 3 analytical mart (mart_laptop_demand_vs_benchmark, mart_user_sessions, mart_search_intent), được xác thực bằng 127 bài kiểm tra dbt tự động.

> **[Vị trí ảnh 5.3.2: Gold Star Schema theo chiều và dbt Lineage DAG]**
![Gold Star Schema theo chiều và dbt Lineage DAG](/images/5-Workshop/5.3-Architecture-data-flow/lineage-graph.png)