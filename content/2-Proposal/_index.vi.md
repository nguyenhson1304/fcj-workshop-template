---
title: "Đề xuất"
date: 2026-12-10
weight: 2
chapter: false
pre: "  2.  "
---

# Đề xuất

# Nền tảng Cloud Data Lakehouse của LaplapTech

## Giải pháp AWS Serverless & IaC hợp nhất cho việc đánh giá hiệu năng phần cứng và phân tích dữ liệu hành vi người dùng (clickstream)

### 1. Tóm tắt dự án

**Nền tảng Cloud Data Lakehouse của LaplapTech** là một giải pháp kỹ thuật dữ liệu (data engineering) tự động hóa toàn diện, được thiết kế dành riêng cho nền tảng đánh giá và kiểm thử phần cứng của **LaplapTech**. Được xây dựng trên **AWS** và triển khai hoàn toàn thông qua **Terraform (Infrastructure as Code - IaC)**, nền tảng này thực hiện thu thập dữ liệu hàng ngày từ các nguồn: ảnh chụp nhanh (snapshot) danh mục sản phẩm, kết quả kiểm thử phần cứng tại phòng lab, và dữ liệu hành vi người dùng (clickstream) với lưu lượng lớn từ cơ sở dữ liệu ClickHouse từ xa. Dữ liệu được đưa vào cấu trúc **Medallion Data Lakehouse (các tầng Bronze, Silver, Gold)** trên Amazon S3. Thông qua việc sử dụng **AWS Lambda, AWS Step Functions, AWS Glue, Amazon Athena, dbt (dbt-athena)** kết hợp với **Apache Iceberg** và **Metabase**, hệ thống tự động hóa các quy trình làm sạch dữ liệu, xử lý cấu trúc JSON lồng nhau, xây dựng mô hình dữ liệu dạng sao (Star Schema) và tạo báo cáo BI, đồng thời đảm bảo chi phí vận hành ở mức tối thiểu.

### 2. Mô tả vấn đề

#### Vấn đề là gì?

LaplapTech tạo ra các tập dữ liệu không đồng nhất bao gồm: danh mục sản phẩm (thương hiệu, mẫu CPU, mẫu GPU, mẫu laptop), kết quả kiểm thử tại phòng lab (kết quả benchmark laptop) và dữ liệu hành vi người dùng tần suất cao (theo dõi sự kiện người dùng - user event tracking), hiện đang được lưu trữ trong một máy chủ ClickHouse tại chỗ (on-premises). Việc truy vấn trực tiếp trên các dữ liệu thô này gây ra một số trở ngại:

* **Sự phức tạp của dữ liệu hành vi (Clickstream) phi cấu trúc:** Các sự kiện người dùng chứa dữ liệu JSON lồng nhau sâu (như `event_data`, `device`) cùng với các thao tác nhập liệu nhanh (ví dụ: gợi ý tự động - autocomplete), gây khó khăn cho việc truy vấn trực tiếp từ các công cụ BI.

* **Thiếu mô hình dữ liệu phục vụ phân tích:** Các bảng dữ liệu nguồn ở dạng chuẩn hóa (normalized) đòi hỏi các thao tác kết nối (join) phức tạp qua nhiều bước, đồng thời thiếu các chỉ số hiệu suất kinh doanh (KPI) được tính toán sẵn (ví dụ: duy trì hiệu năng pin khi dùng nguồn AC so với DC, hoặc so sánh nhu cầu người dùng với kết quả kiểm thử thực tế). * **Quy trình thủ công và thiếu ổn định:** Việc thực hiện các truy vấn tùy hứng (ad-hoc) mà không có quy trình nạp dữ liệu tự động hàng ngày, lập danh mục lược đồ (schema cataloging) hay kiểm tra chất lượng dữ liệu sẽ dẫn đến các rủi ro như trùng lặp dữ liệu, bảng điều khiển (dashboard) hiển thị thông tin lỗi thời và chi phí truy vấn cao.

#### Giải pháp

Chúng tôi triển khai mô hình **Serverless Medallion Data Lakehouse** trên AWS, được quản lý thông qua Terraform:

1. **Nạp và điều phối dữ liệu tự động:** Amazon EventBridge kích hoạt một state machine trong AWS Step Functions vào lúc 00:00 (UTC+7) mỗi ngày. Quy trình này gọi một hàm AWS Lambda (nằm trong VPC đa vùng khả dụng - Multi-AZ) để trích xuất dữ liệu nhật ký hành vi người dùng (clickstream logs) và các bản chụp dữ liệu danh mục (dimension snapshots) từ ClickHouse, sau đó lưu trữ vào Amazon S3 (tầng `laplaptech-bronze`) dưới định dạng NDJSON nén bằng Gzip.

2. **Lập danh mục lược đồ (Schema Cataloging):** Các AWS Glue Crawler tự động suy luận lược đồ và đăng ký các phân vùng dữ liệu theo kiểu Hive (year=/month=/day=) vào AWS Glue Data Catalog.

3. **Chuyển đổi dữ liệu trong Lakehouse (Tầng Silver & Gold):** Thông qua GitHub Actions, công cụ **dbt-athena** thực hiện chuyển đổi dữ liệu thô thành các bảng định dạng **Apache Iceberg + Parquet**. Dữ liệu được đưa vào tầng `laplaptech-silver` (đã loại bỏ trùng lặp, chuẩn hóa kiểu dữ liệu và làm phẳng cấu trúc JSON) và tầng `laplaptech-gold` (mô hình Star Schema gồm 7 bảng cùng các tập dữ liệu phục vụ nghiệp vụ), đồng thời được kiểm chứng bởi các bài kiểm tra chất lượng dữ liệu tự động.

4. **BI tự phục vụ (Self-Service BI):** Metabase kết nối trực tiếp với Amazon Athena (tầng `laplaptech_gold`) để cung cấp các bảng điều khiển tương tác về nhu cầu sản phẩm, hiệu suất phần cứng và phễu tìm kiếm của người dùng.

#### Lợi ích và Hiệu quả đầu tư (ROI)

* **Tự động hóa vận hành:** Loại bỏ các thao tác trích xuất và chuyển đổi dữ liệu thủ công nhờ các quy trình chạy tự động hàng ngày (thông qua EventBridge, Step Functions và GitHub Actions) cùng khả năng triển khai hạ tầng đồng nhất chỉ với một lệnh duy nhất (`terraform apply`).

* **Ưu tiên thử nghiệm dựa trên dữ liệu:** Xác định các mẫu máy tính xách tay có nhu cầu cao nhưng chưa có dữ liệu kiểm chuẩn (hiện tại chỉ mới bao phủ khoảng 4% các mẫu máy đang lưu hành), từ đó tối ưu hóa việc sử dụng các nguồn lực thử nghiệm phần cứng vốn rất tốn kém.

* **Tối ưu chi phí và hiệu suất truy vấn:** Việc chuyển đổi các tệp nhật ký thô (.json.gz) sang định dạng cột **Apache Parquet / Iceberg** giúp giảm khoảng 80–90% khối lượng dữ liệu cần quét trên Amazon Athena, đồng thời loại bỏ chi phí duy trì các cụm kho dữ liệu (data warehouse cluster) phải chạy liên tục. ### 3. Kiến trúc Giải pháp

Nền tảng này tách biệt các thành phần lưu trữ, siêu dữ liệu (metadata) và tính toán trên một mạng AWS bảo mật với cấu trúc đa vùng sẵn sàng (Multi-AZ) cùng mô hình "Medallion Lakehouse" ba tầng:

![Kiến trúc hệ thống](/images/2-Proposal/system-architecture.png)

#### Các Dịch vụ AWS & Công cụ Mã nguồn mở được sử dụng

* **Terraform (IaC):** Cấu hình và quản lý toàn bộ các tài nguyên AWS — bao gồm mạng, bảo mật, lưu trữ, tính toán, danh mục dữ liệu (catalog) và điều phối — theo phương pháp khai báo (declarative).

* **Amazon VPC (Multi-AZ) & S3 Gateway Endpoint:** Cô lập các tiến trình Lambda trong các mạng con (subnet) riêng tư trên hai Vùng sẵn sàng (Availability Zones - us-east-1a, us-east-1b). Sử dụng NAT Gateway để truy cập ClickHouse bên ngoài và VPC Endpoint (miễn phí) để truyền tải dữ liệu đến S3 thông qua mạng nội bộ AWS.

* **AWS Secrets Manager:** Lưu trữ an toàn thông tin xác thực kết nối tới ClickHouse từ xa (bao gồm host, port, tên người dùng, mật khẩu và tên cơ sở dữ liệu).

* **Amazon EventBridge & AWS Step Functions:** Lên lịch và điều phối quy trình nạp dữ liệu hàng ngày (từ Lambda đến Glue Crawler), tích hợp sẵn cơ chế thử lại (retry) và xử lý lỗi.

* **AWS Lambda (Python 3.11):** Sử dụng thư viện `clickhouse-connect` để trích xuất toàn bộ ảnh chụp nhanh (snapshot) của danh mục dữ liệu cùng các sự kiện phát sinh trong khoảng thời gian 24 giờ gần nhất, sau đó lưu trữ vào S3.