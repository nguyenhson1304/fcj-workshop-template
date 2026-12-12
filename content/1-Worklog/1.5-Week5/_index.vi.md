---
title: "Worklog Tuần 5"
date: 2026-11-02
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu Tuần 5:

- Hiểu mô hình điện toán Serverless và cơ chế bên trong AWS Lambda (Execution Role, Layer, Cold Start, Concurrency)
- Xây dựng RESTful/HTTP API bằng Amazon API Gateway
- Tách rời workload phân tán bằng Amazon SQS, Dead-Letter Queue (DLQ), Amazon SNS và Amazon EventBridge

### Công việc thực hiện trong tuần:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 1 | - Tìm hiểu kiến trúc AWS Lambda: <br>&emsp; + Mô hình gọi hàm (Synchronous, Asynchronous, Event Source Mapping) <br>&emsp; + Lambda Execution Role, Environment Variable, Layer và điều chỉnh Timeout/Memory | 02/11/2026 | 02/11/2026 | https://cloudjourney.awsfcaj.com/ |
| 2 | - **Thực hành (Lambda hướng sự kiện):** <br>&emsp; + Tạo Python Lambda tự động được kích hoạt khi upload object lên S3 (`s3:ObjectCreated:*`) <br>&emsp; + Đóng gói thư viện Python bên ngoài thành Lambda Layer có thể tái sử dụng | 03/11/2026 | 03/11/2026 | https://cloudjourney.awsfcaj.com/ |
| 3 | - Tìm hiểu Amazon API Gateway: <br>&emsp; + REST API và HTTP API <br>&emsp; + Lambda Proxy Integration, Request Validation, Throttling và CORS | 04/11/2026 | 04/11/2026 | https://cloudjourney.awsfcaj.com/ |
| 4 | - **Thực hành (Serverless CRUD API):** <br>&emsp; + Đưa Lambda function ra API thông qua Amazon API Gateway, sử dụng DynamoDB làm backend <br>&emsp; + Kiểm thử API endpoint bằng `curl` và Postman | 05/11/2026 | 05/11/2026 | https://cloudjourney.awsfcaj.com/ |
| 5 | - Tìm hiểu messaging và định tuyến sự kiện: <br>&emsp; + Amazon SQS (Standard và FIFO, Visibility Timeout, Dead-Letter Queue) <br>&emsp; + Amazon SNS (Pub/Sub fan-out) và Amazon EventBridge | 06/11/2026 | 06/11/2026 | https://cloudjourney.awsfcaj.com/ |
| 6 | - **Thực hành (Pipeline sự kiện chịu lỗi):** <br>&emsp; + Xây kiến trúc fan-out SNS → SQS → Lambda với Dead-Letter Queue (DLQ) cho bản ghi lỗi <br>&emsp; + Định tuyến S3 event qua Amazon EventBridge để lọc theo rule | 07/11/2026 | 07/11/2026 | https://cloudjourney.awsfcaj.com/ |

### Thành quả Tuần 5:

- Xây dựng Python Lambda hướng sự kiện được kích hoạt tự động khi upload file lên S3 và đóng gói dependency bằng Lambda Layer.
- Triển khai REST API serverless bằng Amazon API Gateway, Lambda và DynamoDB.
- Triển khai kiến trúc messaging tách rời bằng SQS Dead-Letter Queue và EventBridge rule để tránh mất dữ liệu âm thầm khi xử lý lỗi.
