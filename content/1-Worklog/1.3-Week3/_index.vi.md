---
title: "Worklog Tuần 3"
date: 2026-10-26
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3:

* Góp phần xây dựng cấu trúc code và quy trình để cả nhóm có thể làm song song.
* Phối hợp với các thành viên để thống nhất API contract, sự kiện và quyền sở hữu database.
* Chạy service mình phụ trách ở local và cùng nhóm kiểm tra toàn hệ thống.

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| :-: | :--- | :----------: | :-------------: | :--- |
| 2 | - Tìm hiểu cấu trúc repository và góp phần ghi lại quy trình làm việc với nhánh, pull request. <br> - Bổ sung nội dung cho hướng dẫn ngắn về cách tổ chức một service. | 26/10/2026 | 26/10/2026 | |
| 3 | - Phối hợp với các thành viên để làm rõ API contract giữa frontend và các service. <br> - Thống nhất tên sự kiện và dữ liệu mà mỗi sự kiện mang theo. | 27/10/2026 | 27/10/2026 | |
| 4 | - Ghi lại schema database của các service trong file DBML dùng chung. <br> - Cùng các thành viên rà soát quyền sở hữu dữ liệu và ranh giới schema. | 28/10/2026 | 28/10/2026 | [DBML](https://dbml.dbdiagram.io/docs/) |
| 5 | - Góp phần cấu hình Docker Compose cho PostgreSQL, Valkey và LocalStack để giả lập SNS, SQS. <br> - Chạy thử service mình phụ trách trong container và hỗ trợ các bạn xử lý lỗi khởi động. | 29/10/2026 | 29/10/2026 | [Docker Compose](https://docs.docker.com/compose/) <br> [LocalStack](https://docs.localstack.cloud/) |
| 6 | - Review các pull request liên quan đến phần việc mình tham gia. <br> - Cùng nhóm chạy toàn bộ hệ thống ở local lần đầu, ghi nhận và xử lý các lỗi phát sinh. | 30/10/2026 | 30/10/2026 | |

### Kết quả tuần 3:

&emsp;◉ Thứ Hai:
<br>&emsp;&emsp;○ Em góp phần thống nhất cách làm việc với nhánh và pull request. Chia thay đổi nhỏ giúp cả nhóm phối hợp và merge thuận lợi hơn.

&emsp;◉ Thứ Ba:
<br>&emsp;&emsp;○ Việc cùng nhóm làm rõ contract giúp mọi người triển khai các service liên quan song song, hạn chế phải chờ nhau.

&emsp;◉ Thứ Tư:
<br>&emsp;&emsp;○ Nhóm ghi schema vào một file dùng chung và cùng rà soát quyền sở hữu dữ liệu. Qua đó, nhóm phát hiện hai service đang dự định đọc bảng của nhau.

&emsp;◉ Thứ Năm:
<br>&emsp;&emsp;○ Em thử cấu hình local với LocalStack để kiểm tra luồng sự kiện mà không cần dùng tài nguyên AWS.

&emsp;◉ Thứ Sáu:
<br>&emsp;&emsp;○ Trong lần chạy toàn hệ thống ở local đầu tiên, ba service không khởi động do biến môi trường chưa đúng. Em cùng nhóm kiểm tra và ghi lại các giá trị cần thiết để mọi người cấu hình lại.