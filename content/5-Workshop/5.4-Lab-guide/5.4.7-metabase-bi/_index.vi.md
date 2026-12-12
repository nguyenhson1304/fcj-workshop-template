---
title: "Triển khai BI Dashboard bằng Metabase"
date: 2026-12-11
weight: 7
chapter: false
pre: "<b>5.4.7.</b>"
---

Trong bước triển khai cuối, bạn sẽ chạy Metabase BI tự host bằng Docker Compose, kết nối với schema laplaptech_gold trong Amazon Athena và xây dựng dashboard tương tác cho lãnh đạo.

### 1. Khởi chạy dịch vụ Metabase cục bộ

Quay lại thư mục gốc repository, nơi có docker-compose.yml, và khởi chạy container ở chế độ detached:

```powershell
cd ..
docker compose up -d
```

Chờ khoảng 45 giây để máy chủ Metabase khởi tạo, sau đó mở http://localhost:3000 trong trình duyệt và hoàn tất thiết lập tài khoản admin ban đầu.

### 2. Kết nối Metabase với Amazon Athena (laplaptech_gold)

1. Nhấn **Settings gear icon** ở góc trên bên phải → **Admin settings** → **Databases** → **Add database**.
2. Điền thông số kết nối:
   - **Database type:** Amazon Athena
   - **Display name:** LaplapTech Gold
   - **Region:** us-east-1
   - **Workgroup:** laplaptech-workgroup
   - **S3 staging directory:** s3://laplaptech-gold/athena-query-results/
   - **Catalog:** AwsDataCatalog
   - **AWS Access Key ID:** AWS IAM Access Key ID của bạn
   - **AWS Secret Access Key:** AWS IAM Secret Access Key của bạn
   - **Schemas:** Chọn **Only these...** và nhập laplaptech_gold
3. Nhấn **Save** và chờ Metabase đồng bộ bảy Gold table.

**[Vị trí ảnh 5.4.7-A: Kết nối Amazon Athena trong Metabase]**

![Kết nối Amazon Athena trong Metabase](/images/5-Workshop/5.4-Lab-guide/5.4.7-metabase-bi/add-athena.png)

### 3. Xây dựng Dashboard phân tích

Tạo hai dashboard tương tác trong **Our analytics**:

- **Dashboard 1 — Nhu cầu sản phẩm và mức bao phủ Benchmark:**
  - Truy vấn mart_laptop_demand_vs_benchmark và dim_laptop để hiển thị mức bao phủ benchmark tổng thể (tỷ lệ model đang hoạt động trong catalog đã được kiểm thử), xếp hạng laptop chưa benchmark có nhiều lượt xem trang và lựa chọn so sánh nhất, đồng thời phân tích nhu cầu theo thương hiệu OEM và phân khúc sản phẩm.
- **Dashboard 2 — Phễu khám phá của người dùng và ý định tìm kiếm:**
  - Truy vấn mart_user_sessions và mart_search_intent để hiển thị tỷ lệ traffic người dùng/bot, trực quan hóa phễu khám phá 4 giai đoạn (Session → Search → Device Detail View → Comparison), so sánh mức tương tác Desktop và Mobile, đồng thời xác định các truy vấn có lượng tìm kiếm cao nhưng tỷ lệ nhấp thấp.

**[Vị trí ảnh 5.4.7-B: Dashboard phân tích Metabase cho lãnh đạo]**

![Dashboard phân tích Metabase](/images/5-Workshop/5.4-Lab-guide/5.4.7-metabase-bi/dashboard-01.png)

![Dashboard phân tích Metabase](/images/5-Workshop/5.4-Lab-guide/5.4.7-metabase-bi/dashboard-02.png)