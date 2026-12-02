---
title: "Blog 3"
date: 2026-10-30
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

## IaC đã giúp mình vượt qua NỖI SỢ THAY ĐỔI

Kỳ thực tập đầu tiên, mình được làm quen với **AWS Console** để dựng hạ tầng cho dự án. Mọi thứ còn mới mẻ, mình hào hứng click từng bước, tạo VPC, subnet, security group, EC2… Với một dự án, mọi chuyện rất suôn sẻ.

Sáu tuần sau, ác mộng bắt đầu khi phải triển khai hạ tầng cho nhiều dự án. Mỗi lần triển khai là một lần lặp lại thao tác, dễ sai sót, khó kiểm soát phiên bản. Càng nhiều môi trường, mọi thứ càng trở nên phức tạp.

Thực ra, mình từng nghe về **CloudFormation** và **Infrastructure as Code (IaC),** nhưng… mình không dám dùng. 

Lý do đơn giản: SỢ. 

Sợ viết sai template, sợ không hiểu hết các resource, sợ mất đi cảm giác kiểm soát khi không còn trực tiếp thao tác trên Console. Mình đã nhầm lẫn sự quen thuộc với sự an toàn.

Chỉ đến khi chứng kiến mọi người loay hoay tìm hiểu rồi mất hàng giờ sửa lỗi, mình mới tự hỏi: Liệu có đáng để cả team tiếp tục lặp lại những khó khăn mà mình từng trải qua?

Bốn ngày mình dành ra nghiên cứu viết và chỉnh sửa bộ template CloudFormation, chạy thử, fix lỗi, rồi deploy. Kết quả khiến mình bất ngờ: **04 ngày để TỰ ĐỘNG HÓA hạ tầng** mà trước đó cả team mất **06 tuần CẤU HÌNH THỦ CÔNG.** Không chỉ tiết kiệm thời gian, hạ tầng giờ đây còn dễ tái sử dụng, dễ review và dễ quản lý phiên bản hơn.

Qua trải nghiệm này, mình rút ra hai điều:

* **NỖI SỢ CÔNG NGHỆ MỚI** thường đến từ việc chưa thử đủ. Khi bắt tay vào làm, những điều mơ hồ dần trở thành những vấn đề cụ thể có thể giải quyết.

* **SỰ QUEN THUỘC** không đồng nghĩa với **HIỆU QUẢ.** Đôi khi, rào cản của sự tiến bộ không nằm ở năng lực, mà nằm ở sự miễn cưỡng thay đổi cách làm việc.

Nếu bạn cũng đang ở vị trí giống mình ngày trước, hãy thử bắt đầu từ một phần hạ tầng nhỏ. Không cần thay đổi mọi thứ ngay lập tức, chỉ cần cho bản thân cơ hội thử một cách làm khác.

Infrastructure as Code không chỉ thay đổi cách mình triển khai hạ tầng, mà còn thay đổi cách mình tư duy về tự động hóa, khả năng kiểm soát và hiệu suất của cả team.

#AWS #CloudFormation #InfrastructureAsCode #DevOps 

![AWS Cloudfront Meme](/fcj-workshop-ridenow/images/3-BlogsPosted/3.3-Blog3/cloudformation_meme.jpg)

### Link bài viết
[IaC đã giúp mình vượt qua NỖI SỢ THAY ĐỔI](https://www.facebook.com/groups/awsstudygroupfcj/posts/2356609191770706/)
