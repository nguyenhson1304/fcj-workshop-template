---
title: "Điều kiện tiên quyết"
date: 2026-12-11
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

Trước khi bắt đầu triển khai thực hành, hãy đảm bảo bạn có quyền phù hợp trên tài khoản AWS, thông tin xác thực cơ sở dữ liệu nguồn và đã cài đặt các công cụ phát triển cục bộ cần thiết.

#### 1. Tài khoản AWS và quyền IAM
* **Tài khoản AWS và Region:** Tài khoản AWS đang hoạt động, được cấu hình để triển khai tài nguyên tại **us-east-1** (N. Virginia).
* **Quyền của IAM User/Role:** Có quyền quản trị hoặc quyền giới hạn phù hợp để tạo và quản lý Amazon VPC, EC2 (Security Groups, NAT Gateway, VPC Endpoints), Amazon S3, AWS Secrets Manager, AWS Lambda, IAM Roles/Policies, AWS Step Functions, Amazon EventBridge, AWS Glue Data Catalog/Crawlers và Amazon Athena.
* **AWS CLI Profile cục bộ:** Được cấu hình bằng `aws configure` với AWS Access Key ID, Secret Access Key và Region mặc định là us-east-1.

#### 2. Thông tin xác thực cơ sở dữ liệu ClickHouse nguồn
* **Host từ xa:** applog.xomdata.com (HTTPS port 443, bật SSL/TLS).
* **Tên database:** laplaptech.
* **Thông tin xác thực:** Username và password chỉ có quyền đọc để trích xuất 6 bảng nguồn (brand, cpu_model, gpu_model, laptop_model, laptop_benchmark_result và user_event_tracking).

#### 3. Công cụ phát triển cục bộ
Cài đặt các công cụ dòng lệnh sau trên máy:
* **Terraform CLI (v1.14+):** Cung cấp và gỡ bỏ hạ tầng cloud AWS theo cách khai báo.
* **AWS CLI (v2):** Xác thực cục bộ và thao tác với S3, Step Functions và Secrets Manager.
* **Python (3.11) và uv (hoặc pip):** Chạy script nạp bù lịch sử và thực thi chuyển đổi dbt-athena cục bộ.
* **Docker Desktop:** Chạy container Metabase BI tự host trên máy cục bộ.
* **Git:** Clone repository dự án và kích hoạt workflow CI/CD GitHub Actions.

#### 4. Tổng quan cấu trúc Repository
Clone repository dự án và xác minh cấu trúc thư mục cấp cao:
* **infrastructure/:** Chứa cấu hình Terraform (main.tf, variables.tf, outputs.tf) và mã AWS Lambda tiếp nhận dữ liệu (src/ingest.py, src/requirements.txt).
* **laplaptech/:** Chứa dự án dbt-athena (dbt_project.yml, models/sources.yml, models/silver/, models/gold/, macros/generate_schema_name.sql).
* **.github/workflows/:** Chứa dbt_daily.yml để chạy CI/CD tự động hằng ngày.
* **docker-compose.yml:** Khai báo dịch vụ Metabase BI cục bộ với vùng lưu metadata H2 duy trì qua các lần chạy.
