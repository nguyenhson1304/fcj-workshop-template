---
title: "Kiểm thử và xác thực"
date: 2026-12-11
weight: 5
chapter: false
pre: "<b>5.5.</b>"
---

Để đảm bảo độ tin cậy production, độ chính xác dữ liệu và kiểm soát chi phí trong LaplapTech Lakehouse, hãy thực hiện bốn bước xác thực sau trên log giám sát AWS, kiểm tra chất lượng dbt, truy vấn SQL Athena và AWS Billing[cite: 3, 4, 5, 6].

### 1. Log tiếp nhận dữ liệu và điều phối (Step Functions và CloudWatch)

- **Lịch sử thực thi AWS Step Functions:** Mở **AWS Step Functions** → **laplaptech-ingestion-pipeline** → **Executions** và kiểm tra lần chạy mới nhất. Xác minh RunClickHouseIngest, StartBronzeCrawler, CheckCrawlerStatus và PipelineSucceeded đều hoàn tất mà không retry hoặc lỗi task.
- **Amazon CloudWatch Logs:** Mở **CloudWatch** → **Log groups** → **/aws/lambda/laplaptech-clickhouse-ingest** và kiểm tra log stream mới nhất. Xác nhận cả sáu bảng đều ghi số lượng hàng đã xuất vào s3://laplaptech-bronze/ và thời gian thực thi thấp hơn nhiều so với timeout 300 giây (khoảng 2–5 giây cho lần chạy tăng dần hằng ngày)[cite: 4, 7].

**[Vị trí ảnh 5.5-A: Log thực thi Lambda trong CloudWatch]**

![Log thực thi Lambda trong CloudWatch](/images/5-Workshop/5.5-Testing-validation/cloudwatch.png)

### 2. Cổng kiểm soát chất lượng dữ liệu tự động (dbt test)

Chạy toàn bộ bộ kiểm thử dbt từ thư mục laplaptech/ để xác thực tính duy nhất của primary key, ràng buộc not-null, giá trị danh mục được chấp nhận và tính toàn vẹn tham chiếu giữa các model Silver và Gold[cite: 6, 7]:

```powershell
cd laplaptech
dbt test
```

Xác nhận cả 127 kiểm tra schema và dữ liệu tùy chỉnh đều đạt (**PASS=127**, **ERROR=0**)[cite: 6, 7].

**[Vị trí ảnh 5.5-B: Kết quả bộ kiểm tra chất lượng dbt]**

![Kiểm thử dbt](/images/5-Workshop/5.5-Testing-validation/dbt-test.png)

### 3. Đối soát KPI và số lượng hàng từ đầu đến cuối trong Amazon Athena

Chạy truy vấn xác thực xuyên tầng trong **Amazon Athena** (laplaptech-workgroup) để kiểm tra số lượng hàng giữa Bronze, Silver, Gold và xác nhận KPI nghiệp vụ đã được điền:

```sql
SELECT 'bronze_events' AS layer, COUNT(*) AS row_count FROM laplaptech_bronze.user_event_tracking
UNION ALL
SELECT 'silver_events' AS layer, COUNT(*) AS row_count FROM laplaptech_silver.user_event_tracking
UNION ALL
SELECT 'gold_human_events' AS layer, COUNT(*) AS row_count FROM laplaptech_gold.fact_user_events
UNION ALL
SELECT 'gold_sessions' AS layer, COUNT(*) AS row_count FROM laplaptech_gold.mart_user_sessions;
```

**[Vị trí ảnh 5.5-C: Đối soát xuyên tầng trong Amazon Athena]**

![Truy vấn](/images/5-Workshop/5.5-Testing-validation/query.png)