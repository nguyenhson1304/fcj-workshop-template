---
title: "Worklog Tuần 8"
date: 2026-11-23
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu Tuần 8:

- Nắm vững **AWS Glue Data Catalog** (Database, Table, Partition, Schema Registry)
- Hiểu **AWS Glue Crawler** (suy luận schema, classifier, exclude pattern và các đánh đổi khi sử dụng production)
- Xây ETL serverless có khả năng mở rộng bằng **AWS Glue Job** (PySpark, DynamicFrame và Spark DataFrame)
- Tối ưu chi phí và hiệu năng Glue bằng **Job Bookmark**, gom nhóm file và **Auto Scaling**

### Công việc thực hiện trong tuần:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 1 | - Tìm hiểu kiến trúc AWS Glue và Data Catalog: <br>&emsp; + Kho metadata tương thích Hive (Database, Table, Partition Index) <br>&emsp; + AWS Glue Schema Registry để áp dụng data contract | 23/11/2026 | 23/11/2026 | https://docs.aws.amazon.com/glue/latest/dg/catalog-and-crawler.html |
| 2 | - Tìm hiểu AWS Glue Crawler và best practice: <br>&emsp; + Classifier tích hợp sẵn và classifier tùy chỉnh <br>&emsp; + Ngăn schema mismatch (`HIVE_BAD_DATA`) và bảng tăng tràn lan bằng Exclude Pattern và định nghĩa DDL tường minh | 24/11/2026 | 24/11/2026 | https://docs.aws.amazon.com/glue/latest/dg/crawler-best-practices.html |
| 3 | - **Thực hành (Glue Catalog và Crawler):** <br>&emsp; + Nạp dataset thô nhiều bảng vào S3 `bronze/` <br>&emsp; + Cấu hình Glue Crawler với exclude pattern để điền dữ liệu vào Glue Data Catalog và kiểm tra schema được suy luận | 25/11/2026 | 25/11/2026 | https://docs.aws.amazon.com/glue/latest/dg/crawler-best-practices.html |
| 4 | - Tìm hiểu lập trình AWS Glue ETL (PySpark và DynamicFrame): <br>&emsp; + `DynamicFrame` (`ResolveChoice`, `ApplyMapping`, `DropNullFields`) so với Apache Spark `DataFrame` <br>&emsp; + Lựa chọn giữa Glue Spark Job và Python Shell Job nhẹ | 26/11/2026 | 26/11/2026 | https://docs.aws.amazon.com/glue/latest/dg/aws-glue-programming-python.html |
| 5 | - Tìm hiểu tối ưu chi phí và hiệu năng Glue: <br>&emsp; + Xử lý dữ liệu tăng dần bằng **Job Bookmark** <br>&emsp; + Giải quyết lỗi Driver OOM do quá nhiều file nhỏ bằng `groupFiles` và bật **Glue Auto Scaling** | 27/11/2026 | 27/11/2026 | https://docs.aws.amazon.com/glue/latest/dg/best-practices-optimize-cost-performance.html |
| 6 | - **Thực hành (Glue ETL tăng dần):** <br>&emsp; + Viết script Glue PySpark làm sạch, loại trùng, chuyển kiểu dữ liệu và ghi Parquet phân vùng vào `silver/` <br>&emsp; + Bật Job Bookmark và xác minh xử lý tăng dần trên các file S3 mới được thêm | 28/11/2026 | 28/11/2026 | https://docs.aws.amazon.com/glue/latest/dg/monitor-continuations.html |

### Thành quả Tuần 8:

- Xây lớp metadata tự động bằng AWS Glue Data Catalog và cấu hình Glue Crawler với exclude pattern phù hợp.
- Phát triển Glue ETL Job bằng PySpark để chuyển bản ghi thô chưa sạch thành bảng Parquet phân vùng, có kiểu dữ liệu rõ ràng.
- Triển khai Glue Job Bookmark và Auto Scaling để xử lý tăng dần và tránh lãng phí chi phí tính toán DPU.
