---
title: "Worklog Tuần 4"
date: 2026-10-26
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu Tuần 4:
- Áp dụng IAM Least Privilege, AWS KMS và Secrets Manager
- Cấu hình VPC Endpoint để truy cập dịch vụ AWS qua private network
- Hiểu serverless với Lambda, API Gateway và messaging (SQS, SNS, Step Functions)

### Công việc thực hiện trong tuần:
| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 1 | Học IAM và mật mã: Least Privilege JSON Policy, IAM Policy Simulator, KMS và Secrets Manager | 26/10/2026 | 26/10/2026 | https://cloudjourney.awsfcaj.com/ |
| 2 | Lưu secret, truy xuất bằng boto3 và cấu hình S3 Gateway VPC Endpoint | 27/10/2026 | 27/10/2026 | https://cloudjourney.awsfcaj.com/ |
| 3 | Học Lambda và API Gateway: execution role, layer, cold start, event source và Lambda proxy | 28/10/2026 | 28/10/2026 | https://cloudjourney.awsfcaj.com/ |
| 4 | Tạo Python Lambda được kích hoạt khi upload object lên S3 và đóng gói dependency bằng Lambda Layer | 29/10/2026 | 29/10/2026 | https://cloudjourney.awsfcaj.com/ |
| 5 | Học SQS, SNS và Step Functions cho quy trình serverless | 30/10/2026 | 30/10/2026 | https://cloudjourney.awsfcaj.com/ |
| 6 | Xây pipeline SNS → SQS → Lambda với DLQ và điều phối task bằng Step Functions | 31/10/2026 | 31/10/2026 | https://cloudjourney.awsfcaj.com/ |

### Thành quả Tuần 4:
- Áp dụng Least Privilege và loại bỏ secret hard-code bằng Secrets Manager và KMS.
- Xây Lambda hướng sự kiện, kích hoạt trực tiếp bởi S3 event.
- Thiết kế workflow chịu lỗi bằng SQS DLQ và AWS Step Functions.
