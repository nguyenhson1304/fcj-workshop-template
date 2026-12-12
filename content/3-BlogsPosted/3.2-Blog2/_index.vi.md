---
title: "Blog 2"
date: 2026-11-27
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# AWS Glue Crawler và Glue ETL: Tránh sai lệch Schema và chi phí DPU phát sinh ngoài dự kiến

**Amazon S3** và **AWS Glue** là nền tảng cốt lõi của Data Lake serverless trên AWS. Tuy nhiên, việc phụ thuộc vào cấu hình mặc định trong môi trường production thường khiến truy vấn **Amazon Athena** bị lỗi do schema drift hoặc làm phát sinh hóa đơn Data Processing Unit (DPU) cao ngoài dự kiến. Bài viết này tổng hợp best practice kiến trúc từ tài liệu AWS để giúp pipeline Glue đáng tin cậy và tiết kiệm chi phí.

### Các nội dung chính

- **Hạn chế của AWS Glue Crawler trong môi trường production:**
  - **Sai lệch khi suy luận kiểu dữ liệu:** Crawler suy luận kiểu dữ liệu từ các bản ghi mẫu (ví dụ phân loại chuỗi số như số điện thoại hoặc mã ZIP thành `bigint`). Khi file tiếp theo chứa ký tự không phải số, truy vấn Athena sẽ lỗi `HIVE_BAD_DATA`.
  - **Bùng nổ số lượng bảng:** Trỏ crawler vào các S3 prefix chưa được tách biệt hợp lý hoặc file có header không đồng nhất có thể tạo ra hàng chục bảng rời rạc thay vì một schema thống nhất.
  - **Best practice:** Chủ yếu dùng Crawler để khám phá dữ liệu ban đầu; quản lý schema production tường minh bằng DDL (`CREATE EXTERNAL TABLE`) hoặc Infrastructure as Code, đồng thời tắt cơ chế tự động ghi đè schema.
- **Kiểm soát chi phí và hiệu năng Glue ETL:**
  - **Bật Job Bookmark:** Theo dõi các S3 object đã xử lý để các ETL job định kỳ chỉ xử lý file mới thay vì đọc lại toàn bộ dataset lịch sử mỗi lần chạy.
  - **Xử lý vấn đề Small Files:** Bật gom nhóm file đầu vào S3 (`groupFiles`) trong Glue DynamicFrames để tránh lỗi Driver Out-Of-Memory (OOM) khi tiếp nhận hàng nghìn file JSON/CSV nhỏ.
  - **Cấp phát tài nguyên compute phù hợp:** Bật **Glue Auto Scaling** để điều chỉnh số worker linh hoạt trong lúc thực thi; dùng job **Python Shell** thay vì cụm Spark cho phép chuyển đổi nhẹ và đặt thời gian idle timeout ngắn cho notebook phát triển tương tác.

### Liên kết bài viết và tài liệu tham khảo

- **Bài đăng trong Facebook Group:** [Xem Blog 2 trên AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj)
![Bằng chứng Blog 2 đã đăng trong AWS Study Group](/images/3-blogposted/02.png)
- **Tài liệu AWS chính thức:**
  - [Best Practices When Using AWS Glue Crawlers](https://docs.aws.amazon.com/glue/latest/dg/crawler-best-practices.html)
  - [Best Practices to Optimize Cost and Performance for AWS Glue](https://docs.aws.amazon.com/glue/latest/dg/best-practices-optimize-cost-performance.html)
  - [Tracking Processed Data Using Job Bookmarks](https://docs.aws.amazon.com/glue/latest/dg/monitor-continuations.html)
