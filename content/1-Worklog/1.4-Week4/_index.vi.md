---
title: "Worklog Tuần 4"
date: 2026-10-26
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu Tuần 4:

- Nắm vững logic đánh giá IAM Policy của AWS và nguyên tắc Least Privilege
- Bảo vệ dữ liệu nhạy cảm khi lưu trữ và truyền tải bằng AWS KMS (Key Management Service)
- Loại bỏ secret hard-code bằng AWS Secrets Manager và SSM Parameter Store
- Giữ traffic nội bộ AWS ngoài Internet công cộng bằng VPC Gateway và Interface Endpoint

### Công việc thực hiện trong tuần:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 1 | - Tìm hiểu sâu về AWS IAM: <br>&emsp; + Identity-based và Resource-based Policy <br>&emsp; + Cấu trúc JSON Policy (`Effect`, `Action`, `Resource`, `Condition`) <br>&emsp; + Truy cập cross-account và STS `AssumeRole` | 26/10/2026 | 26/10/2026 | https://cloudjourney.awsfcaj.com/ |
| 2 | - **Thực hành (IAM Least Privilege):** <br>&emsp; + Viết IAM Policy JSON tùy chỉnh để giới hạn quyền truy cập vào các prefix S3 cụ thể <br>&emsp; + Xác thực quyền bằng IAM Policy Simulator | 27/10/2026 | 27/10/2026 | https://cloudjourney.awsfcaj.com/ |
| 3 | - Tìm hiểu mật mã và quản lý secret: <br>&emsp; + AWS KMS (Customer Managed Key và AWS Managed Key, Envelope Encryption) <br>&emsp; + AWS Secrets Manager (tự động xoay vòng) và SSM Parameter Store | 28/10/2026 | 28/10/2026 | https://cloudjourney.awsfcaj.com/ |
| 4 | - **Thực hành (KMS và Secrets Manager):** <br>&emsp; + Tạo KMS CMK và bắt buộc bật mã hóa SSE-KMS mặc định trên S3 bucket <br>&emsp; + Lưu thông tin xác thực database trong Secrets Manager và truy xuất động bằng Python `boto3` | 29/10/2026 | 29/10/2026 | https://cloudjourney.awsfcaj.com/ |
| 5 | - Tìm hiểu kết nối riêng tư và kiểm toán bảo mật: <br>&emsp; + VPC Gateway Endpoint (S3, DynamoDB) và Interface Endpoint (PrivateLink) <br>&emsp; + AWS CloudTrail, AWS Config và Amazon GuardDuty | 30/10/2026 | 30/10/2026 | https://cloudjourney.awsfcaj.com/ |
| 6 | - **Thực hành (VPC Gateway Endpoint):** <br>&emsp; + Cấu hình S3 Gateway VPC Endpoint trên Private Route Table để EC2/Lambda private truy cập S3 mà không phát sinh phí xử lý dữ liệu NAT Gateway <br>&emsp; + Giới hạn S3 Bucket Policy bằng `aws:SourceVpce` | 31/10/2026 | 31/10/2026 | https://cloudjourney.awsfcaj.com/ |

### Thành quả Tuần 4:

- Xây dựng IAM Policy JSON chi tiết theo quyền tối thiểu và xác minh giới hạn truy cập bằng IAM Policy Simulator.
- Tích hợp AWS Secrets Manager và mã hóa KMS vào workflow Python để không đưa thông tin xác thực vào source code.
- Cấu hình S3 Gateway VPC Endpoint, loại bỏ phí xử lý dữ liệu NAT Gateway cho traffic S3 trong cùng Region, đồng thời giữ dữ liệu trong AWS private backbone.
