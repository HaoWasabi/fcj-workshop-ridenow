---
title : "Chuẩn bị: Công cụ, AWS CLI và biến cấu hình dùng chung"
date : 2024-01-01 
weight : 2
chapter : false
pre : " <b> 5.2. </b> "
---

# 5.2. CÁC BƯỚC CHUẨN BỊ TRIỂN KHAI RIDENOW TRÊN AWS
## 5.2.1. Giới thiệu
Trước khi bắt đầu triển khai hệ thống RideNow lên AWS, em cần chuẩn bị môi trường làm việc, cài đặt các công cụ cần thiết và kiểm tra quyền truy cập vào tài khoản AWS.
Mục đích của giai đoạn này là đảm bảo máy tính có thể kết nối và tương tác với các dịch vụ AWS, đồng thời thống nhất các thông số cấu hình được sử dụng xuyên suốt quá trình triển khai.
Trong phần này, em thực hiện các công việc chính bao gồm:
- Chuẩn bị các công cụ triển khai.
- Thiết lập môi trường Bash trên Windows.
- Kiểm tra thông tin xác thực AWS.
- Cấu hình Region và môi trường triển khai.
- Khai báo và kiểm tra các biến dùng chung.

---
## 5.2.2. Chuẩn bị các công cụ triển khai
Đầu tiên, em tiến hành cài đặt và kiểm tra các công cụ cần thiết để phục vụ việc triển khai hệ thống RideNow.
Các công cụ được sử dụng bao gồm:

|Công cụ|Chức năng|
|---|---|
|AWS CLI v2|Tương tác và quản lý các tài nguyên AWS thông qua dòng lệnh|
|Docker|Đóng gói các service thành Docker image và đẩy lên Amazon ECR|
|kubectl|Quản lý các tài nguyên Kubernetes trên Amazon EKS|
|Helm|Cài đặt và quản lý các ứng dụng trên Kubernetes|
|jq|Đọc và xử lý dữ liệu JSON|
|Bash|Thực thi các câu lệnh triển khai|

Trong đó, AWS CLI được sử dụng để tương tác với AWS; Docker phục vụ quá trình đóng gói ứng dụng; còn kubectl và Helm được sử dụng để quản lý các thành phần Kubernetes.
![Ảnh minh họa các bước chuẩn bị RideNow](/fcj-workshop-ridenow/images/5-Workshop/5.2/5.2-deployment-tools-overview.png)
Việc chuẩn bị đầy đủ những công cụ này giúp quá trình triển khai diễn ra thống nhất và hạn chế các lỗi phát sinh do thiếu công cụ.

**Kiểm tra các công cụ bằng lệnh:**
![Ảnh minh họa các bước chuẩn bị RideNow](/fcj-workshop-ridenow/images/5-Workshop/5.2/5.2-check-tool-versions.png)

---
## 5.2.3. Thiết lập môi trường Bash trên Windows
Do các câu lệnh trong workshop sử dụng cú pháp Bash, trong khi máy tính của em chạy hệ điều hành Windows, nên em sử dụng Windows Subsystem for Linux, gọi tắt là WSL.
WSL cho phép chạy môi trường Linux trực tiếp trên Windows mà không cần cài đặt hệ điều hành Linux riêng biệt.
Trong workshop này, em sử dụng Ubuntu thông qua WSL để thực hiện các lệnh AWS CLI và các thao tác triển khai.
Để cài đặt Ubuntu, em mở PowerShell với quyền Administrator và thực hiện:
![Ảnh minh họa các bước chuẩn bị RideNow](/fcj-workshop-ridenow/images/5-Workshop/5.2/5.2-install-ubuntu-wsl.png)
Sau khi cài đặt, em mở Ubuntu Terminal và kiểm tra môi trường bằng lệnh:
![Ảnh minh họa các bước chuẩn bị RideNow](/fcj-workshop-ridenow/images/5-Workshop/5.2/5.2-verify-linux-bash-environment.png)
Nếu kết quả hiển thị thông tin Linux thì môi trường Bash đã hoạt động.

