---
title: "Tổng quan Workshop"
date: 2026-12-11
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

# 5.1. Tổng quan Workshop

Phần này trình bày mục tiêu học tập, đối tượng tham gia, thời lượng ước tính và lộ trình Lakehouse Medallion bốn giai đoạn của workshop **Nền tảng Cloud Data Lakehouse LaplapTech**.

#### 5.1.1. Mục tiêu Workshop và kiến thức đạt được

Sau khi hoàn thành lab thực hành này, bạn sẽ xây dựng và xác thực bốn năng lực Data Engineering cốt lõi trên AWS:

+ **Infrastructure as Code (IaC) trên AWS:** Cung cấp VPC Multi-AZ an toàn, private subnet, S3 Gateway VPC Endpoint, AWS Secrets Manager, AWS Lambda, AWS Step Functions, Amazon EventBridge, AWS Glue Data Catalog và Amazon Athena bằng các cấu hình Terraform dạng module.
+ **Tiếp nhận serverless và lưu trữ Medallion:** Triển khai phương thức trích xuất kết hợp — snapshot đầy đủ hằng ngày cho các dimension phần cứng đã chuẩn hóa và trích xuất tăng dần trong 24 giờ cho log clickstream lưu lượng lớn — lưu dưới dạng NDJSON nén Gzip trong Amazon S3.
+ **Mô hình hóa Lakehouse với Apache Iceberg và dbt-athena:** Làm sạch log thô, làm phẳng thuộc tính JSON lồng nhau (event_data và device), áp dụng thao tác MERGE upsert idempotent và xây dựng Star Schema chiều gồm 7 bảng cùng lớp business mart dựa trên Parquet nén Snappy và Apache Iceberg.
+ **Tự động hóa CI/CD và BI tự phục vụ:** Tự động chạy build dữ liệu hằng ngày và hơn 24 bài kiểm tra chất lượng dữ liệu bằng GitHub Actions; kết nối Metabase với Amazon Athena để trực quan hóa mức độ bao phủ benchmark phần cứng và hành vi tìm kiếm của người dùng.

#### 5.1.2. Đối tượng tham gia và thời lượng ước tính

+ **Đối tượng:** Data Engineer, Analytics Engineer, Cloud Architect và lập trình viên muốn chuyển từ bài tập SQL cục bộ sang kiến trúc AWS Lakehouse production.
+ **Kiến thức nền khuyến nghị:** Có hiểu biết cơ bản về SQL, Python, Git và các khái niệm AWS nền tảng (IAM, S3, VPC).
+ **Thời lượng ước tính:** Tổng cộng khoảng 2,5–3 giờ:
  + **Phần 1 — Điều kiện tiên quyết và cung cấp Terraform:** 30 phút
  + **Phần 2 — Nạp bù lịch sử, tiếp nhận bằng Step Functions và lập catalog Glue:** 45 phút
  + **Phần 3 — Mô hình hóa Apache Iceberg Silver và Gold cùng kiểm thử dữ liệu dbt:** 60 phút
  + **Phần 4 — GitHub Actions CI/CD, Metabase BI và dọn dẹp:** 45 phút

#### 5.1.3. Lộ trình Lab từ đầu đến cuối (Bronze → Silver → Gold → BI)

Workshop lần lượt đi qua bốn giai đoạn kiến trúc:

1. **Giai đoạn 1 — Tầng Bronze (Tiếp nhận dữ liệu thô và lập catalog):** Trích xuất 6 bảng nguồn từ ClickHouse (brand, cpu_model, gpu_model, laptop_model, laptop_benchmark_result, user_event_tracking) vào s3://laplaptech-bronze/ bằng AWS Lambda được EventBridge và Step Functions điều phối; sau đó đăng ký schema và phân vùng ngày kiểu Hive (year=/month=/day=) trong AWS Glue Data Catalog.
2. **Giai đoạn 2 — Tầng Silver (Làm sạch và chuẩn hóa Iceberg):** Chạy model dbt-athena để loại trùng snapshot, chuẩn hóa kiểu dữ liệu, lọc bot traffic, làm phẳng chuỗi JSON lồng nhau và tạo 6 bảng Apache Iceberg + Parquet trong s3://laplaptech-silver/.
3. **Giai đoạn 3 — Tầng Gold (Star Schema và Business Mart):** Xây dựng 2 dimension dùng chung (dim_laptop, dim_date), 2 fact table cốt lõi (fact_laptop_benchmark, fact_user_events) và 3 analytical mart (mart_laptop_demand_vs_benchmark, mart_user_sessions, mart_search_intent) trong s3://laplaptech-gold/.
4. **Giai đoạn 4 — Cung cấp dữ liệu, tự động hóa và dọn dẹp:** Lên lịch build hằng ngày bằng GitHub Actions, xuất bản dashboard tương tác cho lãnh đạo trong Metabase kết nối với Amazon Athena và chạy terraform destroy để loại bỏ chi phí cloud phát sinh.

> **[Vị trí ảnh 5.1: Sơ đồ lộ trình Workshop và luồng dữ liệu Medallion từ đầu đến cuối]**
![Kiến trúc dữ liệu](/images/5-Workshop/5.1-Workshop-overview/data-architecture.png)
