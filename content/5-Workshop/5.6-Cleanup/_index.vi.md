---
title: "Dọn dẹp"
date: 2026-12-11
weight: 6
chapter: false
pre: "<b>5.6.</b>"
---

Để tránh các khoản phí AWS tính theo giờ phát sinh liên tục — đặc biệt là NAT Gateway của VPC (khoảng $0.045/giờ) — hãy làm theo thứ tự các bước sau để gỡ bỏ an toàn tài nguyên cục bộ và trên cloud sau khi hoàn thành workshop hoặc demo.

### 1. Dừng và xóa container Metabase cục bộ

Từ thư mục chứa `docker-compose.yml`, dừng container Docker Metabase đang chạy:

```powershell
docker compose down
```

### 2. Xóa toàn bộ object trong các bucket Amazon S3 Medallion

AWS không cho Terraform xóa bucket S3 còn chứa object. Dùng AWS CLI để xóa nội dung cả ba bucket (bao gồm log truy vấn Athena trong laplaptech-gold/athena-query-results/):

```powershell
aws s3 rm s3://laplaptech-bronze --recursive
aws s3 rm s3://laplaptech-silver --recursive
aws s3 rm s3://laplaptech-gold --recursive
```

### 3. Hủy hạ tầng AWS bằng Terraform

Điều hướng đến thư mục infrastructure và chạy terraform destroy:

```powershell
cd infrastructure
terraform destroy -auto-approve
```

*(Lưu ý: AWS cần khoảng 15–20 phút để tháo và xóa Elastic Network Interface (ENI) gắn với Lambda function trong private subnet trước khi xóa VPC.)*

### 4. Xác minh lần cuối trong AWS Console

Sau khi Terraform hiển thị **Destroy complete!**, kiểm tra nhanh tại **us-east-1** để xác nhận không còn tài nguyên tính phí:

- **VPC Console → NAT Gateways:** Xác nhận trạng thái là **Deleted** (không còn NAT Gateway ở trạng thái Available).
- **S3 Console:** Xác nhận các bucket laplaptech-bronze, laplaptech-silver và laplaptech-gold đã bị xóa.
- **Secrets Manager:** Xác nhận laplaptech/clickhouse-credentials đã bị xóa.

**[Vị trí ảnh 5.6: Kết quả hoàn tất Terraform Destroy]**

![Kết quả hoàn tất Terraform Destroy](/images/5-Workshop/5.6-Cleanup/terraform-destroy.png)
