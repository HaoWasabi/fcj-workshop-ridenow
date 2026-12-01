---
title: "Các bài blog đã đăng"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

###  [Blog 1 - Amazon ElastiCache for Valkey - Không chỉ là Cache: Dùng thế nào và khi nào nên dùng?](3.1-Blog1/)
Blog giới thiệu Amazon ElastiCache for Valkey và chia sẻ những trải nghiệm thực tế sau khi dùng dịch vụ này trong hệ thống đặt xe RideNow. Nội dung tập trung vào năm vai trò của Valkey (cache-aside, lưu dữ liệu tạm, GEO, Pub/Sub và Streams), cách phân biệt Valkey với SQS và SNS, cùng nguyên tắc khi nào nên dùng và khi nào không nên dùng cache.

### [Blog 2 - Vì sao Database nên nằm trong Private Subnet và không mở port 5432 ra Internet?](3.2-Blog2/)
Blog chia sẻ kinh nghiệm bảo mật cơ sở dữ liệu PostgreSQL khi triển khai hệ thống Microservices trên AWS. Nội dung tập trung vào vai trò của Private Subnet và Security Group, lợi ích của việc tham chiếu Security Group thay vì địa chỉ IP, cùng cách áp dụng nguyên tắc Least Privilege và bảo mật nhiều lớp để hạn chế truy cập trái phép vào Database.


###  [Blog 3 - IaC đã giúp mình vượt qua NỖI SỢ THAY ĐỔI](3.3-Blog3/)
Bài blog này không đơn thuần chia sẻ về công nghệ, mà kể về sự trưởng thành trong tư duy của một người làm kỹ thuật. CloudFormation là công cụ, và cũng là chìa khóa giúp tác giả vượt qua nỗi sợ đổi mới của bản thân và từ bỏ thói quen cấu hình thủ công khi đối mặt với thử thách triển khai nhiều hạ tầng dự án.