---
title: "Đề xuất"
date: 2026-12-10
weight: 2
chapter: false
pre: "  2.  "
---

# Đề xuất

# Nền tảng Cloud Data Lakehouse LaplapTech

## Giải pháp AWS Serverless và IaC hợp nhất cho phân tích benchmark phần cứng và clickstream

### 1. Tóm tắt điều hành

**Nền tảng Cloud Data Lakehouse LaplapTech** là giải pháp kỹ thuật dữ liệu tự động từ đầu đến cuối, được thiết kế cho nền tảng đánh giá và benchmark phần cứng **LaplapTech**. Được xây dựng trên **AWS** và cung cấp hoàn toàn bằng **Terraform (Infrastructure as Code)**, nền tảng tiếp nhận snapshot danh mục quan hệ hằng ngày, số liệu benchmark thực tế trong phòng lab và log clickstream web có lưu lượng lớn từ cơ sở dữ liệu ClickHouse từ xa vào **Medallion Data Lakehouse** ba tầng (Bronze, Silver, Gold) trên Amazon S3. Sử dụng **AWS Lambda**, **AWS Step Functions**, **AWS Glue**, **Amazon Athena**, **dbt (dbt-athena)** với **Apache Iceberg** và **Metabase**, hệ thống tự động làm sạch dữ liệu, làm phẳng JSON bán cấu trúc, mô hình hóa Star Schema và lập báo cáo BI, đồng thời duy trì chi phí vận hành ở mức thấp.

### 2. Phát biểu vấn đề

#### Vấn đề là gì?

LaplapTech tạo ra nhiều tập dữ liệu không đồng nhất trong danh mục sản phẩm (brand, cpu_model, gpu_model, laptop_model), kết quả kiểm thử trong phòng lab (laptop_benchmark_result) và telemetry người dùng tần suất cao (user_event_tracking), được lưu trên máy chủ ClickHouse tại chỗ. Việc truy vấn trực tiếp log production thô gây ra một số nút thắt:

* **Clickstream có cấu trúc phức tạp:** Sự kiện người dùng chứa payload JSON lồng nhau nhiều cấp (event_data, device) và các lần gõ phím autocomplete liên tục, khó truy vấn trực tiếp bằng công cụ BI.

* **Thiếu mô hình dữ liệu phân tích:** Các bảng nguồn đã chuẩn hóa đòi hỏi nhiều bước join phức tạp và thiếu KPI nghiệp vụ được tính sẵn (chẳng hạn mức duy trì hiệu năng pin khi dùng AC so với DC hoặc mức độ bao phủ benchmark so với nhu cầu).

* **Quy trình thủ công và thiếu ổn định:** Chạy truy vấn tùy thời điểm mà không có tiếp nhận dữ liệu hằng ngày tự động, lập catalog schema hay kiểm thử chất lượng dữ liệu sẽ dẫn đến nguy cơ trùng lặp dữ liệu, dashboard lỗi thời và chi phí truy vấn cao.

#### Giải pháp

Chúng tôi triển khai **Serverless Medallion Data Lakehouse** trên AWS và quản lý bằng Terraform:

1. **Tiếp nhận và điều phối tự động:** Amazon EventBridge kích hoạt state machine AWS Step Functions hằng ngày lúc 12:00 AM (UTC+7), gọi hàm AWS Lambda bên trong VPC Multi-AZ để trích xuất log clickstream tăng dần và snapshot dimension từ ClickHouse vào Amazon S3 (laplaptech-bronze) dưới dạng NDJSON nén Gzip.

2. **Lập catalog schema:** AWS Glue Crawler tự động suy luận schema và đăng ký các phân vùng ngày theo kiểu Hive (year=/month=/day=) trong AWS Glue Data Catalog.

3. **Chuyển đổi Lakehouse (Silver và Gold):** Được kích hoạt thông qua GitHub Actions, **dbt-athena** chuyển đổi dữ liệu thô thành các bảng **Apache Iceberg + Parquet** trong laplaptech-silver (các entity đã loại trùng, định kiểu và làm phẳng JSON) và laplaptech-gold (Star Schema gồm 7 bảng và lớp business mart), được xác thực bằng các bài kiểm tra chất lượng dữ liệu tự động.

4. **BI tự phục vụ:** Metabase kết nối trực tiếp với Amazon Athena (laplaptech_gold) để cung cấp dashboard tương tác về nhu cầu sản phẩm, hiệu quả phần cứng và phễu tìm kiếm của người dùng.

#### Lợi ích và lợi tức đầu tư

* **Tự động hóa vận hành:** Loại bỏ việc trích xuất và chuyển đổi dữ liệu thủ công bằng pipeline hằng ngày theo lịch (EventBridge + Step Functions + GitHub Actions) và triển khai hạ tầng có thể tái lập chỉ bằng một lệnh (`terraform apply`).

* **Ưu tiên phòng lab dựa trên dữ liệu:** Xác định laptop có nhu cầu cao nhưng chưa có benchmark trong phòng lab (hiện chỉ khoảng 4% danh mục model đang hoạt động được bao phủ), qua đó tối ưu nguồn lực kiểm thử phần cứng có chi phí cao.

* **Hiệu quả chi phí và truy vấn:** Chuyển log `.json.gz` thô thành các bảng dạng cột **Apache Parquet / Iceberg** giúp giảm khoảng 80–90% lượng dữ liệu Amazon Athena quét, đồng thời tránh chi phí duy trì cụm data warehouse luôn bật.

### 3. Kiến trúc giải pháp

Nền tảng tách biệt lớp lưu trữ, metadata và compute trên mạng AWS Multi-AZ an toàn cùng Lakehouse Medallion ba tầng:

![Kiến trúc hệ thống](/images/2-Proposal/system-architecture.png)

#### Các dịch vụ AWS và công cụ mã nguồn mở được sử dụng

* **Terraform (IaC):** Khai báo, cung cấp và quản lý toàn bộ tài nguyên mạng, bảo mật, lưu trữ, compute, catalog và điều phối trên AWS.

* **Amazon VPC (Multi-AZ) và S3 Gateway Endpoint:** Cô lập Lambda worker trong private subnet trên hai Availability Zone (us-east-1a, us-east-1b), sử dụng NAT Gateway để kết nối ClickHouse bên ngoài và VPC Endpoint miễn phí để truyền dữ liệu riêng tư tới S3.

* **AWS Secrets Manager:** Lưu an toàn thông tin xác thực kết nối ClickHouse từ xa (host, port, username, password, database).

* **Amazon EventBridge và AWS Step Functions:** Lên lịch và điều phối quy trình tiếp nhận dữ liệu hằng ngày (Lambda → Glue Crawler), tích hợp xử lý lỗi và retry.

* **AWS Lambda (Python 3.11):** Chạy clickhouse-connect để trích xuất snapshot toàn bộ catalog và các khoảng sự kiện tăng dần trong 24 giờ vào S3.

* **Amazon S3 (lưu trữ Medallion):** Ba bucket riêng biệt (laplaptech-bronze, laplaptech-silver, laplaptech-gold) lưu file `.json.gz` thô và tập dữ liệu `.parquet` đã chuyển đổi.

* **AWS Glue Data Catalog và Crawler:** Đăng ký metadata bảng và phân vùng ngày trong các namespace Bronze, Silver và Gold.

* **Amazon Athena và dbt (dbt-athena):** Công cụ SQL serverless Trino/Presto thực thi các phép chuyển đổi dbt để tạo bảng **Apache Iceberg** và chạy kiểm tra schema/toàn vẹn dữ liệu tự động.

* **GitHub Actions và Metabase:** Tự động chạy dbt build hằng ngày và cung cấp dashboard tương tác cho lãnh đạo.

#### Thiết kế thành phần

* **Tầng Bronze (laplaptech-bronze):** Vùng tiếp nhận bất biến, lưu file NDJSON thô phân vùng theo ngày (`year=YYYY/month=MM/day=DD/`) cho 6 bảng nguồn.

* **Tầng Silver (laplaptech-silver):** Các bảng Apache Iceberg đã làm sạch; loại trùng bản ghi snapshot bằng window function, làm phẳng thuộc tính JSON lồng nhau trong event_data và device, lọc bot traffic và chuẩn hóa kiểu dữ liệu.

* **Tầng Gold (laplaptech-gold):** Star Schema dạng dimensional gồm 2 dimension dùng chung (dim_laptop, dim_date), 2 fact table (fact_laptop_benchmark, fact_user_events) và 3 business mart (mart_laptop_demand_vs_benchmark, mart_user_sessions, mart_search_intent).

### 4. Triển khai kỹ thuật

#### Các giai đoạn triển khai

1. **Khảo sát và thiết kế kiến trúc (Tuần 1):** Phân tích 6 schema nguồn ClickHouse, xác định 5 vấn đề nghiệp vụ cốt lõi và thiết kế kiến trúc AWS Lakehouse Multi-AZ.

2. **Cung cấp hạ tầng bằng Infrastructure as Code (Tuần 2):** Viết cấu hình Terraform dạng module (main.tf, variables.tf, outputs.tf) để triển khai mạng VPC, S3 bucket, IAM role, Secrets Manager, Lambda, Glue, Athena, EventBridge và Step Functions.

3. **Tiếp nhận dữ liệu và nạp bù lịch sử (Tuần 3):** Phát triển script Python (ingest.py và backfill_events.py) để nạp khoảng 793.000+ bản ghi clickstream lịch sử và bảng catalog vào Bronze S3, sau đó lập catalog bằng Glue Crawler.

4. **Mô hình hóa Lakehouse, tự động hóa và BI (Tuần 4):** Triển khai model Iceberg Silver và Gold bằng dbt-athena, cấu hình kiểm tra chất lượng dữ liệu dbt tự động, lên lịch chạy hằng ngày qua GitHub Actions và xây dựng dashboard Metabase.

#### Yêu cầu kỹ thuật

* **Môi trường Cloud và IaC:** AWS Account (us-east-1), Terraform CLI, AWS CLI và Python 3.11 cùng clickhouse-connect, dbt-core và dbt-athena-community.

* **Khối lượng và định dạng dữ liệu:** Các model laptop đang hoạt động trong catalog, các lần chạy kiểm thử benchmark và khoảng 793.596 sự kiện người dùng đã loại trùng trong 89.864 phiên; được chuyển từ NDJSON nén Gzip sang Parquet nén Snappy, với metadata Apache Iceberg.

### 5. Lộ trình và các mốc triển khai

* **Tuần 1 — Lập kế hoạch và khảo sát schema:** Hoàn thành từ điển dữ liệu nguồn, xác định vấn đề nghiệp vụ và sơ đồ kiến trúc AWS.

* **Tuần 2 — Cung cấp hạ tầng:** Triển khai tài nguyên AWS cốt lõi bằng `terraform apply` và xác minh kết nối của private subnet trong VPC.

* **Tuần 3 — Tiếp nhận và lập catalog Bronze:** Thực hiện nạp bù dữ liệu lịch sử (`backfill_events.py`), kiểm thử Lambda tăng dần hằng ngày và đăng ký metadata bằng Glue Crawler.

* **Tuần 4 — Chuyển đổi Silver/Gold, CI/CD và BI:** Xây dựng đủ 13 model Iceberg Silver/Gold, vượt qua toàn bộ kiểm tra dbt, bật lịch chạy hằng ngày bằng EventBridge và GitHub Actions, đồng thời xuất bản dashboard Metabase.

### 6. Ước tính ngân sách

#### Chi phí hạ tầng và vận hành (ước tính hàng tháng)

*(Lưu ý: Chi phí phản ánh việc sử dụng để phát triển/demo đang hoạt động tại us-east-1; chạy `terraform destroy` khi không sử dụng sẽ loại bỏ chi phí NAT Gateway VPC phát sinh liên tục.)*

* **Dịch vụ AWS:**

  * **Amazon S3 Standard:** khoảng $0.05/tháng (khoảng 1–2 GB trên các bucket Bronze, Silver, Gold).

  * **AWS Lambda:** $0.00/tháng (nằm trong AWS Free Tier: 1 lần gọi mỗi ngày, bộ nhớ 512–1024 MB).

  * **AWS Step Functions và EventBridge:** $0.00/tháng (nằm trong Free Tier: khoảng 30 state transition/tháng).

  * **AWS Glue Data Catalog và Crawler:** khoảng $0.15/tháng (miễn phí 1 triệu catalog object đầu tiên; thời gian DPU chạy Crawler mỗi ngày ở mức tối thiểu).

  * **Amazon Athena:** khoảng $0.10/tháng ($5.00/TB dữ liệu quét; nén Parquet giúp lượng quét hằng ngày của dbt và BI duy trì dưới vài GB).

  * **AWS Secrets Manager:** $0.40/tháng (1 secret lưu thông tin xác thực ClickHouse).

  * **Amazon VPC (NAT Gateway — 1 AZ):** khoảng $32.40/tháng (khoảng $0.045/giờ nếu chạy liên tục 24/7; khoảng $1.08/ngày trong những ngày workshop/demo hoạt động).

* **Công cụ bên thứ ba / mã nguồn mở:**

  * **Terraform, dbt-athena, GitHub Actions, Metabase (Local/Docker):** $0.00/tháng.

**Tổng ước tính:** **khoảng $0.70/tháng** (chỉ stack dữ liệu serverless) hoặc **khoảng $33.10/tháng** (bao gồm NAT Gateway một AZ chạy 24/7).

### 7. Đánh giá rủi ro

#### Ma trận rủi ro

* **Chi phí NAT Gateway khi nhàn rỗi vượt dự toán:** Khả năng cao nếu để chạy liên tục, ảnh hưởng ngân sách ở mức trung bình.

* **Trùng lặp clickstream do các cửa sổ tiếp nhận dữ liệu chồng lấn:** Khả năng trung bình, ảnh hưởng lớn đến độ chính xác phân tích.

* **Schema ClickHouse upstream hoặc JSON key thay đổi:** Khả năng thấp, ảnh hưởng trung bình đến việc pipeline bị lỗi.

* **Kết nối ClickHouse từ xa hết thời gian chờ:** Khả năng thấp, ảnh hưởng trung bình đến độ mới của dữ liệu hằng ngày.

#### Chiến lược giảm thiểu

* **Kiểm soát chi phí:** Quản lý toàn bộ hạ tầng bằng Terraform để có thể khởi tạo môi trường phục vụ workshop/demo và hủy sau đó (`terraform destroy`), đồng thời thiết lập cảnh báo AWS Billing.

* **Tính idempotent và loại trùng:** Áp dụng cơ chế loại trùng xác định bằng window function (`ROW_NUMBER()`) và thao tác upsert Apache Iceberg MERGE theo event_id trong tầng Silver để chạy lại không làm trùng bản ghi.

* **Kiểm soát chất lượng dữ liệu tự động:** Bắt buộc các kiểm tra dbt tự động (unique, not_null, accepted_values, relationships) trong CI/CD trước khi dữ liệu được sử dụng ở lớp BI downstream.

* **Điều phối chịu lỗi:** Cấu hình chính sách retry trong AWS Step Functions với exponential backoff để xử lý gián đoạn mạng tạm thời.

#### Kế hoạch dự phòng

* **Khôi phục pipeline khi lỗi:** Vì tầng Bronze lưu các snapshot thô bất biến, phân vùng theo ngày trên S3, mọi lỗi trong logic Silver hoặc Gold đều có thể được sửa và tạo lại sạch bằng `dbt build --full-refresh` mà không cần truy vấn lại cơ sở dữ liệu nguồn.

### 8. Kết quả kỳ vọng

#### Cải tiến kỹ thuật

* **Lakehouse tự động từ đầu đến cuối:** Thay thế các truy vấn SQL tùy thời điểm trên log thô bằng pipeline Bronze → Silver → Gold tự động làm mới hằng ngày, sử dụng Apache Iceberg và Parquet.

* **Hạ tầng Cloud có thể tái lập:** Toàn bộ môi trường AWS được quản lý phiên bản bằng Terraform, cho phép triển khai hoặc hủy nhanh trong vài phút.

#### Giá trị dài hạn và giá trị Workshop

* **Phân tích sản phẩm có thể hành động:** Cung cấp dashboard Metabase sẵn sàng sử dụng để theo dõi hiệu quả benchmark phần cứng, ý định tìm kiếm và các khoảng trống kiểm thử.

* **Blueprint tham khảo có thể tái sử dụng:** Làm mẫu workshop thực hành về các best practice Data Engineering hiện đại (IaC, Serverless ETL, Medallion Architecture, Open Table Format và Analytics Engineering).