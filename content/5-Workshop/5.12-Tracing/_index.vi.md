---
title : "Tracing với X-Ray"
date : 2024-01-01
weight : 12
chapter : false
pre : " <b> 5.12. </b> "
---

Trong phần này, chúng ta bật **distributed tracing** cho bảy service của RideNow bằng **OpenTelemetry** và **AWS X-Ray**. Sau đó, chúng ta học cách đọc trace trên AWS Console để tìm xem một request đi qua những service nào, chậm ở đâu và lỗi ở đâu.

## Tổng quan

Một lần đặt chuyến trên RideNow đi qua nhiều service: `trip-service` nhận request, gọi `payment-service` để giữ tiền, ghi vào database, rồi publish sự kiện lên SNS. Sau đó `matching-service`, `payment-service` và `notification-worker` xử lý sự kiện đó từ SQS. Khi có lỗi hoặc request chậm, log của từng service riêng lẻ không cho biết toàn bộ hành trình của request.

**Distributed tracing** giải quyết vấn đề này. Mỗi request được gán một **trace id**. Mỗi service ghi lại một **span** (một đoạn công việc, có thời điểm bắt đầu và thời lượng) và chuyển trace id cho service kế tiếp, kể cả khi đi qua SNS và SQS. X-Ray ghép các span có cùng trace id thành một trace hoàn chỉnh.

Luồng dữ liệu như sau:

```text
7 service (OpenTelemetry Java agent)
   │  OTLP gRPC :4317
   ▼
ADOT Collector (2 pod, namespace ridenow)
   │  HTTPS, IAM role ridenow-prod-adot-collector (IRSA)
   ▼
AWS X-Ray  ──►  CloudWatch console: Service map, Traces, Timeline
```

Cách tổ chức này mang lại ba lợi ích:

- **Không sửa code**: OpenTelemetry Java agent tự tạo span cho HTTP, JDBC, Redis, SNS và SQS. Agent được gắn bằng biến `JAVA_TOOL_OPTIONS` trong manifest Kubernetes.
- **Chỉ một nơi có quyền ghi X-Ray**: các service gửi span tới ADOT Collector trong cluster và không cần quyền IAM nào cho X-Ray. Chỉ Collector có role ghi vào X-Ray.
- **Nối trace với log**: mỗi response có header `X-Trace-Id`, và mỗi dòng log có `trace_id=...`. Từ một lỗi người dùng báo, bạn tìm được ngay trace và log tương ứng.

> **Chi phí:** X-Ray tính phí theo số trace được ghi và được truy vấn, có free tier mỗi tháng. Hai pod ADOT Collector trên Fargate tính phí theo vCPU và bộ nhớ mỗi giờ. Hãy xoá chúng theo [5.12](../5.13-Cleanup/) khi không dùng nữa.

## Thiết lập biến

**1.** Mở một shell Bash mới ở thư mục gốc của repository RideNow và chạy khối lệnh dưới đây. Khối này gán lại các biến dùng chung và tra cứu những giá trị mà các phần trước đã tạo:

```bash
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
AWS_REGION=$(aws configure get region)
export AWS_DEFAULT_REGION="$AWS_REGION"
ENV=prod
CLUSTER_NAME=ridenow-prod
ADOT_COLLECTOR_TAG=v0.51.0

[ -n "$ACCOUNT_ID" ] || echo "STOP: ACCOUNT_ID is empty. Check your AWS credentials."
[ -n "$AWS_REGION" ] || echo "STOP: AWS_REGION is empty. Set a default region for your AWS CLI profile."

OIDC_ID=$(aws eks describe-cluster --name "$CLUSTER_NAME" --query 'cluster.identity.oidc.issuer' --output text 2>/dev/null | sed 's|.*/||')
[ -n "$OIDC_ID" ] && [ "$OIDC_ID" != "None" ] || echo "STOP: OIDC_ID is empty. Create the EKS cluster and the OIDC provider first (5.8)."

ALB_DNS=$(kubectl get ingress ridenow -n ridenow -o jsonpath='{.status.loadBalancer.ingress[0].hostname}' 2>/dev/null)
[ -n "$ALB_DNS" ] || echo "STOP: ALB_DNS is empty. Deploy the services and the Ingress first (5.9)."

echo "ACCOUNT_ID=$ACCOUNT_ID"
echo "AWS_REGION=$AWS_REGION"
echo "CLUSTER_NAME=$CLUSTER_NAME"
echo "OIDC_ID=$OIDC_ID"
echo "ALB_DNS=$ALB_DNS"
```

Kết quả mong đợi (các ID đã được che):

```text
ACCOUNT_ID=123456789012
AWS_REGION=ap-southeast-1
CLUSTER_NAME=ridenow-prod
OIDC_ID=2D9B8186C99CE2FB...
ALB_DNS=k8s-ridenow-ridenow-xxxxxxxxxx-1234567890.ap-southeast-1.elb.amazonaws.com
```

`ADOT_COLLECTOR_TAG` là phiên bản image của ADOT Collector trên Amazon ECR Public. Nếu có dòng bắt đầu bằng `STOP`, hãy hoàn thành phần được nhắc tới rồi chạy lại.

**2.** Khối lệnh thứ hai tra cứu role mà chúng ta sẽ tạo ở bước 2. **Chưa chạy nó bây giờ.** Chúng ta sẽ quay lại chạy nó ở đầu bước 3.

```bash
ADOT_COLLECTOR_ROLE_ARN=$(aws iam get-role --role-name "${CLUSTER_NAME}-adot-collector" --query Role.Arn --output text 2>/dev/null)
[ -n "$ADOT_COLLECTOR_ROLE_ARN" ] || echo "STOP: ADOT_COLLECTOR_ROLE_ARN is empty. Create the role in step 2 first."
echo "ADOT_COLLECTOR_ROLE_ARN=$ADOT_COLLECTOR_ROLE_ARN"
```

Kết quả mong đợi:

```text
ADOT_COLLECTOR_ROLE_ARN=arn:aws:iam::123456789012:role/ridenow-prod-adot-collector
```

## Tài nguyên được tạo

Sau phần này, tài khoản và cluster của bạn có thêm các tài nguyên sau:

| Nơi tạo | Tài nguyên | Tên |
|---|---|---|
| IAM | Customer managed policy | `ridenow-prod-adot-collector-xray` |
| IAM | Role (IRSA) | `ridenow-prod-adot-collector` |
| Kubernetes `ridenow` | ServiceAccount | `adot-collector` |
| Kubernetes `ridenow` | ConfigMap | `adot-collector-config` |
| Kubernetes `ridenow` | Deployment (2 replica) | `adot-collector` |
| Kubernetes `ridenow` | Service (ClusterIP, cổng 4317 và 4318) | `adot-collector` |
| Kubernetes `ridenow` | PodDisruptionBudget | `adot-collector` |

Phần này không tạo lại image hay service. Bảy service đã deploy ở 5.9 đã có sẵn OpenTelemetry agent, chúng chỉ đang thiếu Collector để nhận trace. X-Ray cũng không cần tạo trước: nó tự nhận trace ngay khi Collector gửi lần đầu.

## Điều kiện tiên quyết

| Tài nguyên | Tên | Tạo ở |
|---|---|---|
| EKS cluster | `ridenow-prod` | 5.8.1 |
| OIDC identity provider của cluster | `oidc.eks.ap-southeast-1.amazonaws.com/id/<OIDC_ID>` | 5.8.2 |
| Bảy service đang chạy, Ingress và ALB | 13 pod `1/1 Running`, Ingress `ridenow` | 5.9 |
| Fargate log router (cho bước 12) | namespace `aws-observability` | 5.9, mục 7 |
| SNS subscription bật Raw message delivery (cho bước 10) | 3 subscription của `ridenow-prod-events` | [5.7](../5.7-Messaging/) |

**1.** Kiểm tra bảy service đang chạy:

```bash
kubectl get pods -n ridenow
```

Kết quả mong đợi: 13 pod ở trạng thái `1/1 Running`.

**2.** Kiểm tra các service đã có OpenTelemetry agent. Các manifest `iac/k8s/20-*.yaml` đến `26-*.yaml` mà bạn đã áp dụng ở 5.9 có sẵn các biến OpenTelemetry, và image build từ Dockerfile của repository có sẵn file agent tại `/opt/otel/`:

```bash
kubectl get deploy trip-service -n ridenow \
  -o jsonpath='{range .spec.template.spec.containers[0].env[*]}{.name}={.value}{"\n"}{end}' | grep -E 'JAVA_TOOL_OPTIONS|OTEL_SERVICE_NAME|OTEL_EXPORTER_OTLP_ENDPOINT'
```

Kết quả mong đợi:

```text
JAVA_TOOL_OPTIONS=-javaagent:/opt/otel/opentelemetry-javaagent.jar
OTEL_SERVICE_NAME=trip-service
OTEL_EXPORTER_OTLP_ENDPOINT=http://adot-collector.ridenow.svc.cluster.local:4317
```

Ý nghĩa các biến chính:

| Biến | Giá trị | Ý nghĩa |
|---|---|---|
| `JAVA_TOOL_OPTIONS` | `-javaagent:/opt/otel/opentelemetry-javaagent.jar` | Bật agent khi JVM khởi động |
| `OTEL_SERVICE_NAME` | tên service | Tên node trên service map |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | `http://adot-collector.ridenow.svc.cluster.local:4317` | Địa chỉ Collector mà chúng ta sẽ tạo ở bước 3 |
| `OTEL_PROPAGATORS` | `xray,tracecontext,baggage` | Truyền trace id qua HTTP header và message attribute của SQS |
| `OTEL_TRACES_SAMPLER_ARG` | `1.0` | Ghi lại 100% request (phù hợp cho workshop) |

Hiện tại các service đã tạo span, nhưng chưa có Collector ở địa chỉ trên nên span bị bỏ đi. Service vẫn chạy bình thường. Ở bước 1 đến 3, chúng ta tạo nơi nhận span và quyền gửi chúng lên X-Ray.

> **Lưu ý:** nếu lệnh trên không in ra `JAVA_TOOL_OPTIONS`, nghĩa là các service của bạn được deploy từ phiên bản repository cũ chưa có tracing. Hãy cập nhật repository, build lại image với một `IMAGE_TAG` mới (tag ECR là immutable, 5.5), rồi làm lại các mục build image và triển khai workload của 5.9.

## Phần A: Triển khai tracing

### 1. Tạo IAM policy cho X-Ray

Policy này cho phép ghi trace vào X-Ray và đọc các sampling rule. Chỉ ADOT Collector được gắn policy này, các service không được gắn.

**1.** Mở **IAM**, chọn **Policies** ở menu bên trái, rồi chọn **Create policy**.

![IAM](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-create-iam-policy.png)

**2.** Ở **Policy editor**, chọn `JSON`. Xoá toàn bộ JSON có sẵn, rồi dán policy sau:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "XRayWriteAndSampling",
      "Effect": "Allow",
      "Action": [
        "xray:PutTraceSegments",
        "xray:PutTelemetryRecords",
        "xray:GetSamplingRules",
        "xray:GetSamplingTargets",
        "xray:GetSamplingStatisticSummaries"
      ],
      "Resource": "*"
    }
  ]
}
```

![IAM](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-create-iam-policy-json.png)

Các action ghi trace và sampling của X-Ray không hỗ trợ giới hạn theo resource, nên `Resource` bắt buộc là `*`.

**3.** Chọn **Next**, rồi điền:

- **Policy name**: `ridenow-prod-adot-collector-xray`
- **Description**: `ADOT Collector writes traces to X-Ray and reads sampling rules.`

![IAM](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-create-policy-click-button.png)

**4.** Chọn **Create policy**. Policy xuất hiện trong danh sách với **Type** là `Customer managed`.

![IAM](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-created-policy.png)

### 2. Tạo IAM role cho ADOT Collector

Role này dùng cơ chế **IRSA** (IAM Roles for Service Accounts): chỉ pod chạy bằng ServiceAccount `ridenow/adot-collector` mới được assume role.

**1.** Mở **IAM**, chọn **Roles**, rồi chọn **Create role**.

**2.** Điền phần **Select trusted entity**:

- **Trusted entity type**: `Web identity`
- **Identity provider**: `oidc.eks.ap-southeast-1.amazonaws.com/id/<OIDC_ID>` (giá trị `OIDC_ID` đã in ra ở mục Thiết lập biến)
- **Audience**: `sts.amazonaws.com`

![IAM](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-create-iam-role-for-adot.png)

**3.** Chọn **Next**. Ở **Add permissions**, đặt bộ lọc là `Customer managed`, tìm `ridenow-prod-adot-collector-xray`, đánh dấu policy đó, rồi chọn **Next**.

![IAM](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-create-iam-role-1.png)

**4.** Đặt **Role name** là `ridenow-prod-adot-collector`, để trống **Description**, rồi chọn **Create role**.

![IAM](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-create-iam-role-2.png)

**5.** Trong danh sách role, mở `ridenow-prod-adot-collector`, chọn tab **Trust relationships**, rồi chọn **Edit trust policy**. Xoá toàn bộ nội dung và dán policy dưới đây, sau khi thay `<ACCOUNT_ID>` và `<OIDC_ID>`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Federated": "arn:aws:iam::<ACCOUNT_ID>:oidc-provider/oidc.eks.ap-southeast-1.amazonaws.com/id/<OIDC_ID>" },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "oidc.eks.ap-southeast-1.amazonaws.com/id/<OIDC_ID>:sub": "system:serviceaccount:ridenow:adot-collector",
          "oidc.eks.ap-southeast-1.amazonaws.com/id/<OIDC_ID>:aud": "sts.amazonaws.com"
        }
      }
    }
  ]
}
```

![IAM](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-iam-role-list.png)

![IAM](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-edit-trust-policy.png)

![IAM](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-edit-trust-policy-2.png)

Trust policy mặc định do console tạo chỉ kiểm tra `aud`, nghĩa là mọi pod trong cluster đều assume được role. Điều kiện `sub` giới hạn role cho đúng ServiceAccount `adot-collector` trong namespace `ridenow`.

> **Lưu ý:** nếu `sub` sai một ký tự, pod Collector vẫn chạy, nhưng log sẽ báo `AccessDenied` khi gửi trace lên X-Ray.

### 3. Triển khai ADOT Collector

ADOT Collector nhận span từ bảy service qua OTLP, gom lại, rồi gửi lên X-Ray bằng role đã tạo ở bước 2. Image của Collector lấy từ Amazon ECR Public, nên bạn không cần build gì.

**1.** Chạy khối lệnh thứ hai của mục Thiết lập biến để lấy `ADOT_COLLECTOR_ROLE_ARN`.

**2.** Áp dụng manifest của Collector:

```bash
sed -e "s|<REGION>|$AWS_REGION|g" \
    -e "s|<ADOT_COLLECTOR_TAG>|$ADOT_COLLECTOR_TAG|g" \
    -e "s|<ADOT_COLLECTOR_ROLE_ARN>|$ADOT_COLLECTOR_ROLE_ARN|g" \
    iac/k8s/15-adot-collector.yaml | kubectl apply -f -
kubectl rollout status deployment/adot-collector -n ridenow --timeout=600s
kubectl get pods -n ridenow -l app=adot-collector
kubectl get svc adot-collector -n ridenow
```

Kết quả mong đợi: năm tài nguyên `serviceaccount`, `configmap`, `deployment`, `service` và `poddisruptionbudget` tên `adot-collector` được `created`. Hai pod `1/1 Running`. Service có kiểu `ClusterIP` với cổng `4317/TCP,4318/TCP` và không có `EXTERNAL-IP`.

![ADOT Collector](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-manifest-of-collector.png)

ConfigMap của Collector có bốn phần chính:

| Thành phần | Vai trò |
|---|---|
| `otlp` receiver | Nhận span từ các service qua gRPC (4317) và HTTP (4318) |
| `filter/noise` | Bỏ span của health probe và các lần poll SQS rỗng, giảm chi phí X-Ray |
| `batch` | Gom span 5 giây một lần trước khi gửi |
| `awsxray` exporter | Gửi trace lên X-Ray bằng role `ridenow-prod-adot-collector` |

**3.** Kiểm tra log của Collector:

```bash
kubectl logs deploy/adot-collector -n ridenow --tail=30
```

![Log](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-log-collector.png)

Kết quả mong đợi: có dòng `Everything is ready. Begin running and processing data.`, không có `AccessDenied` hay dòng `error`. Nếu thấy `AccessDenied`, hãy kiểm tra lại trust policy ở bước 2.

**4.** Kiểm tra toàn bộ pod trong namespace:

```bash
kubectl get pods -n ridenow
```

![Log](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-check-pod-of-namespace.png)

Kết quả mong đợi: 15 pod `1/1 Running` (13 pod service cộng 2 pod `adot-collector`). Các service không cần khởi động lại: chúng tự gửi span tới Collector ngay khi Collector sẵn sàng.

### 4. Gửi request và tìm trace đầu tiên

**1.** Tạo một người dùng và đặt một chuyến đi qua ALB, rồi in header `X-Trace-Id` của response:

```bash
BASE="http://$ALB_DNS"
RUN=$(date +%s)
RIDER_ID=$(curl -s -X POST "$BASE/api/users" -H 'Content-Type: application/json' \
  -d "{\"cognitoSub\":\"trace-$RUN\",\"email\":\"trace.$RUN@test.com\",\"fullName\":\"Trace $RUN\"}" | jq -r .id)
echo "rider: $RIDER_ID"
curl -s -D - -o /dev/null -X POST "$BASE/api/trips" -H 'Content-Type: application/json' \
  -d "{\"passengerId\":\"$RIDER_ID\",\"rideType\":\"CAR\",\"pickupLat\":10.7769,\"pickupLng\":106.7009,\"destinationLat\":10.8231,\"destinationLng\":106.6297,\"paymentMethod\":\"SIMULATED_CARD\"}" \
  | grep -iE '^(HTTP|x-trace-id)'
```

Kết quả mong đợi, ví dụ:

```text
rider: e67aa689-429c-4a21-a7dc-963dde33b819
HTTP/1.1 201
X-Trace-Id: 1-02adf0dc-78251f93861bba0555970936
```

![Request and first trace](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-request-and-first-trace.png)

Hãy ghi lại giá trị sau `X-Trace-Id`, đó là `TRACE_ID` dùng ở các bước sau. Nếu nhận `503` ở lần đầu, đó là do `payment-service` vừa khởi động (cold start): hãy gửi lại request.

**2.** Trên console, gõ `CloudWatch` vào ô tìm kiếm và mở **CloudWatch**. Ở menu bên trái, chọn **Application Signals (APM)** -> **Trace Map**.

![X-Ray](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-trace-map.png)

**3.** Để mở đúng trace vừa tạo, dán địa chỉ sau vào trình duyệt (thay `<TRACE_ID>`):

```text
https://ap-southeast-1.console.aws.amazon.com/cloudwatch/home?region=ap-southeast-1#xray:traces/<TRACE_ID>
```

Trace xuất hiện trong vòng 1 đến 2 phút: Collector gom span 5 giây, và X-Ray cần dưới một phút để index. Nếu sau 2 phút vẫn chưa thấy, xem mục Xử lý sự cố ở cuối trang này.

**4.** Tạo thêm traffic để có dữ liệu cho Phần B. Khối lệnh này tạo một tài xế, đặt chuyến, rồi đi hết vòng đời của chuyến: accept, arrive, start, complete. Sự kiện `trip.completed` sẽ kích hoạt luồng thanh toán qua SNS và SQS:

```bash
J='Content-Type: application/json'; RUN=$(date +%s)
DU=$(curl -s -X POST "$BASE/api/users" -H "$J" -d "{\"cognitoSub\":\"d-$RUN\",\"email\":\"d.$RUN@test.com\",\"fullName\":\"Driver $RUN\"}" | jq -r .id)
D=$(curl -s -X POST "$BASE/api/drivers" -H "$J" -d "{\"userId\":\"$DU\",\"licenseNumber\":\"LIC-$RUN\"}" | jq -r .id)
curl -s -o /dev/null -X POST "$BASE/api/drivers/$D/vehicles" -H "$J" -d "{\"plateNumber\":\"51A-$RUN\",\"vehicleType\":\"CAR\",\"brand\":\"Toyota\",\"model\":\"Vios\",\"color\":\"white\"}"
curl -s -o /dev/null -X POST "$BASE/api/drivers/$D/online" -H "$J" -d '{}'
curl -s -o /dev/null -X POST "$BASE/api/drivers/$D/location" -H "$J" -d '{"lat":10.7770,"lng":106.7010}'
T=$(curl -s -X POST "$BASE/api/trips" -H "$J" -d "{\"passengerId\":\"$RIDER_ID\",\"rideType\":\"CAR\",\"pickupLat\":10.7769,\"pickupLng\":106.7009,\"destinationLat\":10.8231,\"destinationLng\":106.6297,\"paymentMethod\":\"SIMULATED_CARD\"}" | jq -r .id)
for STEP in "accept?driverId=$D" arrive start complete; do
  curl -s -D - -o /dev/null -X POST "$BASE/api/trips/$T/$STEP" | grep -iE '^(HTTP|x-trace-id)' | tr -d '\r' | paste -sd' ' | sed "s|^|${STEP%%\?*}: |"
done
curl -s -o /dev/null -X POST "$BASE/api/drivers/$D/offline" -H "$J" -d '{}'
```

Kết quả mong đợi: bốn dòng `HTTP/1.1 200`, mỗi dòng có một `X-Trace-Id`:

```text
accept: HTTP/1.1 200  X-Trace-Id: 1-624512ce-...
arrive: HTTP/1.1 200  X-Trace-Id: 1-44d0adfb-...
start: HTTP/1.1 200  X-Trace-Id: 1-76720734-...
complete: HTTP/1.1 200  X-Trace-Id: 1-a33861ef-...
```

![Add traffic](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-add-traffic.png)

Hãy ghi lại trace id của dòng `complete`, dùng ở bước 10.

## Phần B: Sử dụng X-Ray trên console

X-Ray giữ trace trong 30 ngày. Luôn kiểm tra region là `ap-southeast-1` trước khi xem: ở region khác, service map sẽ trống.

### 5. Đọc service map

**1.** Mở **CloudWatch**, chọn **Application Signals →  Trace Map**. Đặt khoảng thời gian là **Last 30 minutes**.

![X-Ray](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-view-trace-service.png)

Cách đọc service map:

- **Mỗi node là một service** hoặc một dịch vụ AWS được gọi tới: bảy service của RideNow, SNS `ridenow-prod-events`, các queue SQS, và database PostgreSQL của từng service. Tên node lấy từ `OTEL_SERVICE_NAME`.
- **Mỗi mũi tên là một lời gọi.** Mũi tên `trip-service → payment-service` là lời gọi giữ tiền đồng bộ. Mũi tên `trip-service → SNS` là việc publish sự kiện.

**2.** Chọn node `trip-service`. Panel bên cạnh hiện biểu đồ độ trễ và tỉ lệ lỗi của node đó.

![X-Ray](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-view-trace-node-service.png)

**3.** Chọn **View traces** trong panel. Trang **Traces** mở ra với bộ lọc `service("trip-service")` đã điền sẵn.

![X-Ray](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-selected-trace-trip-service.png)

### 6. Đọc danh sách trace

**1.** Chọn **X-Ray traces → Traces**, đặt khoảng thời gian là **Last 30 minutes**, để trống ô lọc, rồi chọn **Run query**.

![X-Ray](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-view-list-trace.png)

Ý nghĩa các cột:

| Cột | Ý nghĩa |
|---|---|
| **ID** | Mã định danh của trace (dạng `1-...`), cùng giá trị với header `X-Trace-Id` trong response. Chọn ID để mở trang chi tiết và xem timeline của trace đó. |
| **Trace status** | Kết quả của cả trace, tính từ mã HTTP của các segment: `OK` (thành công, 2xx), `Error` (lỗi phía client, 4xx), `Fault` (lỗi phía server, 5xx hoặc exception), hoặc `Throttle` (bị giới hạn tốc độ, 429). |
| **Timestamp** | Thời điểm trace bắt đầu, tức là lúc request đầu tiên đến service. Dùng để tìm trace theo thời gian bạn gửi request. |
| **Response code** | Mã HTTP mà request đầu tiên trả về cho người gọi, ví dụ `201` khi tạo chuyến thành công hoặc `503` khi `payment-service` ngừng hoạt động. |
| **Response time** | Thời gian service đầu tiên (service nhận request từ ALB) xử lý và trả lời cho người gọi, tính bằng giây. Đây là thời gian mà người dùng phải chờ. |
| **Duration** | Tổng thời gian từ lúc trace bắt đầu đến lúc hoạt động cuối cùng của trace kết thúc, tính bằng giây. Duration bao gồm cả các công việc chạy bất đồng bộ sau khi đã trả lời người dùng. |
| **HTTP method** | Phương thức HTTP của request đầu tiên, ví dụ `GET`, `POST`. |
| **URL address** | Địa chỉ của request đầu tiên, ví dụ `/api/trips` hoặc `/api/users`. |

**Response time và Duration thường khác nhau.** Một trace thông thường như `POST /api/trips` có hai giá trị gần bằng nhau, vì `trip-service` chờ `payment-service` rồi mới trả lời. Với trace `complete` (hoàn thành chuyến đi), Response time ngắn vì `trip-service` trả lời ngay sau khi publish sự kiện lên SNS, còn Duration dài hơn vì phần thanh toán qua SQS và `payment-service` còn chạy tiếp sau đó. Khi tìm request chậm, hãy nhìn Response time để biết người dùng phải chờ bao lâu, và nhìn Duration để biết toàn bộ công việc mất bao lâu.

### 7. Đọc timeline của một trace

**1.** Trong bảng **Traces**, chọn **ID** của một trace `POST /api/trips` có status `201`.

**2.** Trang chi tiết có hai phần: **Trace details** ở trên (service map của riêng trace này) và **Segments timeline** ở dưới.

![X-Ray](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-selected-trace-status-ok.png)

Cách đọc timeline:

- Mỗi dòng là một segment (một service) hoặc sub-segment (một lời gọi mà service đó thực hiện). Thanh ngang cho biết lời gọi bắt đầu khi nào và kéo dài bao lâu.
- Thanh con nằm trong thanh cha. `trip-service` chờ `payment-service` trả lời, nên thanh của `payment-service` nằm trong thanh của `trip-service`. Đây là **critical path**, quyết định tổng thời gian của request.
- Để tìm chỗ chậm, hãy tìm thanh dài nhất mà không có thanh con nào dài.

Một lần đặt chuyến gồm: `trip-service` `POST /api/trips`, lời gọi tới `payment-service`, các lời gọi JDBC tới database của mỗi service, và span `ridenow-events publish` với lời gọi SNS bên dưới.

**3.** Chọn dòng của lời gọi tới `payment-service`. Panel bên cạnh có các tab **Overview**, **Resources**, **Annotations**, **Metadata** và **Exceptions**.

![X-Ray](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-view-trace-metadata.png)

### 8. Lọc trace bằng filter expression

**1.** Gõ từng biểu thức sau vào ô lọc của trang **Traces** và chọn **Run query**. Bạn có thể kết hợp chúng bằng `AND` và `OR`.

| Biểu thức | Kết quả |
|---|---|
| `service("payment-service")` | Các trace đi qua payment-service |
| `http.url CONTAINS "/api/trips"` | Các trace của API trip |
| `responsetime > 2` | Các trace chậm hơn 2 giây |
| `error` | Các trace có lỗi 4xx |
| `fault` | Các trace có lỗi 5xx hoặc exception |
| `annotation.ridenow_event_type = "trip.completed"` | Các trace có sự kiện `trip.completed` |

![X-Ray](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-run-query.png)

![X-Ray](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-run-query-2.png)

### 9. Nhóm trace và tạo group

**1.** Trên trang **Traces**, nhóm tạm thời bằng **Filter Expression** và **Query Refinner**. Nhập trực tiêp trên thanh tìm kiếm hoặc **Refine query by**, chọn và sau đó nhấn **Add to query**.


![X-Ray](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-filter-query.png)

**2.** Để lưu một bộ lọc dùng lại nhiều lần, chúng ta sẽ tạo một **Group**. Vào **CloudWatch** -> **Settings** -> **X-Ray-traces** -> **View settings** của **Group**.

![X-Ray](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-create-group-1.png)

**3.** Chọn **Create Group**.

![X-Ray](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-create-group-2.png)

- **Group name**: `ridenow-faults`
- **Filter expression**: `fault`

![X-Ray](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-create-group-3.png)

**4.** Chọn **Create group**. Group này có service map và số liệu riêng, và sẽ trống cho đến bước 11.

![X-Ray](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-create-group-4.png)

### 10. Theo dõi luồng thanh toán qua SNS và SQS

Đây là phần thể hiện rõ nhất giá trị của distributed tracing. Khi chuyến đi hoàn thành, `trip-service` publish `trip.completed` lên SNS, queue `ridenow-prod-payment` nhận nó, và `payment-service` trừ tiền. Hai service không gọi trực tiếp nhau, nhưng vẫn nằm trong cùng một trace nhờ trace id được truyền qua message attribute.

**1.** Mở trace `complete` mà bạn đã ghi lại ở bước 4, hoặc lọc bằng `annotation.ridenow_event_type = "trip.completed"` rồi mở trace mới nhất.

**2.** Đọc timeline từ trên xuống dưới:

1. `trip-service` `POST /api/trips/{id}/complete`
2. `ridenow-events publish` (PRODUCER) và lời gọi `SNS.Publish` bên dưới
3. `ridenow-prod-payment process trip.completed` trong `payment-service` (CONSUMER)
4. `payment.capture` và các lời gọi JDBC tới database của payment
5. `notifications process trip.completed` trong `notification-worker`

![X-Ray](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-read-timeline.png)
![X-Ray](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-read-timeline-2.png)
![X-Ray](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-read-timeline-3.png)
![X-Ray](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-read-timeline-4.png)

### 11. Mô phỏng lỗi: tắt payment-service

Chúng ta tạm tắt `payment-service` để xem X-Ray hiển thị lỗi như thế nào.

**1.** Ghi lại số replica hiện tại, rồi tắt service:

```bash
kubectl get deployment payment-service -n ridenow -o jsonpath='{.spec.replicas}{"\n"}'
kubectl scale deployment/payment-service -n ridenow --replicas=0
kubectl wait --for=delete pod -l app=payment-service -n ridenow --timeout=120s
```

Kết quả mong đợi: lệnh đầu in `2`.

![Close payment service](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-close-payment-service.png)

**2.** Gửi một lần đặt chuyến:

```bash
curl -s -D - -o /dev/null -X POST "$BASE/api/trips" -H 'Content-Type: application/json' \
  -d "{\"passengerId\":\"$RIDER_ID\",\"rideType\":\"CAR\",\"pickupLat\":10.7769,\"pickupLng\":106.7009,\"destinationLat\":10.8231,\"destinationLng\":106.6297,\"paymentMethod\":\"SIMULATED_CARD\"}" \
  | grep -iE '^(HTTP|x-trace-id)'
```

Kết quả mong đợi: `HTTP/1.1 503` và một dòng `X-Trace-Id`. Không giữ được tiền nên chuyến đi không được tạo.

![X-Ray](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-close-payment-service-2.png)

**3.** Trên trang **Traces**, lọc bằng `fault` với khoảng thời gian **Last 5 minutes**, rồi mở trace mới nhất. Chọn dòng màu đỏ của lời gọi tới `payment-service` và mở tab **Exceptions**: bạn thấy lỗi kết nối tới `payment-service:8083`.

![X-Ray](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-close-payment-service-3.png)
![X-Ray](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-close-payment-service-4.png)
![X-Ray](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-close-payment-service-5.png)

**4.** Mở **Trace map** với **Last 5 minutes**. Node `trip-service` có một phần màu đỏ, và lời gọi tới `payment-service` hiện màu đỏ. Group `ridenow-faults` ở bước 9 giờ cũng có dữ liệu.

![X-Ray](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-close-payment-service-6.png)

**5.** Khôi phục `payment-service`:

```bash
kubectl scale deployment/payment-service -n ridenow --replicas=2
kubectl rollout status deployment/payment-service -n ridenow --timeout=900s
```

Kết quả mong đợi: `deployment "payment-service" successfully rolled out`. Gửi lại request đặt chuyến ở bước 2, bạn sẽ nhận `201`. Chờ khoảng một phút và refresh service map với **Last 5 minutes**: các vòng tròn trở lại màu xanh.

![X-Ray](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-open-payment-service.png)

### 12. Tìm log của một trace

Mỗi dòng log của các service có dạng `trace_id=<X-Ray id> span_id=<span id>`. `trace_id` chính là giá trị của header `X-Trace-Id`.

**1.** Tìm log theo trace id bằng `kubectl` (thay `<TRACE_ID>`):

```bash
for S in trip-service payment-service notification-worker; do
  echo "== $S"; kubectl logs deploy/$S -n ridenow --tail=500 | grep "trace_id=<TRACE_ID>"
done
```

Kết quả mong đợi: các dòng log của những service đã xử lý request. Request thành công có thể không ghi log ở mức INFO, nhưng dòng lỗi luôn có trace id.

![X-Ray](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-find-log.png)

## Giá trị cần ghi lại

| Biến | Giá trị | Được dùng bởi |
|---|---|---|
| `ADOT_COLLECTOR_ROLE_ARN` | ARN của role `ridenow-prod-adot-collector` | Manifest `15-adot-collector.yaml` |

## Kiểm tra kết quả

**1.** Trong cùng shell, chạy các lệnh sau:

```bash
kubectl get pods -n ridenow --no-headers | grep -c ' 1/1 .*Running'
kubectl get svc adot-collector -n ridenow -o jsonpath='{.spec.type}{"\n"}'
kubectl logs deploy/adot-collector -n ridenow --tail=50 | grep -ciE 'accessdenied|error'
aws xray get-trace-summaries --start-time $(date -d '-10 min' +%s) --end-time $(date +%s) \
  --filter-expression 'service("trip-service")' --query 'length(TraceSummaries)'
```

Kết quả mong đợi:

```text
15
ClusterIP
0
12
```

![X-Ray](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-check.png)

Có 15 pod đang chạy, Service `adot-collector` chỉ truy cập được bên trong cluster (`ClusterIP`), log Collector không có lỗi, và X-Ray có ít nhất một trace của `trip-service` trong 10 phút gần nhất (số trace của bạn có thể khác). Nếu số trace là `0`, hãy gửi lại request ở bước 4 rồi chờ một phút.

## Xử lý sự cố

| Triệu chứng | Nguyên nhân thường gặp | Cách sửa |
|---|---|---|
| Không có trace nào trên console | Sai region, khoảng thời gian quá ngắn, hoặc Collector chưa chạy | Chọn `ap-southeast-1`, mở rộng khoảng thời gian, kiểm tra 2 pod `adot-collector` ở bước 3 |
| Response không có header `X-Trace-Id` | Service chạy image hoặc manifest cũ, chưa có agent | Xem lưu ý ở mục Điều kiện tiên quyết |
| Log Collector có `AccessDenied` | Role thiếu policy hoặc trust policy sai `sub` | Kiểm tra lại bước 2, rồi `kubectl rollout restart deployment/adot-collector -n ridenow` |
| Trace dừng ở SNS | Subscription chưa bật Raw message delivery | Bật lại ở **SNS → Subscriptions** (5.7) |
| Pod bị `OOMKilled` | Agent cần thêm bộ nhớ | Tăng memory limit trong manifest rồi áp dụng lại |
| Pod Collector ở trạng thái `Pending` | Fargate đang cấp node | Chờ vài phút; namespace `ridenow` cần Fargate profile (5.8) |

Nếu Collector ngừng hoạt động, các service vẫn chạy bình thường: span bị bỏ đi và không request nào bị lỗi.
