---
title: "Worklog Tuần 2"
date: 2026-10-12
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu Tuần 2:

- Nắm vững thiết kế Amazon VPC (lập kế hoạch IPv4 CIDR, public/private subnet, Internet Gateway, NAT Gateway)
- Hiểu Security Group stateful và Network ACL (NACL) stateless
- Tìm hiểu EC2 IAM Instance Profile, User Data bootstrap và AWS Systems Manager (SSM) Session Manager
- Cấu hình Elastic Load Balancing (ALB) và Auto Scaling Group (ASG) cho kiến trúc có khả năng chịu lỗi

### Công việc thực hiện trong tuần:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 1 | - Nghiên cứu kiến trúc Amazon VPC: <br>&emsp; + Lập kế hoạch IPv4 CIDR block <br>&emsp; + Public Subnet và Private Subnet <br>&emsp; + Route Table, Internet Gateway (IGW) và NAT Gateway | 12/10/2026 | 12/10/2026 | https://cloudjourney.awsfcaj.com/ |
| 2 | - **Thực hành (Custom VPC):** <br>&emsp; + Thiết kế, xây dựng VPC multi-AZ từ đầu <br>&emsp; + Cấu hình route table public/private, Security Group và NACL | 13/10/2026 | 13/10/2026 | https://cloudjourney.awsfcaj.com/ |
| 3 | - Tìm hiểu các thao tác EC2 nâng cao: <br>&emsp; + Script bootstrap EC2 User Data <br>&emsp; + IAM Instance Profile (gắn IAM Role vào EC2) <br>&emsp; + AWS Systems Manager (SSM) Session Manager | 14/10/2026 | 14/10/2026 | https://cloudjourney.awsfcaj.com/ |
| 4 | - **Thực hành (EC2 và IAM Role):** <br>&emsp; + Khởi chạy EC2 trong private subnet <br>&emsp; + Gắn IAM Role vào EC2 và truy cập S3 bằng Python `boto3` mà không hard-code Access Key <br>&emsp; + Kết nối an toàn bằng SSM Session Manager mà không mở Port 22 | 15/10/2026 | 15/10/2026 | https://cloudjourney.awsfcaj.com/ |
| 5 | - Tìm hiểu tính sẵn sàng cao và khả năng mở rộng: <br>&emsp; + Application Load Balancer (ALB), Listener và Target Group <br>&emsp; + Launch Template và EC2 Auto Scaling Group (ASG) | 16/10/2026 | 16/10/2026 | https://cloudjourney.awsfcaj.com/ |
| 6 | - **Thực hành (Kiến trúc HA và quản lý chi phí):** <br>&emsp; + Triển khai ALB phân phối traffic đến EC2 trên hai Availability Zone <br>&emsp; + Kiểm tra và dọn EBS volume chưa gắn cùng Elastic IP (`EC2-Other`) trong Cost Explorer | 17/10/2026 | 17/10/2026 | https://cloudjourney.awsfcaj.com/ |

### Thành quả Tuần 2:

- Xây dựng Amazon VPC multi-AZ với public/private subnet cô lập, Internet Gateway và NAT Gateway.
- Hiểu vì sao gắn IAM Instance Profile (IAM Role) vào EC2 quan trọng hơn hard-code thông tin xác thực tĩnh trong script Python.
- Thực hành truy cập shell an toàn bằng AWS SSM Session Manager mà không để lộ SSH Port 22 hoặc Public IP.
- Cấu hình Application Load Balancer cùng Auto Scaling và xác minh việc dọn tài nguyên mồ côi trong AWS Cost Explorer.
