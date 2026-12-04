---
title: "FCAJ Community Day October 2026"
date: 2026-09-29
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

### Mục tiêu của sự kiện

FCAJ Community Day được tổ chức nhằm tạo không gian học hỏi, chia sẻ kiến thức và kết nối giữa chuyên gia, sinh viên, lập trình viên cùng những người quan tâm đến công nghệ điện toán đám mây. Sự kiện tập trung vào các chủ đề thực tiễn như xây dựng hệ thống phần mềm quy mô lớn, kiến trúc Serverless, xử lý bất đồng bộ và định hướng phát triển nghề nghiệp trong lĩnh vực Cloud.

Các mục tiêu chính gồm: tiếp cận kinh nghiệm thực tế khi thiết kế và vận hành hệ thống lớn; cập nhật công nghệ mới của AWS; nâng cao hiểu biết về kiến trúc bất đồng bộ với Amazon SQS; tìm hiểu kỹ năng cần thiết và lộ trình phát triển nghề nghiệp; khuyến khích tinh thần học hỏi liên tục, đóng góp mã nguồn mở và mở rộng mạng lưới kết nối trong cộng đồng AWS Việt Nam.

### Nội dung nổi bật

**Xây dựng Software Factory với AI**  
Diễn giả chia sẻ những bài học thực tiễn khi xây dựng mô hình Software Factory quy mô lớn và tích hợp AI vào toàn bộ vòng đời phát triển phần mềm. Một con số khá ấn tượng được đưa ra: nhóm khoảng 5–6 người hoàn tất gần 3.000 merge request trong một tháng (khoảng 100 mỗi ngày), tăng gấp 3 lần so với tháng trước, phần lớn nhờ sự hỗ trợ của AI. Phần này cũng phân tích các nhóm doanh nghiệp khác nhau trong việc tiếp cận AI và nhấn mạnh rằng khi chi phí token không còn là rào cản lớn, bài toán chuyển sang khai thác tối đa năng suất.

**AWS Lambda Web Functions**  
Phiên này giới thiệu khả năng hỗ trợ HTTP trực tiếp (Native HTTP Support) và xử lý đồng thời nhiều yêu cầu của Lambda, giúp giảm lớp adapter trung gian, cải thiện độ trễ và tối ưu chi phí. Có phần so sánh hiệu năng, chi phí giữa kiến trúc Serverless và mô hình triển khai Docker trên EC2/ECS, giúp hiểu rõ hơn khi nào nên chọn giải pháp nào.

**Amazon SQS và hệ thống bất đồng bộ**  
Phần chia sẻ làm rõ vai trò của cơ chế xử lý bất đồng bộ trong các hệ thống hiện đại. Amazon SQS giúp giảm sự phụ thuộc giữa các thành phần (decoupling), nâng cao khả năng mở rộng và độ tin cậy. Các mẫu thiết kế như Fan-out, Priority Queue và Dead-Letter Queue (DLQ) cũng được đề cập, mang tính ứng dụng thực tế cao.

**Hành trình thực tập AWS**  
Đây là phần khá gần gũi với sinh viên. Bạn Trần Minh Tuấn chia sẻ lộ trình học AWS sau khoảng 1,5–3 tháng thực tập. Ba nguồn học được giới thiệu gồm AWS Study Group (lab tiếng Việt), AWS Skill Builder (Cloud Practitioner, Cloud Quest, Builder Labs) và AWS Builder Center (cộng đồng, hackathon, Student Builder). Lộ trình gợi ý: học nền tảng → thực hành lab → ghi lại lỗi → làm dự án nhỏ → viết bài chia sẻ. Mẹo được nhấn mạnh nhiều nhất: **luôn cleanup tài nguyên sau mỗi lab**. Một câu chuyện thực tế về việc quên dọn dẹp dẫn đến chi phí lên tới hàng trăm USD khiến nhiều người tham dự nhớ lâu.

**Đóng góp mã nguồn mở**  
Phần cuối hướng dẫn cách bắt đầu Pull Request đầu tiên và duy trì thói quen đóng góp thường xuyên. Lợi ích được nhấn mạnh không chỉ ở kỹ năng kỹ thuật mà còn ở khả năng làm việc nhóm, xây dựng portfolio và mở rộng cơ hội nghề nghiệp.

### Những kiến thức rút ra

- **AI trong quy trình phát triển**: AI mang lại hiệu quả cao nhất khi được tích hợp xuyên suốt vòng đời phát triển phần mềm, không chỉ dừng ở việc hỗ trợ viết code.
- **Serverless và tối ưu chi phí**: Lambda Web Functions với Native HTTP Support và Multi-concurrency giúp giảm độ trễ cũng như chi phí so với kiến trúc truyền thống có adapter.
- **Kiến trúc bất đồng bộ**: Amazon SQS là công cụ quan trọng để decoupling hệ thống, tăng khả năng chịu lỗi và mở rộng. Việc thiết kế DLQ và cơ chế retry cần được cân nhắc ngay từ đầu.
- **Lộ trình học AWS thực tế**: Không cần phức tạp – Skill Builder → lab → dự án → viết bài chia sẻ. Cleanup tài nguyên sau mỗi lần thực hành là thói quen bắt buộc để kiểm soát chi phí.
- **Giá trị của cộng đồng và open source**: Việc chia sẻ kinh nghiệm giữa các thực tập sinh và đóng góp mã nguồn mở giúp rút ngắn khoảng cách giữa lý thuyết và thực tế, đồng thời xây dựng network nghề nghiệp.

### Áp dụng vào công việc / dự án

- Đánh giá và thử nghiệm Lambda Web Functions trong các dự án phù hợp, so sánh hiệu năng và chi phí với kiến trúc hiện tại.
- Xác định các nghiệp vụ có thể chuyển sang xử lý bất đồng bộ bằng SQS (xử lý nền, thông báo, đơn hàng…), đồng thời thiết lập Dead-Letter Queue và giám sát bằng CloudWatch.
- Áp dụng tư duy Software Factory: tăng cường tự động hóa trong CI/CD, chuẩn hóa quy trình và ghi chép kinh nghiệm để chia sẻ trong nhóm.
- Thực hành theo lộ trình gợi ý: lab → ghi lỗi → dự án nhỏ → viết bài. Đặc biệt chú trọng dọn dẹp tài nguyên sau mỗi lần thực hành.
- Bắt đầu tìm hiểu và thử đóng góp vào các dự án mã nguồn mở liên quan đến AWS để tích lũy kinh nghiệm và xây dựng hồ sơ năng lực.

### Trải nghiệm tại sự kiện

FCAJ Community Day mang lại không khí gần gũi và thực tế hơn so với nhiều sự kiện chuyên gia thuần túy. Việc có cả diễn giả doanh nghiệp lẫn các bạn thực tập sinh chia sẻ giúp nội dung dễ tiếp cận và áp dụng ngay.

Phần mình ấn tượng nhất là chia sẻ về hành trình thực tập AWS và câu chuyện về chi phí phát sinh do quên cleanup. Những kinh nghiệm cụ thể, gần với giai đoạn mình đang đi khiến nội dung trở nên thiết thực. Ngoài kiến thức kỹ thuật về Lambda, SQS hay Software Factory, sự kiện còn củng cố tư duy học tập liên tục, chú trọng thực hành và kiểm soát chi phí – những điều rất quan trọng khi làm việc với AWS.

### Event Photos

![FCAJ Community Day Vietnam - Photo 1](/images/4-EventParticipated/4.2-Event2/aws_builder.jpg)

![FCAJ Community Day Vietnam - Photo 2](/images/4-EventParticipated/4.2-Event2/fcaj_community.jpg)