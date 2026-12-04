---
title : "Giám sát: CloudWatch Logs, Alarm và Dashboard"
date : 2024-01-01
weight : 11
chapter : false
pre : " <b> 5.11. </b> "
---

## 5.11.1. Tổng quan

Trong phần này, bạn sẽ thiết lập giám sát toàn diện cho RideNow platform với CloudWatch, bao gồm:

- **21 CloudWatch Alarms** giám sát messaging, database, cache và ALB
- **SNS Topic** để gửi thông báo qua email
- **Dashboard** hiển thị metrics quan trọng
- **Log Groups** cho EKS cluster và Fargate pods
- **Saved Queries** để phân tích logs theo trace ID và lỗi

## 5.11.2. Quy ước chung

Hai quy ước này áp dụng cho **tất cả** các CloudWatch Alarm trong hướng dẫn:

### 5.11.2.1. Datapoints to alarm

CloudFormation template chỉ thiết lập `EvaluationPeriods`. Khi tạo alarm trên AWS Console, bạn cần đặt:

> **Datapoints to alarm = Evaluation periods**

**Ví dụ:** Nếu Evaluation periods là `3`, đặt Datapoints to alarm là `3 out of 3`

**Ý nghĩa:** Cả 3 lần đánh giá liên tiếp đều phải vi phạm ngưỡng thì alarm mới chuyển sang trạng thái `In alarm`.

### 5.11.2.2. Cấu hình SNS notifications

Tất cả alarms sử dụng SNS topic: `ridenow-prod-alarms`

| Trạng thái alarm | Hành động |
|---|---|
| **In alarm** | ✅ Gửi thông báo đến `ridenow-prod-alarms` |
| **OK** | ✅ Gửi thông báo đến `ridenow-prod-alarms` |
| **Insufficient data** | ❌ Không gửi thông báo |

{{% notice info %}}
Bạn sẽ nhận email khi alarm chuyển sang trạng thái cảnh báo hoặc trở lại bình thường. Trạng thái `Insufficient data` không gửi thông báo để tránh spam khi alarm mới khởi tạo.
{{% /notice %}}

---

## 5.11.3. Các bước triển khai

### 5.11.3.1. Bước 1: Tạo Pod Log Group

Fargate log router yêu cầu log group phải tồn tại trước (với `auto_create_group: false`).

1. Truy cập **CloudWatch** → **Logs** → **Log management** → **Create log group**

   ![Create Log Group](/images/5-Workshop/5.11-CloudWatch/cloudwatch-create-log-group.png)

2. Cấu hình log group:
   - **Log group name:** `/aws/eks/ridenow-prod/fargate`
   - **Retention setting:** `2 weeks (14 days)`
   - **Log class:** `Standard`
   - **KMS key ARN:** _(để trống)_

3. Thêm tag:
   - **Key:** `Environment`
   - **Value:** `prod`

4. Chọn **Create**

   ![Log Group Configuration](/images/5-Workshop/5.11-CloudWatch/cloudwatch-log-group-config.png)
   ![Log Group Created](/images/5-Workshop/5.11-CloudWatch/cloudwatch-log-group-created.png)

---

### 5.11.3.2. Bước 2: Tạo SNS Topic

1. Truy cập **Amazon SNS** → **Topics** → **Create topic**

   ![Create SNS Topic](/images/5-Workshop/5.11-CloudWatch/sns-create-topic.png)

2. Cấu hình topic:
   - **Type:** `Standard`
   - **Name:** `ridenow-prod-alarms`
   - **Encryption:** `Disabled` _(xem lý do ở Bước 3)_

   ![SNS Topic Configuration](/images/5-Workshop/5.11-CloudWatch/sns-topic-config.png)

3. Thêm tag:
   - **Key:** `Environment`
   - **Value:** `prod`

4. Chọn **Create topic**

5. **Sao chép Topic ARN** (dạng: `arn:aws:sns:ap-southeast-1:ACCOUNT_ID:ridenow-prod-alarms`)

   ![Topic ARN](/images/5-Workshop/5.11-CloudWatch/sns-topic-arn.png)

---

### 5.11.3.3. Bước 3: Tạo Email Subscription

{{% notice note %}}
Bỏ qua bước này nếu `ALARM_EMAIL` trống. Các alarms vẫn hoạt động và hiển thị trên console/dashboard.
{{% /notice %}}

1. Trong topic `ridenow-prod-alarms`, chọn tab **Subscriptions** → **Create subscription**

   ![Create Subscription](/images/5-Workshop/5.11-CloudWatch/sns-create-subscription.png)

2. Cấu hình subscription:
   - **Topic ARN:** `ridenow-prod-alarms`
   - **Protocol:** `Email`
   - **Endpoint:** Địa chỉ email của bạn

   ![Subscription Configuration](/images/5-Workshop/5.11-CloudWatch/sns-subscription-config.png)

3. Chọn **Create subscription**

4. Trạng thái sẽ là **Pending confirmation** cho đến khi bạn xác nhận qua email

   ![Pending Confirmation](/images/5-Workshop/5.11-CloudWatch/sns-pending-confirmation.png)
   ![Confirmation Email](/images/5-Workshop/5.11-CloudWatch/sns-confirmation-email.png)
   ![Confirm Subscription](/images/5-Workshop/5.11-CloudWatch/sns-confirm-button.png)
   ![Subscription Confirmed](/images/5-Workshop/5.11-CloudWatch/sns-subscription-confirmed.png)

---

### 5.11.3.4. Bước 4: Cấu hình SNS Topic Policy

#### Tại sao không dùng KMS Encryption?

SNS topic `ridenow-prod-alarms` được cố ý để **Encryption Disabled** vì:

- CloudWatch Alarm cần quyền gửi thông báo đến SNS topic
- AWS-managed KMS key (`aws/sns`) không cho phép chỉnh sửa Key Policy
- Điều này có thể khiến CloudWatch không gửi được thông báo

{{% notice info %}}
Nội dung thông báo chỉ chứa tên alarm, trạng thái và metric values. **Không có thông tin nhạy cảm.**
{{% /notice %}}

Nếu muốn bật mã hóa, bạn cần:
- Sử dụng **Customer-managed KMS key**
- Cấu hình Key Policy cho phép `cloudwatch.amazonaws.com` sử dụng key

#### Cấu hình Access Policy

1. Truy cập **Amazon SNS** → **Topics** → chọn `ridenow-prod-alarms`

   ![Select Topic](/images/5-Workshop/5.11-CloudWatch/sns-select-topic.png)
   ![Topic Details](/images/5-Workshop/5.11-CloudWatch/sns-topic-details.png)

2. Chọn **Edit** → mở rộng mục **Access policy - optional**

3. Thay thế policy hiện tại bằng JSON sau (thay `ACCOUNT_ID` ở **3 vị trí**):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowCloudWatchAlarms",
      "Effect": "Allow",
      "Principal": {
        "Service": "cloudwatch.amazonaws.com"
      },
      "Action": "sns:Publish",
      "Resource": "arn:aws:sns:ap-southeast-1:ACCOUNT_ID:ridenow-prod-alarms",
      "Condition": {
        "StringEquals": {
          "aws:SourceAccount": "ACCOUNT_ID"
        },
        "ArnLike": {
          "aws:SourceArn": "arn:aws:cloudwatch:ap-southeast-1:ACCOUNT_ID:alarm:*"
        }
      }
    }
  ]
}
```

**Ví dụ:** Nếu AWS Account ID là `492767006533`:
```
arn:aws:sns:ap-southeast-1:492767006533:ridenow-prod-alarms
```

![Access Policy](/images/5-Workshop/5.11-CloudWatch/sns-access-policy.png)

4. Chọn **Save changes**

   ![Save Policy](/images/5-Workshop/5.11-CloudWatch/sns-save-policy.png)

---

### 5.11.3.5. Bước 5: Tạo CloudWatch Alarms

Bạn sẽ tạo **21 alarms** chia thành 4 nhóm. Tất cả sử dụng **Threshold type: Static**.

#### Quy trình tạo alarm

Đường dẫn: **CloudWatch** → **Alarms** → **All alarms** → **Create alarm** → **Select metric**

![Create Alarm](/images/5-Workshop/5.11-CloudWatch/cloudwatch-create-alarm.png)
![Select Metric](/images/5-Workshop/5.11-CloudWatch/cloudwatch-select-metric.png)

**Các bước trong wizard:**

1. **Specify metric and conditions**
   - Chọn metric và cấu hình Statistic, Period
   - Đặt điều kiện so sánh và Threshold
   - Mở **Additional configuration** để đặt Datapoints to alarm và Missing data treatment

2. **Configure actions**
   - **Alarm state trigger:** `In alarm`
   - **SNS topic:** `ridenow-prod-alarms`
   - Chọn **Add notification**, đặt trigger `OK` và chọn cùng SNS topic
   - Xóa các actions mặc định (Auto Scaling, EC2, Systems Manager)

3. **Add name and description**
   - Điền Alarm name và Alarm description từ bảng bên dưới

4. **Preview and create**
   - Kiểm tra cấu hình và chọn **Create alarm**

---

#### 5.1. Messaging Alarms (7 alarms)

{{% notice warning %}}
Bỏ qua nhóm này nếu `EnableMessaging` là `false`
{{% /notice %}}

**Missing data treatment:** `Treat missing data as good (not breaching)`  
_(SQS và SNS chỉ publish metrics khi có traffic)_

##### DLQ Depth (3 alarms)

**Metric path:** SQS → Queue Metrics → `ApproximateNumberOfMessagesVisible`

| Alarm name | QueueName | Alarm description |
|---|---|---|
| `ridenow-prod-matching-dlq-depth` | `ridenow-prod-matching-dlq` | Có message đang chờ trong ridenow-prod-matching-dlq. |
| `ridenow-prod-payment-dlq-depth` | `ridenow-prod-payment-dlq` | Có message đang chờ trong ridenow-prod-payment-dlq. |
| `ridenow-prod-notifications-dlq-depth` | `ridenow-prod-notifications-dlq` | Có message đang chờ trong ridenow-prod-notifications-dlq. |

**Cấu hình chung:**
- **Statistic:** `Maximum`
- **Period:** `1 minute` (60s)
- **Condition:** `Greater than` `0`
- **Datapoints to alarm:** `1 out of 1`

##### Queue Age (3 alarms)

**Metric path:** SQS → Queue Metrics → `ApproximateAgeOfOldestMessage`

| Alarm name | QueueName | Alarm description |
|---|---|---|
| `ridenow-prod-matching-queue-age` | `ridenow-prod-matching` | Message cũ nhất trong ridenow-prod-matching cũ hơn ngưỡng. |
| `ridenow-prod-payment-queue-age` | `ridenow-prod-payment` | Message cũ nhất trong ridenow-prod-payment cũ hơn ngưỡng. |
| `ridenow-prod-notifications-queue-age` | `ridenow-prod-notifications` | Message cũ nhất trong ridenow-prod-notifications cũ hơn ngưỡng. |

**Cấu hình chung:**
- **Statistic:** `Maximum`
- **Period:** `1 minute` (60s)
- **Condition:** `Greater than` `300` (seconds)
- **Datapoints to alarm:** `3 out of 3`

##### SNS Delivery Failures (1 alarm)

**Metric path:** SNS → Topic Metrics → `NumberOfNotificationsFailed`  
**TopicName:** `ridenow-prod-events` _(event topic, không phải alarm topic)_

| Field | Value |
|---|---|
| **Alarm name** | `ridenow-prod-events-delivery-failed` |
| **Alarm description** | SNS topic ridenow-prod-events không gửi được notification. |
| **Statistic** | `Sum` |
| **Period** | `5 minutes` (300s) |
| **Condition** | `Greater than` `0` |
| **Datapoints to alarm** | `1 out of 1` |

---

#### 5.2. Database Alarms (12 alarms)

**Missing data treatment:** `Treat missing data as missing` _(mặc định, RDS publish liên tục)_

**Metric path:** RDS → Per-Database Metrics → chọn metric → chọn hàng có **DBInstanceIdentifier** = `ridenow-prod-<service>-db`

**Statistic:** `Average` (cho tất cả 12 alarms)

| # | Service | Metric | Condition | Period | Datapoints | Alarm name |
|---|---|---|---|---|---|---|
| 1 | `user` | `CPUUtilization` | `Greater than 80` | 300s | 3 out of 3 | `ridenow-prod-user-db-cpu` |
| 2 | `user` | `FreeStorageSpace` | `Lower than 2147483648` | 300s | 1 out of 1 | `ridenow-prod-user-db-free-storage` |
| 3 | `driver` | `CPUUtilization` | `Greater than 80` | 300s | 3 out of 3 | `ridenow-prod-driver-db-cpu` |
| 4 | `driver` | `FreeStorageSpace` | `Lower than 2147483648` | 300s | 1 out of 1 | `ridenow-prod-driver-db-free-storage` |
| 5 | `trip` | `CPUUtilization` | `Greater than 80` | 300s | 3 out of 3 | `ridenow-prod-trip-db-cpu` |
| 6 | `trip` | `FreeStorageSpace` | `Lower than 2147483648` | 300s | 1 out of 1 | `ridenow-prod-trip-db-free-storage` |
| 7 | `payment` | `CPUUtilization` | `Greater than 80` | 300s | 3 out of 3 | `ridenow-prod-payment-db-cpu` |
| 8 | `payment` | `FreeStorageSpace` | `Lower than 2147483648` | 300s | 1 out of 1 | `ridenow-prod-payment-db-free-storage` |
| 9 | `matching` | `CPUUtilization` | `Greater than 80` | 300s | 3 out of 3 | `ridenow-prod-matching-db-cpu` |
| 10 | `matching` | `FreeStorageSpace` | `Lower than 2147483648` | 300s | 1 out of 1 | `ridenow-prod-matching-db-free-storage` |
| 11 | `notification` | `CPUUtilization` | `Greater than 80` | 300s | 3 out of 3 | `ridenow-prod-notification-db-cpu` |
| 12 | `notification` | `FreeStorageSpace` | `Lower than 2147483648` | 300s | 1 out of 1 | `ridenow-prod-notification-db-free-storage` |

**Alarm descriptions:**

| Suffix | Description template |
|---|---|
| `-db-cpu` | `CPU của ridenow-prod-<service>-db vượt ngưỡng.` |
| `-db-free-storage` | `Free storage của ridenow-prod-<service>-db dưới ngưỡng.` |

**Ngưỡng:**
- CPU: 80% (`DbCpuThresholdPercent`)
- Storage: 2147483648 bytes = 2 GiB (`DbFreeStorageThresholdBytes`)

---

#### 5.3. Valkey Alarm (1 alarm)

{{% notice warning %}}
Bỏ qua nhóm này nếu `EnableRedis` là `false`
{{% /notice %}}

**Missing data treatment:** `Treat missing data as missing` _(mặc định)_

Alarm này sử dụng **metric math** để lấy giá trị maximum của cả 2 nodes (`ridenow-prod-redis-001` và `ridenow-prod-redis-002`).

**Các bước tạo:**

1. **Select metric:** ElastiCache → Cache Node Metrics
   - Tick `DatabaseMemoryUsagePercentage` cho cả 2 nodes

2. **Graphed metrics:**
   - Đặt **Statistic:** `Average` cho cả 2 hàng
   - Đặt **Period:** `5 minutes` cho cả 2 hàng
   - ID tự động: `m1` và `m2`

3. **Add math expression:**
   - Chọn **Add math** → **Start with empty expression**
   - **Details:** `MAX([m1,m2])`
   - **Label:** `DatabaseMemoryUsagePercentage`

4. **Select metric for alarm:**
   - Bỏ chọn checkbox của `m1` và `m2`
   - Chỉ expression được đánh giá

5. **Conditions:**
   - `Greater than` `80`
   - **Datapoints to alarm:** `3 out of 3`

6. **Alarm details:**
   - **Alarm name:** `ridenow-prod-redis-memory`
   - **Alarm description:** `Valkey memory usage of ridenow-prod-redis is above the threshold on a node.`

---

#### 5.4. ALB Alarm (1 alarm)

{{% notice warning %}}
Bỏ qua nhóm này nếu `ALB_FULL_NAME` trống
{{% /notice %}}

**Missing data treatment:** `Treat missing data as good (not breaching)`  
_(ALB chỉ publish metrics khi có traffic)_

**Metric path:** ApplicationELB → Per AppELB Metrics → `HTTPCode_Target_5XX_Count`  
**LoadBalancer dimension:** `ALB_FULL_NAME` (dạng `app/<name>/<id>`)

{{% notice tip %}}
Đọc tên ALB từ **EC2 Console** → **Load Balancers** (ALB được tạo bởi AWS Load Balancer Controller từ Ingress)
{{% /notice %}}

| Field | Value |
|---|---|
| **Alarm name** | `ridenow-prod-alb-5xx` |
| **Alarm description** | Targets phía sau ALB trả về 5xx responses vượt ngưỡng. |
| **Statistic** | `Sum` |
| **Period** | `1 minute` (60s) |
| **Condition** | `Greater than` `5` |
| **Datapoints to alarm** | `3 out of 3` |

---

### 5.11.3.6. Bước 6: Tạo CloudWatch Dashboard

Dashboard `ridenow-prod` hiển thị tất cả metrics quan trọng trên lưới 24 cột.

#### Cấu trúc dashboard

| Row (y) | Widgets | Hiển thị khi |
|---|---|---|
| 1 (y=0, h=4) | **Alarm status** (width 24) - liệt kê 21 alarms | Luôn luôn |
| 2 (y=4, h=6) | **DLQ visible messages** (w=12) + **Oldest message age** (w=12) | Messaging bật |
| 3 (y=10, h=6) | **RDS CPUUtilization** (w=12) + **Valkey memory %** (w=12) | RDS luôn, Valkey khi bật |
| 4 (y=16, h=6) | **ALB target 5xx** (w=12) | `ALB_FULL_NAME` được đặt |
| 5 (y=22, h=6) | **ERROR count per service** (w=24) - Logs Insights | Luôn luôn |

#### Các bước tạo

1. Truy cập **CloudWatch** → **Dashboards** → **Create dashboard**

2. **Dashboard name:** `ridenow-prod` → **Create dashboard**

3. Thêm từng widget với cấu hình sau:

**Widget 1: Alarm Status**
- **Type:** Alarm status
- **Title:** `Alarm status`
- **Alarms:** Tick tất cả 21 alarms `ridenow-prod-*`

**Widget 2: DLQ Visible Messages** _(nếu messaging bật)_
- **Type:** Line, Data source: Metrics
- **Title:** `DLQ visible messages`
- **Metrics:** 
  - SQS → `ApproximateNumberOfMessagesVisible` của 3 DLQs
  - **Statistic:** `Maximum`
  - **Period:** `60s`

**Widget 3: Oldest Message Age** _(nếu messaging bật)_
- **Type:** Line, Data source: Metrics
- **Title:** `Oldest message age (s)`
- **Metrics:** 
  - SQS → `ApproximateAgeOfOldestMessage` của 3 work queues
  - **Statistic:** `Maximum`
  - **Period:** `60s`

**Widget 4: RDS CPUUtilization**
- **Type:** Line, Data source: Metrics
- **Title:** `RDS CPUUtilization`
- **Metrics:** 
  - RDS → `CPUUtilization` của 6 databases
  - **Statistic:** `Average`
  - **Period:** `300s`
  - **Labels:** user, driver, trip, payment, matching, notification

**Widget 5: Valkey Memory** _(nếu Valkey bật)_
- **Type:** Line, Data source: Metrics
- **Title:** `Valkey memory % (max of nodes)`
- **Metrics:** 
  - ElastiCache → `DatabaseMemoryUsagePercentage` của 2 nodes
  - **Math expression:** `MAX([a,b])`
  - **Statistic:** `Average`
  - **Period:** `300s`

**Widget 6: ALB Target 5xx** _(nếu ALB tồn tại)_
- **Type:** Line, Data source: Metrics
- **Title:** `ALB target 5xx`
- **Metrics:** 
  - ApplicationELB → `HTTPCode_Target_5XX_Count`
  - **Statistic:** `Sum`
  - **Period:** `60s`

**Widget 7: ERROR Count by Service**
- **Type:** Line, Data source: Logs
- **Title:** `ERROR count per service`
- **Log group:** `/aws/eks/ridenow-prod/fargate`
- **Query:**

```
fields @timestamp, kubernetes.container_name as service
| filter log like / ERROR /
| stats count(*) as errors by bin(5m), service
```

4. Kéo và thay đổi kích thước widgets theo layout bảng trên

5. Chọn **Save**

{{% notice tip %}}
**Cách nhanh hơn:** Sử dụng **Actions** → **View/edit source** để dán JSON body trực tiếp (tham khảo `DashboardBody` trong CloudFormation template)
{{% /notice %}}

---

### 5.11.3.7. Bước 7: Tạo Saved Queries

Hai queries để phân tích logs trên `/aws/eks/ridenow-prod/fargate`.

#### Hiểu về log format

Services ghi log dạng **plain-text** (không phải JSON) theo format:
```
... logger : trace_id=<id> span_id=<id> message
```

Log router thêm các trường Kubernetes:

| Field | Mô tả |
|---|---|
| `log` | Dòng log thô |
| `kubernetes.container_name` | Tên service (vd: `trip-service`) |
| `trace_id=` | Text token trong `log` (không phải field riêng) |

{{% notice warning %}}
Vì logs là plain text, **không có trường** `trace_id` hay `level` trong Logs Insights. Dùng `like` để tìm kiếm trong `log`.
{{% /notice %}}

---

#### Query 1: By Trace ID

Tìm tất cả logs theo X-Ray trace ID.

1. **CloudWatch** → **Logs** → **Logs Insights**

2. **Select log group:** `/aws/eks/ridenow-prod/fargate`

3. Dán query:

```
fields @timestamp, kubernetes.container_name as service, log
| filter log like "trace_id=1-REPLACE-ME"
| sort @timestamp asc
```

4. **Save** → **Query name:** `ridenow-prod/by-trace-id` → **Save**

{{% notice info %}}
Khi sử dụng, thay `1-REPLACE-ME` bằng Trace ID thực từ response header `X-Trace-Id` (vd: `1-67a1b2c3-0123456789abcdef01234567`)
{{% /notice %}}

---

#### Query 2: Errors by Service

Đếm số lượng ERROR logs theo service.

1. Trong **Logs Insights**, giữ log group `/aws/eks/ridenow-prod/fargate`

2. Dán query:

```
fields @timestamp, kubernetes.container_name as service
| filter log like / ERROR /
| stats count(*) as errors by service, bin(5m)
```

3. **Save** → **Query name:** `ridenow-prod/errors-by-service` → **Save**

{{% notice tip %}}
Đặt time range = `1h` trước khi **Run query** để đếm lỗi trong giờ vừa qua
{{% /notice %}}

---

#### Fallback nếu `service` trống

Nếu `kubernetes.container_name` trống (do filter chưa hoạt động khi event đầu tiên được ghi), lấy service từ log stream name:

```
fields @timestamp, @logStream, log
| parse @logStream "kube.var.log.containers.*_ridenow_" as pod
| filter log like / ERROR /
| stats count(*) as errors by pod, bin(5m)
```

**Vị trí:** Saved queries được lưu tại **Logs Insights** → **Queries** trong thư mục `ridenow-prod`

---

## 5.11.4. Giá trị cần ghi lại

Lưu các giá trị này để sử dụng trong Post-Deploy và Verify:

| Output | Value | Console location |
|---|---|---|
| `AlarmTopicArn` | `arn:aws:sns:ap-southeast-1:ACCOUNT_ID:ridenow-prod-alarms` | Amazon SNS → Topics → ridenow-prod-alarms → ARN |
| `PodLogGroupName` | `/aws/eks/ridenow-prod/fargate` | CloudWatch → Logs → Log management |
| `DashboardName` | `ridenow-prod` | CloudWatch → Dashboards |

---

## 5.11.5. Post-Deploy

Chạy các bước sau để kích hoạt logging và kiểm tra alarms.

#### Setup biến môi trường

```bash
export AWS_REGION=ap-southeast-1
export ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
export TOPIC_ARN="arn:aws:sns:${AWS_REGION}:${ACCOUNT_ID}:ridenow-prod-alarms"
echo "$TOPIC_ARN"
```

**Kết quả mong đợi:** `arn:aws:sns:ap-southeast-1:<your-account-id>:ridenow-prod-alarms`

---

### 5.11.5.1. Apply Fargate Log Router

{{% notice info %}}
Đây là **log router step** mà `06-eks-cluster.md` bước 7 đề cập. Thực hiện sau khi:
- Log group `/aws/eks/ridenow-prod/fargate` đã tồn tại
- Pod execution role có inline policy `fargate-log-router-logs`
{{% /notice %}}

```bash
kubectl apply -f iac/k8s/01-aws-logging.yaml
kubectl get configmap aws-logging -n aws-observability
kubectl get namespace aws-observability --show-labels
```

**Kết quả mong đợi:**
- `namespace/aws-observability created`
- `configmap/aws-logging created`
- ConfigMap `DATA` = `2`
- Namespace `Active` với label `aws-observability=enabled`

---

### 5.11.5.2. Restart Services

Restart tất cả deployments để pods mới khởi động với log router hoạt động:

```bash
kubectl rollout restart deploy -n ridenow
kubectl get deploy -n ridenow -o name | xargs -n1 kubectl rollout status -n ridenow --timeout=600s
```

**Kết quả mong đợi:**
- `deployment.apps/<name> restarted` cho mỗi deployment
- `deployment "<name>" successfully rolled out` cho từng deployment

{{% notice note %}}
Fargate khởi động microVM mới cho mỗi pod, quá trình này mất vài phút
{{% /notice %}}

Kiểm tra log streams:

```bash
aws logs describe-log-streams --log-group-name /aws/eks/ridenow-prod/fargate \
  --order-by LastEventTime --descending --max-items 5 \
  --query 'logStreams[].logStreamName' --output text
```

**Kết quả mong đợi:** Tên streams bắt đầu bằng `fargate-kube.var.log.containers.` và chứa tên services

---

### 5.11.5.3. Xác nhận SNS Subscription

{{% notice warning %}}
Bỏ qua nếu `ALARM_EMAIL` trống
{{% /notice %}}

1. Mở email từ `AWS Notifications` với subject:  
   `AWS Notification - Subscription Confirmation`

2. Chọn **Confirm subscription**

3. Trình duyệt hiển thị: `Subscription confirmed!`

Kiểm tra:

```bash
aws sns list-subscriptions-by-topic --topic-arn "$TOPIC_ARN" \
  --query 'Subscriptions[].[Protocol,Endpoint,SubscriptionArn]' --output text
```

**Kết quả mong đợi:** `email  <your-address>  arn:aws:sns:...:ridenow-prod-alarms:<uuid>`

---

### 5.11.5.4. Test Query: Tìm Logs theo Trace ID

Gửi booking request và lấy trace ID:

```bash
ALB_DNS=$(kubectl get ingress ridenow -n ridenow -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
BASE="http://$ALB_DNS"
RUN=$(date +%s)

RIDER_ID=$(curl -s -X POST "$BASE/api/users" -H 'Content-Type: application/json' \
  -d "{\"cognitoSub\":\"logs-$RUN\",\"email\":\"logs.$RUN@test.com\",\"fullName\":\"Logs $RUN\"}" \
  | jq -r .id)

curl -s -D - -o /dev/null -X POST "$BASE/api/trips" -H 'Content-Type: application/json' \
  -d "{\"passengerId\":\"$RIDER_ID\",\"rideType\":\"CAR\",\"pickupLat\":10.7769,\"pickupLng\":106.7009,\"destinationLat\":10.8231,\"destinationLng\":106.6297,\"paymentMethod\":\"SIMULATED_CARD\"}" \
  | grep -iE '^(HTTP|x-trace-id)'
```

**Kết quả mong đợi:**
- `HTTP/1.1 201`
- `x-trace-id: 1-6650a1b2-3c4d5e6f7a8b9c0d1e2f3a4b`

Sao chép trace ID và test query:

1. **CloudWatch** → **Logs** → **Logs Insights** → **Queries**
2. Mở `ridenow-prod/by-trace-id` → **Apply**
3. Thay `1-REPLACE-ME` bằng trace ID của bạn
4. Time range: **Last 30 minutes** → **Run query**

**Kết quả mong đợi:** Logs từ:
- `trip-service` (luôn luôn)
- `matching-service` (thường có, đến sau vài giây)
- `payment-service` (không đảm bảo, chỉ khi có warning/error)
- `notification-worker` (không đảm bảo)

---

### 5.11.5.5. Test Alarm: DLQ Path

Kiểm tra toàn bộ chuỗi: alarm → SNS → email

{{% notice warning %}}
Thực hiện khi không có message thật trong DLQ
{{% /notice %}}

Kiểm tra DLQ trống:

```bash
DLQ_URL=$(aws sqs get-queue-url --queue-name ridenow-prod-notifications-dlq --query QueueUrl --output text)
aws sqs get-queue-attributes --queue-url "$DLQ_URL" \
  --attribute-names ApproximateNumberOfMessages --query 'Attributes.ApproximateNumberOfMessages' --output text
```

**Kết quả mong đợi:** `0`

Gửi test message:

```bash
aws sqs send-message --queue-url "$DLQ_URL" \
  --message-body '{"test":"cloudwatch-guide alarm test"}'
```

Chờ 2-4 phút, kiểm tra alarm state:

```bash
aws cloudwatch describe-alarms --alarm-names ridenow-prod-notifications-dlq-depth \
  --query 'MetricAlarms[0].StateValue' --output text
```

**Kết quả mong đợi:** `ALARM`

Bạn sẽ nhận email: `ALARM: "ridenow-prod-notifications-dlq-depth" in Asia Pacific (Singapore)`

Purge DLQ để alarm về `OK`:

```bash
aws sqs purge-queue --queue-url "$DLQ_URL"
sleep 120
aws cloudwatch describe-alarms --alarm-names ridenow-prod-notifications-dlq-depth \
  --query 'MetricAlarms[0].StateValue' --output text
```

**Kết quả mong đợi:** 
- State: `OK`
- Email thứ 2: `OK: "ridenow-prod-notifications-dlq-depth" ...`

---

### 5.11.5.6. Query Control-Plane Logs

Tìm failed authentication trong `/aws/eks/ridenow-prod/cluster`:

1. **CloudWatch** → **Logs** → **Logs Insights**
2. **Select log group:** `/aws/eks/ridenow-prod/cluster`
3. Time range: **Last 24 hours**
4. Dán query:

```
fields @timestamp, @logStream, @message
| filter @logStream like /authenticator/
| filter @message like /(?i)(access denied|not authorized|unauthorized|invalid|could not|failed)/
| sort @timestamp desc
| limit 50
```

5. **Run query**

**Kết quả mong đợi:** 
- Không có hàng (cluster healthy)
- Hoặc vài hàng `level=warning` với `access denied` (IAM không được map)

---

## 5.11.6. Verify

### 5.11.6.1. Kiểm tra Log Groups

```bash
aws logs describe-log-groups --log-group-name-prefix /aws/eks/ridenow-prod/ \
  --query 'logGroups[].[logGroupName,retentionInDays]' --output text
```

**Kết quả mong đợi:**
```
/aws/eks/ridenow-prod/cluster  14
/aws/eks/ridenow-prod/fargate  14
```

---

### 5.11.6.2. Kiểm tra Alarms

```bash
# Đếm tổng số alarms
aws cloudwatch describe-alarms --alarm-name-prefix ridenow-prod- \
  --query 'length(MetricAlarms)' --output text

# Đếm ALB alarm
aws cloudwatch describe-alarms --alarm-name-prefix ridenow-prod-alb- \
  --query 'length(MetricAlarms)' --output text

# Kiểm tra alarms không dùng đúng SNS topic
aws cloudwatch describe-alarms --alarm-name-prefix ridenow-prod- \
  --query "MetricAlarms[?AlarmActions[0]!='$TOPIC_ARN'].AlarmName" --output text
```

**Kết quả mong đợi:**
- `21` (tổng số alarms)
- `1` (ALB alarm)
- _(dòng trống - tất cả alarms dùng đúng topic)_

---

### 5.11.6.3. Kiểm tra Dashboard

```bash
aws cloudwatch get-dashboard --dashboard-name ridenow-prod \
  --query 'DashboardName' --output text

aws cloudwatch get-dashboard --dashboard-name ridenow-prod \
  --query 'DashboardBody' --output text | jq '.widgets | length'
```

**Kết quả mong đợi:**
- `ridenow-prod`
- `7` (với mọi feature bật)

---

### 5.11.6.4. Kiểm tra Subscription

```bash
aws sns list-subscriptions-by-topic --topic-arn "$TOPIC_ARN" \
  --query 'Subscriptions[].SubscriptionArn' --output text

aws sns get-subscription-attributes \
  --subscription-arn "$(aws sns list-subscriptions-by-topic --topic-arn "$TOPIC_ARN" \
    --query 'Subscriptions[0].SubscriptionArn' --output text)" \
  --query 'Attributes.[PendingConfirmation,Protocol,Endpoint]' --output text
```

**Kết quả mong đợi:** `false  email  <your-address>`

---

## 5.11.7. Lưu ý về chi phí

{{% notice warning %}}
CloudWatch không miễn phí ngoài free tier. Kiểm tra [CloudWatch Pricing](https://aws.amazon.com/cloudwatch/pricing/) trước khi để tài nguyên chạy lâu dài.
{{% /notice %}}

| Item | Cách tính phí | Trong workshop này |
|---|---|---|
| **Log ingestion** | Per GB | 7 services ghi vào `/aws/eks/ridenow-prod/fargate` + EKS audit logs |
| **Log storage** | Per GB/month | Dừng tăng sau 14 ngày (nhờ retention) |
| **Logs Insights queries** | Per GB scanned | Mỗi lần chạy query + dashboard ERROR widget |
| **Dashboards** | Per dashboard/month | 1 dashboard (nằm trong 3 dashboards miễn phí) |
| **Alarms** | Per alarm metric/month | 22 alarm metrics - 10 miễn phí = **12 metrics tính phí** |
| **SNS** | Per request/delivery | Negligible |

### 5.11.7.1. Giải thích alarm pricing

- **Metric math alarm:** Tính phí theo số metrics trong expression (max 10), không phải 1 alarm = 1 phí
- **21 alarms = 22 metrics:** 20 alarms đơn + 1 Valkey alarm (2 metrics)
- **12 metrics tính phí** sau 10 miễn phí

### 5.11.7.2. Giảm chi phí

- **Giảm retention:** Chỉnh `LogRetentionDays` trong `iac/params/prod.json` (không giảm ingestion cost)
- **Giới hạn query time range:** Càng ngắn càng ít data scanned
- **Xóa tài nguyên không dùng:** Theo hướng dẫn Teardown

---

## 5.11.8. Teardown

Xóa tài nguyên theo thứ tự (tham khảo bảng Teardown trong [README.md](./README.md)):

| Bước | Tài nguyên | Cách xóa |
|---|---|---|
| **A1** | Dashboard `ridenow-prod` | CloudWatch → Dashboards → tick dashboard → **Delete dashboard** |
| **A2** | 21 alarms `ridenow-prod-*` | CloudWatch → Alarms → tìm `ridenow-prod-` → chọn tất cả → **Actions → Delete** |
| **A3** | SNS subscription + topic | SNS → Subscriptions → xóa subscription → Topics → xóa `ridenow-prod-alarms` |
| **A4** | Saved queries + pod log group | Logs Insights → Queries → xóa 2 queries → Logs → xóa `/aws/eks/ridenow-prod/fargate` |
| **10a** | Control-plane log group | Xóa `/aws/eks/ridenow-prod/cluster` **sau khi cluster bị xóa** |

{{% notice danger %}}
**Thứ tự quan trọng:**
- Xóa alarms **trước** SNS topic
- Xóa control-plane log group **sau** khi xóa cluster
{{% /notice %}}

#### Verify teardown

```bash
aws cloudwatch describe-alarms --alarm-name-prefix ridenow-prod- \
  --query 'length(MetricAlarms)' --output text
  
aws cloudwatch list-dashboards --dashboard-name-prefix ridenow-prod \
  --query 'length(DashboardEntries)' --output text
  
aws logs describe-log-groups --log-group-name-prefix /aws/eks/ridenow-prod/ \
  --query 'length(logGroups)' --output text
```

**Kết quả mong đợi:** `0  0  0`

{{% notice info %}}
**CloudFormation users:** Thứ tự đã tích hợp sẵn trong `iac/scripts/teardown.sh`:
- Stack `09-observability` xóa trước (pod log group, alarms, dashboard, SNS)
- Stack `06-eks-cluster` xóa sau (control-plane log group)
{{% /notice %}}
