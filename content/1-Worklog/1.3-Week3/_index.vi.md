---
title: "Worklog Tuần 3"
date: 2026-10-19
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu Tuần 3:
- Hiểu Object Storage (S3), Block Storage (EBS) và File Storage (EFS)
- Nắm Storage Classes, Versioning, Lifecycle Policies, Bucket Policies và mã hóa trên S3
- Phân biệt Amazon RDS và DynamoDB
- Triển khai ứng dụng full-stack CRUD kết nối EC2 với RDS

### Công việc thực hiện trong tuần:
| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 1 | Học S3: bucket/object/prefix/partitioning, Storage Classes, lifecycle, Block Public Access, bucket policy và pre-signed URL | 19/10/2026 | 19/10/2026 | https://cloudjourney.awsfcaj.com/ |
| 2 | Tạo S3 bucket, bật versioning, cấu hình lifecycle; tạo EBS snapshot và mount EFS trên hai EC2 | 20/10/2026 | 20/10/2026 | https://cloudjourney.awsfcaj.com/ |
| 3 | Học RDS/Aurora: DB Subnet Group, Multi-AZ, Read Replica, backup và Security Group chaining | 21/10/2026 | 21/10/2026 | https://cloudjourney.awsfcaj.com/ |
| 4 | Triển khai RDS MySQL/PostgreSQL trong private subnet; chạy ứng dụng Node.js CRUD trên EC2 bằng PM2; cấu hình `.env` | 22/10/2026 | 22/10/2026 | https://cloudjourney.awsfcaj.com/ |
| 5 | Học DynamoDB và ElastiCache: partition key, sort key, GSI/LSI, capacity mode và DynamoDB Streams | 23/10/2026 | 23/10/2026 | https://cloudjourney.awsfcaj.com/ |
| 6 | Tạo bảng DynamoDB, thao tác bằng AWS CLI và Python boto3; dọn tài nguyên RDS và EC2 | 24/10/2026 | 24/10/2026 | https://cloudjourney.awsfcaj.com/ |

### Thành quả Tuần 3:
- Nắm được vòng đời dữ liệu và kiểm soát bảo mật S3, nền tảng cho Data Lake.
- Triển khai ứng dụng Node.js CRUD trên EC2 bằng PM2, kết nối RDS private và xử lý DNS/Security Group.
- Mô hình hóa dữ liệu NoSQL trên DynamoDB và thao tác S3/DynamoDB bằng Python `boto3`.
