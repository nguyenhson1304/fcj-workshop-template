---
title: "Cung cấp hạ tầng AWS bằng Terraform"
date: 2026-12-11
weight: 1
chapter: false
pre: "<b>5.4.1.</b>"
---

Trong bước này, bạn sẽ khai báo và triển khai toàn bộ hạ tầng AWS nền tảng bằng Terraform, đảm bảo mạng, lưu trữ, bảo mật, compute, metadata catalog và điều phối workflow tại us-east-1 có thể tái lập.

### 1. Xem lại bản thiết kế hạ tầng Terraform

Trước khi chạy Terraform, kiểm tra infrastructure/main.tf và infrastructure/variables.tf để xác nhận các resource cốt lõi sẽ được triển khai:

- **Lưu trữ S3 Medallion (aws_s3_bucket):** Ba bucket riêng — laplaptech-bronze (vùng tiếp nhận dữ liệu thô), laplaptech-silver (bảng Iceberg đã làm sạch) và laplaptech-gold (Star Schema chiều và kết quả truy vấn Athena) — được cấu hình mã hóa phía máy chủ (AES256) và chặn truy cập công khai.
- **VPC Multi-AZ và mạng (aws_vpc, aws_subnet, aws_nat_gateway, aws_vpc_endpoint):** VPC 10.0.0.0/16 tùy chỉnh trải rộng trên us-east-1a và us-east-1b, gồm hai public subnet, hai private subnet, một NAT Gateway để truy vấn ClickHouse outbound và S3 Gateway VPC Endpoint miễn phí để lưu lượng Lambda đến S3 đi hoàn toàn trong AWS private backbone.
- **Quản lý secret (aws_secretsmanager_secret):** Tạo secret laplaptech/clickhouse-credentials để lưu thông tin kết nối database từ xa mà không hard-code thông tin xác thực trong source code.
- **Worker tiếp nhận serverless (aws_lambda_function và aws_iam_role):** Đóng gói infrastructure/src/ingest.py cùng dependency Python thành deployment archive và cấp IAM execution role quyền tối thiểu cho Secrets Manager, ghi S3 Bronze, CloudWatch Logs và quản lý VPC ENI.
- **Metadata và lớp truy vấn (aws_glue_catalog_database, aws_glue_crawler, aws_athena_workgroup):** Cung cấp database laplaptech_bronze, laplaptech_silver và laplaptech_gold, cấu hình laplaptech-bronze-crawler trên cả sáu thư mục gốc bảng và tạo laplaptech-workgroup.
- **Điều phối và lập lịch (aws_sfn_state_machine và aws_cloudwatch_event_rule):** Triển khai state machine laplaptech-ingestion-pipeline và trigger cron EventBridge hằng ngày lúc 17:00 UTC (00:00 UTC+7).

### 2. Khởi tạo, xác thực và áp dụng Terraform

Mở terminal, điều hướng đến thư mục infrastructure và chạy các lệnh vòng đời Terraform:

```powershell
cd infrastructure
terraform init
terraform fmt -check
terraform validate
terraform plan -out=tfplan
terraform apply tfplan
```

Chờ khoảng 2–3 phút để NAT Gateway và VPC Endpoint được cung cấp xong. Xác nhận Terraform xuất ra tên bucket, Lambda function ARN và Step Functions state machine ARN vừa tạo.

**[Vị trí ảnh 5.4.1-A: Kết quả Terraform Apply]**

![Kết quả Terraform Apply](/images/5-Workshop/5.4-Lab-guide/5.4.1-terraform-infra/terraform-apply.png)

### 3. Lưu thông tin xác thực ClickHouse trong AWS Secrets Manager

Thêm thông số kết nối ClickHouse từ xa vào secret vừa tạo bằng AWS CLI:

```powershell
aws secretsmanager put-secret-value `
  --secret-id "laplaptech/clickhouse-credentials" `
  --secret-string '{"host":"applog.xomdata.com","port":443,"username":"<YOUR_CLICKHOUSE_USER>","password":"<YOUR_CLICKHOUSE_PASSWORD>","database":"laplaptech"}' `
  --region us-east-1
```

Xác minh secret đã được tạo thành công mà không hiển thị giá trị:

```powershell
aws secretsmanager describe-secret `
  --secret-id "laplaptech/clickhouse-credentials" `
  --region us-east-1
```

**[Vị trí ảnh 5.4.1-B: Xác minh AWS Secrets Manager Console]**

![Kết quả Terraform Apply](/images/5-Workshop/5.4-Lab-guide/5.4.1-terraform-infra/secretsmanager.png)