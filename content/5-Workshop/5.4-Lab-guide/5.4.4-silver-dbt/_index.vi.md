---
title: "Xây dựng bảng Silver Iceberg bằng dbt"
date: 2026-12-11
weight: 4
chapter: false
pre: "<b>5.4.4.</b>"
---

Trong bước này, bạn sẽ cấu hình dbt-athena và thực thi lớp chuyển đổi Silver để làm sạch log Bronze thô, phân tích payload JSON bán cấu trúc, loại trùng bản ghi snapshot và tạo bảng Apache Iceberg trong s3://laplaptech-silver/.

### 1. Cấu hình dbt Profile cục bộ và xác minh kết nối

Đảm bảo file profile dbt cục bộ (~/.dbt/profiles.yml) được cấu hình để sử dụng Amazon Athena và laplaptech-workgroup. Lưu ý s3_data_naming được đặt thành schema_table_unique vì thao tác thay thế bảng Apache Iceberg yêu cầu vị trí UUID duy nhất trong S3:

```yaml
laplaptech:
  target: dev
  outputs:
    dev:
      type: athena
      s3_staging_dir: s3://laplaptech-gold/athena-query-results/
      s3_data_dir: s3://laplaptech-silver/
      s3_data_naming: schema_table_unique
      region_name: us-east-1
      schema: laplaptech_silver
      database: awsdatacatalog
      work_group: laplaptech-workgroup
      threads: 4
```

Xác minh macros/generate_schema_name.sql có trong dự án dbt để tên schema tùy chỉnh (laplaptech_silver và laplaptech_gold) không bị thêm tiền tố hai lần, sau đó kiểm tra kết nối từ thư mục dbt laplaptech/:

```powershell
cd laplaptech
dbt debug
```

Xác nhận dòng cuối của kết quả là **All checks passed!**.

![Kiểm tra dbt debug](/images/5-Workshop/5.4-Lab-guide/5.4.4-silver-dbt/dbt-debug.png)

### 2. Xem lại logic mô hình hóa tầng Silver

Các model Silver trong laplaptech/models/silver/ giữ nguyên grain 1:1 với sáu entity nguồn, đồng thời tạo thành bảng **Apache Iceberg** được lưu bằng **Parquet nén Snappy**:

- **Loại trùng snapshot (brand, cpu_model, gpu_model, laptop_model, laptop_benchmark_result):** Áp dụng window function ROW_NUMBER() phân vùng theo primary key để chỉ giữ bản ghi mới nhất của mỗi entity qua các snapshot hằng ngày.
- **Chuẩn hóa thuộc tính phần cứng (laptop_model):** Phân tích công suất dạng số từ chuỗi văn bản thành cpu_tdp_w và gpu_tdp_w (DECIMAL(10, 2)).
- **Làm phẳng JSON Clickstream và upsert tăng dần (user_event_tracking):** Trích xuất key lồng nhau từ event_data (page_name, target_laptop_model_id, page_url, referrer_url, pagination_page, search_keyword đã trim/chuyển chữ thường và comparison_device_ids) và device (os_name, os_version, client_device_category, user_agent); chuyển Unix epoch timestamp thành TIMESTAMP, đánh dấu crawler (is_bot) và chạy Apache Iceberg MERGE tăng dần theo event_id.

### 3. Tạo các model Silver

Chạy dbt để build cả sáu bảng Silver Iceberg:

```powershell
dbt run --select silver
```

Xác nhận cả sáu model hoàn thành với trạng thái **OK created sql table model** (và **OK created sql incremental model** cho user_event_tracking) trong laplaptech_silver.

**[Vị trí ảnh 5.4.4: Kết quả thực thi dbt Run Silver]**

![Kết quả thực thi dbt Run Silver](/images/5-Workshop/5.4-Lab-guide/5.4.4-silver-dbt/dbt-run-silver.png)