---
title: "Worklog Tuần 2"
date: 2026-10-12
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu Tuần 2:

- Nghiên cứu kiến trúc Amazon VPC: CIDR, public/private subnet, Internet Gateway và NAT Gateway
- Phân biệt Security Groups stateful và Network ACLs stateless
- Tìm hiểu vòng đời EC2, các hình thức mua, User Data và Instance Role
- Học Elastic Load Balancing (ALB) và EC2 Auto Scaling Groups (ASG) để đảm bảo tính sẵn sàng cao

### Công việc thực hiện trong tuần:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 1 | Học VPC cơ bản: lập kế hoạch CIDR, public/private subnet, route table, IGW và NAT Gateway | 12/10/2026 | 12/10/2026 | https://cloudjourney.awsfcaj.com/ |
| 2 | Thực hành: tạo custom multi-AZ VPC, cấu hình route table, Security Group và NACL | 13/10/2026 | 13/10/2026 | https://cloudjourney.awsfcaj.com/ |
| 3 | Học EC2 nâng cao: User Data, IAM Instance Profile và Systems Manager Session Manager | 14/10/2026 | 14/10/2026 | https://cloudjourney.awsfcaj.com/ |
| 4 | Thực hành: khởi tạo EC2 trong private subnet, gắn IAM Role và truy cập S3 bằng boto3/AWS CLI không dùng Access Key | 15/10/2026 | 15/10/2026 | https://cloudjourney.awsfcaj.com/ |
| 5 | Học tính sẵn sàng và mở rộng: ALB, Target Groups, Launch Templates và ASG | 16/10/2026 | 16/10/2026 | https://cloudjourney.awsfcaj.com/ |
| 6 | Triển khai ALB phân phối HTTP traffic qua hai AZ; kiểm tra và dọn tài nguyên EBS, Elastic IP và NAT Gateway | 17/10/2026 | 17/10/2026 | https://cloudjourney.awsfcaj.com/ |

### Thành quả Tuần 2:

- Xây dựng Amazon VPC tùy chỉnh với public/private subnet trên nhiều Availability Zone.
- Hiểu lợi ích của IAM Role trên EC2 thay vì lưu static Access Key trong mã nguồn.
- Cấu hình ALB và Auto Scaling để xử lý tăng tải và tăng khả năng chịu lỗi.
- Kiểm tra, dọn EBS volume không gắn và Elastic IP để tránh chi phí `EC2-Other` ngoài ý muốn.
