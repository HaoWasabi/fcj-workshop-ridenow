---
title: "Worklog Tuần 6"
date: 2026-11-16
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:

* Chuẩn bị cluster Amazon EKS chạy trên AWS Fargate cho các service RideNow.
* Chỉ cấp cho mỗi workload những quyền AWS mà service account của nó cần.
* Triển khai bảy service và kiểm tra request được định tuyến qua Application Load Balancer.

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| :-: | :--- | :----------: | :-------------: | :--- |
| 2 | - Tạo cluster Amazon EKS, AWS KMS key để mã hóa secret của cluster và ba Fargate profile. <br> - Kiểm tra cluster đã sẵn sàng cho workload RideNow. | 23/11/2026 | 23/11/2026 | [Amazon EKS](https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html) <br> [AWS KMS](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html) |
| 3 | - Cấu hình workload DNS nội bộ của cluster chạy trên AWS Fargate. <br> - Tạo nhà cung cấp danh tính OIDC của IAM và giới hạn IAM role cho service account trong namespace `ridenow`. | 24/11/2026 | 24/11/2026 | [IAM roles for service accounts](https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html) |
| 4 | - Cấu hình quyền truy cập của workload tới các giá trị trong AWS Secrets Manager và thiết lập định tuyến request qua Application Load Balancer. <br> - Cho phép Amazon RDS nhận lưu lượng ở cổng 5432 và ElastiCache for Valkey ở cổng 6379 trong security group. | 25/11/2026 | 25/11/2026 | [AWS Secrets Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html) <br> [Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html) <br> [Amazon RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Overview.RDSSecurityGroups.html) <br> [ElastiCache for Valkey](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/WhatIs.html) |
| 5 | - Triển khai bảy service lên Amazon EKS và kiểm tra workload đã sẵn sàng. <br> - Tìm nguyên nhân và sửa các workload còn Pending hoặc liên tục khởi động lại. | 26/11/2026 | 26/11/2026 | [Amazon EKS](https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html) |
| 6 | - Cấu hình Ingress cho từng service và kiểm tra Application Load Balancer định tuyến request chính xác. <br> - Chạy API test và ghi lại các bước triển khai hiệu quả. | 27/11/2026 | 27/11/2026 | [Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html) |

### Kết quả tuần 6:

&emsp;◉ Thứ Hai:
<br>&emsp;&emsp;○ Tạo cluster Amazon EKS, AWS KMS key và ba Fargate profile. Control plane mất khoảng mười phút để sẵn sàng.

&emsp;◉ Thứ Ba:
<br>&emsp;&emsp;○ Chuyển workload DNS nội bộ của cluster sang AWS Fargate. Nhà cung cấp danh tính OIDC của IAM được tạo, đồng thời role cho service account trong `ridenow` được giới hạn.

&emsp;◉ Thứ Tư:
<br>&emsp;&emsp;○ Thiết lập quyền truy cập AWS Secrets Manager cho workload và cấu hình định tuyến request qua Application Load Balancer. Lưu lượng database và cache được giới hạn ở các cổng cần dùng.

&emsp;◉ Thứ Năm:
<br>&emsp;&emsp;○ Triển khai bảy service và sửa các workload còn Pending hoặc khởi động lại. Tên một service account chưa khớp với IAM role.

&emsp;◉ Thứ Sáu:
<br>&emsp;&emsp;○ Kiểm tra Ingress của từng service và xác nhận API test chạy qua Application Load Balancer. Các bước triển khai hiệu quả được ghi lại cho workshop.