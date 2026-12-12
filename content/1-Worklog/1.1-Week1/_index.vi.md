---
title: "Worklog Tuần 1"
date: 2026-10-05
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Mục tiêu Tuần 1:

- Xem video giới thiệu chương trình First Cloud AI Journey (FCAJ) và tìm hiểu nội quy thực tập
- Kết nối và làm quen với các thành viên, mentor của First Cloud AI Journey
- Thiết lập repository tài liệu workshop Hugo cục bộ (`fcj-workshop-template`)
- Vẽ sơ đồ kiến trúc AWS cơ bản bằng draw.io với bộ biểu tượng AWS chính thức
- Tìm hiểu AWS Global Infrastructure và thực hành các thao tác cơ bản trên AWS Management Console và AWS CLI

### Công việc thực hiện trong tuần:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 1 | - Xem video giới thiệu chương trình <br> - Làm quen với các thành viên FCAJ <br> - Fork và clone GitHub repository `fcj-workshop-template`, thiết lập Hugo trên máy | 05/10/2026 | 05/10/2026 | 1. https://youtu.be/AQlsd0nWdZk?si=5Oo3c9YQ7nvjW9G2 <br> 2. https://github.com/thienluhoan/fcj-workshop-template |
| 2 | - Vẽ sơ đồ kiến trúc AWS bằng draw.io <br> - Đọc và ghi chú nội quy, quy định tại đơn vị thực tập | 06/10/2026 | 06/10/2026 | 1. https://hcm-rules.awsfcaj.com/1-regulations/ <br> 2. https://youtu.be/l8isyDe-GwY?si=F5kKlwC5ExutL2yQ |
| 3 | - Tìm hiểu kiến thức nền tảng về AWS: <br>&emsp; + Vì sao nên sử dụng điện toán đám mây và AWS? <br>&emsp; + AWS Global Infrastructure (Region, Availability Zone, Edge Location) <br>&emsp; + Shared Responsibility Model | 07/10/2026 | 07/10/2026 | https://www.youtube.com/playlist?list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i |
| 4 | - Tạo tài khoản AWS Free Tier và bật MFA cho Root <br> - Làm quen với AWS Management Console <br> - Thiết lập Billing Alerts, AWS Budgets và kiểm tra Cost Explorer | 08/10/2026 | 08/10/2026 | https://cloudjourney.awsfcaj.com/ |
| 5 | - Tìm hiểu kiến thức cơ bản về AWS IAM, Amazon VPC và Amazon EC2: <br>&emsp; + IAM Users, Groups, Roles và Policies <br>&emsp; + Subnet, Route Table, Security Group <br>&emsp; + EC2 Instance Type, Key Pair và AMI | 09/10/2026 | 09/10/2026 | https://cloudjourney.awsfcaj.com/ |
| 6 | - **Thực hành:** <br>&emsp; + Khởi chạy Amazon Linux EC2 và kết nối qua SSH/EC2 Instance Connect <br>&emsp; + Gắn, định dạng và mount EBS volume <br>&emsp; + Cài đặt, cấu hình AWS CLI (`aws configure`) | 10/10/2026 | 10/10/2026 | https://cloudjourney.awsfcaj.com/ |

### Thành quả Tuần 1:

- Kết nối với mentor và các thực tập sinh FCAJ; nắm được lộ trình chương trình, nội quy và tiêu chuẩn tài liệu.
- Fork và cấu hình template Hugo static site cục bộ để ghi lại tiến độ hằng tuần.
- Hiểu AWS Global Infrastructure và các nhóm dịch vụ cốt lõi (Compute, Storage, Networking, Database, Security).
- Tạo và bảo mật tài khoản AWS Free Tier bằng MFA và AWS Budgets để theo dõi chi phí ngay từ đầu.
- Cài đặt, cấu hình AWS CLI (`Access Key`, `Secret Key`, `Default Region`) và thực hành các lệnh cơ bản (`aws sts get-caller-identity`, `aws ec2 describe-regions`, `aws ec2 describe-instances`).
- Khởi chạy Amazon Linux EC2, kết nối bằng SSH/EC2 Instance Connect và gắn EBS volume.
