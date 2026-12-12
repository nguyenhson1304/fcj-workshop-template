---
title: "Nạp bù lịch sử và tiếp nhận dữ liệu hằng ngày"
date: 2026-12-11
weight: 2
chapter: false
pre: "<b>5.4.2.</b>"
---

Sau khi triển khai Bronze S3 bucket, Lambda worker và Step Functions state machine, bạn sẽ nạp bản ghi clickstream lịch sử vào S3 và kích hoạt workflow tiếp nhận dữ liệu hằng ngày được điều phối.

### 1. Tìm hiểu chiến lược tiếp nhận dữ liệu kết hợp

Worker tiếp nhận (infrastructure/src/ingest.py) sử dụng hai phương thức trích xuất phù hợp với đặc tính dữ liệu nguồn:

- **Snapshot đầy đủ hằng ngày (5 bảng Catalog và Benchmark):** Trích xuất toàn bộ brand, cpu_model, gpu_model, laptop_model và laptop_benchmark_result vào s3://laplaptech-bronze/{table}/year=YYYY/month=MM/day=DD/{table}.json.gz.
- **Cửa sổ tăng dần 24 giờ (bảng Clickstream):** Lọc user_event_tracking theo elton_created_at trong ngày UTC liền trước, tránh quét toàn bộ bảng log lịch sử trong các lần chạy hằng ngày.

### 2. Chạy nạp bù Clickstream lịch sử

Để nạp dữ liệu clickstream lịch sử của các tháng trước khi sử dụng các lần chạy tăng dần hằng ngày, chạy tiện ích nạp bù cục bộ từ thư mục gốc repository:

```powershell
cd ..
python infrastructure/src/backfill_events.py
```

Script nhóm bản ghi lịch sử theo ngày sự kiện UTC, nén mỗi batch hằng ngày thành NDJSON nén Gzip (.json.gz) và tải trực tiếp lên đường dẫn phân vùng kiểu Hive (s3://laplaptech-bronze/user_event_tracking/year=YYYY/month=MM/day=DD/).

**[Vị trí ảnh 5.4.2-A: Tiến trình nạp bù lịch sử trong Terminal]**

![Tiến trình nạp bù lịch sử trong Terminal](/images/5-Workshop/5.4-Lab-guide/5.4.2-bronze-ingestion/backfill-events.png)

### 3. Kích hoạt pipeline tiếp nhận dữ liệu hằng ngày trong AWS Step Functions

1. Đăng nhập **AWS Management Console**, xác nhận Region là **us-east-1**, rồi mở **AWS Step Functions**.
2. Chọn **State machines** ở menu bên trái và chọn **laplaptech-ingestion-pipeline**.
3. Chọn **Start execution**, giữ nguyên input JSON mặc định rỗng ({}), rồi chọn **Start execution**.
4. Theo dõi sơ đồ state machine khi thực thi các bước:
   - **RunClickHouseIngest:** Gọi Lambda trong private VPC subnet để trích xuất sáu bảng nguồn vào s3://laplaptech-bronze/.
   - **StartBronzeCrawler:** Kích hoạt laplaptech-bronze-crawler để quét các S3 prefix mới.
   - **WaitForCrawler & CheckCrawlerStatus:** Kiểm tra trạng thái Crawler mỗi 20 giây cho đến khi chuyển từ RUNNING sang READY.
   - **PipelineSucceeded:** Hoàn tất workflow với trạng thái Succeeded.

**[Vị trí ảnh 5.4.2-B: Sơ đồ thực thi AWS Step Functions]**

![Sơ đồ thực thi AWS Step Functions](/images/5-Workshop/5.4-Lab-guide/5.4.2-bronze-ingestion/daily-ingestion.png)