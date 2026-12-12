---
title: "Worklog Tuần 3"
date: 2026-10-19
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu Tuần 3:

- So sánh dịch vụ lưu trữ AWS: Object Storage (Amazon S3), Block Storage (Amazon EBS) và File Storage (Amazon EFS)
- Nắm vững tính năng Amazon S3: Versioning, Bucket Policy, Pre-signed URL và mã hóa
- Hiểu cơ sở dữ liệu quan hệ (Amazon RDS/Aurora) và cơ sở dữ liệu NoSQL (Amazon DynamoDB)
- Triển khai và xử lý sự cố ứng dụng backend CRUD trên EC2 kết nối với Amazon RDS private

### Công việc thực hiện trong tuần:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 1 | - Tìm hiểu nền tảng Amazon S3: <br>&emsp; + Bucket, Object, Prefix và quy tắc đặt tên Key <br>&emsp; + Block Public Access, Bucket Policy và Pre-signed URL <br>&emsp; + Mã hóa phía máy chủ (SSE-S3, SSE-KMS) | 19/10/2026 | 19/10/2026 | https://cloudjourney.awsfcaj.com/ |
| 2 | - **Thực hành (Lưu trữ):** <br>&emsp; + Tạo S3 bucket, bật Versioning và thử upload object bằng `boto3` <br>&emsp; + Tạo EBS Snapshot và mount chung Amazon EFS trên hai EC2 instance | 20/10/2026 | 20/10/2026 | https://cloudjourney.awsfcaj.com/ |
| 3 | - Tìm hiểu cơ sở dữ liệu quan hệ (Amazon RDS và Aurora): <br>&emsp; + DB Subnet Group, triển khai Multi-AZ và Read Replica <br>&emsp; + Automated Backup, Snapshot và Security Group chaining | 21/10/2026 | 21/10/2026 | https://cloudjourney.awsfcaj.com/ |
| 4 | - **Thực hành (Lab Full-Stack EC2 và RDS):** <br>&emsp; + Cung cấp Amazon RDS trong private subnet <br>&emsp; + Triển khai ứng dụng Node.js CRUD trên EC2, quản lý bằng `pm2` <br>&emsp; + Cấu hình `.env` với RDS endpoint và xác minh kết nối database | 22/10/2026 | 22/10/2026 | https://cloudjourney.awsfcaj.com/ |
| 5 | - Tìm hiểu cơ sở dữ liệu NoSQL (Amazon DynamoDB) và caching (ElastiCache): <br>&emsp; + Partition Key, Sort Key, GSI và LSI <br>&emsp; + Provisioned/On-Demand Capacity và DynamoDB Streams | 23/10/2026 | 23/10/2026 | https://cloudjourney.awsfcaj.com/ |
| 6 | - **Thực hành (DynamoDB và dọn dẹp):** <br>&emsp; + Tạo DynamoDB table và thực hiện truy vấn CRUD bằng Python `boto3` <br>&emsp; + Terminate tài nguyên lab RDS và EC2 để không vượt giới hạn Free Tier | 24/10/2026 | 24/10/2026 | https://cloudjourney.awsfcaj.com/ |

### Thành quả Tuần 3:

- Hiểu khác biệt kiến trúc giữa S3, EBS và EFS, đồng thời thực hành thao tác S3 bằng `boto3`.
- Triển khai ứng dụng Node.js trên EC2 bằng `pm2`, kết nối với Amazon RDS private và xử lý vấn đề cấu hình DNS/biến môi trường (`ENOTFOUND`).
- Học mô hình hóa dữ liệu NoSQL trong Amazon DynamoDB (Partition/Sort Key, GSI) và thực hiện truy vấn qua AWS CLI và Python.
