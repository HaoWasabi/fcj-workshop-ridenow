---
title: "Worklog Tuần 6"
date: 2026-11-16
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:

* Em tạo cluster Amazon EKS trên Fargate và chuẩn bị để chạy các workload của RideNow.
* Em giới hạn quyền AWS của từng workload theo service account cần sử dụng.
* Em triển khai bảy service và kiểm tra request đi tới chúng qua Application Load Balancer.

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| :-: | :--- | :----------: | :-------------: | :--- |
| 2 | - Em tạo cluster Amazon EKS, KMS key cho secret của cluster và cả ba Fargate profile. <br> - Em kiểm tra các workload mặc định của cluster. | 23/11/2026 | 23/11/2026 | [Amazon EKS](https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html) |
| 3 | - Em cấu hình workload DNS nội bộ của cluster chạy trên Fargate. <br> - Em tạo nhà cung cấp danh tính OIDC của IAM và giới hạn IAM role cho service account trong namespace `ridenow`. | 24/11/2026 | 24/11/2026 | [IAM roles for service accounts](https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html) |
| 4 | - Em cấu hình add-on của cluster để đồng bộ giá trị từ AWS Secrets Manager và tạo Application Load Balancer. <br> - Em chỉ mở security group cho Amazon RDS ở cổng 5432 và ElastiCache for Valkey ở cổng 6379. | 25/11/2026 | 25/11/2026 | [AWS Secrets Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html) <br> [Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html) |
| 5 | - Em triển khai bảy service lên Amazon EKS và kiểm tra workload. <br> - Em sửa các workload bị Pending hoặc khởi động lại liên tục. | 26/11/2026 | 26/11/2026 | [Amazon EKS](https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html) |
| 6 | - Em cấu hình Ingress cho từng service và kiểm tra Application Load Balancer định tuyến request chính xác. <br> - Em chạy API test và ghi lại các bước triển khai đã hoạt động. | 27/11/2026 | 27/11/2026 | [Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html) |

### Kết quả tuần 6:

&emsp;◉ Thứ Hai:
<br>&emsp;&emsp;○ Em tạo xong cluster, KMS key và ba Fargate profile. Control plane mất khoảng mười phút.

&emsp;◉ Thứ Ba:
<br>&emsp;&emsp;○ Em điều chỉnh workload DNS nội bộ để chạy trên Fargate, rồi tạo nhà cung cấp danh tính OIDC của IAM và giới hạn role cho service account trong `ridenow`.

&emsp;◉ Thứ Tư:
<br>&emsp;&emsp;○ Em cấu hình add-on để đồng bộ giá trị từ AWS Secrets Manager và tạo Application Load Balancer. Em cũng giới hạn quyền truy cập database và cache đúng cổng cần dùng.

&emsp;◉ Thứ Năm:
<br>&emsp;&emsp;○ Em triển khai bảy service và sửa các workload bị Pending hoặc khởi động lại. Tên một service account chưa khớp với IAM role.

&emsp;◉ Thứ Sáu:
<br>&emsp;&emsp;○ Em kiểm tra Ingress của các service và xác nhận API test chạy qua Application Load Balancer. Em ghi lại các bước triển khai cho workshop.