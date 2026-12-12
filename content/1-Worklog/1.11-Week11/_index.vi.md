---
title: "Worklog Tuần 11"
date: 2026-12-14
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu Tuần 11:

- Hiểu kiến trúc Cloud Data Warehouse với **Amazon Redshift** và **Redshift Serverless**
- Nắm thiết kế bảng vật lý Redshift (**Distribution Style**, **Sort Key** và encoding nén cột)
- Thực hành nạp dữ liệu hàng loạt tốc độ cao từ S3 (lệnh `COPY`) và truy vấn Data Lake bằng **Redshift Spectrum**
- Xây dashboard BI tương tác và trực quan hóa KPI bằng **Amazon QuickSight**

### Công việc thực hiện trong tuần:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 1 | - Tìm hiểu kiến trúc Amazon Redshift: <br>&emsp; + Leader Node, Compute Node, Slice và Massively Parallel Processing (MPP) <br>&emsp; + Provisioned Cluster (node RA3 với Managed Storage) và **Amazon Redshift Serverless** (RPU) | 14/12/2026 | 14/12/2026 | https://docs.aws.amazon.com/redshift/latest/mgmt/welcome.html |
| 2 | - Tìm hiểu tối ưu bảng Redshift: <br>&emsp; + Distribution Style (`KEY`, `ALL`, `EVEN`, `AUTO`) để giảm trao đổi dữ liệu giữa các node <br>&emsp; + **Sort Key** kiểu Compound và Interleaved, Zone Map để bỏ qua block | 15/12/2026 | 15/12/2026 | https://docs.aws.amazon.com/redshift/latest/dg/t_Distributing_data.html |
| 3 | - **Thực hành (Redshift Serverless và nạp bằng `COPY`):** <br>&emsp; + Cung cấp Redshift Serverless workgroup và namespace <br>&emsp; + Nạp dataset Parquet đã tinh chỉnh từ S3 vào Star Schema table của Redshift bằng lệnh `COPY` song song và IAM Role | 16/12/2026 | 16/12/2026 | https://docs.aws.amazon.com/redshift/latest/dg/r_COPY.html |
| 4 | - Tìm hiểu Redshift Spectrum và tích hợp Lakehouse: <br>&emsp; + Truy vấn trực tiếp bảng Data Lake bên ngoài trên S3 từ Redshift mà không cần nạp dữ liệu <br>&emsp; + Lệnh `UNLOAD` xuất kết quả truy vấn trở lại S3 dưới dạng Parquet | 17/12/2026 | 17/12/2026 | https://docs.aws.amazon.com/redshift/latest/dg/c-getting-started-using-spectrum.html |
| 5 | - Tìm hiểu Business Intelligence bằng Amazon QuickSight: <br>&emsp; + Engine in-memory SPICE và chế độ Direct Query <br>&emsp; + Kết nối QuickSight với Amazon Athena và Amazon Redshift | 18/12/2026 | 18/12/2026 | https://docs.aws.amazon.com/quicksight/latest/user/welcome.html |
| 6 | - **Thực hành (BI Dashboard và dọn dẹp):** <br>&emsp; + Kết nối QuickSight với bảng Gold trong Athena/Redshift và tạo biểu đồ KPI, xu hướng <br>&emsp; + Xóa tài nguyên Redshift Serverless và snapshot để tránh phí RPU/lưu trữ | 19/12/2026 | 19/12/2026 | https://docs.aws.amazon.com/quicksight/latest/user/create-a-data-set.html |

### Thành quả Tuần 11:

- Hiểu hoạt động nội bộ của data warehouse MPP và cách Distribution Style, Sort Key ảnh hưởng trực tiếp đến tốc độ truy vấn Amazon Redshift.
- Nạp dataset Parquet từ S3 vào Redshift Serverless bằng lệnh `COPY` song song và truy vấn bảng Data Lake bên ngoài qua Redshift Spectrum.
- Xây dashboard BI tương tác trong Amazon QuickSight, sử dụng SPICE và dataset Athena/Redshift.
