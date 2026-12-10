---
title: "Blog 1"
date: 2026-11-23
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# Tối ưu lưu trữ Data Lake trên Amazon S3: Storage Classes, Lifecycle Policies và các cạm bẫy chi phí

Khi xây dựng Data Lake nhiều vùng trên **Amazon S3** (`raw/`, `curated/`, `analytics/`), việc giữ toàn bộ dữ liệu trong tầng mặc định **S3 Standard** sẽ trở nên tốn kém khi nhật ký lịch sử và bản sao cơ sở dữ liệu tích lũy theo thời gian. Dựa trên tài liệu chính thức của AWS, bài viết phân tích cách lựa chọn S3 Storage Classes phù hợp với mô hình truy cập dữ liệu và tránh các chi phí phát sinh khó nhận ra.

### Các nội dung chính

- **Phân tầng dữ liệu theo mức độ sử dụng:** Chia đối tượng trong Data Lake thành **Hot** (0–30 ngày, AWS Glue và Amazon Athena truy vấn thường xuyên), **Warm** (30–90 ngày, kiểm tra ad-hoc thỉnh thoảng) và **Cold** (trên 90 ngày, lưu giữ để tuân thủ, kiểm toán hoặc xử lý lại pipeline).
- **Chọn S3 Storage Class phù hợp:**
  - **S3 Standard:** Truy xuất trong vài mili giây, không tính phí truy xuất, phù hợp cho dữ liệu `curated/` và `analytics/` đang được sử dụng.
  - **S3 Standard-IA:** Chi phí lưu trữ thấp hơn, có phí truy xuất theo GB và thời gian lưu trữ tối thiểu 30 ngày cho dữ liệu lịch sử ít truy cập.
  - **S3 Glacier Instant Retrieval:** Tiết kiệm chi phí lưu trữ đáng kể, truy xuất trong vài mili giây (thời gian lưu trữ tối thiểu 90 ngày), phù hợp với dữ liệu `raw/` dài hạn nhưng đôi khi vẫn cần truy vấn bằng Athena ngay lập tức.
  - **S3 Glacier Deep Archive:** Chi phí lưu trữ thấp nhất cho dữ liệu tuân thủ nhiều năm (khôi phục sau 12–48 giờ, thời gian lưu trữ tối thiểu 180 ngày).
  - **S3 Intelligent-Tiering:** Tự động di chuyển tầng lưu trữ và không tính phí truy xuất khi mô hình truy cập không thể dự đoán.
- **Tự động chuyển tầng bằng S3 Lifecycle Policies:** Áp dụng quy tắc theo tiền tố để chuyển dữ liệu `raw/` sang tầng lạnh sau 30 ngày và tự động xóa thư mục staging tạm hoặc kết quả truy vấn Athena sau 7 ngày.
- **Bốn cạm bẫy chi phí cần tránh:**
  1. **Phí chuyển tầng với file nhỏ:** Chuyển hàng triệu file nhỏ (<128 KB) có thể phát sinh phí yêu cầu chuyển đổi vượt quá khoản tiết kiệm lưu trữ; hãy gom file trước hoặc cấu hình bộ lọc kích thước object tối thiểu.
  2. **Phạt do thời gian lưu trữ tối thiểu:** Xóa object trước thời hạn tối thiểu 30, 90 hoặc 180 ngày sẽ dẫn đến phí xóa sớm theo tỷ lệ.
  3. **Multipart upload chưa hoàn tất:** Upload lớn bị gián đoạn để lại các phần có thể tính phí trong bucket; hãy cấu hình quy tắc lifecycle tự động hủy sau 7 ngày.
  4. **Phiên bản không còn hiện hành không được quản lý:** Ghi đè file trong bucket bật versioning sẽ giữ lại các phiên bản cũ vô thời hạn nếu không cấu hình quy tắc hết hạn cho phiên bản không còn hiện hành.

### Liên kết bài viết và tài liệu tham khảo

- **Bài viết trong Facebook Group:** [Xem Blog 1 trên AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj)
![Bằng chứng Blog 1 đã đăng trong AWS Study Group](/images/3-blogposted/01.png)
- **Tài liệu chính thức của AWS:**
  - [Amazon S3 Storage Classes](https://aws.amazon.com/s3/storage-classes/)
  - [Managing Your Storage Lifecycle](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html)
  - [Amazon S3 Pricing](https://aws.amazon.com/s3/pricing/)
