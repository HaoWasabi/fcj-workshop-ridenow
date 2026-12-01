---
title : "Giới thiệu: Kiến trúc RideNow trên AWS"
date : 2024-01-01 
weight : 1
chapter : false
pre : " <b> 5.1. </b> "
---

# 5.1. Giới thiệu – Xây dựng hạ tầng Production cho hệ thống RideNow trên AWS
 
## 5.1.1. Tổng quan
 
**RideNow** là hệ thống backend gọi xe (ride-sharing) theo hướng cloud-native, được xây dựng dưới dạng monorepo **Spring Boot Microservices**. Hành khách đặt chuyến, tài xế nhận và hoàn thành chuyến đi. Nghiệp vụ được giữ ở mức đơn giản có chủ đích; trọng tâm của dự án là phần kỹ thuật phía sau: xử lý đồng thời, nhắn tin phân tán, Valkey (giao thức Redis) và lộ trình triển khai lên **Amazon EKS**.
 
Để các service hoạt động trong môi trường thực tế, ngoài mã nguồn ứng dụng, chúng ta cần một hệ thống hạ tầng hỗ trợ đầy đủ: mạng, bảo mật, lưu trữ dữ liệu, giao tiếp giữa các service và triển khai container.
 
Trong chương này, em tập trung vào môi trường **Production** (đặt tên là `prod`) và sử dụng AWS Region **Asia Pacific (Singapore)** – `ap-southeast-1`. Vì đây là môi trường vận hành thực tế, các thành phần hạ tầng cần được tổ chức rõ ràng, có cơ chế kiểm soát truy cập, bảo vệ dữ liệu và hỗ trợ vận hành.
 
> **Nguyên tắc Local-first:** mỗi ranh giới của hệ thống đều được chạy thử với bản thay thế cục bộ trước (container PostgreSQL, container Valkey, LocalStack cho SNS/SQS). Sau đó **cùng một mã nguồn** được trỏ sang dịch vụ AWS được quản lý chỉ bằng cách thay đổi biến môi trường.
 
**Mục tiêu:**
 
- Xây dựng các lớp hạ tầng cần thiết cho RideNow bằng AWS Management Console.
- Kiểm tra từng lớp sau khi cấu hình để đảm bảo tài nguyên đáp ứng yêu cầu của hệ thống.
- Triển khai các service lên Amazon EKS và đưa frontend lên S3 + CloudFront.
- Dọn dẹp tài nguyên sau khi hoàn thành để tránh phát sinh chi phí.

## 5.1.2. Kiến trúc ứng dụng

### Các service
 
Mỗi service là một ứng dụng Spring Boot có thể triển khai độc lập và sở hữu **cơ sở dữ liệu PostgreSQL riêng**. Các service không đọc trực tiếp database của nhau; chúng giao tiếp qua HTTP hoặc sự kiện và chỉ lưu định danh của service khác dưới dạng UUID.
 
| Service | Cổng | Vai trò | Điểm nổi bật |
| --- | --- | --- | --- |
| `user-service` | 8081 | Tài khoản, hồ sơ người dùng | – |
| `driver-service` | 8080 | Tài xế, phương tiện, trạng thái trực tiếp | Vị trí và trạng thái sẵn sàng lưu trong Valkey; đọc hồ sơ theo mẫu cache-aside |
| `trip-service` | 8082 | Vòng đời chuyến đi (state machine) | Khóa lạc quan để đảm bảo "chỉ một tài xế nhận được chuyến"; ủy quyền thanh toán đồng bộ trước khi tạo chuyến |
| `payment-service` | 8083 | Thanh toán | Authorize → capture/release có tính idempotent |
| `matching-service` | 8085 | Ghép cặp hành khách – tài xế | Xử lý bất đồng bộ; tìm tài xế gần bằng Redis GEO; service nội bộ |
| `notification-worker` | 8084 | Hộp thư thông báo | Tiêu thụ SQS, có retry và dead-letter queue |
| `realtime-gateway` | 8086 | Theo dõi vị trí trực tiếp | Truyền vị trí tài xế tới hành khách qua SSE; không có database |

### Hai ranh giới phân tán chính
 
**1. Đồng bộ khi cần câu trả lời ngay, bất đồng bộ ở mọi nơi còn lại.**
Khi trạng thái chuyến đi thay đổi, service phát sự kiện lên một **SNS topic**. Mỗi bên tiêu thụ có một subscription riêng, lọc theo loại sự kiện, và nhận sự kiện qua **SQS queue** của chính mình (kèm dead-letter queue):
 
- `trip.requested` → matching-service
- `trip.completed`, `trip.cancelled` → payment-service
- mọi sự kiện → notification-worker
**2. Valkey đảm nhận nhiều vai trò.**
Trên cloud, em sử dụng ElastiCache for Valkey cho năm mục đích: lưu vị trí và trạng thái tài xế, chỉ mục **GEO** để tìm tài xế gần nhất, **Pub/Sub** cho theo dõi trực tiếp, **Stream** vị trí tài xế (matching-service đọc qua consumer group nên khi pod khởi động lại vẫn bắt kịp) và **cache-aside** cho hồ sơ tài xế.

## 5.1.3. Kiến trúc hạ tầng

### Kiến trúc tổng thể

![AWS Architecture 01](/fcj-workshop-ridenow/images/5-Workshop/5.1-Workshop-overview/aws_architecture-01.jpg)
 
**Hình 1: Kiến trúc hạ tầng tổng thể của dự án RakiBookery**
 
Để triển khai hệ thống Microservices trên AWS, chúng ta cần kết hợp nhiều dịch vụ. Em chia hạ tầng thành **tám lớp**, mỗi lớp đảm nhận một vai trò riêng nhưng liên kết với các lớp còn lại.
 
| # | Lớp | Dịch vụ AWS | Vai trò |
| --- | --- | --- | --- |
| 1 | Identity | IAM Roles, IAM Policies | Phân quyền theo Least Privilege |
| 2 | Network | VPC, Subnets, NAT Gateway, Security Groups | Tách biệt vùng công khai và nội bộ |
| 3 | Images | Amazon ECR | Lưu trữ Docker image của từng service |
| 4 | Data | RDS PostgreSQL, Secrets Manager, KMS | Lưu trữ và bảo vệ dữ liệu |
| 5 | Messaging & Cache | SNS, SQS, ElastiCache for Valkey | Giao tiếp bất đồng bộ và bộ nhớ đệm |
| 6 | Compute | Amazon EKS, AWS Fargate | Chạy và điều phối container |
| 7 | Ingress | Application Load Balancer, AWS Load Balancer Controller | Định tuyến lưu lượng vào hệ thống |
| 8 | Frontend | Amazon S3, Amazon CloudFront | Lưu trữ và phân phối giao diện |
 
### Lớp 1 – Identity: quản lý danh tính và phân quyền
 
AWS IAM cho phép xác định tài nguyên hoặc service nào được thực hiện hành động cụ thể trên AWS. Ví dụ, một service chỉ cần đọc từ SQS thì chỉ được cấp quyền liên quan đến SQS, thay vì quyền quản trị toàn bộ tài khoản. Cách làm này tuân theo nguyên tắc **Least Privilege**: chỉ cấp quyền tối thiểu cần thiết cho từng thành phần.
 
### Lớp 2 – Network: hạ tầng mạng
 
Amazon VPC cung cấp môi trường mạng riêng cho toàn bộ tài nguyên. Subnets chia mạng thành **Public Subnet** và **Private Subnet**. NAT Gateway cho phép tài nguyên trong Private Subnet chủ động truy cập ra Internet mà không nhận kết nối trực tiếp từ bên ngoài. Security Groups đóng vai trò bộ lọc lưu lượng, kiểm soát kết nối đi vào và đi ra của từng tài nguyên. Kết hợp các thành phần này giúp phân tách khu vực công khai với khu vực nội bộ và hạn chế truy cập không cần thiết.
 
### Lớp 3 – Images: quản lý container image
 
Mỗi Microservice được đóng gói thành một Docker image và lưu trong một ECR Repository riêng, ví dụ `ridenow/user-service` và `ridenow/driver-service`. Ngoài lưu trữ, Amazon ECR hỗ trợ quản lý phiên bản, kiểm soát truy cập, mã hóa và quét lỗ hổng bảo mật, giúp image được quản lý tập trung trước khi triển khai lên EKS.
 
### Lớp 4 – Data: lưu trữ và bảo vệ dữ liệu
 
Amazon RDS PostgreSQL cung cấp cơ sở dữ liệu quan hệ do AWS quản lý. AWS Secrets Manager lưu trữ thông tin nhạy cảm như thông tin xác thực kết nối database, còn AWS KMS quản lý khóa mã hóa để bảo vệ dữ liệu. Nhờ đó, database được tách khỏi các service ứng dụng và thông tin quan trọng được bảo vệ tốt hơn.
 
### Lớp 5 – Messaging & Cache: truyền thông điệp và bộ nhớ đệm
 
SNS hỗ trợ mô hình Publish/Subscribe để phân phối một sự kiện đến nhiều bên đăng ký. SQS cung cấp hàng đợi giúp các service giao tiếp bất đồng bộ và giảm phụ thuộc trực tiếp vào nhau. ElastiCache for Valkey cung cấp bộ nhớ đệm tốc độ cao cho dữ liệu cần truy cập thường xuyên. Các dịch vụ này đặc biệt phù hợp với kiến trúc Microservices vì service có thể trao đổi dữ liệu và xử lý công việc qua thông điệp thay vì luôn gọi trực tiếp đến nhau.
 
### Lớp 6 – Compute: nền tảng thực thi ứng dụng
 
Amazon EKS là dịch vụ Kubernetes do AWS quản lý, dùng để triển khai và điều phối ứng dụng dưới dạng container. AWS Fargate cho phép chạy container mà không cần trực tiếp quản lý các máy chủ EC2 bên dưới, giúp nhóm tập trung vào cấu hình và vận hành workload thay vì quản lý hạ tầng máy chủ.
 
### Lớp 7 – Ingress: quản lý lưu lượng truy cập
 
Application Load Balancer tiếp nhận và phân phối các HTTP/HTTPS request đến thành phần ứng dụng phù hợp. AWS Load Balancer Controller quản lý tài nguyên Load Balancer dựa trên cấu hình Kubernetes, nhờ đó lưu lượng từ bên ngoài được định tuyến đến đúng service của RideNow.
 
### Lớp 8 – Frontend: phân phối giao diện người dùng
 
Amazon S3 lưu trữ các tập tin tĩnh của frontend (HTML, CSS, JavaScript). Amazon CloudFront là dịch vụ CDN, phân phối nội dung thông qua các điểm hiện diện trên toàn cầu. Kết hợp S3 và CloudFront tạo nên cơ chế lưu trữ và phân phối frontend phù hợp với môi trường Cloud.


## 5.1.4. Kiến trúc triển khai trên Amazon EKS
 
Sau khi đã nắm các lớp hạ tầng, sơ đồ dưới đây cho thấy cách các lớp này kết hợp với nhau để vận hành RideNow trên Amazon EKS bên trong AWS Cloud. Sơ đồ tập trung vào bốn service cốt lõi: **User**, **Driver**, **Trip** và **Payment**.
 
![Kiến trúc triển khai RideNow trên Amazon EKS](/fcj-workshop-ridenow/images/5-Workshop/5.1-Workshop-overview/aws_architecture-02.jpg)
 
**Hình 2: Kiến trúc triển khai RideNow trên Amazon EKS**
 
### Các thành phần trong sơ đồ
 
| Thành phần | Vai trò |
| --- | --- |
| **Internet Gateway** | Cổng kết nối giữa VPC và Internet, cho phép lưu lượng đi vào và đi ra hệ thống |
| **Application Load Balancer** | Tiếp nhận request từ người dùng và định tuyến vào các service trong cluster EKS |
| **EKS Cluster – namespace `app`** | Chạy các service dưới dạng container; namespace `app` gom toàn bộ workload của ứng dụng vào một nhóm logic |
| **User, Driver, Trip, Payment Service** | Bốn service được đóng gói thành container và triển khai trong namespace `app` |
| **Amazon RDS (User DB, Driver DB, Trip DB, Payment DB)** | Mỗi service sở hữu một cơ sở dữ liệu riêng, đặt trong Private Subnet |
| **Amazon SQS** | Hàng đợi thông điệp giúp các service giao tiếp bất đồng bộ |
| **NAT Gateway** | Cho phép tài nguyên trong mạng nội bộ chủ động truy cập ra Internet mà không nhận kết nối trực tiếp từ bên ngoài |
| **Payment Provider** | Đơn vị cung cấp dịch vụ thanh toán bên ngoài AWS |
 
### Luồng hoạt động chính
 
1. **Luồng request của người dùng:** request đi từ Internet qua Internet Gateway đến Application Load Balancer, sau đó được định tuyến vào các service trong namespace `app` của EKS Cluster.
2. **Luồng dữ liệu:** mỗi service chỉ kết nối đến cơ sở dữ liệu RDS của chính nó. Các database nằm trong Private Subnet nên không nhận kết nối trực tiếp từ Internet.
3. **Luồng bất đồng bộ qua SQS:** Trip Service gửi thông điệp vào một hàng đợi SQS, Payment Service nhận thông điệp từ hàng đợi này để xử lý thanh toán. Nhờ vậy hai service không phụ thuộc trực tiếp vào nhau. User Service và Driver Service cùng gửi thông điệp đến hàng đợi SQS còn lại.
4. **Luồng gọi ra ngoài:** khi cần thanh toán, Payment Service gọi đến Payment Provider thông qua NAT Gateway và Internet Gateway (đường nét đứt trong sơ đồ).
### Các điểm thiết kế đáng chú ý
 
- **Database per service:** mỗi service có database riêng, giúp các service phát triển và triển khai độc lập, không phụ thuộc vào schema của nhau.
- **Giao tiếp bất đồng bộ:** SQS tách rời các service, giảm phụ thuộc trực tiếp và giúp hệ thống chịu lỗi tốt hơn.
- **Tách vùng mạng:** database nằm trong Private Subnet, lưu lượng ra ngoài đi qua NAT Gateway, lưu lượng vào chỉ đi qua Application Load Balancer.
- **Nhóm workload theo namespace:** namespace `app` giúp quản lý, phân quyền và theo dõi các service của RideNow thuận tiện hơn.
> **Lưu ý:** sơ đồ trên được rút gọn để làm rõ luồng triển khai cốt lõi. Các thành phần khác của hệ thống như SNS, ElastiCache for Valkey, matching-service, notification-worker và realtime-gateway được trình bày ở mục 5.1.2 và sẽ được triển khai ở các phần tương ứng trong chương.
 
## 5.1.5. Mối quan hệ giữa các lớp hạ tầng
 
Các lớp hạ tầng không hoạt động độc lập mà phụ thuộc lẫn nhau. Cấu hình của một lớp có thể cần tài nguyên hoặc thông tin được tạo ở lớp trước, vì vậy việc triển khai cần theo một thứ tự hợp lý:
 
1. **Identity và Network** là nền tảng: các tài nguyên còn lại cần VPC, Subnets và quyền IAM phù hợp.
2. **Images và Data** chuẩn bị "nguyên liệu" cho ứng dụng: Docker image trên ECR và cơ sở dữ liệu trên RDS (kèm Secrets Manager, KMS).
3. **Messaging & Cache** cung cấp kênh giao tiếp: SNS/SQS cho sự kiện, Valkey cho dữ liệu thời gian thực.
4. **Compute và Ingress** chạy ứng dụng: các workload trên EKS lấy image từ ECR, kết nối RDS, SNS/SQS và ElastiCache; ALB định tuyến request từ người dùng đến từng service.
5. **Frontend** hoàn thiện hệ thống: tập tin giao diện lưu trên S3 và phân phối qua CloudFront.
Đây cũng là lý do chương được chia thành nhiều phần nhỏ, thay vì tạo tất cả tài nguyên cùng một lúc.
 
## 5.1.6. Chuẩn bị và lưu ý chi phí
 
- Tài khoản AWS có quyền tạo các tài nguyên thuộc tám lớp ở trên.
- Môi trường: `prod`, Region `ap-southeast-1` (Singapore).
- Một số tài nguyên (EKS, NAT Gateway, RDS, ElastiCache) tính phí theo giờ. Em khuyến nghị hoàn thành workshop liên tục và thực hiện bước **dọn dẹp tài nguyên** ở cuối chương