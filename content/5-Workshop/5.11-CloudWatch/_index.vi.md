---
title : "CloudWatch"
date : 2024-01-01
weight : 11
chapter : false
pre : " <b> 5.11. </b> "
---

Hai quy ước áp dụng cho tất cả các bước tạo CloudWatch Alarm
1. Datapoints to alarm

Template chỉ thiết lập EvaluationPeriods.

Khi cấu hình trên AWS Console, giá trị Datapoints to alarm phải bằng số lượng Evaluation periods.

Ví dụ:
- Evaluation periods: 3
- Datapoints to alarm: 3 out of 3
Điều này có nghĩa là cả 3 lần đánh giá đều phải vi phạm ngưỡng thì Alarm mới chuyển sang trạng thái In alarm.

2. Cấu hình thông báo SNS

Tất cả các Alarm đều sử dụng chung SNS Topic:

ridenow-prod-alarms

Cấu hình thông báo như sau:
Trạng thái Alarm	Hành động
In alarm	Gửi thông báo đến ridenow-prod-alarms
OK	Gửi thông báo đến ridenow-prod-alarms
Insufficient data	Không thực hiện hành động

Như vậy, bạn sẽ nhận được email khi Alarm chuyển sang trạng thái cảnh báo hoặc trở lại bình thường.

Riêng trạng thái Insufficient data, hệ thống không gửi thông báo. Điều này giúp tránh nhận email không cần thiết khi Alarm vừa được khởi tạo và chưa có đủ dữ liệu để đánh giá.


## 1. Pod log group (PodLogGroup)

Fargate log router ghi log vào đây với tùy chọn auto_create_group false, do đó bạn cần tạo log group trước và tự thiết lập thời gian lưu trữ.

Truy cập CloudWatch -> Logs -> Log management -> Create log group.
![alt text](image.png)

Đặt Log group name là /aws/eks/ridenow-prod/fargate.

Đặt Retention setting là 2 weeks (14 days). Đây là giá trị mặc định của LogRetentionDays.

Để Log class ở Standard.

Để trống KMS key ARN.

Tại mục Tags, chọn Add new tag. Đặt Key là Environment và Value là prod.

Chọn Create.
![alt text](image-1.png)

![alt text](image-2.png)

## 2. Alarm topic và email subscription (AlarmTopic, AlarmEmailSubscription)
Truy cập Amazon SNS -> Topics -> Create topic.
![alt text](image-3.png)
Đặt Type là Standard.
Đặt Name là ridenow-prod-alarms.
![alt text](image-10.png)
Để Encryption disabled (xem lý do ở bước 3).
Tại mục Tags, đặt Key là Environment và Value là prod.
Chọn Create topic.

Sao chép topic ARN. Nó có dạng arn:aws:sns:ap-southeast-1:ACCOUNT_ID:ridenow-prod-alarms.
![alt text](image-11.png)
Bỏ qua phần còn lại của bước này nếu ALARM_EMAIL trống. Template sẽ tạo topic không có subscription, và các alarm vẫn thay đổi trạng thái trên console và dashboard.

Trong topic, vào tab Subscriptions và chọn Create subscription.
![alt text](image-7.png)
Để Topic ARN là ridenow-prod-alarms.
Đặt Protocol là Email.
Đặt Endpoint là địa chỉ ALARM_EMAIL của bạn.
![alt text](image-12.png)
Chọn Create subscription.
Trạng thái sẽ là Pending confirmation cho đến khi bạn mở email từ AWS Notifications và chọn Confirm subscription. Bạn sẽ xác nhận nó trong phần Post-Deploy.

![alt text](image-13.png)

![alt text](image-14.png)
![alt text](image-15.png)
![alt text](image-16.png)
## 3. Cấu hình quyền truy cập SNS Topic và lý do không sử dụng KMS (AlarmTopicPolicy)
Phần này hướng dẫn cấu hình quyền truy cập cho SNS Topic ridenow-prod-alarms, đảm bảo chỉ CloudWatch Alarm thuộc AWS Account của bạn mới được phép gửi thông báo vào Topic.

### 3.1. Tại sao không sử dụng KMS Encryption?
SNS Topic ridenow-prod-alarms được cố ý để Encryption Disabled.

Lý do:
- CloudWatch Alarm cần quyền gửi thông báo đến SNS Topic.
- Nếu sử dụng AWS-managed KMS key aws/sns, bạn không thể chỉnh sửa Key Policy để cấp quyền cho cloudwatch.amazonaws.com.
- Điều này có thể khiến CloudWatch không gửi được thông báo đến SNS Topic đã mã hóa.

Nội dung thông báo chỉ chứa:
- Tên Alarm.
- Trạng thái Alarm.
- Các giá trị Metric.
Không chứa thông tin bí mật (Secrets).

Nếu muốn bật mã hóa trong tương lai, bạn cần sử dụng Customer-managed KMS key và cấu hình Key Policy cho phép cloudwatch.amazonaws.com sử dụng key.

Event Topic trong file 05-messaging.md cũng được để không mã hóa vì lý do tương tự.

### 3.2. Cấu hình Access Policy

**Bước 1. Mở SNS Topic**

1. Truy cập AWS Console → Amazon SNS → Topics.
![alt text](image-17.png)
2. Chọn Topic ridenow-prod-alarms.
![alt text](image-18.png)
3. Nhấn Edit.
4. Mở rộng mục Access policy - optional.

**Bước 2. Thay thế JSON Policy**

Xóa nội dung policy hiện tại và thay bằng đoạn JSON dưới đây.

Thay ACCOUNT_ID bằng AWS Account ID của bạn ở cả 3 vị trí.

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



Ví dụ, nếu AWS Account ID của bạn là 492767006533, hãy thay thành:
arn:aws:sns:ap-southeast-1:492767006533:ridenow-prod-alarms

![alt text](image-19.png)

**Bước 3. Lưu cấu hình**

Nhấn Save changes.

![alt text](image-20.png)
## 4. Alarms
Bạn sẽ tạo 21 CloudWatch Alarm, được chia thành 4 nhóm. Tất cả đều sử dụng Threshold type là Static (ngưỡng tĩnh).

Trong mỗi lần tạo Alarm, các bước thực hiện trong wizard như sau:

- **Specify metric and conditions** (Chọn metric và thiết lập điều kiện): Chọn metric, sau đó cấu hình Statistic, Period, phép so sánh và giá trị ngưỡng (Threshold). Mở phần Additional configuration để thiết lập Datapoints to alarm và Missing data treatment.

- **Configure actions** (Cấu hình hành động): Trong mục Notification:
  - Đặt Alarm state trigger thành In alarm.
  - Tại Send a notification to the following SNS topic, chọn Select an existing SNS topic.
  - Chọn SNS topic có tên ridenow-prod-alarms.
  - Chọn Add notification, đặt trigger thành OK và chọn lại cùng SNS topic đó.
  - Xóa các hành động mặc định Auto Scaling, EC2 và Systems Manager nếu wizard cung cấp các tùy chọn này.

- **Add name and description** (Thêm tên và mô tả): Điền Alarm name và Alarm description theo thông tin trong các bảng bên dưới.

- **Preview and create** (Xem lại và tạo): Kiểm tra cấu hình, sau đó chọn Create alarm để tạo Alarm.

**Cách bắt đầu tạo Alarm:**

Truy cập theo đường dẫn:

CloudWatch -> Alarms -> All alarms -> Create alarm -> Select metric

![alt text](image-21.png)

![alt text](image-22.png)


### 4.1. Messaging alarms (7 alarms)

SQS và SNS chỉ publish metrics khi có traffic, do đó với 7 alarm này, đặt **Missing data treatment** thành `Treat missing data as good (not breaching)`. Bỏ qua nhóm này nếu messaging tắt (`EnableMessaging` là `false`).

**DLQ depth (3 alarms).** Đường dẫn metric: **SQS -> Queue Metrics**, tên metric `ApproximateNumberOfMessagesVisible`, **QueueName** = tên DLQ. Tạo một alarm cho mỗi hàng.

| Alarm name | QueueName (dimension) | Alarm description |
|---|---|---|
| `ridenow-prod-matching-dlq-depth` | `ridenow-prod-matching-dlq` | `Có message đang chờ trong ridenow-prod-matching-dlq.` |
| `ridenow-prod-payment-dlq-depth` | `ridenow-prod-payment-dlq` | `Có message đang chờ trong ridenow-prod-payment-dlq.` |
| `ridenow-prod-notifications-dlq-depth` | `ridenow-prod-notifications-dlq` | `Có message đang chờ trong ridenow-prod-notifications-dlq.` |

Cho mỗi alarm: **Statistic** `Maximum`, **Period** `1 minute` (60 s), **Conditions** `Greater` than `0`, **Datapoints to alarm** `1 out of 1`.

**Queue age (3 alarms).** Đường dẫn metric: **SQS -> Queue Metrics**, tên metric `ApproximateAgeOfOldestMessage`, **QueueName** = tên work queue.

| Alarm name | QueueName (dimension) | Alarm description |
|---|---|---|
| `ridenow-prod-matching-queue-age` | `ridenow-prod-matching` | `Message cũ nhất trong ridenow-prod-matching cũ hơn ngưỡng.` |
| `ridenow-prod-payment-queue-age` | `ridenow-prod-payment` | `Message cũ nhất trong ridenow-prod-payment cũ hơn ngưỡng.` |
| `ridenow-prod-notifications-queue-age` | `ridenow-prod-notifications` | `Message cũ nhất trong ridenow-prod-notifications cũ hơn ngưỡng.` |

Cho mỗi alarm: **Statistic** `Maximum`, **Period** `1 minute`, **Conditions** `Greater` than `300` (`QueueAgeThresholdSeconds`), **Datapoints to alarm** `3 out of 3`.

**SNS delivery failures (1 alarm).** Đường dẫn metric: **SNS -> Topic Metrics**, tên metric `NumberOfNotificationsFailed`, **TopicName** = `ridenow-prod-events` (event topic từ `05-messaging.md`, không phải alarm topic).

| Field | Value |
|---|---|
| **Alarm name** | `ridenow-prod-events-delivery-failed` |
| **Alarm description** | `SNS topic ridenow-prod-events không gửi được notification.` |
| **Statistic** | `Sum` |
| **Period** | `5 minutes` (300 s) |
| **Conditions** | `Greater` than `0` |
| **Datapoints to alarm** | `1 out of 1` |

### 4.2. Database alarms (12 alarms)

Một alarm CPU và một alarm free-storage cho mỗi service, 6 services với 2 metrics. RDS publish liên tục, do đó để **Missing data treatment** ở giá trị mặc định `Treat missing data as missing`. Đường dẫn metric: **RDS -> Per-Database Metrics**, chọn tên metric, sau đó chọn hàng có **DBInstanceIdentifier** là `ridenow-prod-<service>-db`. **Statistic** là `Average` cho tất cả 12 alarms. Trong wizard, **Period** `300` là `5 minutes`, **Greater** là `Greater than threshold` và **Lower** là `Lower than threshold`.

| # | Service | Metric | Condition and threshold | Period | Datapoints to alarm | Alarm name |
|---|---|---|---|---|---|---|
| 1 | `user` | `CPUUtilization` | `Greater` than `80` (percent) | 300 s | 3 out of 3 | `ridenow-prod-user-db-cpu` |
| 2 | `user` | `FreeStorageSpace` | `Lower` than `2147483648` (bytes) | 300 s | 1 out of 1 | `ridenow-prod-user-db-free-storage` |
| 3 | `driver` | `CPUUtilization` | `Greater` than `80` | 300 s | 3 out of 3 | `ridenow-prod-driver-db-cpu` |
| 4 | `driver` | `FreeStorageSpace` | `Lower` than `2147483648` | 300 s | 1 out of 1 | `ridenow-prod-driver-db-free-storage` |
| 5 | `trip` | `CPUUtilization` | `Greater` than `80` | 300 s | 3 out of 3 | `ridenow-prod-trip-db-cpu` |
| 6 | `trip` | `FreeStorageSpace` | `Lower` than `2147483648` | 300 s | 1 out of 1 | `ridenow-prod-trip-db-free-storage` |
| 7 | `payment` | `CPUUtilization` | `Greater` than `80` | 300 s | 3 out of 3 | `ridenow-prod-payment-db-cpu` |
| 8 | `payment` | `FreeStorageSpace` | `Lower` than `2147483648` | 300 s | 1 out of 1 | `ridenow-prod-payment-db-free-storage` |
| 9 | `matching` | `CPUUtilization` | `Greater` than `80` | 300 s | 3 out of 3 | `ridenow-prod-matching-db-cpu` |
| 10 | `matching` | `FreeStorageSpace` | `Lower` than `2147483648` | 300 s | 1 out of 1 | `ridenow-prod-matching-db-free-storage` |
| 11 | `notification` | `CPUUtilization` | `Greater` than `80` | 300 s | 3 out of 3 | `ridenow-prod-notification-db-cpu` |
| 12 | `notification` | `FreeStorageSpace` | `Lower` than `2147483648` | 300 s | 1 out of 1 | `ridenow-prod-notification-db-free-storage` |

Alarm descriptions, với `<service>` được thay bằng service trong hàng:

| Alarm name suffix | Alarm description |
|---|---|
| `-db-cpu` | `CPU của ridenow-prod-<service>-db vượt ngưỡng.` |
| `-db-free-storage` | `Free storage của ridenow-prod-<service>-db dưới ngưỡng.` |

Các ngưỡng sử dụng giá trị mặc định của template: `DbCpuThresholdPercent` 80 và `DbFreeStorageThresholdBytes` 2147483648 (2 GiB, 10% của ổ đĩa 20 GiB trong `iac/params/prod.json`).

### 4.3. Valkey alarm (1 alarm)

Bỏ qua nhóm này nếu Valkey tắt (`EnableRedis` là `false`). ElastiCache publish theo từng node, dưới dimension `CacheClusterId`. Replication group `ridenow-prod-redis` có hai nodes, `ridenow-prod-redis-001` và `ridenow-prod-redis-002`. Primary có thể chuyển sau khi failover, do đó alarm lấy **giá trị maximum của cả hai nodes** bằng metric math. Để **Missing data treatment** ở giá trị mặc định `Treat missing data as missing`.

1. Trong wizard, chọn **Select metric**, mở **ElastiCache -> Cache Node Metrics**, và tick `DatabaseMemoryUsagePercentage` cho `ridenow-prod-redis-001` và cho `ridenow-prod-redis-002`.
2. Chọn **Select metric**. Tại tab **Graphed metrics**, đặt **Statistic** thành `Average` và **Period** thành `5 minutes` cho cả hai hàng. Wizard gán cho chúng id là `m1` và `m2`.
3. Tại cùng tab, chọn **Add math -> Start with empty expression**. Đặt **Details** thành `MAX([m1,m2])` và **Label** thành `DatabaseMemoryUsagePercentage`. (Template đặt tên các id là `n1`, `n2` và `e1`; tên không quan trọng.)
4. Bỏ chọn checkbox của `m1` và `m2` để chỉ expression được đánh giá.
5. Đặt **Conditions** `Greater` than `80` (`CacheMemoryThresholdPercent`) và **Datapoints to alarm** `3 out of 3`.
6. Đặt **Alarm name** là `ridenow-prod-redis-memory` và **Alarm description** là `Valkey memory usage of ridenow-prod-redis is above the threshold on a node.`

Nếu console hiển thị các tên node khác trong **Cache Node Metrics**, hãy sử dụng những tên đó.

### 4.4. ALB alarm (1 alarm)

ALB được tạo bởi AWS Load Balancer Controller từ Ingress, không phải từ stack, do đó bạn đọc tên của nó trong EC2 console. Bỏ qua nhóm này nếu `ALB_FULL_NAME` trống: template sẽ không tạo ALB alarm. ALB chỉ publish metrics khi có traffic, do đó đặt **Missing data treatment** thành `Treat missing data as good (not breaching)`.

Đường dẫn metric: **ApplicationELB -> Per AppELB Metrics**, hàng có **LoadBalancer** là `ALB_FULL_NAME` (dạng `app/<name>/<id>`), tên metric `HTTPCode_Target_5XX_Count`.

| Field | Value |
|---|---|
| **Alarm name** | `ridenow-prod-alb-5xx` |
| **Alarm description** | `Targets phía sau ALB trả về 5xx responses vượt ngưỡng.` |
| **Statistic** | `Sum` |
| **Period** | `1 minute` (60 s) |
| **Conditions** | `Greater` than `5` (`Alb5xxThreshold`) |
| **Datapoints to alarm** | `3 out of 3` |

## 5. Dashboard (`Dashboard`)

Dashboard `ridenow-prod` là một trang widgets trên lưới 24 cột. Các hàng widget (`y` là hàng lưới nơi widget bắt đầu):

| Row (`y`) | Widgets, từ trái sang phải | Hiển thị khi |
|---|---|---|
| 1 (`y` 0, height 4) | **Alarm status**, full width (24), liệt kê tất cả 21 alarms của hướng dẫn này | luôn luôn |
| 2 (`y` 4, height 6) | **DLQ visible messages** (12 wide): `ApproximateNumberOfMessagesVisible` của 3 DLQs, `Maximum`, 60 s. **Oldest message age (s)** (12 wide): `ApproximateAgeOfOldestMessage` của 3 work queues, `Maximum`, 60 s | messaging bật |
| 3 (`y` 10, height 6) | **RDS CPUUtilization** (12 wide): six lines, `Average`, 300 s, labels `user`, `driver`, `trip`, `payment`, `matching`, `notification`. **Valkey memory % (max of nodes)** (12 wide): `MAX` của hai nodes, `Average`, 300 s | RDS luôn luôn, Valkey khi bật |
| 4 (`y` 16, height 6) | **ALB target 5xx** (12 wide): `HTTPCode_Target_5XX_Count`, `Sum`, 60 s | `ALB_FULL_NAME` được đặt |
| 5 (`y` 22, height 6) | **ERROR count per service**, full width (24): Logs Insights widget, time series | luôn luôn |

Tạo dashboard:

1. Truy cập **CloudWatch -> Dashboards -> Create dashboard**.
2. Đặt **Dashboard name** là `ridenow-prod`. Chọn **Create dashboard**.
3. Trong hộp thoại **Add widget**, thêm các widgets từ bảng, từng cái một. Sử dụng **Alarm status** cho hàng 1 và **Line** với **Data source types** `Metrics` cho hàng 2 đến 4. Với hàng 5, chọn **Line** với **Data source types** `Logs`, chọn log group `/aws/eks/ridenow-prod/fargate`, và dán query này:

   ```
   fields @timestamp, kubernetes.container_name as service
   | filter log like / ERROR /
   | stats count(*) as errors by bin(5m), service
   ```

4. Với mỗi metric widget, nhập **Title** từ bảng, sau đó chọn các metrics tại mục **Metrics** và đặt **Statistic** và **Period** từ bảng. Với Valkey widget, thêm math expression `MAX([a,b])` như trong bước 4.3 và bỏ chọn checkbox của hai hàng nguồn.
5. Với **Alarm status**, đặt **Title** là `Alarm status`, sau đó tick tất cả các alarm `ridenow-prod-` bạn đã tạo.
6. Kéo và thay đổi kích thước mỗi widget về hàng `y` và chiều rộng trong bảng. Chọn **Save**.

Cách nhanh hơn khi đã có một widget: chọn **Actions -> View/edit source** và dán JSON body với cùng layout, như trong `DashboardBody` trong template. Source view cũng hiển thị vị trí lưới (`x`, `y`, `width`, `height`) được sử dụng ở trên.

**Nơi chỉnh sửa widget.** Mở **CloudWatch -> Dashboards -> `ridenow-prod`**. Di chuột qua widget và chọn menu ba chấm (**Widget actions**) -> **Edit** để thay đổi metrics, statistic, period hoặc title của nó. Chọn **Save** ở trên cùng khi hoàn tất. Sử dụng **Actions -> View/edit source** để chỉnh sửa toàn bộ trang dưới dạng JSON. Nếu thêm alarm sau, hãy thêm nó vào widget **Alarm status** theo cách tương tự, nếu không nó sẽ không hiển thị ở đó.

## 6. Saved queries (`TraceIdQuery`, `ErrorsByServiceQuery`)

Cả hai queries đều chạy trên pod log group `/aws/eks/ridenow-prod/fargate`.

**Những gì queries dựa vào.** Bảy services ghi log dưới dạng **plain-text**, không phải JSON, theo định dạng `... logger : trace_id=<id> span_id=<id> message`. Log router lưu trữ mỗi dòng là một event và thêm các trường Kubernetes. Các queries chỉ sử dụng những tên này:

| Name | Mô tả |
|---|---|
| `log` | Dòng log thô. Các queries lọc trên nó bằng `like`. |
| `kubernetes.container_name` | Được thêm bởi Kubernetes filter của router. Nó bằng tên service, ví dụ `trip-service`. |
| `trace_id=` | Một text token bên trong `log`, không phải là field. Trace query khớp với chuỗi `trace_id=<id>`. |

Bởi vì các dòng là plain text, tên trường `trace_id` và `level` không tồn tại trong Logs Insights. Không viết `filter trace_id = ...`. Level nằm ngay sau timestamp, ví dụ `... ERROR 1 --- ... : trace_id=...`, do đó `like / ERROR /` khớp với token level.

**Saved query 1: by trace id.**

1. Truy cập **CloudWatch -> Logs -> Logs Insights**.
2. Tại mục **Select log group(s)**, chọn `/aws/eks/ridenow-prod/fargate`.
3. Thay thế query box với văn bản dưới đây.

   ```
   fields @timestamp, kubernetes.container_name as service, log
   | filter log like "trace_id=1-REPLACE-ME"
   | sort @timestamp asc
   ```

4. Chọn **Save**. Đặt **Query name** là `ridenow-prod/by-trace-id`. Chọn **Save**.

Khi sử dụng, thay `1-REPLACE-ME` bằng Trace_Id từ response header `X-Trace-Id` (`09-xray-tracing.md`), ví dụ `1-67a1b2c3-0123456789abcdef01234567`. Query giữ placeholder này có chủ đích.

**Saved query 2: errors by service.**

1. Trong **Logs Insights**, giữ log group `/aws/eks/ridenow-prod/fargate`.
2. Thay thế query box với văn bản dưới đây.

   ```
   fields @timestamp, kubernetes.container_name as service
   | filter log like / ERROR /
   | stats count(*) as errors by service, bin(5m)
   ```

3. Chọn **Save**. Đặt **Query name** là `ridenow-prod/errors-by-service`. Chọn **Save**.

Để đếm lỗi trong giờ vừa qua, đặt time range ở trên cùng thành `1h` trước khi chọn **Run query**.

**Nếu `service` trống.** `kubernetes.container_name` đến từ Kubernetes filter của router, và nó bị thiếu nếu các event đầu tiên được ghi trước khi filter hoạt động. Chạy query một lần trong Post-Deploy. Nếu cột trống, lấy service từ tên log stream thay thế. Thay dòng đầu tiên của query bằng:

```
fields @timestamp, @logStream, log
```

và thêm `| parse @logStream "kube.var.log.containers.*_ridenow_" as pod` sau nó. `pod` sẽ chứa tên pod, bắt đầu bằng tên service. Group by `pod` thay vì `service`.

Saved queries được lưu trữ theo region và được liệt kê tại **Logs Insights -> Queries** trong thư mục `ridenow-prod`.

## Các giá trị cần ghi lại

Đọc những giá trị này trong console và lưu lại. Topic ARN được sử dụng bởi Post-Deploy và Verify, và các tên được sử dụng khi bạn tìm kiếm tài nguyên sau này.

| Output_Equivalent (Template output) | Value | Console location | Consumed by |
|---|---|---|---|
| `AlarmTopicArn` | `arn:aws:sns:ap-southeast-1:ACCOUNT_ID:ridenow-prod-alarms` | **Amazon SNS -> Topics** -> `ridenow-prod-alarms`, **Details -> ARN** | Post-Deploy step 3 and Verify step 4 |
| `PodLogGroupName` | `/aws/eks/ridenow-prod/fargate` | **CloudWatch -> Logs -> Log management**, **Log group** column | Post-Deploy steps 1 and 4 and Verify step 1 |
| `DashboardName` | `ridenow-prod` | **CloudWatch -> Dashboards**, **Name** column | Verify step 3 |

## Post-Deploy

Chạy các bước này từ repo root trong WSL, theo thứ tự. Cluster, các services và `kubectl` context đến từ `06-eks-cluster.md` và `07-eks-addons.md`. Đặt biến một lần:

```bash
export AWS_REGION=ap-southeast-1
export ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
export TOPIC_ARN="arn:aws:sns:${AWS_REGION}:${ACCOUNT_ID}:ridenow-prod-alarms"
echo "$TOPIC_ARN"
```

Kết quả mong đợi: một dòng `arn:aws:sns:ap-southeast-1:<your account id>:ridenow-prod-alarms`.

### 1. Fargate log router (apply `iac/k8s/01-aws-logging.yaml`)

Đây là **log router step** mà `06-eks-cluster.md` bước 7 trỏ đến: đây là **bước 1 của phần Post-Deploy này**. Thực hiện sau khi log group `/aws/eks/ridenow-prod/fargate` tồn tại (Create the resources, bước 1) và sau khi pod execution role có inline policy `fargate-log-router-logs` (`01-iam.md`).

Manifest tạo namespace `aws-observability` (label `aws-observability: enabled`) và ConfigMap `aws-logging`. Router chỉ đọc ConfigMap khi pod khởi động, do đó các pods đang chạy cần restart (bước 2).

```bash
kubectl apply -f iac/k8s/01-aws-logging.yaml
kubectl get configmap aws-logging -n aws-observability
kubectl get namespace aws-observability --show-labels
```

Kết quả mong đợi: `namespace/aws-observability created` và `configmap/aws-logging created` (hoặc `unchanged` nếu chạy lại). `kubectl get configmap` liệt kê `aws-logging` với `DATA` `2`. Namespace hiển thị `Active` và label `aws-observability=enabled`.

### 2. Restart các services

Restart tất cả deployment trong `ridenow` để mỗi pod mới khởi động với log router hoạt động. Mỗi lần restart thay thế pods từng cái một, do đó các services vẫn available.

```bash
kubectl rollout restart deploy -n ridenow
kubectl get deploy -n ridenow -o name | xargs -n1 kubectl rollout status -n ridenow --timeout=600s
```

Kết quả mong đợi: `deployment.apps/<name> restarted` cho mỗi deployment, sau đó `deployment "<name>" successfully rolled out` cho từng deployment. Fargate khởi động một microVM mới cho mỗi pod, do đó quá trình này mất vài phút. Sau đó kiểm tra log streams tồn tại:

```bash
aws logs describe-log-streams --log-group-name /aws/eks/ridenow-prod/fargate \
  --order-by LastEventTime --descending --max-items 5 \
  --query 'logStreams[].logStreamName' --output text
```

Kết quả mong đợi: tên streams bắt đầu bằng `fargate-kube.var.log.containers.` và chứa tên services, ví dụ `trip-service`. Kết quả trống sau 3 phút có nghĩa là router không thể ghi: kiểm tra inline policy với `aws iam get-role-policy --role-name ridenow-prod-eks-fargate-pod-execution-role --policy-name fargate-log-router-logs` và đọc **Create the resources** bước 1.

### 3. Xác nhận SNS subscription

Bỏ qua bước này nếu `ALARM_EMAIL` trống.

1. Mở email từ `AWS Notifications` với subject `AWS Notification - Subscription Confirmation`. Kiểm tra thư mục spam nếu không tìm thấy.
2. Chọn **Confirm subscription**. Trình duyệt hiển thị `Subscription confirmed!`.

```bash
aws sns list-subscriptions-by-topic --topic-arn "$TOPIC_ARN" \
  --query 'Subscriptions[].[Protocol,Endpoint,SubscriptionArn]' --output text
```

Kết quả mong đợi: một hàng `email  <your address>  arn:aws:sns:...:ridenow-prod-alarms:<uuid>`. Giá trị `PendingConfirmation` ở cột cuối cùng có nghĩa là email chưa được xác nhận. Verify bước 4 kiểm tra lại trạng thái.

### 4. Tìm logs của một request theo trace id

Các services trả về X-Ray trace id trong response header `X-Trace-Id`, và ghi cùng id đó trong mọi dòng log dưới dạng `trace_id=<id>` (`09-xray-tracing.md`). Gửi một booking và đọc header:

```bash
ALB_DNS=$(kubectl get ingress ridenow -n ridenow -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
BASE="http://$ALB_DNS"
RUN=$(date +%s)
RIDER_ID=$(curl -s -X POST "$BASE/api/users" -H 'Content-Type: application/json' \
  -d "{\"cognitoSub\":\"logs-$RUN\",\"email\":\"logs.$RUN@test.com\",\"fullName\":\"Logs $RUN\"}" | jq -r .id)
curl -s -D - -o /dev/null -X POST "$BASE/api/trips" -H 'Content-Type: application/json' \
  -d "{\"passengerId\":\"$RIDER_ID\",\"rideType\":\"CAR\",\"pickupLat\":10.7769,\"pickupLng\":106.7009,\"destinationLat\":10.8231,\"destinationLng\":106.6297,\"paymentMethod\":\"SIMULATED_CARD\"}" \
  | grep -iE '^(HTTP|x-trace-id)'
```

Kết quả mong đợi: `HTTP/1.1 201` và một dòng như `x-trace-id: 1-6650a1b2-3c4d5e6f7a8b9c0d1e2f3a4b`. Sao chép giá trị sau `x-trace-id:`. `503` ở trip đầu tiên sau deploy là payment cold start; gửi lại request.

Sau đó, trong console:

1. Truy cập **CloudWatch -> Logs -> Logs Insights -> Queries** (tab **Saved queries**) và mở thư mục `ridenow-prod`. Chọn `ridenow-prod/by-trace-id` và **Apply** (hoặc **Load**). Log group `/aws/eks/ridenow-prod/fargate` được chọn.
2. Trong query, thay `1-REPLACE-ME` bằng trace id của bạn.
3. Đặt time range thành **Last 30 minutes** và chọn **Run query**. Logs đến CloudWatch trong khoảng một phút, do đó chờ một phút và chạy lại nếu kết quả trống.

Kết quả mong đợi: các dòng được sắp xếp, tất cả có cùng giá trị `trace_id=`, từ các services này (theo call path trong code):

- `trip-service`: luôn luôn. Nó xử lý request và ghi log `Published event type=trip.requested ...` sau khi trip được lưu.
- `matching-service`: bình thường. Nó đọc `trip.requested` từ queue của mình và tiếp tục cùng trace (`09-xray-tracing.md`), do đó các dòng của nó xuất hiện khi nó xử lý event và publish event của riêng nó, ví dụ `Published event type=...`. Chúng có thể đến vài giây sau request, do đó chạy lại query nếu chúng bị thiếu.
- `payment-service`: không đảm bảo. `trip-service` gọi nó đồng bộ và trace bao gồm call đó trong X-Ray, nhưng authorization thành công không ghi dòng INFO trong `payment-service` và không publish event. Các dòng của nó chỉ xuất hiện cho warnings và errors.
- `notification-worker`: không đảm bảo. Nó chỉ ghi log ở INFO trong các trường hợp như event không có recipient.

Kết quả chỉ có dòng `trip-service` là bình thường. Sử dụng X-Ray trace (`09-xray-tracing.md`) để xem `payment-service` và queue hops. Nếu cột `service` trống, sử dụng fallback trong **Create the resources**, bước 6.

### 5. Test alarm: DLQ path

Bước này kiểm tra toàn bộ chuỗi: alarm, SNS topic, email. Nó gửi một message vô hại đến dead-letter queue của notifications, chờ alarm và purge queue sau đó. Thực hiện khi không có message thật trong DLQ đó.

```bash
DLQ_URL=$(aws sqs get-queue-url --queue-name ridenow-prod-notifications-dlq --query QueueUrl --output text)
aws sqs get-queue-attributes --queue-url "$DLQ_URL" \
  --attribute-names ApproximateNumberOfMessages --query 'Attributes' --output json
```

Kết quả mong đợi: `"ApproximateNumberOfMessages": "0"`. Nếu không phải `0`, dừng lại: một message thật đang chờ và alarm đã, hoặc sắp, ở trạng thái ALARM. Đọc nó trước (`aws sqs receive-message --queue-url "$DLQ_URL"`) và không purge nó.

Gửi test message:

```bash
aws sqs send-message --queue-url "$DLQ_URL" --message-body '{"test":"cloudwatch-guide alarm test"}'
```

Kết quả mong đợi: JSON với `MessageId` và `MD5OfMessageBody`.

Chờ 2 đến 4 phút, sau đó đọc trạng thái alarm:

```bash
aws cloudwatch describe-alarms --alarm-names ridenow-prod-notifications-dlq-depth \
  --query 'MetricAlarms[0].StateValue' --output text
```

Kết quả mong đợi: `ALARM`. Nó ở `OK` hoặc `INSUFFICIENT_DATA` trong vài phút đầu, do đó lặp lại lệnh mỗi phút. Alarm sử dụng period 60 giây với một datapoint, và SQS metric được publish với độ trễ một hoặc hai phút. Trong khoảng 5 phút, bạn cũng nhận được email `ALARM: "ridenow-prod-notifications-dlq-depth" in Asia Pacific (Singapore)` tại địa chỉ `ALARM_EMAIL` của bạn (bỏ qua phần này nếu nó trống). Dashboard widget **Alarm status** hiển thị alarm màu đỏ.

Purge DLQ sau đó, để alarm trở về `OK` và queue sạch:

```bash
aws sqs purge-queue --queue-url "$DLQ_URL"
sleep 120
aws cloudwatch describe-alarms --alarm-names ridenow-prod-notifications-dlq-depth \
  --query 'MetricAlarms[0].StateValue' --output text
```

Kết quả mong đợi: `purge-queue` không in gì. Sau vài phút, trạng thái là `OK`, và email thứ hai `OK: "ridenow-prod-notifications-dlq-depth" ...` đến. SQS cho phép một purge mỗi queue mỗi 60 giây, và purge có thể mất đến 60 giây. Nếu trạng thái vẫn là `ALARM`, chờ và chạy lại lệnh cuối.

### 6. Tìm failed logins trong control-plane logs

EKS authenticator log ghi lại mỗi request mà API server từ chối vì IAM identity không được ánh xạ. Chạy failed-authentication query trên control-plane log group `/aws/eks/ridenow-prod/cluster`:

1. Truy cập **CloudWatch -> Logs -> Logs Insights**.
2. Tại mục **Select log group(s)**, chọn `/aws/eks/ridenow-prod/cluster`.
3. Đặt time range thành **Last 24 hours**, dán query bên dưới và chọn **Run query**.

```
fields @timestamp, @logStream, @message
| filter @logStream like /authenticator/
| filter @message like /(?i)(access denied|not authorized|unauthorized|invalid|could not|failed)/
| sort @timestamp desc
| limit 50
```

Kết quả mong đợi: không có hàng nào trên cluster healthy, hoặc vài hàng với `level=warning` và message như `access denied`, một hàng cho mỗi sign-in bị từ chối, với tên stream bắt đầu bằng `authenticator-`. Nếu kết quả trống và bạn muốn xem query hoạt động, chạy `kubectl get ns` với IAM identity không được ánh xạ trong cluster (hoặc sau khi `aws sts get-caller-identity` hiển thị role khác), chờ một đến hai phút và chạy lại query. Query không trả về hàng nào trong **mọi** control-plane stream (thử xóa dòng `filter` thứ hai) có nghĩa là năm log types không bật: kiểm tra **EKS -> Clusters** -> `ridenow-prod` -> tab **Observability** -> **Control plane logging**.

## Verify

Chạy các lệnh này trong WSL. Mỗi kết quả là điều kiện để bước được xem là tốt.

### 1. Log groups

```bash
aws logs describe-log-groups --log-group-name-prefix /aws/eks/ridenow-prod/ \
  --query 'logGroups[].[logGroupName,retentionInDays]' --output text
```

Kết quả mong đợi: hai hàng, `/aws/eks/ridenow-prod/cluster  14` và `/aws/eks/ridenow-prod/fargate  14`. Giá trị `None` thay vì `14` có nghĩa là retention chưa được đặt: **Actions -> Edit retention setting(s)** trong console.

### 2. Alarms

```bash
aws cloudwatch describe-alarms --alarm-name-prefix ridenow-prod- \
  --query 'length(MetricAlarms)' --output text
aws cloudwatch describe-alarms --alarm-name-prefix ridenow-prod-alb- \
  --query 'length(MetricAlarms)' --output text
aws cloudwatch describe-alarms --alarm-name-prefix ridenow-prod- \
  --query "MetricAlarms[?AlarmActions[0]!='$TOPIC_ARN'].AlarmName" --output text
```

Kết quả mong đợi: `21` (3 DLQ, 3 queue age, 1 SNS, 12 database, 1 Valkey và 1 ALB), sau đó `1` cho ALB alarm, sau đó một dòng trống: mỗi alarm gửi đến `ridenow-prod-alarms`. Số đếm là `20` và số thứ hai là `0` nếu bạn để ALB alarm cho sau. Các trạng thái là `OK` hoặc `INSUFFICIENT_DATA` ngay sau khi tạo, không phải `ALARM`; kiểm tra bằng `aws cloudwatch describe-alarms --alarm-name-prefix ridenow-prod- --state-value ALARM --query 'MetricAlarms[].AlarmName' --output text`, lệnh này không nên in gì.

### 3. Dashboard

```bash
aws cloudwatch get-dashboard --dashboard-name ridenow-prod \
  --query 'DashboardName' --output text
aws cloudwatch get-dashboard --dashboard-name ridenow-prod \
  --query 'DashboardBody' --output text | jq '.widgets | length'
```

Kết quả mong đợi: `ridenow-prod`, sau đó `7` với mọi switch bật (1 alarm status, 2 messaging, 1 RDS CPU, 1 Valkey memory, 1 ALB 5xx và 1 error widget). Số này thấp hơn 2, 1 hoặc 1 cho mỗi phần tắt. Lỗi `ResourceNotFound` có nghĩa là tên dashboard sai.

### 4. Subscription

```bash
aws sns list-subscriptions-by-topic --topic-arn "$TOPIC_ARN" \
  --query 'Subscriptions[].SubscriptionArn' --output text
aws sns get-subscription-attributes \
  --subscription-arn "$(aws sns list-subscriptions-by-topic --topic-arn "$TOPIC_ARN" --query 'Subscriptions[0].SubscriptionArn' --output text)" \
  --query 'Attributes.[PendingConfirmation,Protocol,Endpoint]' --output text
```

Kết quả mong đợi: một ARN kết thúc bằng `:ridenow-prod-alarms:<uuid>`, sau đó `false  email  <your address>`. `PendingConfirmation` `false` có nghĩa là trạng thái là **Confirmed**. Trong console, **Amazon SNS -> Subscriptions** hiển thị **Status** `Confirmed`. Bỏ qua bước này nếu `ALARM_EMAIL` trống: lệnh đầu tiên sẽ không in gì.

## Lưu ý về chi phí

Không có gì trong hướng dẫn này miễn phí ngoại trừ những gì CloudWatch free tier bao gồm. Kiểm tra giá hiện tại trên [trang CloudWatch pricing](https://aws.amazon.com/cloudwatch/pricing/) trước khi để tài nguyên chạy, vì giá thay đổi và khác nhau theo region. Mỗi mục dưới đây là những gì bạn phải trả, không phải một số tiền.

| Item | What is billed | In this guide |
|---|---|---|
| Log ingestion | Per GB of log data sent to CloudWatch Logs | All seven services write to `/aws/eks/ridenow-prod/fargate`. A chatty service raises this most. The EKS audit log in `/aws/eks/ridenow-prod/cluster` is often the largest of the control-plane streams. |
| Log storage | Per GB per month of stored data | Stops growing when the retention period starts to delete old data: both groups use `LogRetentionDays` (14 days). Without retention, storage would grow for ever. |
| Logs Insights queries | Per GB of data scanned | Each run of a query, and each time the dashboard loads the **ERROR count per service** widget, scans the pod log group. Keep the time range short. |
| Dashboards | Per dashboard per month, beyond the free three, prorated by the hour | One dashboard (`ridenow-prod`) fits in the free three. A fourth dashboard in the account is billed. |
| Alarms | Per alarm metric per month, beyond the free ten, prorated by the hour | See below. |
| Alarm topic | SNS requests and email deliveries | Negligible at alarm volumes. |

**Số lượng alarm, với metric math.** Một metric alarm được tính phí cho mỗi metric trong expression của nó, tối đa 10 với metric math, không phải một lần cho mỗi alarm. 21 alarms chứa 22 alarm metrics: 20 alarms với một metric mỗi cái, cộng Valkey alarm (`MAX` của hai nodes) với hai metrics. Do đó 12 alarm metrics được tính phí sau 10 miễn phí.

**Retention dừng tăng trưởng storage.** Retention không giảm chi phí ingestion. Nó chỉ giới hạn thời gian lưu trữ dữ liệu, do đó chi phí storage ngừng tăng sau `LogRetentionDays` và ở gần tốc độ ingestion nhân 14 ngày. Để giữ ít hơn, giảm `LogRetentionDays` trong `iac/params/prod.json` (stack 06 cho cluster group, stack 09 cho pod group) hoặc chỉnh sửa retention của mỗi group trong console.

## Teardown

Xóa tài nguyên của hướng dẫn này trước các tài nguyên mà chúng giám sát. Các bước khớp với các hàng **A1** đến **A4** và **10a** của bảng Teardown trong [README.md](./README.md). Thứ tự quan trọng ở hai nơi: alarms trước topic mà chúng thông báo, và control-plane log group sau cluster.

| Hàng README | Tài nguyên | Cách thực hiện |
|---|---|---|
| A1 | Dashboard `ridenow-prod` | **CloudWatch -> Dashboards** -> tick `ridenow-prod` -> **Delete dashboard**. |
| A2 | 21 alarms `ridenow-prod-*` | **CloudWatch -> Alarms -> All alarms**, tìm kiếm `ridenow-prod-`, chọn tất cả, **Actions -> Delete**. Xóa chúng trước topic. |
| A3 | Email subscription và topic `ridenow-prod-alarms` | **Amazon SNS -> Subscriptions**, xóa subscription. Sau đó **Topics** -> `ridenow-prod-alarms` -> **Delete**. |
| A4 | Saved queries `ridenow-prod/by-trace-id` và `ridenow-prod/errors-by-service`, sau đó pod log group `/aws/eks/ridenow-prod/fargate` | **CloudWatch -> Logs Insights -> Queries**, mở từng cái trong thư mục `ridenow-prod`, **Actions -> Delete**. Sau đó **CloudWatch -> Logs -> Log management**, tick group, **Actions -> Delete log group(s)**. Router ngừng ghi khi group bị xóa, và việc xóa nó dừng chi phí lưu trữ pod log. |
| 10a | Control-plane log group `/aws/eks/ridenow-prod/cluster` | Cùng vị trí với A4, sau khi cluster bị xóa (README bước 10). Nếu xóa sớm hơn, EKS tạo lại nó không có retention trong khi logging đang bật. |

Kiểm tra không còn gì:

```bash
aws cloudwatch describe-alarms --alarm-name-prefix ridenow-prod- --query 'length(MetricAlarms)' --output text
aws cloudwatch list-dashboards --dashboard-name-prefix ridenow-prod --query 'length(DashboardEntries)' --output text
aws logs describe-log-groups --log-group-name-prefix /aws/eks/ridenow-prod/ --query 'length(logGroups)' --output text
```

Kết quả mong đợi: `0`, `0`, `0`.

Với CloudFormation stacks (`iac/scripts/teardown.sh`), thứ tự đã được tích hợp: stack `09-observability` được xóa đầu tiên và loại bỏ pod log group, tất cả alarms, dashboard, topic và saved queries. Control-plane log group được xóa với stack `06-eks-cluster`.
