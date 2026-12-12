---
title: "Hướng dẫn thực hành từng bước"
date: 2026-12-11
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

Trong phần này, bạn sẽ triển khai và chạy toàn bộ LaplapTech Serverless Data Lakehouse theo từng bước — từ cung cấp hạ tầng AWS bằng Terraform đến trực quan hóa thông tin Star Schema Gold trong Metabase.

#### Các bước thực hành

1. [Cung cấp hạ tầng AWS bằng Terraform](5.4.1-terraform-infra/)
2. [Nạp bù lịch sử và tiếp nhận dữ liệu hằng ngày](5.4.2-bronze-ingestion/)
3. [Khám phá schema bằng AWS Glue Crawler](5.4.3-glue-catalog/)
4. [Xây dựng bảng Silver Iceberg bằng dbt](5.4.4-silver-dbt/)
5. [Xây dựng Gold Star Schema và Marts](5.4.5-gold-dbt/)
6. [Tự động hóa CI/CD bằng GitHub Actions](5.4.6-cicd-automation/)
7. [Triển khai BI Dashboard bằng Metabase](5.4.7-metabase-bi/)