---
title: "Worklog Tuần 5"
date: 2026-11-02
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu Tuần 5:
- Hiểu kiến trúc Cloud Data Lake trên S3 theo mô hình Bronze/Raw, Silver/Curated và Gold/Analytics
- Nắm AWS Glue Data Catalog, Crawlers và ETL Jobs
- Tối ưu truy vấn Athena bằng Apache Parquet và partitioning
- Tìm hiểu Kinesis/Data Firehose và Amazon Redshift

### Công việc thực hiện trong tuần:
| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 1 | Học thiết kế Data Lake và định dạng dữ liệu: `raw/`, `curated/`, `analytics/`, Parquet/ORC và partitioning | 02/11/2026 | 02/11/2026 | https://cloudjourney.awsfcaj.com/ |
| 2 | Học AWS Glue Data Catalog, Crawlers, PySpark và Python Shell | 03/11/2026 | 03/11/2026 | https://cloudjourney.awsfcaj.com/ |
| 3 | Tiếp nhận CSV/JSON vào S3 raw; chạy Glue Crawler và ETL sang Parquet partitioned trong curated | 04/11/2026 | 04/11/2026 | https://cloudjourney.awsfcaj.com/ |
| 4 | Truy vấn Athena, đo dữ liệu quét và chi phí giữa CSV thô và Parquet partitioned | 05/11/2026 | 05/11/2026 | https://cloudjourney.awsfcaj.com/ |
| 5 | Học streaming ingestion và data warehouse: Kinesis, Data Firehose và Redshift | 06/11/2026 | 06/11/2026 | https://cloudjourney.awsfcaj.com/ |
| 6 | Mô phỏng Data Firehose → S3 bằng Python producer, truy vấn dữ liệu trong Athena và dọn tài nguyên | 07/11/2026 | 07/11/2026 | https://cloudjourney.awsfcaj.com/ |

### Thành quả Tuần 5:
- Xây Data Lake nhiều tầng trên S3 và tự động khám phá schema bằng Glue Crawler.
- Chuyển dữ liệu thô sang Parquet partitioned, giảm dung lượng quét và chi phí truy vấn Athena.
- Mô phỏng streaming ingestion bằng Python và Amazon Data Firehose.
