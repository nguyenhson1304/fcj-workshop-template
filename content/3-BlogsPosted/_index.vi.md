---
title: "Các bài blog đã đăng"
date: 2026-11-20
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

<!-- {{% notice warning %}}  
⚠️ **Lưu ý:** Các thông tin dưới đây chỉ nhằm mục đích tham khảo, vui lòng **không sao chép nguyên văn** cho bài báo cáo của bạn kể cả warning này.
{{% /notice %}} -->

Phần này liệt kê và tóm tắt ba bài blog kỹ thuật mà nhóm tôi đã chuẩn bị và đăng trong cộng đồng [AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj) trong thời gian thực tập, tập trung vào kiến trúc AWS Data Engineering, tối ưu chi phí và độ tin cậy của pipeline.

### [Blog 1 - Tối ưu lưu trữ Data Lake trên Amazon S3 bằng S3 Storage Classes và Lifecycle Policies](3.1-Blog1/)
Bài blog phân tích lý do lưu trữ mọi vùng của Data Lake (`raw/`, `curated/`, `analytics/`) lâu dài trong **S3 Standard** có thể làm tăng hóa đơn lưu trữ. Bài viết so sánh các S3 Storage Classes cho dữ liệu nóng, ấm và lạnh, hướng dẫn tự động chuyển tầng bằng **S3 Lifecycle Policies**, đồng thời chỉ ra bốn lỗi thường gặp về hóa đơn: phí chuyển đổi đối với file nhỏ, thời gian lưu trữ tối thiểu, multipart upload chưa hoàn tất và các phiên bản không còn hiện hành.

### [Blog 2 - AWS Glue Crawler và Glue ETL: Tránh sai lệch schema và chi phí DPU bất ngờ](3.2-Blog2/)
Bài blog giải thích cơ chế hoạt động của **AWS Glue Crawlers** và **Glue ETL Jobs** trong serverless Data Lake. Bài viết giải thích vì sao suy luận schema tự động có thể gây lỗi `HIVE_BAD_DATA` trong Amazon Athena hoặc tạo các bảng catalog trùng lặp, đồng thời đề xuất các thực hành tốt như quản lý schema bằng DDL, exclude patterns, **Job Bookmarks** cho xử lý tăng dần, gom nhóm file và Auto Scaling để tránh tiêu thụ DPU không cần thiết.

### [Blog 3 - Quan sát và khả năng chịu lỗi trong Serverless Data Pipeline](3.3-Blog3/)
Bài blog đề cập đến rủi ro lỗi âm thầm và mất dữ liệu trong pipeline serverless hướng sự kiện khi dữ liệu đầu vào không hợp lệ hoặc hệ thống downstream bị quá tải. Bài viết trình bày giới hạn retry mặc định của các quy trình bất đồng bộ, cách cô lập bản ghi lỗi bằng **Dead-Letter Queues (DLQs)**, điều phối quy trình ETL nhiều bước bằng **AWS Step Functions** và **Amazon EventBridge**, cùng cách cấu hình cảnh báo chủ động qua **Amazon CloudWatch Alarms** và **Amazon SNS**.