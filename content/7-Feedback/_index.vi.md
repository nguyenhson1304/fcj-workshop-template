---
title: "Chia sẻ và phản hồi"
date: 2026-12-28
weight: 7
chapter: false
pre: " <b> 7. </b> "
---

> Dưới đây là những suy ngẫm và phản hồi cá nhân của tôi sau khi hoàn thành chương trình thực tập **First Cloud AI Journey (FCAJ)**. Tôi hy vọng những chia sẻ này góp phần giúp các khóa tiếp theo có trải nghiệm ý nghĩa hơn trong hành trình theo đuổi Cloud và Data Engineering.

### Đánh giá tổng thể

**1. Môi trường làm việc**<br>
Môi trường học tập và làm việc tại FCAJ cởi mở, có tính cộng tác và được tổ chức tốt. Mỗi khi gặp trở ngại kỹ thuật trong lab — chẳng hạn định tuyến VPC, vấn đề quyền IAM hoặc cấu hình template Hugo cục bộ — mentor và các thực tập sinh khác đều nhanh chóng hướng dẫn và chia sẻ kinh nghiệm xử lý sự cố. Việc được tiếp cận các module tự học rõ ràng (`cloudjourney.awsfcaj.com`), milestone hằng tuần có cấu trúc và sự kiện cộng đồng trực tiếp tại Bitexco Financial Tower tạo nên sự cân bằng tích cực giữa tự học và hợp tác với đồng nghiệp.

**2. Sự hỗ trợ từ Mentor/Admin nhóm**<br>
Mentor và đội ngũ admin FCAJ hỗ trợ nhất quán, chu đáo trong suốt chương trình 12 tuần. Thay vì chỉ đưa sẵn lời giải, mentor khuyến khích tôi đọc tài liệu AWS chính thức, phân tích log lỗi (như chỉ số CloudWatch và Cost Explorer) và tự suy xét các trade-off kiến trúc trước khi xem xét thiết kế của tôi. Hướng dẫn, template và thời hạn được truyền đạt rõ ràng ngay từ ngày đầu, giúp lộ trình thực tập dễ theo dõi.

**3. Mức độ liên quan của công việc với chuyên ngành**<br>
Lộ trình Data Engineer kết nối kiến thức cơ sở dữ liệu/lập trình ở đại học với kiến trúc dữ liệu cloud-native hiện đại. Việc xây Data Lake nhiều vùng trên Amazon S3, chuyển đổi dataset sang Apache Parquet bằng AWS Glue, truy vấn qua Amazon Athena và áp dụng IAM Least Privilege cùng FinOps giúp củng cố trực tiếp nền tảng học thuật bằng các workflow production theo tiêu chuẩn ngành.

**4. Cơ hội học tập và phát triển kỹ năng**<br>
Ngoài kỹ năng AWS chuyên môn, chương trình giúp tôi hình thành những thói quen kỹ thuật thiết yếu: tự vẽ sơ đồ Well-Architected, ước tính ngân sách cloud bằng AWS Pricing Calculator, viết tài liệu kỹ thuật song ngữ rõ ràng và chia sẻ kiến thức với cộng đồng **AWS Study Group** rộng hơn. Việc tham gia các buổi sinh hoạt cộng đồng — gồm Fireside Chat với Tiến sĩ Werner Vogels, FCAJ Community Day và CMC Global Buildathon Kickoff — cũng mở rộng góc nhìn của tôi về quyền sở hữu hệ thống và việc học tập liên tục trong kỷ nguyên AI.

**5. Văn hóa công ty và tinh thần đội nhóm**<br>
Văn hóa builder tại FCAJ năng động, tôn trọng và hỗ trợ lẫn nhau. Thực tập sinh ở các lộ trình khác nhau chủ động trao đổi ý tưởng, review bài blog của nhau và giúp nhau xử lý vấn đề môi trường hoặc thanh toán. Ngay cả trong hình thức học từ xa/kết hợp, cảm giác thuộc về cộng đồng cloud builder nhiệt huyết vẫn rất rõ ràng.

**6. Chính sách và quyền lợi thực tập**<br>
Chương trình có lịch học tự chủ linh hoạt đi kèm các sản phẩm bàn giao hằng tuần rõ ràng, giúp cân bằng với việc học ở trường. Cơ hội trực tiếp thực hành lab được tuyển chọn, gặp diễn giả ngành, tham gia sự kiện kết nối cộng đồng AWS và nhận mentor review có cấu trúc cho proposal/workshop mang lại giá trị thực tiễn rất lớn.

---

### Câu hỏi bổ sung

- **Điều gì khiến bạn hài lòng nhất trong kỳ thực tập?**<br>
  Được chứng kiến kiến trúc Data Engineering từ đầu đến cuối hoàn thiện — từ tiếp nhận dữ liệu thô vào S3, tự động hóa ETL và lập catalog, truy vấn file Parquet tối ưu trong Athena đến xác minh cảnh báo CloudWatch tự động — đồng thời hiểu rõ các đánh đổi về bảo mật và chi phí đằng sau mỗi quyết định thiết kế.

- **Theo bạn, chương trình nên cải thiện điều gì cho các thực tập sinh trong tương lai?**<br>
  Nếu có thêm mini-clinic hoặc giờ hỏi đáp riêng theo từng lộ trình vào khoảng Tuần 6–7 (khi thực tập sinh chuyển từ lab nền tảng sang xác định phạm vi kiến trúc Proposal và Workshop), các bạn sẽ kiểm chứng độ phức tạp của dataset và giới hạn chi phí AWS Free Tier nhanh hơn. Ngoài ra, cập nhật Hugo starter template để hỗ trợ các phiên bản Hugo mới sẽ tiết kiệm thời gian thiết lập trong Tuần 1.

- **Nếu giới thiệu cho bạn bè, bạn có đề xuất họ thực tập tại đây không? Vì sao?**<br>
  **Có, chắc chắn.** FCAJ là một trong những bệ phóng tốt nhất cho sinh viên muốn tiếp xúc AWS thực hành, có cấu trúc thay vì chỉ học lý thuyết thụ động. Sau chương trình, bạn không chỉ có kỹ năng cloud thực tế mà còn có bài viết kỹ thuật đã xuất bản, portfolio workshop từ đầu đến cuối có thể tái lập và kết nối với các AWS builder năng động tại Việt Nam.

---

### Đề xuất và kỳ vọng

- **Bạn có đề xuất nào để cải thiện trải nghiệm thực tập không?**  
Không, tôi không có đề xuất nào.

- **Bạn có muốn tiếp tục tham gia chương trình trong tương lai không?**<br>
  Có — tôi rất muốn tiếp tục tham gia cộng đồng FCAJ và AWS Study Group, dù là đóng góp thêm bài viết kỹ thuật, tham gia buildathon trong tương lai hay hỗ trợ các khóa sau với vai trò peer mentor.

- **Ý kiến khác (chia sẻ tự do):**<br>
  Cảm ơn toàn thể đội ngũ tổ chức First Cloud AI Journey, mentor và các thực tập sinh đã tạo nên môi trường học tập hỗ trợ và truyền cảm hứng trong suốt 12 tuần vừa qua. Tư duy kỹ thuật và thói quen builder tôi tích lũy được sẽ là nền tảng vững chắc cho sự nghiệp Data Engineering trong tương lai.
