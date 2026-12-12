---
title: "Workshop"
date: 2026-12-11
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

# Xây dựng Serverless Data Lakehouse LaplapTech trên AWS

#### Tổng quan

Các nền tảng phân tích hiện đại cần pipeline đáng tin cậy, tiết kiệm chi phí để chuyển danh mục giao dịch thô và log clickstream bán cấu trúc thành mô hình nghiệp vụ sạch, sẵn sàng truy vấn mà không cần quản lý các cụm máy chủ lớn.

Trong workshop thực hành này, bạn sẽ xây dựng, tự động hóa, kiểm thử và gỡ bỏ một **Medallion Data Lakehouse (Bronze, Silver, Gold)** hoàn chỉnh trên AWS bằng **Terraform**, **AWS Lambda**, **AWS Step Functions**, **AWS Glue**, **Amazon Athena**, **dbt (dbt-athena)** với **Apache Iceberg**, **GitHub Actions** và **Metabase**.

Bạn sẽ triển khai bốn giai đoạn cốt lõi trong vòng đời dữ liệu:
+ **Tầng Bronze (Tiếp nhận và lập catalog)** - Trích xuất snapshot danh mục phần cứng đã chuẩn hóa và log clickstream lưu lượng lớn từ cơ sở dữ liệu ClickHouse bên ngoài vào Amazon S3 bằng AWS Lambda trong VPC Multi-AZ; điều phối bằng EventBridge và Step Functions, lập catalog bằng AWS Glue.
+ **Tầng Silver (Làm sạch và chuẩn hóa Iceberg)** - Loại trùng snapshot hằng ngày, làm phẳng payload telemetry JSON lồng nhau và tạo các bảng Apache Iceberg + Parquet bằng dbt-athena.
+ **Tầng Gold (Star Schema và Business Mart)** - Xây dựng dimension dùng chung, fact table cốt lõi và business mart tổng hợp sẵn để phân tích hiệu quả benchmark phần cứng, khoảng trống kiểm thử và ý định tìm kiếm của người dùng.
+ **Tự động hóa, BI và dọn dẹp** - Tự động chạy build hằng ngày cùng hơn 127 bài kiểm tra chất lượng dữ liệu bằng GitHub Actions, trực quan hóa KPI trong Metabase và gỡ bỏ toàn bộ tài nguyên cloud bằng Terraform.

#### Nội dung

1. [Tổng quan Workshop](5.1-Workshop-overview/)
2. [Điều kiện tiên quyết](5.2-Prerequiste/)
3. [Kiến trúc và luồng dữ liệu](5.3-Architecture-data-flow/)
4. [Hướng dẫn thực hành từng bước](5.4-Lab-guide/)
5. [Kiểm thử và xác thực](5.5-Testing-validation/)
6. [Dọn dẹp](5.6-Cleanup/)
7. [Demo sản phẩm và sản phẩm bàn giao](5.7-Demo/)
