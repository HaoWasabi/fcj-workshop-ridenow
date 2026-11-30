---
title: "FCAJ Community Day - Tháng 10/2026"
date: 2026-10-31
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Bài Thu hoạch: "FCAJ Community Day"

**Thời gian:** Thứ Bảy, 31 tháng 10, 2026 | 9:00 - 12:00 GMT+7  
**Địa điểm:** Bitexco Financial Tower, Thành phố Hồ Chí Minh

### Mục tiêu của sự kiện

FCAJ Community Day là sự kiện cộng đồng AWS tập trung vào việc chia sẻ kinh nghiệm thực tế, kiến thức chuyên sâu và xu hướng công nghệ cloud computing. Sự kiện tạo cầu nối giữa các chuyên gia, sinh viên và những người đam mê công nghệ AWS, nhằm:

- Học hỏi từ các trường hợp thực tế về xây dựng hệ thống quy mô lớn
- Cập nhật kiến thức về các dịch vụ AWS mới như Lambda Web Functions
- Hiểu rõ hơn về kiến trúc bất đồng bộ với Amazon SQS
- Khám phá con đường phát triển sự nghiệp trong lĩnh vực cloud
- Tạo kết nối với cộng đồng AWS tại Việt Nam

### Nội dung nổi bật

**1. Lessons Learned from Building Software Factories (9:00 - 9:25)**
- Bài học thực tế từ việc xây dựng "nhà máy phần mềm" quy mô lớn
- Những cạm bẫy phổ biến cần tránh và giải pháp hiệu quả
- Góc nhìn từ đội ngũ đã triển khai thành công trong thực tế

**2. Education - Preparing Cloud Talent (9:30 - 9:55)**
- Quan điểm của giáo viên về chuẩn bị nhân tài cloud cho thế hệ tiếp theo
- Những kỹ năng sinh viên cần trang bị trước khi vào ngành
- Cách thu hẹp khoảng cách giữa trường đại học và doanh nghiệp

**3. AWS Lambda Web Functions (10:00 - 10:25)**
- Kiến trúc Serverless Web mới với native HTTP support và 128-request multi-concurrency
- Loại bỏ overhead của adapter và tận dụng Active CPU Billing để tối ưu chi phí
- So sánh hiệu năng thực tế giữa Serverless và Docker trên EC2/ECS

**4. Amazon SQS: Building Asynchronous Systems (10:30 - 11:00)**
- Lý do hệ thống hiện đại cần xử lý bất đồng bộ
- Sử dụng Amazon SQS để tách rời và mở rộng kiến trúc
- Các design pattern và mẹo thực tế cho triển khai

**5. My 3-Month AWS Internship Journey (11:00 - 11:25)**
- Trải nghiệm thực tập 3 tháng tại AWS
- Áp dụng các dịch vụ AWS vào dự án thực tế
- Bài học và lời khuyên cho những ai sắp bắt đầu thực tập

**6. Start & Maintain Consistency with Open Source Contributing (11:30 - 12:00)**
- Cách tạo pull request đầu tiên cho dự án open source
- Xây dựng thói quen đóng góp đều đặn và duy trì động lực
- Tác động đến kỹ năng và sự nghiệp cá nhân

### Những kiến thức rút ra

**1. Kiến trúc Serverless và Tối ưu hóa**
- Lambda Web Functions với native HTTP support giúp giảm đáng kể latency và chi phí so với cách tiếp cận truyền thống
- Active CPU Billing cho phép tính toán chi phí chính xác hơn, chỉ trả tiền cho CPU thực sự sử dụng
- Multi-concurrency (128 requests) thay đổi cách thiết kế ứng dụng serverless để xử lý traffic cao

**2. Kiến trúc Bất đồng bộ với SQS**
- Tách rời (decoupling) các thành phần hệ thống là chìa khóa để scale hiệu quả
- SQS không chỉ là message queue mà còn là công cụ để xây dựng hệ thống fault-tolerant
- Các pattern như fanout, priority queues, và dead-letter queues rất hữu ích trong thực tế

**3. Software Factory và Quy trình**
- Automation và standardization là nền tảng để scale team và product
- Cần balance giữa flexibility và consistency khi xây dựng quy trình
- Fail fast và learn from mistakes quan trọng hơn là tránh mọi rủi ro

**4. Phát triển Sự nghiệp**
- Thực tập và hands-on experience quan trọng hơn chứng chỉ
- Open source contribution là cách tốt nhất để học và xây dựng portfolio
- Networking trong cộng đồng mở ra nhiều cơ hội học hỏi và phát triển

### Áp dụng vào công việc

**1. Áp dụng Lambda Web Functions**
- Đánh giá lại các API Gateway + Lambda hiện tại để xem có thể migrate sang Lambda Web Functions không
- Thực hiện benchmark để so sánh performance và cost giữa các approach
- Tối ưu hóa cold start bằng cách tận dụng multi-concurrency

**2. Triển khai SQS cho Asynchronous Processing**
- Identify các use case phù hợp: background jobs, order processing, notification sending
- Thiết kế error handling và retry logic với Dead Letter Queues
- Implement monitoring và alerting cho queue depth và processing time

**3. Cải thiện Quy trình Phát triển**
- Áp dụng các best practices từ Software Factory vào CI/CD pipeline
- Standardize coding conventions và architecture patterns
- Document lessons learned và share knowledge với team

**4. Đầu tư vào Học tập Liên tục**
- Contribute vào các AWS open source projects
- Tham gia regular vào các community events và meetups
- Mentor junior developers và share kiến thức thực tế

### Trải nghiệm tại sự kiện

FCAJ Community Day là một trải nghiệm tuyệt vời với không khí chuyên nghiệp nhưng thân thiện. Sự kiện được tổ chức tại Bitexco Financial Tower, một trong những địa điểm đẳng cấp nhất Sài Gòn, tạo môi trường lý tưởng cho việc học hỏi và networking.

**Điểm nổi bật:**
- Các speakers đều có kinh nghiệm thực chiến sâu, không chỉ lý thuyết suông
- Q&A sessions rất sôi nổi, có nhiều câu hỏi hay và practical
- Cộng đồng AWS tại Việt Nam rất năng động và nhiệt tình
- Có cơ hội gặp gỡ và trao đổi trực tiếp với các professionals và đồng nghiệp

**Kết nối cộng đồng:**
Sau mỗi session đều có thời gian để trao đổi, networking và chia sẻ kinh nghiệm. Đây là cơ hội quý báu để:
- Tìm hiểu cách các công ty khác đang sử dụng AWS
- Giải đáp thắc mắc về technical challenges đang gặp phải
- Xây dựng mối quan hệ với professionals trong ngành
- Khám phá cơ hội nghề nghiệp và collaboration

Sự kiện kết thúc với session về Open Source Contributing - một chủ đề đặc biệt ý nghĩa vì nó không chỉ về technical skills mà còn về cách đóng góp cho cộng đồng và phát triển bản thân. Đây cũng là thông điệp chính của FCAJ Community Day: **Learn, Share, Grow Together**.

### Hình ảnh sự kiện

![FCAJ Community Day Group Photo](/fcj-workshop-ridenow/images/4-EventParticipated/4.1-Event1/1.png)
*Hình ảnh tập thể cùng các speakers và participants tại FCAJ Community Day - Bitexco Financial Tower, Sài Gòn*

Cảm ơn ban tổ chức FCAJ và toàn bộ speakers đã mang đến một buổi sáng thật bổ ích và đầy cảm hứng! 🚀
