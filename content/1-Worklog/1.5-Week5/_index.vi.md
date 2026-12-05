---
title: "Worklog Tuần 5"
date: 2026-11-09
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5:

* Dựng tầng dữ liệu: database, secret, mã hóa.
* Dựng tầng nhắn tin: SNS, SQS và cache cho vị trí tài xế theo thời gian thực.
* Kiểm tra sự kiện chảy đúng như đã thiết kế.
* Ôn tập và thực hành một số dịch vụ AWS của dự án: VPC, RDS, KMS, Secrets Manager, SNS, SQS và ElastiCache.

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| :-: | :--- | :----------: | :-------------: | :--- |
| 2 | - Ôn tập kiến thức mạng VPC và thực hành kiểm tra quyền truy cập của subnet, security group. <br> - Tạo KMS key, DB subnet group và instance RDS PostgreSQL đầu tiên; xác nhận chỉ nhận kết nối từ bên trong VPC. | 09/11/2026 | 09/11/2026 | [Amazon VPC](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html) <br> [Amazon RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html) <br> [AWS KMS](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html) |
| 3 | - Ôn tập RDS và Secrets Manager, sau đó tạo năm database còn lại. <br> - Dùng master secret do RDS quản lý để không cần xem hoặc nhập mật khẩu database. | 10/11/2026 | 10/11/2026 | [Amazon RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html) <br> [AWS Secrets Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html) |
| 4 | - Ôn tập luồng nhắn tin SNS và SQS, sau đó tạo SNS topic, ba queue kèm dead-letter queue và các subscription có filter. <br> - Cấu hình queue policy để chỉ topic mới gửi được tin. | 11/11/2026 | 11/11/2026 | [Amazon SNS](https://docs.aws.amazon.com/sns/latest/dg/welcome.html) <br> [Amazon SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html) |
| 5 | - Ôn tập ElastiCache for Valkey và thực hành kiểm tra quyền truy cập mạng. <br> - Tạo replication group cho trạng thái tài xế, tra cứu vị trí và luồng vị trí; cấu hình security group tương ứng. | 12/11/2026 | 12/11/2026 | [Amazon ElastiCache](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/WhatIs.html) |
| 6 | - Thực hành gửi sự kiện qua SNS và kiểm tra chúng đến đúng SQS queue.| 13/11/2026 | 13/11/2026 | |

### Kết quả tuần 5:

&emsp;◉ Thứ Hai:
<br>&emsp;&emsp;○ Database đầu tiên chạy. Multi-AZ tạo rất lâu, nên em học cách bấm tạo rồi đi làm việc khác.

&emsp;◉ Thứ Ba:
<br>&emsp;&emsp;○ Sáu database, sáu secret, không có mật khẩu nào nằm trong ghi chú của nhóm.

&emsp;◉ Thứ Tư:
<br>&emsp;&emsp;○ Một tin nhắn không đến nơi vì queue policy của em ghi sai ARN của topic. Dead-letter queue giúp em nhận ra lỗi này.

&emsp;◉ Thứ Năm:
<br>&emsp;&emsp;○ Cache chỉ truy cập được từ security group của cluster.

&emsp;◉ Thứ Sáu:
<br>&emsp;&emsp;○ Sự kiện chảy đúng như hình vẽ trên bảng ở tuần 2.