---
title: "Blog 2"
date: 2026-10-15
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---
## Vì sao Database nên nằm trong Private Subnet và không mở port 5432 ra Internet?

Khi thực hành triển khai hệ thống Microservices trên AWS, mình tìm hiểu cách bảo vệ PostgreSQL bằng **VPC, Private Subnet và Security Group**.

Trước đây, mình nghĩ chỉ cần đặt Database trong Private Subnet là đủ an toàn. Nhưng thực tế, Private Subnet và Security Group có vai trò khác nhau.

## 1. Private Subnet bảo vệ điều gì?

Private Subnet thường được thiết kế không có route trực tiếp đến Internet Gateway.

Điều này giúp hạn chế khả năng truy cập trực tiếp từ Internet đến những tài nguyên bên trong subnet.

Tuy nhiên, Private Subnet không tự động kiểm soát mọi kết nối giữa các tài nguyên trong VPC.

## 2. Security Group hoạt động như thế nào?

Security Group là một dạng tường lửa ảo ở cấp tài nguyên, cho phép kiểm soát lưu lượng Inbound và Outbound.

Ví dụ, PostgreSQL sử dụng cổng TCP `5432`.

Thay vì cấu hình:

`TCP 5432 → 0.0.0.0/0`

Mình thiết lập:

`TCP 5432 → Application/Cluster Security Group`

Điều này có nghĩa là rule chỉ cho phép kết nối từ những tài nguyên sử dụng Security Group được chỉ định, thay vì mở quyền cho mọi địa chỉ IPv4.

## 3. Tại sao nên tham chiếu Security Group thay vì IP?

Trong môi trường Cloud, địa chỉ IP của các workload có thể thay đổi khi tài nguyên được tạo lại hoặc mở rộng.

Tham chiếu Security Group giúp quản lý quyền truy cập dựa trên nhóm tài nguyên, thay vì phải cập nhật thủ công danh sách IP.

Đây cũng là một cách áp dụng nguyên tắc **Least Privilege – chỉ cấp những quyền thực sự cần thiết**.

## Bài học mình rút ra

Private Subnet giúp phân tách mạng, còn Security Group kiểm soát các kết nối được phép. Kết hợp cả hai sẽ tạo ra nhiều lớp bảo vệ cho Database.

Dĩ nhiên, Security Group không thay thế việc xác thực PostgreSQL, mã hóa kết nối và các biện pháp bảo mật khác.

![AWS RDS trong Private Subnet](/fcj-workshop-ridenow/images/3-BlogsPosted/3.2-Blog2/subnet.png)
### Link bài viết
[Vì sao Database nên nằm trong Private Subnet và không mở port 5432 ra Internet?](https://www.facebook.com/groups/awsstudygroupfcj/posts/2353494158748876/)
