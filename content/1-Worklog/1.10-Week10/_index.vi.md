---
title: "Worklog Tuần 10"
date: 2026-12-07
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu Tuần 10:

- Hiểu mô hình tiếp nhận dữ liệu streaming thời gian thực và micro-batch trong Data Engineering
- Nắm vững **Amazon Kinesis Data Streams** (Shard, Partition Key, chế độ Provisioned và On-Demand, thời gian lưu giữ)
- Nắm vững **Amazon Data Firehose** (gợi ý Buffering, chuyển đổi inline bằng Lambda, tự động chuyển đổi Parquet, phân phối tới S3/Redshift)
- Tìm hiểu các trường hợp sử dụng và đánh đổi khi sử dụng **Amazon MSK (Managed Streaming for Apache Kafka)**

### Công việc thực hiện trong tuần:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 1 | - Tìm hiểu nền tảng Streaming và Amazon Kinesis Data Streams: <br>&emsp; + Producer, Consumer, Shard, giới hạn thông lượng và thiết kế Partition Key (tránh Hot Shard) <br>&emsp; + Chế độ năng lực On-Demand và Provisioned, Enhanced Fan-Out | 07/12/2026 | 07/12/2026 | https://docs.aws.amazon.com/streams/latest/dev/introduction.html |
| 2 | - Tìm hiểu Amazon Data Firehose: <br>&emsp; + Phân phối gần thời gian thực, không cần quản trị, tới S3, Redshift và OpenSearch <br>&emsp; + Điều chỉnh Buffer Size và Buffer Interval, dynamic partitioning và chuyển đổi JSON sang Parquet trực tiếp | 08/12/2026 | 08/12/2026 | https://docs.aws.amazon.com/firehose/latest/dev/what-is-this-service.html |
| 3 | - **Thực hành (Streaming Producer và Firehose Pipeline):** <br>&emsp; + Viết Python producer dùng `boto3` để gửi sự kiện JSON clickstream/IoT mô phỏng <br>&emsp; + Cấu hình Amazon Data Firehose để buffer, chuyển đổi qua Lambda và phân phối file Parquet phân vùng lên S3 | 09/12/2026 | 09/12/2026 | https://docs.aws.amazon.com/firehose/latest/dev/basic-create.html |
| 4 | - Tìm hiểu xử lý Stream và phân tích thời gian thực: <br>&emsp; + Consumer Kinesis Stream bằng AWS Lambda (Event Source Mapping, batch window, bisect-on-error) <br>&emsp; + Amazon Managed Service for Apache Flink (tổng hợp tumbling/sliding window thời gian thực) | 10/12/2026 | 10/12/2026 | https://docs.aws.amazon.com/lambda/latest/dg/with-kinesis.html |
| 5 | - So sánh dịch vụ Streaming trên AWS: <br>&emsp; + Amazon Kinesis Data Streams, Amazon Data Firehose và Amazon MSK (Apache Kafka) | 11/12/2026 | 11/12/2026 | https://aws.amazon.com/streaming-data/ |
| 6 | - **Thực hành (Giám sát Stream và dọn dẹp):** <br>&emsp; + Theo dõi `IncomingRecords`, `WriteProvisionedThroughputExceeded` và độ mới dữ liệu phân phối Firehose trong CloudWatch <br>&emsp; + Xóa Kinesis Stream và Firehose delivery stream sau khi kiểm thử | 12/12/2026 | 12/12/2026 | https://docs.aws.amazon.com/firehose/latest/dev/monitoring.html |

### Thành quả Tuần 10:

- Hiểu cách lập kế hoạch năng lực shard, phân phối Partition Key và tiêu thụ stream có khả năng chịu lỗi trong Amazon Kinesis.
- Xây pipeline tiếp nhận streaming từ đầu đến cuối bằng Python `boto3` producer và Amazon Data Firehose, tự động chuyển đổi dữ liệu sang Parquet trong S3.
- Học cách theo dõi độ trễ stream và chỉ số thông lượng trong CloudWatch, đồng thời so sánh kiến trúc Kinesis, Firehose và Amazon MSK.
