---
title: "Worklog Tuần 6"
date: 2026-11-09
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu Tuần 6:

- Tìm hiểu container trên AWS: Amazon ECR, Amazon ECS (Fargate và EC2 launch type) và tổng quan Amazon EKS
- Nắm giám sát, logging và cảnh báo tự động bằng Amazon CloudWatch và Amazon SNS
- Học nền tảng Infrastructure as Code (IaC) bằng AWS CloudFormation và Terraform

### Công việc thực hiện trong tuần:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 1 | - Tìm hiểu dịch vụ container trên AWS: <br>&emsp; + Đóng gói Docker image và Amazon Elastic Container Registry (ECR) <br>&emsp; + Amazon ECS Cluster, Task Definition, Service và AWS Fargate | 09/11/2026 | 09/11/2026 | https://cloudjourney.awsfcaj.com/ |
| 2 | - **Thực hành (ECS Fargate):** <br>&emsp; + Container hóa script xử lý dữ liệu Python bằng Docker <br>&emsp; + Push image lên Amazon ECR và chạy dưới dạng serverless task trên ECS Fargate | 10/11/2026 | 10/11/2026 | https://cloudjourney.awsfcaj.com/ |
| 3 | - Tìm hiểu observability và giám sát: <br>&emsp; + Amazon CloudWatch Logs, Log Retention Policy, Metric Filter, Dashboard và Alarm <br>&emsp; + Thông báo sự cố tự động qua CloudWatch Alarm và Amazon SNS | 11/11/2026 | 11/11/2026 | https://cloudjourney.awsfcaj.com/ |
| 4 | - **Thực hành (CloudWatch Alerting):** <br>&emsp; + Cấu hình CloudWatch Log Group và Metric Filter để phát hiện lỗi ứng dụng <br>&emsp; + Tạo CloudWatch Alarm kích hoạt SNS email alert khi vượt ngưỡng lỗi | 12/11/2026 | 12/11/2026 | https://cloudjourney.awsfcaj.com/ |
| 5 | - Tìm hiểu Infrastructure as Code (IaC): <br>&emsp; + Khái niệm cung cấp tài nguyên theo kiểu khai báo (AWS CloudFormation và Terraform) <br>&emsp; + Quản lý state, phụ thuộc tài nguyên và môi trường có thể tái lập | 13/11/2026 | 13/11/2026 | https://cloudjourney.awsfcaj.com/ |
| 6 | - **Thực hành (Cung cấp IaC):** <br>&emsp; + Khai báo cung cấp S3 bucket, IAM Role và Lambda function bằng IaC <br>&emsp; + Xác minh việc xóa stack sạch sẽ (`terraform destroy`/xóa CloudFormation stack) | 14/11/2026 | 14/11/2026 | https://cloudjourney.awsfcaj.com/ |

### Thành quả Tuần 6:

- Hoàn thành giai đoạn AWS Foundations sáu tuần về networking, compute, storage, database, security, serverless, container, observability và IaC.
- Xây dựng và chạy workload Python container hóa trên Amazon ECR và ECS Fargate.
- Cấu hình giám sát log và thông báo lỗi tự động bằng CloudWatch Metric Filter, Alarm và SNS.
- Thực hành cung cấp Infrastructure as Code theo kiểu khai báo và gỡ bỏ tài nguyên sạch sẽ.
