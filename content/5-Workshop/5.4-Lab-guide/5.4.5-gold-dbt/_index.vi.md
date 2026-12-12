---
title: "Xây dựng Gold Star Schema và Marts"
date: 2026-12-11
weight: 5
chapter: false
pre: "<b>5.4.5.</b>"
---

Sau khi hoàn tất tầng Silver đã làm sạch, bạn sẽ xây dựng Gold dimensional Star Schema và các business mart tổng hợp sẵn trong laplaptech_gold để cung cấp dữ liệu cho dashboard BI tự phục vụ.

### 1. Xác minh cấu hình Gold trong dbt_project.yml

Trước khi chạy các model Gold, xác nhận dbt_project.yml ghi đè schema đích và S3 bucket cho model trong models/gold/ để bảng Gold được tạo dưới dạng Apache Iceberg + Parquet trong s3://laplaptech-gold/ và đăng ký trong laplaptech_gold:

```yaml
models:
  laplaptech:
    silver:
      +materialized: table
      +schema: laplaptech_silver
      +table_type: iceberg
      +format: parquet
    gold:
      +materialized: table
      +schema: laplaptech_gold
      +table_type: iceberg
      +format: parquet
      +s3_data_dir: s3://laplaptech-gold/
```

### 2. Xem kiến trúc Gold Star Schema gồm 7 bảng

Các model trong laplaptech/models/gold/ được tổ chức thành ba lớp phân tích:

- **Dimension dùng chung:**
  - **dim_date:** Dimension lịch từ 2020-01-01 đến 2030-12-31, gồm các thuộc tính year, quarter, month, week_of_year, day_of_week và is_weekend.
  - **dim_laptop:** Dimension sản phẩm chính, phi chuẩn hóa laptop_model cùng thương hiệu OEM, CPU model/brand, GPU model/brand, product_segment suy ra (Gaming, Workstation, Ultraportable, Standard), total_carry_weight và cờ has_active_benchmark.
- **Fact table cốt lõi:**
  - **fact_laptop_benchmark:** Các lượt benchmark đang hoạt động trong lab, được bổ sung KPI tính sẵn như office_battery_hours, office_battery_min_per_whr (hiệu quả pin), gb6_multicore_battery_retention_pct (mức duy trì hiệu năng khi rút nguồn AC so với DC) và gb6_multicore_per_kg (tỷ lệ hiệu năng trên trọng lượng).
  - **fact_user_events:** Fact table clickstream đã loại trùng, liên kết với dim_laptop và dim_date, gồm ingestion_latency_seconds cùng cờ người dùng đã xác thực/khách.
- **Business mart tổng hợp sẵn:**
  - **mart_laptop_demand_vs_benchmark:** Kết hợp lượt xem trang từ người dùng, lựa chọn so sánh và mức bao phủ benchmark để gán testing_priority_tier cho kế hoạch kiểm thử laptop trong lab biên tập.
  - **mart_user_sessions:** Tổng hợp mức độ tương tác và phễu theo session (thời lượng session, số laptop riêng biệt đã xem, cờ chuyển đổi tìm kiếm/so sánh).
  - **mart_search_intent:** Dùng window function (LEAD) để gộp các tiền tố autocomplete được gõ nhanh thành truy vấn tìm kiếm cuối cùng và theo dõi tỷ lệ nhấp vào thiết bị sau đó.

### 3. Tạo các model Gold

Chạy dbt để build cả bảy bảng Gold Apache Iceberg trong s3://laplaptech-gold/:

```powershell
dbt run --select gold
```

Xác nhận cả bảy model hoàn thành với trạng thái **OK created sql table model** trong laplaptech_gold.

![Kết quả thực thi dbt Run Gold](/images/5-Workshop/5.4-Lab-guide/5.4.5-gold-dbt/dbt-run-gold.png)

### 4. Tạo và kiểm tra biểu đồ lineage tương tác

Tạo catalog metadata của dự án và khởi chạy website tài liệu dbt tương tác cục bộ:

```powershell
dbt docs generate
dbt docs serve
```

Mở http://localhost:8080 trong trình duyệt và nhấn biểu tượng **Lineage Graph** màu xanh ở góc dưới bên phải để kiểm tra toàn bộ dependency DAG Bronze → Silver → Gold. Nhấn Ctrl + C trong terminal khi đã kiểm tra xong.

**[Vị trí ảnh 5.4.5: Biểu đồ dbt Lineage tương tác]**

![Kết quả thực thi dbt Run Gold](/images/5-Workshop/5.4-Lab-guide/5.4.5-gold-dbt/lineage-graph.png)