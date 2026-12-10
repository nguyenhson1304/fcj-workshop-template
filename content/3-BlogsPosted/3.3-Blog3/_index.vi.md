---
title: "Blog 3"
date: 2026-11-29
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# Quan sát và khả năng chịu lỗi trong Serverless Data Pipeline

Bài blog đề cập đến rủi ro lỗi âm thầm và mất dữ liệu trong pipeline serverless hướng sự kiện khi dữ liệu đầu vào không hợp lệ hoặc hệ thống downstream bị quá tải. Bài viết hướng dẫn cấu hình cơ chế retry, cô lập bản ghi lỗi, điều phối quy trình nhiều bước và giám sát chủ động.

### Các nội dung chính

- Phân tích giới hạn retry mặc định của quy trình bất đồng bộ và rủi ro khi không có Dead-Letter Queue.
- Cô lập bản ghi lỗi bằng **Dead-Letter Queues (DLQs)** để lưu lại dữ liệu cần kiểm tra hoặc xử lý lại.
- Điều phối quy trình ETL nhiều bước bằng **AWS Step Functions** thay vì ghép nối các lambda call phức tạp.
- Dùng **Amazon EventBridge** để kích hoạt quy trình theo sự kiện hoặc lịch trình.
- Cấu hình cảnh báo chủ động với **Amazon CloudWatch Alarms** và **Amazon SNS**.
- Theo dõi CloudWatch Logs, metric, retry count và trạng thái execution để phát hiện lỗi sớm.

### Liên kết bài viết và tài liệu tham khảo

- [Xem bài Blog 3 trên AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj)
- [AWS Step Functions](https://aws.amazon.com/step-functions/)
- [Amazon EventBridge](https://aws.amazon.com/eventbridge/)
- [Amazon CloudWatch Alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html)
