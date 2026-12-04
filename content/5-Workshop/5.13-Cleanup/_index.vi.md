---
title : "Dọn dẹp: Xóa toàn bộ tài nguyên RideNow"
date : 2024-01-01
weight : 13
chapter : false
pre : " <b> 5.13. </b> "
---

Trong phần này, chúng ta xóa mọi thứ đã dựng ở 5.3 đến 5.11 để chi phí tính theo giờ dừng lại. Chúng ta làm theo **thứ tự ngược với lúc tạo**: một tài nguyên chỉ xóa được khi mọi thứ đang dùng nó đã bị xóa.

Mở AWS console và chọn region **Asia Pacific (Singapore)** `ap-southeast-1` ở góc trên bên phải.

> **Cảnh báo:** Ingress của EKS đã tạo một **Application Load Balancer** trong VPC. Nếu không xóa nó (bước 2), VPC và các NAT gateway sẽ không xóa được và vẫn tiếp tục tính phí.

## 5.13.1. Xóa các tài nguyên

### 5.13.1.1. CloudWatch (5.11)

- **CloudWatch > Alarms**: chọn tất cả alarm `ridenow-prod-*`, rồi **Actions > Delete**.
- **CloudWatch > Dashboards**: xóa dashboard của RideNow.
- **CloudWatch > Logs Insights > Saved queries**: xóa hai saved query.
- **SNS > Topics**: xóa `ridenow-prod-alarms` cùng email subscription của nó.
- **CloudWatch > Log groups**: xóa các log group trong `/aws/eks/ridenow-prod/` (tùy chọn, log tốn rất ít phí).

### 5.13.1.2. EKS và load balancer (5.8, 5.9)

**1.** Mở **EKS > Clusters > `ridenow-prod` > Compute** và xóa ba Fargate profile **từng cái một**, chờ mỗi cái xóa xong: `ridenow-prod-observability`, `ridenow-prod-app`, `ridenow-prod-system`.

**2.** Quay lại **Clusters**, chọn `ridenow-prod` rồi chọn **Delete**. Toàn bộ pod, Ingress và các add-on Helm bị xóa cùng cluster.

**3.** Mở **EC2 > Load Balancers** và xóa load balancer do Ingress tạo (có tag `elbv2.k8s.aws/cluster = ridenow-prod`).

**4.** Mở **EC2 > Target Groups** và xóa các target group có tên bắt đầu bằng `k8s-`.

**5.** Mở **EC2 > Security Groups** và xóa các group có tên bắt đầu bằng `k8s-` (do load balancer controller tạo).

> Nếu `kubectl` vẫn dùng được, bạn có thể chạy `kubectl delete ingress --all -n ridenow` trước bước 2. Khi đó controller sẽ tự xóa load balancer.

### 5.13.1.3. IAM cho EKS (5.8, 5.9)

- **IAM > Roles**: xóa sáu IRSA role `ridenow-prod-alb-controller`, `ridenow-prod-external-secrets`, `ridenow-prod-trip-service`, `ridenow-prod-payment-service`, `ridenow-prod-matching-service`, `ridenow-prod-notification-worker`.
- **IAM > Identity providers**: xóa OIDC provider của cluster.
- **IAM > Policies**: xóa `AWSLoadBalancerControllerIAMPolicy`.
- **KMS > Customer managed keys**: chọn key có alias `ridenow-prod-eks-secrets`, rồi **Key actions > Schedule key deletion** (tối thiểu 7 ngày).

### 5.13.1.4. Frontend (5.10)

**1.** **CloudFront > Distributions**: chọn `RideNow prod frontend`, chọn **Disable**, chờ đến khi **Last modified** hiện ngày, rồi chọn **Delete**.

**2.** **CloudFront > Functions**: xóa `ridenow-prod-spa-rewrite`. **CloudFront > Origin access**: xóa `ridenow-prod-frontend-oac`.

**3.** **S3 > Buckets**: chọn `ridenow-prod-frontend-<account id>-<region>`, chọn **Empty**, rồi **Delete**.

**4.** **IAM > Roles**: xóa `ridenow-prod-frontend-deploy` (chỉ khi bạn đã tạo).

### 5.13.1.5. Messaging và cache (5.7)

- **ElastiCache > Valkey caches**: xóa `ridenow-prod-redis`. Sau đó mở **Subnet groups** và xóa subnet group của Valkey.
- **SNS > Subscriptions**: xóa ba subscription. Sau đó **Topics**: xóa `ridenow-prod-events`.
- **SQS > Queues**: xóa `ridenow-prod-matching`, `ridenow-prod-payment`, `ridenow-prod-notifications`, rồi ba DLQ của chúng.

### 5.13.1.6. Database (5.6)

**1.** **RDS > Databases**: xóa sáu instance `ridenow-prod-<service>-db`. Bỏ qua final snapshot nếu bạn không cần.

**2.** Sau khi cả sáu instance đã bị xóa, mở **RDS > Subnet groups** và xóa DB subnet group.

**3.** **KMS > Customer managed keys**: đặt lịch xóa key có alias `ridenow-prod-rds`.

### 5.13.1.7. Container image (5.5)

**ECR > Repositories**: chọn bảy repository `ridenow/<service>` rồi chọn **Delete** (image bị xóa cùng repository).

### 5.13.1.8. Mạng (5.4)

Xóa theo thứ tự sau:

**1.** **EC2 > Security Groups**: xóa sáu group `ridenow-prod-<service>-service-sg`, `ridenow-prod-redis-sg`, rồi `ridenow-prod-db-sg` và `ridenow-prod-cluster-sg`. Nếu một group còn được rule của group khác tham chiếu, hãy xóa rule đó trước.

**2.** **VPC > NAT gateways**: xóa cả hai gateway và chờ đến khi hiện **Deleted**. Sau đó mở **Elastic IPs** và **Release** cả hai địa chỉ.

**3.** **VPC > Route tables**: xóa route table public và hai route table private.

**4.** **VPC > Subnets**: xóa bốn subnet.

**5.** **VPC > Internet gateways**: **Detach** gateway khỏi VPC, rồi xóa nó.

**6.** **VPC > Your VPCs**: xóa `ridenow-prod-vpc`.

### 5.13.1.9. Định danh (5.3)

**IAM > Roles**: xóa hai EKS role (cluster và Fargate pod execution). **IAM > Policies**: xóa app-access policy và bốn messaging policy.

> Nếu việc xóa báo lỗi phụ thuộc, thông báo sẽ nêu tên tài nguyên đang dùng nó. Hãy xóa tài nguyên đó trước.

## 5.13.2. Kiểm tra

Mở từng console dưới đây và xác nhận danh sách không còn tài nguyên RideNow:

| Console | Cần kiểm tra |
|---|---|
| EKS > Clusters | Không còn `ridenow-prod` |
| EC2 > Load Balancers | Không còn load balancer |
| VPC > NAT gateways, Elastic IPs | Không còn NAT gateway, không còn địa chỉ chưa gắn |
| VPC > Your VPCs | Không còn `ridenow-prod-vpc` |
| RDS > Databases | Không còn instance `ridenow-prod-*` |
| ElastiCache > Valkey caches | Không còn `ridenow-prod-redis` |
| CloudFront, S3 | Không còn distribution hoặc bucket của RideNow |

KMS key đã đặt lịch xóa vẫn hiện trong 7 ngày và không tốn phí sau khi đặt lịch. Để chắc chắn, hãy mở **Billing > Bills** vào ngày hôm sau và xác nhận không có khoản phí mới.