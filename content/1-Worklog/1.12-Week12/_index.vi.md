---
title: "Worklog Tuần 12"
date: 2026-12-21
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Mục tiêu Tuần 12:

- Điều phối workflow Data Engineering phức tạp, nhiều bước bằng **AWS Step Functions** và **Amazon MWAA (Managed Workflows for Apache Airflow)**
- Hiểu cơ chế quản trị Data Lake tập trung và kiểm soát truy cập chi tiết bằng **AWS Lake Formation**
- Tổng hợp **FinOps** cho Data Engineering (ước tính chi phí, cost allocation tag và Well-Architected Data Analytics Lens)
- Hoàn tất đánh giá thực tập cuối kỳ, kiểm tra tài liệu song ngữ và xác minh dọn dẹp tài khoản AWS

### Công việc thực hiện trong tuần:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 1 | - Tìm hiểu điều phối Data Pipeline trên AWS: <br>&emsp; + AWS Step Functions (workflow Standard và Express, `Retry`, `Catch`, nhánh song song, tích hợp SDK cho Glue/Athena) <br>&emsp; + Tổng quan Amazon MWAA (DAG Apache Airflow được quản lý) và Step Functions | 21/12/2026 | 21/12/2026 | https://docs.aws.amazon.com/step-functions/latest/dg/concepts-error-handling.html |
| 2 | - **Thực hành (Step Functions ETL State Machine):** <br>&emsp; + Xây Step Functions State Machine điều phối Data Ingestion → Glue Crawler → Glue ETL Job → SNS Alert khi lỗi <br>&emsp; + Mô phỏng task lỗi để xác minh retry tự động và thông báo lỗi SNS | 23/12/2026 | 23/12/2026 | https://docs.aws.amazon.com/step-functions/latest/dg/connect-glue.html |
| 3 | - Tìm hiểu quản trị dữ liệu và bảo mật bằng AWS Lake Formation: <br>&emsp; + Mô hình quyền tập trung (bảo mật cấp table, column, row trên Athena, Glue và Redshift) <br>&emsp; + Data lineage, tagging (LF-Tags) và chia sẻ dữ liệu cross-account | 25/12/2026 | 25/12/2026 | https://docs.aws.amazon.com/lake-formation/latest/dg/what-is-lake-formation.html |
| 4 | - Tìm hiểu AWS Well-Architected Data Analytics Lens và FinOps: <br>&emsp; + Rà soát pipeline dữ liệu theo các khía cạnh Operational Excellence, Security, Reliability, Performance và Cost Optimization <br>&emsp; + Cost Allocation Tag, AWS Pricing Calculator và AWS Cost Anomaly Detection | 28/12/2026 | 28/12/2026 | https://docs.aws.amazon.com/wellarchitected/latest/analytics-lens/analytics-lens.html |
| 5 | - Hoàn thiện tài liệu song ngữ và xác minh repository: <br>&emsp; + Kiểm tra file Markdown tiếng Anh, tiếng Việt, Hugo build và triển khai GitHub Pages <br>&emsp; + Kiểm tra tất cả AWS Region trong Cost Explorer và Billing Dashboard để đảm bảo không còn tài nguyên đang tính phí | 30/12/2026 | 30/12/2026 | https://workshop-sample.awsfcaj.com/ |
| 6 | - Tổng kết thực tập và thuyết trình cuối: <br>&emsp; + Trình bày báo cáo cuối kỳ và hoàn tất tổng kết chương trình thực tập FCAJ | 01/01/2027 | 01/01/2027 | https://cloudjourney.awsfcaj.com/ |

### Thành quả Tuần 12:

- Hoàn thành chương trình học 12 tuần gồm **AWS Cloud Foundations (Tuần 1–6)** và **AWS Data Engineering & Analytics (Tuần 7–12)**.
- Xây workflow điều phối chịu lỗi bằng AWS Step Functions, tích hợp Glue Job, xử lý lỗi và cảnh báo SNS.
- Nắm vững các khái niệm quản trị Data Lake chi tiết trong AWS Lake Formation và nguyên tắc Well-Architected FinOps cho nền tảng dữ liệu production.
- Xác minh đã dọn dẹp toàn bộ tài nguyên AWS trên các Region dùng trong lab và hoàn tất website Hugo song ngữ.
