---
title: "Worklog Tuần 7"
date: 2026-11-16
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu Tuần 7:

- Nắm vững các mẫu thiết kế Cloud Data Lake trên Amazon S3 (Medallion Architecture: Bronze/Raw, Silver/Curated, Gold/Analytics)
- Hiểu định dạng file dạng cột (Apache Parquet, Apache ORC) so với định dạng dạng hàng (CSV, JSON) và cách nén (Snappy, GZIP)
- Tối ưu chi phí lưu trữ Data Lake bằng S3 Storage Classes và S3 Lifecycle Policies
- Tìm hiểu open table format hiện đại trên AWS (Apache Iceberg) để hỗ trợ giao dịch ACID trên S3

### Công việc thực hiện trong tuần:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 1 | - Tìm hiểu Cloud Data Lake và Medallion Architecture: <br>&emsp; + Thiết kế các vùng S3 tách biệt `bronze/` (thô), `silver/` (đã làm sạch) và `gold/` (tổng hợp) <br>&emsp; + Tính bất biến dữ liệu, quy ước đặt tên prefix và lựa chọn partition key (tránh partition quá mức với cardinality cao) | 16/11/2026 | 16/11/2026 | https://docs.aws.amazon.com/whitepapers/latest/building-data-lakes/building-data-lake-aws.html |
| 2 | - Tìm hiểu lưu trữ dạng cột và kích thước file: <br>&emsp; + Cấu trúc bên trong Apache Parquet và ORC (row group, column chunk, predicate pushdown) <br>&emsp; + Giải quyết "Small Files Problem" (gom các file JSON/CSV nhỏ thành file Parquet khoảng 128 MB trở lên) | 17/11/2026 | 17/11/2026 | https://docs.aws.amazon.com/athena/latest/ug/columnar-storage.html |
| 3 | - Tìm hiểu S3 Storage Class và tự động hóa Lifecycle cho Data Lake: <br>&emsp; + Phân tầng dữ liệu Hot (`S3 Standard`), Warm (`Standard-IA`) và Cold (`Glacier Instant Retrieval`, `Deep Archive`) <br>&emsp; + Tránh các vấn đề Lifecycle (phí chuyển tầng cho file nhỏ, thời gian lưu trữ tối thiểu, multipart upload chưa hoàn tất) | 18/11/2026 | 18/11/2026 | https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html |
| 4 | - **Thực hành (Phân tầng và gom gọn Data Lake):** <br>&emsp; + Cấu hình S3 Lifecycle để chuyển object trong `bronze/` sau 30 ngày và hủy multipart upload chưa hoàn tất sau 7 ngày <br>&emsp; + Viết script Python `pyarrow`/`pandas` chuyển bản ghi CSV/JSON thô thành Parquet phân vùng, nén Snappy | 19/11/2026 | 19/11/2026 | https://aws.amazon.com/blogs/storage/ |
| 5 | - Tìm hiểu Data Lake có giao dịch (Apache Iceberg trên AWS): <br>&emsp; + Giao dịch ACID, schema evolution, partition evolution và truy vấn time travel trên Amazon S3 | 20/11/2026 | 20/11/2026 | https://docs.aws.amazon.com/athena/latest/ug/querying-iceberg.html |
| 6 | - **Thực hành (Thao tác trên Iceberg Table):** <br>&emsp; + Tạo Apache Iceberg table trên S3 và thử `INSERT`, `UPDATE`, `MERGE INTO` cùng truy vấn time travel | 21/11/2026 | 21/11/2026 | https://docs.aws.amazon.com/athena/latest/ug/querying-iceberg.html |

### Thành quả Tuần 7:

- Thiết kế cấu trúc Medallion Data Lake nhiều vùng trên Amazon S3, có Lifecycle transition tự động và quy tắc dọn multipart upload.
- Chuyển dataset dạng hàng thô thành file Apache Parquet phân vùng, tăng đáng kể hiệu quả nén lưu trữ và đọc dữ liệu.
- Tìm hiểu khả năng Data Lake giao dịch bằng Apache Iceberg trên AWS để hỗ trợ cập nhật từng hàng và schema evolution.
