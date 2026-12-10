---
title: "Blog 2"
date: 2026-11-27
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# AWS Glue Crawler và Glue ETL: Tránh sai lệch schema và chi phí DPU bất ngờ

Bài blog phân tích cơ chế hoạt động của **AWS Glue Crawlers** và **Glue ETL Jobs** trong Serverless Data Lake. Việc chỉ dựa vào suy luận schema tự động có thể dẫn đến lỗi `HIVE_BAD_DATA` trong Amazon Athena hoặc tạo các bảng catalog trùng lặp. Bài viết đề xuất cách quản lý schema rõ ràng, cấu hình phạm vi crawler và tối ưu tài nguyên để kiểm soát chi phí DPU.

### Các nội dung chính

- Giải thích quy trình chạy của AWS Glue Crawler và cách crawler cập nhật Data Catalog.
- Phân tích nguyên nhân sai lệch schema do định dạng file, object mới, dữ liệu thiếu hoặc thay đổi kiểu dữ liệu.
- Hướng dẫn quản lý DDL schema, loại trừ thư mục không phù hợp bằng exclude patterns và kiểm soát sự khác biệt giữa các bảng.
- Sử dụng **Job Bookmarks** để xử lý dữ liệu tăng dần thay vì đọc lại toàn bộ nguồn.
- Gom nhiều file nhỏ thành các batch phù hợp để giảm chi phí và tăng hiệu quả xử lý.
- Bật Auto Scaling cho Glue Job và theo dõi DPU để tránh cấp phát tài nguyên dư thừa.

### Liên kết bài viết và tài liệu tham khảo

- [Xem bài Blog 2 trên AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj)
- [AWS Glue Crawlers](https://docs.aws.amazon.com/glue/latest/dg/add-crawler.html)
- [AWS Glue ETL Jobs](https://docs.aws.amazon.com/glue/latest/dg/aws-glue-programming-etl.html)
- [AWS Glue Job Bookmarks](https://docs.aws.amazon.com/glue/latest/dg/monitor-continuations.html)
