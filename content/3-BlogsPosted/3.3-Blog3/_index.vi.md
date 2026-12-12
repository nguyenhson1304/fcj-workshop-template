---
title: "Blog 3"
date: 2026-11-29
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# Khả năng quan sát và chịu lỗi trong Serverless Data Pipeline

Pipeline serverless hướng sự kiện trên AWS — nơi thao tác upload lên **Amazon S3** kích hoạt chuyển đổi bằng **AWS Lambda** hoặc **AWS Glue** — thường chạy trơn tru với dữ liệu kiểm thử sạch. Tuy nhiên, luồng dữ liệu production thực tế thường có schema sai định dạng, thiếu trường hoặc timeout kết nối tạm thời. Nếu không có cơ chế điều phối và giám sát phù hợp, pipeline có thể gặp lỗi âm thầm và mất dữ liệu không thể khôi phục.

### Các nội dung chính

- **Rủi ro khi chỉ sử dụng trigger sự kiện trực tiếp:**
  - **Giới hạn retry bất đồng bộ mặc định:** Khi S3 gọi Lambda bất đồng bộ, các lần thực thi lỗi được retry tối đa hai lần rồi bị loại bỏ vĩnh viễn, trừ khi cấu hình destination khi lỗi.
  - **Chuỗi nhiều bước rời rạc:** Ghép nhiều trigger S3-to-Lambda độc lập khiến khó xác định pipeline ETL nhiều giai đoạn bị dừng ở đâu và khó chạy lại riêng bước thất bại.
- **Thiết kế điều phối chịu lỗi:**
  - **Cô lập sự kiện lỗi bằng Dead-Letter Queue (DLQ):** Gắn SQS DLQ hoặc failure destination cho các lần gọi bất đồng bộ để lưu payload lỗi nhằm kiểm tra và chạy lại, thay vì loại bỏ.
  - **Tập trung workflow bằng AWS Step Functions:** Điều phối pipeline nhiều giai đoạn (Ingestion → Validation → Glue ETL → Catalog Update) bằng state machine với exponential backoff retry cho từng bước, định tuyến lỗi bằng `Catch` và theo dõi thực thi trực quan.
  - **Định tuyến sự kiện linh hoạt bằng Amazon EventBridge:** Chuyển S3 event tới EventBridge để lọc chi tiết theo prefix/suffix và fan-out đến nhiều đích (ví dụ kích hoạt cả điều phối ETL lẫn ghi audit log).
- **Giám sát chủ động và cảnh báo tự động:**
  - **Logging tập trung:** Áp dụng logging có cấu trúc và chính sách retention tường minh trong **Amazon CloudWatch Logs** cho Lambda, Glue và Step Functions.
  - **Thông báo lỗi tự động:** Cấu hình **CloudWatch Alarm** trên các chỉ số lỗi quan trọng (`Errors`, `ExecutionsFailed` và số message hiển thị trong DLQ), kết nối với **Amazon SNS** để lập tức cảnh báo kỹ sư khi phát hiện bất thường.

### Liên kết bài viết và tài liệu tham khảo

- **Bài đăng trong Facebook Group:** [Xem Blog 3 trên AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj)
![Bằng chứng Blog 3 đã đăng trong AWS Study Group](/images/3-blogposted/03.png)
- **Tài liệu AWS chính thức:**
  - [Error Handling and Automatic Retries in AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/invocation-retries.html)
  - [Error Handling in AWS Step Functions](https://docs.aws.amazon.com/step-functions/latest/dg/concepts-error-handling.html)
  - [Using Amazon EventBridge with Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/EventBridge.html)
  - [Using Amazon CloudWatch Alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html)
