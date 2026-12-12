---
title: "Event 2"
date: 2026-10-31
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Báo cáo tổng kết: “FCAJ Community Day”

### Thông tin sự kiện

- **Tên sự kiện:** FCAJ Community Day
- **Thời gian:** 09:00 – 12:00, thứ Bảy, ngày 31 tháng 10 năm 2026
- **Địa điểm:** Bitexco Financial Tower, số 02 đường Hải Triều, phường Sài Gòn, Thành phố Hồ Chí Minh
- **Vai trò:** Người tham dự

### Mục tiêu sự kiện

- Học hỏi kinh nghiệm kỹ thuật thực tế về xây dựng “software factory” có khả năng mở rộng, kiến trúc web serverless hiện đại và hệ thống bất đồng bộ trên AWS.
- Tiếp thu lời khuyên chuẩn bị nghề nghiệp từ nhà giáo dục và cựu thực tập sinh AWS đã hoàn thành thành công hành trình FCAJ ba tháng.
- Tìm hiểu cách bắt đầu và duy trì đóng góp open-source nhất quán để nâng cao kỹ năng kỹ thuật và sự hiện diện chuyên môn.
- Kết nối với các thực tập sinh, diễn giả cộng đồng và AWS builder tại Thành phố Hồ Chí Minh.

### Chương trình và điểm nổi bật

#### 1. Bài học từ việc xây dựng Software Factory (09:00 – 09:25)
- Tìm hiểu kinh nghiệm thực tế trong thiết kế pipeline phân phối tiêu chuẩn hóa, có thể lặp lại và vận hành ở quy mô lớn (“software factory”).
- Nêu các vấn đề vận hành thường gặp khi mở rộng quy trình kỹ thuật và những thực hành thực tế hiệu quả ổn định trong production.

#### 2. Giáo dục và sẵn sàng cho ngành (09:30 – 09:55)
- Lắng nghe góc nhìn của nhà giáo dục về việc chuẩn bị thế hệ nhân lực cloud tiếp theo.
- Thảo luận nền tảng kỹ thuật, thói quen giải quyết vấn đề và kỹ năng mềm mà sinh viên cần rèn luyện để thu hẹp khoảng cách giữa chương trình đại học và yêu cầu doanh nghiệp.

#### 3. AWS Lambda Web Functions: Tư duy lại kiến trúc Web Serverless (10:00 – 10:25)
- Tìm hiểu cách hỗ trợ HTTP gốc và khả năng đa concurrency 128 request đang thay đổi mô hình serverless compute.
- Thảo luận việc loại bỏ overhead của adapter và tận dụng Active CPU Billing để tăng hiệu quả chi phí; nội dung được minh họa bằng benchmark hiệu năng trực tiếp so sánh Serverless với Docker trên EC2/ECS.

#### 4. Amazon SQS: Xây dựng hệ thống bất đồng bộ (10:30 – 11:00)
- Tìm hiểu vì sao hệ thống phân tán hiện đại dựa vào xử lý bất đồng bộ để hấp thụ đột biến traffic và ngăn lỗi dây chuyền.
- Minh họa cách **Amazon SQS** tách rời producer và consumer, cải thiện khả năng chịu lỗi và cho phép từng thành phần hệ thống mở rộng độc lập bằng các mẫu messaging đã được kiểm chứng.

#### 5. Hành trình thực tập AWS ba tháng của tôi (11:00 – 11:25)
- Lắng nghe chia sẻ trực tiếp từ cựu thực tập sinh về trải nghiệm chương trình FCAJ ba tháng và cách áp dụng dịch vụ AWS vào dự án capstone thực tế.
- Tiếp thu mẹo thực tế về quản lý thời gian, tài liệu hóa và xử lý sự cố trong quá trình thực hiện dự án.

#### 6. Bắt đầu và duy trì đóng góp Open Source nhất quán (11:30 – 12:00)
- Trình bày các bước có thể áp dụng để bắt đầu đóng góp open-source từ đầu.
- Nhấn mạnh việc xây dựng thói quen đóng góp hằng ngày/hằng tuần bền vững và tác động dài hạn đến chất lượng code, hợp tác và phát triển nghề nghiệp.

### Bài học chính và suy ngẫm cá nhân

- **Tách rời để tăng khả năng phục hồi:** Các mẫu sử dụng **Amazon SQS** thực tế cho thấy message queue giúp bảo vệ pipeline xử lý downstream trước lượng dữ liệu đầu vào tăng đột biến hoặc tình trạng downstream chậm tạm thời.
- **Tiêu chuẩn hóa và khả năng tái lập:** Buổi chia sẻ về “software factory” nhấn mạnh tự động hóa có thể lặp lại và tài liệu rõ ràng quan trọng không kém việc viết logic ứng dụng hoặc pipeline cốt lõi.
- **Lộ trình cho nửa sau kỳ thực tập:** Kinh nghiệm từ cựu thực tập sinh chương trình AWS ba tháng giúp tôi có chuẩn tham chiếu rõ hơn để tổ chức dự án Data Engineering sắp tới, quản lý milestone và trình bày trade-off kỹ thuật.

### Áp dụng vào kỳ thực tập Data Engineering

- **Thiết kế pipeline hướng sự kiện và tách rời:** Áp dụng nguyên tắc tách rời bất đồng bộ khi thiết kế workflow tiếp nhận dữ liệu và ETL để producer upstream và job xử lý downstream hoạt động độc lập, xử lý lỗi linh hoạt.
- **Kỷ luật thực hiện dự án:** Vận dụng bài học về timeline và tài liệu từ buổi chia sẻ hành trình thực tập để lên kế hoạch, triển khai Proposal và Workshop Data Engineering Tuần 7–12 trôi chảy.
- **Tư duy cộng đồng và Open Source:** Duy trì code sạch, có thể tái lập và tài liệu song ngữ rõ ràng trong GitHub repository công khai để builder khác dễ theo dõi và học hỏi từ workshop.

### Ảnh check-in sự kiện

![Check-in tại FCAJ Community Day](/images/4-events/02.png)

> Tham dự FCAJ Community Day ở giữa kỳ thực tập mang đến sự kết hợp hữu ích giữa các phiên kỹ thuật chuyên sâu — như kiến trúc bất đồng bộ với Amazon SQS và khả năng Lambda hiện đại — cùng lời khuyên thực tế từ cựu thực tập sinh và nhà giáo dục để hoàn thành hành trình AWS ba tháng thật tốt.
