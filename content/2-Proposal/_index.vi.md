---
title: "Bản đề xuất"
date: 2026-09-09
weight: 2
chapter: false
pre: "<b>2. </b>"
---
 
# RideNow - Hệ thống gọi xe Cloud-Native
 
## Xây dựng hạ tầng Production trên Amazon EKS
 
### 1. Tổng quan dự án
 
RideNow là hệ thống backend gọi xe (ride-sharing) theo hướng cloud-native, được xây dựng dưới dạng monorepo **Spring Boot Microservices**. Hành khách đặt chuyến, tài xế nhận và hoàn thành chuyến đi; hệ thống gồm bảy service độc lập: `user-service`, `driver-service`, `trip-service`, `payment-service`, `matching-service`, `notification-worker` và `realtime-gateway`. Nghiệp vụ được giữ ở mức đơn giản có chủ đích; trọng tâm của dự án là phần kỹ thuật phía sau: xử lý đồng thời, nhắn tin phân tán qua SNS/SQS, dữ liệu thời gian thực với Valkey (giao thức Redis) và lộ trình triển khai lên **Amazon EKS**.
 
Đề xuất này trình bày giải pháp triển khai RideNow trên nền tảng Amazon Web Services (AWS) cho môi trường **Production** (`prod`) tại Region **Asia Pacific (Singapore) - `ap-southeast-1`**. Giải pháp xây dựng hạ tầng theo tám lớp (Identity, Network, Images, Data, Messaging & Cache, Compute, Ingress, Frontend), đáp ứng các yêu cầu về bảo mật, khả năng mở rộng, giao tiếp bất đồng bộ giữa các service và khả năng tái triển khai nhất quán.
 
---
 
### 2. Phát biểu vấn đề
 
#### Hiện trạng
 
Trước khi triển khai đề xuất, RideNow chủ yếu được phát triển và kiểm chứng trong môi trường cục bộ, chưa vận hành trên hạ tầng AWS ở mức Production. Cụ thể:
 
- **Môi trường cục bộ:** Toàn bộ hệ thống chạy bằng `docker compose` với các bản thay thế cục bộ (container PostgreSQL, container Valkey, LocalStack cho SNS/SQS).
- **Chưa có hạ tầng Production:** Mạng VPC, phân quyền IAM, cơ sở dữ liệu quản lý, hàng đợi và bộ nhớ đệm trên AWS chưa được thiết lập đồng bộ.
- **Chưa triển khai trên Kubernetes được quản lý:** Các service chưa được đóng gói, lưu trữ trên ECR và vận hành trên Amazon EKS, chưa có lớp Ingress để đưa lưu lượng người dùng vào hệ thống.
#### Mục tiêu
 
Đề xuất hướng tới các mục tiêu kỹ thuật sau:
 
- Xây dựng hạ tầng AWS theo tám lớp, mỗi lớp được cấu hình và kiểm tra độc lập.
- Áp dụng nguyên tắc **Least Privilege** cho IAM và bảo vệ thông tin nhạy cảm bằng Secrets Manager và KMS.
- Tách vùng mạng công khai và nội bộ: database và workload nằm trong Private Subnet, lưu lượng vào đi qua Application Load Balancer.
- Triển khai các service dưới dạng container trên Amazon EKS, mỗi service sở hữu database riêng.
- Giao tiếp bất đồng bộ qua SNS/SQS (có dead-letter queue) và dữ liệu thời gian thực qua ElastiCache for Valkey.
- Giữ nguyên tắc **Local-first**: cùng một mã nguồn chạy cục bộ và trên AWS, chỉ thay đổi biến môi trường.
- Đưa frontend lên Amazon S3 + CloudFront; dọn dẹp tài nguyên sau khi hoàn thành để kiểm soát chi phí.
#### Giải pháp
 
- Thiết kế kiến trúc hạ tầng AWS cho môi trường `prod`.
- Thiết lập Identity, Network, Images (Amazon ECR) và Data (RDS PostgreSQL, Secrets Manager, KMS).
- Thiết lập Messaging & Cache (SNS, SQS, ElastiCache for Valkey).
- Triển khai các service lên Amazon EKS (kết hợp AWS Fargate) và cấu hình Ingress bằng ALB + AWS Load Balancer Controller.
- Phân phối frontend bằng S3 + CloudFront.
- Kiểm thử end-to-end và hoàn thiện tài liệu triển khai theo từng giai đoạn.
#### Lợi tức đầu tư
 
Việc chuẩn hóa hạ tầng mang lại những giá trị thiết thực:
 
- **Tách biệt và độc lập giữa các service:** Mô hình database-per-service và giao tiếp qua sự kiện giúp từng service phát triển, triển khai và mở rộng độc lập.
- **Chịu lỗi tốt hơn:** SQS kèm dead-letter queue, cơ chế retry và xử lý idempotent giúp hệ thống không mất sự kiện khi một thành phần gặp sự cố.
- **Bảo mật và kiểm soát tốt hơn:** IAM theo Least Privilege, thông tin xác thực nằm trong Secrets Manager, dữ liệu được bảo vệ bằng KMS và database không tiếp xúc trực tiếp với Internet.
- **Giảm công sức vận hành hạ tầng máy chủ:** EKS kết hợp Fargate giúp tập trung vào cấu hình workload thay vì quản lý máy chủ EC2.
- **Triển khai nhất quán:** Cùng một image và cấu hình theo môi trường giúp hệ thống chạy giống nhau trên laptop, Docker Compose và EKS.
---
 
### 3. Sơ đồ kiến trúc
 
#### Kiến trúc tổng thể
 
![Sơ đồ kiến trúc 1](/fcj-workshop-ridenow/images/5-Workshop/5.1-Workshop-overview/aws_architecture-01.jpg)
 
Kiến trúc hạ tầng được chia thành tám lớp:
 
- **Identity:** AWS IAM Roles và Policies quản lý quyền truy cập theo Least Privilege.
- **Network:** Amazon VPC, Public/Private Subnet, NAT Gateway và Security Groups phân tách vùng công khai với vùng nội bộ.
- **Images:** Mỗi service được đóng gói thành Docker image và lưu trong một ECR Repository riêng.
- **Data:** Amazon RDS PostgreSQL lưu dữ liệu quan hệ; Secrets Manager lưu thông tin xác thực; KMS quản lý khóa mã hóa.
- **Messaging & Cache:** SNS phát sự kiện, SQS (kèm dead-letter queue) phân phối sự kiện cho từng bên tiêu thụ, ElastiCache for Valkey phục vụ dữ liệu thời gian thực.
- **Compute:** Amazon EKS kết hợp AWS Fargate chạy và điều phối các container.
- **Ingress:** Application Load Balancer và AWS Load Balancer Controller định tuyến lưu lượng vào các service.
- **Frontend:** Amazon S3 lưu tập tin tĩnh, Amazon CloudFront phân phối nội dung đến người dùng.
#### Kiến trúc triển khai trên Amazon EKS
 
![Sơ đồ kiến trúc 2](/fcj-workshop-ridenow/images/5-Workshop/5.1-Workshop-overview/aws_architecture-02.jpg)
 
- Người dùng truy cập hệ thống qua Internet Gateway và Application Load Balancer (ALB), sau đó lưu lượng được định tuyến vào các service trong namespace `app` của EKS Cluster.
- Mỗi service (User, Driver, Trip, Payment) chạy dưới dạng container và chỉ kết nối đến cơ sở dữ liệu Amazon RDS riêng của mình, đặt trong Private Subnet.
- Các service giao tiếp bất đồng bộ qua Amazon SQS: Trip Service gửi thông điệp, Payment Service nhận để xử lý thanh toán.
- Payment Service gọi Payment Provider bên ngoài thông qua NAT Gateway và Internet Gateway.
#### Các thành phần kiến trúc
 
| Dịch vụ AWS | Loại hình dịch vụ | Vai trò & chức năng trong hệ thống |
| --- | --- | --- |
| **AWS IAM** | Identity & Access Management | Quản lý vai trò (Roles) và chính sách (Policies), cấp quyền tối thiểu cho từng service. |
| **Amazon VPC** | Networking | Cung cấp mạng riêng ảo với Public/Private Subnet, Route Tables, Internet Gateway, NAT Gateway và Security Groups. |
| **Amazon ECR** | Container Registry | Lưu trữ Docker image của từng service, hỗ trợ quản lý phiên bản và quét lỗ hổng bảo mật. |
| **Amazon RDS PostgreSQL** | Relational Database | Cơ sở dữ liệu quan hệ do AWS quản lý, mỗi service sở hữu một database riêng. |
| **AWS Secrets Manager** | Secrets Management | Lưu trữ thông tin nhạy cảm như thông tin xác thực kết nối database. |
| **AWS KMS** | Key Management | Quản lý khóa mã hóa để bảo vệ dữ liệu. |
| **Amazon SNS** | Pub/Sub Messaging | Phát sự kiện miền; mỗi bên tiêu thụ đăng ký riêng và lọc theo loại sự kiện. |
| **Amazon SQS** | Message Queue | Hàng đợi riêng cho từng bên tiêu thụ, kèm dead-letter queue để xử lý thông điệp lỗi. |
| **Amazon ElastiCache for Valkey** | In-memory Cache | Lưu vị trí tài xế, chỉ mục GEO, Pub/Sub, Stream vị trí và cache-aside hồ sơ tài xế. |
| **Amazon EKS** | Container Orchestration | Dịch vụ Kubernetes do AWS quản lý, triển khai và điều phối các service dưới dạng container. |
| **AWS Fargate** | Serverless Compute | Chạy container mà không cần trực tiếp quản lý máy chủ EC2. |
| **Application Load Balancer** | Load Balancing | Tiếp nhận HTTP/HTTPS request và phân phối đến các service; được quản lý bởi AWS Load Balancer Controller. |
| **Amazon S3** | Object Storage | Lưu trữ tập tin tĩnh của frontend (HTML, CSS, JavaScript). |
| **Amazon CloudFront** | Content Delivery Network (CDN) | Phân phối nội dung frontend từ S3 đến người dùng qua các điểm hiện diện. |
| **AWS CloudFormation** | Infrastructure as Code | Triển khai hạ tầng bằng template, hỗ trợ triển khai lặp lại và nhất quán. |
 
#### AWS Well-Architected Framework
 
| Trụ cột | Giải pháp áp dụng |
| --- | --- |
| Operational Excellence | CloudFormation (Infrastructure as Code), Flyway quản lý schema, cấu hình theo biến môi trường, nguyên tắc Local-first |
| Security | IAM Least Privilege, Secrets Manager, KMS, Private Subnet, Security Groups |
| Reliability | SQS + dead-letter queue, retry, xử lý idempotent, khóa lạc quan cho nhận chuyến, consumer group cho Stream vị trí |
| Performance Efficiency | ElastiCache for Valkey (GEO, cache-aside), ghép cặp bất đồng bộ, CloudFront cho frontend |
| Cost Optimization | AWS Fargate (không quản lý máy chủ), dọn dẹp tài nguyên sau khi hoàn thành workshop |
| Sustainability | Chạy theo nhu cầu với Fargate, giải phóng tài nguyên không còn sử dụng |
 
---
 
### 4. Timeline & Milestones
 
| Giai đoạn | Hạng mục công việc chính |
| --- | --- |
| **Giai đoạn 1: Nghiên cứu & Thiết kế** | - Tìm hiểu kiến trúc microservices của RideNow, luồng sự kiện SNS/SQS và vai trò của Valkey.<br>- Thiết kế kiến trúc hạ tầng AWS và sơ đồ luồng dữ liệu. |
| **Giai đoạn 2: Chạy cục bộ & Kiểm chứng** | - Chạy toàn bộ hệ thống bằng `docker compose` (service, database, Valkey, LocalStack).<br>- Chạy bộ kiểm thử end-to-end cục bộ để xác nhận hệ thống hoạt động đúng. |
| **Giai đoạn 3: Foundation & Infrastructure** | - Thiết lập IAM và VPC (Public/Private Subnet, NAT Gateway, Security Groups).<br>- Tạo ECR Repositories và đẩy Docker image.<br>- Cấp phát RDS PostgreSQL, Secrets Manager, KMS. |
| **Giai đoạn 4: Messaging & Cache** | - Tạo SNS topic, SQS queue, subscription và dead-letter queue.<br>- Thiết lập ElastiCache for Valkey. |
| **Giai đoạn 5: EKS & Ingress** | - Tạo EKS Cluster và cấu hình Fargate.<br>- Triển khai các service bằng Kubernetes manifest.<br>- Cấu hình ALB và AWS Load Balancer Controller. |
| **Giai đoạn 6: Frontend, Kiểm thử & Hoàn thiện** | - Đưa frontend lên S3 + CloudFront.<br>- Kiểm thử toàn diện (End-to-End Testing).<br>- Dọn dẹp tài nguyên và hoàn thiện tài liệu triển khai. |
 
---
 
### 5. Ngân sách dự kiến
 
> *Số liệu ước tính dựa trên giá on-demand công khai của AWS tại Region `ap-southeast-1`, tháng 11/2026.*

Chi phí của hệ thống chủ yếu đến từ các tài nguyên tính phí theo giờ: Amazon EKS, NAT Gateway, Application Load Balancer, RDS PostgreSQL và ElastiCache for Valkey. Vì vậy, ngân sách phụ thuộc nhiều vào thời gian tài nguyên được duy trì.

| Dịch vụ | Cấu hình theo kiến trúc hiện tại | Đơn giá | Chi phí/tháng (720h) | Chi phí ~60h workshop |
| --- | --- | --- | --- | --- |
| Amazon EKS | 1 cluster, standard support | $0.10/h | $72.00 | $6.00 |
| AWS Fargate | 7 pod × 0.25 vCPU + 0.5 GB RAM | ~$0.013/h/pod | $65.52 | $5.46 |
| Amazon RDS PostgreSQL | 6 × `db.t4g.micro` Multi-AZ, 20 GiB gp3 | $0.050/h × 6 | $216.00 | $18.00 |
| NAT Gateway | 1 gateway | $0.045/h | $32.40 | $2.70 |
| Application Load Balancer | 1 ALB | ~$0.008/h + LCU | $5.76 | $0.48 |
| Amazon ElastiCache for Valkey | 1 × `cache.t4g.small` | ~$0.034/h | $24.48 | $2.04 |
| Public IPv4 | ~5 địa chỉ (NAT EIP, ALB…) | $0.008/IP/h × 5 | $28.80 | $2.40 |
| Amazon SNS và Amazon SQS | 1 topic, 3 queue + DLQ | Theo lượng dùng | ~$1.00 | ~$0.10 |
| Amazon S3 và CloudFront | Lưu trữ và phân phối frontend | Theo lượng dùng | ~$1.00 | ~$0.10 |
| Amazon ECR, Secrets Manager và KMS | 7 repo, 6 secret, 1 KMS key | ~$0.40/secret/tháng | ~$2.90 | ~$2.90 |
| **Tổng ước tính** | | | **~$449.86** | **~$40.18** |

**Ba tài nguyên cần xóa ngay sau workshop để tránh phát sinh chi phí:**
1. **RDS** – chiếm ~48% tổng chi phí, xóa ngay sau bước Verify
2. **EKS cluster** – xóa workload trước, xóa cluster sau
3. **NAT Gateway** – xóa trước khi xóa VPC

Các biện pháp tối ưu chi phí dự kiến áp dụng:

- Hoàn thành workshop trong một lần làm và thực hiện bước **dọn dẹp tài nguyên** ở cuối để tránh phát sinh chi phí ngoài ý muốn.
- Theo dõi chặt các nhóm chi phí chính: EKS, NAT Gateway, ALB, RDS và ElastiCache.
- Chỉ duy trì số lượng tài nguyên cần thiết; xóa hoặc dừng tài nguyên không còn sử dụng sau khi kiểm thử.
- Sử dụng CloudFront để giảm tải cho nguồn phân phối frontend.
---
 
### 6. Đánh giá rủi ro
 
#### Ma trận rủi ro
 
| Rủi ro | Khả năng | Ảnh hưởng |
| --- | --- | --- |
| Chi phí AWS vượt dự báo (EKS, NAT Gateway, ALB, RDS, ElastiCache) | Trung bình | Trung bình |
| Pod hoặc container gặp lỗi | Trung bình | Trung bình |
| Sự cố cơ sở dữ liệu | Thấp | Cao |
| Lộ thông tin nhạy cảm | Thấp | Rất cao |
| Mất hoặc xử lý trùng sự kiện giữa các service | Trung bình | Cao |
| Lưu lượng tăng đột biến | Trung bình | Trung bình |
| Lỗi cấu hình mạng hoặc IAM khiến service không kết nối được | Trung bình | Trung bình |
| Lỗi trong quá trình triển khai phiên bản mới | Trung bình | Trung bình |
 
#### Kế hoạch dự phòng và ứng phó
 
- Khi chi phí tăng bất thường, xác định dịch vụ phát sinh và dừng hoặc điều chỉnh tài nguyên không cần thiết.
- Khi pod hoặc service lỗi, kiểm tra log của pod, trạng thái health check của ALB và cấu hình Kubernetes trước khi rollback hoặc triển khai bản sửa.
- Với sự kiện lỗi, kiểm tra dead-letter queue; thao tác xử lý được thiết kế idempotent nên có thể xử lý lại an toàn.
- Khi có sự cố dữ liệu, ưu tiên bảo vệ dữ liệu, đánh giá ảnh hưởng và khôi phục theo quy trình backup/restore.
- Khi phát hiện dấu hiệu lộ thông tin xác thực, thu hồi hoặc xoay vòng secret, đồng thời rà soát quyền IAM liên quan.
---
 
### 7. Kết quả mong đợi
 
Sau khi hoàn thành quá trình triển khai, hệ thống dự kiến đạt được các kết quả sau:
 
- **Cải tiến kỹ thuật:** Hạ tầng Production của RideNow được xây dựng đầy đủ theo tám lớp trên AWS; các service vận hành trên Amazon EKS, giao tiếp bất đồng bộ qua SNS/SQS và dữ liệu thời gian thực qua Valkey; luồng đặt chuyến, ghép cặp, thanh toán, thông báo và theo dõi vị trí hoạt động end-to-end.
- **Giá trị dài hạn:** Hình thành nền tảng hạ tầng và quy trình triển khai có thể tái sử dụng cho các hệ thống microservices khác trên AWS; là cơ sở để mở rộng thêm tính năng, tăng số lượng service hoặc cải thiện khả năng quan sát và tự động hóa trong tương lai.
---
 
### 8. Tài liệu tham khảo
 
[1]: [AWS Well-Architected Framework](https://aws.amazon.com/vi/architecture/well-architected/)
 
[2]: [The First Cloud Journey](https://cloudjourney.awsfcaj.com/)
 
[3]: [AWS Documentation](https://docs.aws.amazon.com/)
 
[4]: [RideNow - Mã nguồn dự án](https://github.com/alixblu/RideNow)
 