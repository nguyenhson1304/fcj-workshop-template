---
title: "Worklog Tuần 9"
date: 2026-11-30
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu Tuần 9:

- Nắm vững phân tích SQL serverless trên Amazon S3 bằng **Amazon Athena** (engine Presto/Trino)
- Cấu hình **Athena Workgroup** để cô lập kết quả truy vấn, giới hạn dữ liệu quét mỗi truy vấn và quản lý chi phí nhóm
- Tối ưu hiệu năng truy vấn SQL và giảm lượng dữ liệu quét bằng partitioning, Partition Projection và columnar pruning
- Xây view Star Schema chiều (tầng `gold/`) và thực hiện Federated Query trên các nguồn dữ liệu bên ngoài

### Công việc thực hiện trong tuần:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 1 | - Tìm hiểu kiến trúc Amazon Athena và Workgroup: <br>&emsp; + Mô hình thực thi truy vấn serverless và chi phí dựa trên dữ liệu quét <br>&emsp; + Cấu hình Athena Workgroup, mã hóa kết quả truy vấn và giới hạn dữ liệu quét mỗi truy vấn | 30/11/2026 | 30/11/2026 | https://docs.aws.amazon.com/athena/latest/ug/workgroups-procedure.html |
| 2 | - Tìm hiểu điều chỉnh truy vấn Athena và quản lý partition: <br>&emsp; + Partition pruning (lọc bằng mệnh đề `WHERE`), `MSCK REPAIR TABLE` so với `ALTER TABLE ADD PARTITION` <br>&emsp; + Loại bỏ độ trễ metadata `GetPartitions` bằng **Athena Partition Projection** | 01/12/2026 | 01/12/2026 | https://docs.aws.amazon.com/athena/latest/ug/partition-projection.html |
| 3 | - **Thực hành (Đo hiệu quả tối ưu truy vấn):** <br>&emsp; + Chạy các truy vấn phân tích giống nhau trên bảng CSV không phân vùng và bảng Apache Parquet có phân vùng trong Athena <br>&emsp; + So sánh thời gian thực thi và chỉ số `Data scanned` trong Query History của Athena | 02/12/2026 | 02/12/2026 | https://docs.aws.amazon.com/athena/latest/ug/performance-tuning.html |
| 4 | - Tìm hiểu dimensional modeling và CTAS trong Athena: <br>&emsp; + Xây bảng Star Schema tầng `gold/` (Fact và Dimension) bằng `CREATE TABLE AS SELECT` (CTAS) <br>&emsp; + Viết SQL phân tích nâng cao (Window Function, CTE, `UNNEST` cho mảng JSON lồng nhau) | 03/12/2026 | 03/12/2026 | https://docs.aws.amazon.com/athena/latest/ug/ctas.html |
| 5 | - Tìm hiểu Athena Federated Query và Data Connector: <br>&emsp; + Truy vấn dữ liệu từ Amazon RDS, DynamoDB và S3 trong cùng một câu lệnh SQL qua Lambda Connector | 04/12/2026 | 04/12/2026 | https://docs.aws.amazon.com/athena/latest/ug/connect-to-a-data-source.html |
| 6 | - **Thực hành (View phân tích tầng Gold):** <br>&emsp; + Xây bảng Star Schema đã chọn lọc và analytical view trong Athena Workgroup cô lập <br>&emsp; + Xác minh giới hạn quản trị truy vấn và dọn các tạo tác truy vấn tạm | 05/12/2026 | 05/12/2026 | https://docs.aws.amazon.com/athena/latest/ug/performance-tuning.html |

### Thành quả Tuần 9:

- Cấu hình Athena Workgroup riêng với giới hạn dữ liệu quét để kiểm soát chi phí phân tích.
- Đo đối chiếu CSV thô với bảng Parquet phân vùng trong Athena, cho thấy lượng dữ liệu quét và độ trễ truy vấn giảm đáng kể.
- Xây bảng Star Schema chiều (tầng `gold/`) bằng CTAS và hàm Trino SQL nâng cao, đồng thời tìm hiểu Partition Projection.
