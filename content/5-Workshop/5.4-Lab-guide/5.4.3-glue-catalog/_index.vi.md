---
title: "Khám phá Schema bằng AWS Glue Crawler"
date: 2026-12-11
weight: 3
chapter: false
pre: "<b>5.4.3.</b>"
---

Sau khi Step Functions hoàn tất chạy laplaptech-bronze-crawler, hãy xác minh cả sáu tập dữ liệu thô và các phân vùng ngày kiểu Hive đã được đăng ký trong AWS Glue Data Catalog và có thể truy vấn bằng Amazon Athena.

### 1. Kiểm tra các bảng đã đăng ký trong AWS Glue

1. Mở AWS Glue Console tại **us-east-1**, chọn **Data Catalog** → **Databases** → **laplaptech_bronze**.
2. Xác nhận Crawler đã tạo đủ sáu external table:
   - brand
   - cpu_model
   - gpu_model
   - laptop_model
   - laptop_benchmark_result
   - user_event_tracking
3. Chọn **user_event_tracking**, kiểm tra thẻ **Schema** để xác nhận tên cột và kiểu dữ liệu được suy luận (bao gồm trường dạng chuỗi cho cột JSON lồng nhau event_data và device, cùng partition key year, month và day).
4. Chuyển sang thẻ **Partitions** để xác minh mỗi thư mục ngày UTC đã nạp được ánh xạ tự động thành partition có thể truy vấn.

**[Vị trí ảnh 5.4.3-A: Các bảng Bronze trong AWS Glue Data Catalog]**

![Các bảng Bronze trong AWS Glue Data Catalog](/images/5-Workshop/5.4-Lab-guide/5.4.3-glue-catalog/bronze-db-glue.png)

### 2. Xác thực dữ liệu Bronze thô trong Amazon Athena

1. Mở Amazon Athena Console tại **us-east-1** và chọn **Query editor**.
2. Trong danh sách **Workgroup** góc trên bên phải, chọn **laplaptech-workgroup** để kết quả truy vấn được ghi vào s3://laplaptech-gold/athena-query-results/.
3. Chọn **laplaptech_bronze** trong danh sách **Database** ở panel bên trái.
4. Chạy truy vấn xác thực partition pruning và số lượng bản ghi:

```sql
SELECT
    year,
    month,
    event_name,
    COUNT(*) AS raw_event_count
FROM laplaptech_bronze.user_event_tracking
GROUP BY year, month, event_name
ORDER BY year DESC, month DESC, raw_event_count DESC
LIMIT 15;
```

Xác nhận Athena trả về kết quả trong vài giây và không có lỗi.

**[Vị trí ảnh 5.4.3-B: Truy vấn xác thực Bronze trong Amazon Athena]**

![Truy vấn xác thực Bronze trong Amazon Athena](/images/5-Workshop/5.4-Lab-guide/5.4.3-glue-catalog/query.png)