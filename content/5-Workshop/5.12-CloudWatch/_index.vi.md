---
title : "CloudWatch"
date : 2024-01-01
weight : 12
chapter : false
pre : " <b> 5.12. </b> "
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


## Pod log group (PodLogGroup)

The Fargate log router writes here with auto_create_group false, so you create the group first and set its retention yourself.

Go to CloudWatch -> Logs -> Log management -> Create log group.
![alt text](image.png)

Set Log group name to /aws/eks/ridenow-prod/fargate.

Set Retention setting to 2 weeks (14 days). This is the LogRetentionDays default of 14.

Leave Log class at Standard.

Leave KMS key ARN empty.

Under Tags, choose Add new tag. Set Key to Environment and Value to prod.

Choose Create.
![alt text](image-1.png)

![alt text](image-2.png)

2. Alarm topic and email subscription (AlarmTopic, AlarmEmailSubscription)
Go to Amazon SNS -> Topics -> Create topic.
![alt text](image-3.png)
Set Type to Standard.
Set Name to ridenow-prod-alarms.
![alt text](image-10.png)
Leave Encryption disabled (see the reason in step 3).
Under Tags, set Key to Environment and Value to prod.
Choose Create topic.

Copy the topic ARN. It has the form arn:aws:sns:ap-southeast-1:ACCOUNT_ID:ridenow-prod-alarms.
![alt text](image-11.png)
Skip the rest of this step if ALARM_EMAIL is empty. The template then creates the topic without a subscription, and alarms still change state in the console and on the dashboard.

In the topic, go to the Subscriptions tab and choose Create subscription.
![alt text](image-7.png)
Leave Topic ARN at ridenow-prod-alarms.
Set Protocol to Email.
Set Endpoint to your ALARM_EMAIL address.
![alt text](image-12.png)
Choose Create subscription.
The status is Pending confirmation until you open the mail from AWS Notifications and choose Confirm subscription. You confirm it in Post-Deploy.

![alt text](image-13.png)

![alt text](image-14.png)
![alt text](image-15.png)
![alt text](image-16.png)
3. Cấu hình quyền truy cập SNS Topic và lý do không sử dụng KMS (AlarmTopicPolicy)
Phần này hướng dẫn cấu hình quyền truy cập cho SNS Topic ridenow-prod-alarms, đảm bảo chỉ CloudWatch Alarm thuộc AWS Account của bạn mới được phép gửi thông báo vào Topic.
1. Tại sao không sử dụng KMS Encryption?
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
2. Cấu hình Access Policy
Bước 1. Mở SNS Topic
1. Truy cập AWS Console → Amazon SNS → Topics.
![alt text](image-17.png)
2. Chọn Topic ridenow-prod-alarms.
![alt text](image-18.png)
3. Nhấn Edit.
4. Mở rộng mục Access policy - optional.
Bước 2. Thay thế JSON Policy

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
Bước 3. Lưu cấu hình

Nhấn Save changes.

![alt text](image-20.png)
##  Alarms
Bạn tạo 21 CloudWatch Alarm, được chia thành 4 nhóm. Tất cả đều sử dụng Threshold type là Static (ngưỡng tĩnh).

Trong mỗi lần tạo Alarm, các bước thực hiện trong wizard như sau:

- Specify metric and conditions (Chọn metric và thiết lập điều kiện): Chọn metric, sau đó cấu hình Statistic, Period, phép so sánh và giá trị ngưỡng (Threshold). Mở phần Additional configuration để thiết lập Datapoints to alarm và Missing data treatment.

- Configure actions (Cấu hình hành động): Trong mục Notification:
- Đặt Alarm state trigger thành In alarm.
- Tại Send a notification to the following SNS topic, chọn Select an existing SNS topic.
- Chọn SNS topic có tên ridenow-prod-alarms.
- Chọn Add notification, đặt trigger thành OK và chọn lại cùng SNS topic đó.
- Xóa các hành động mặc định Auto Scaling, EC2 và Systems Manager nếu wizard cung cấp các tùy chọn này.
- Add name and description (Thêm tên và mô tả): Điền Alarm name và Alarm description theo thông tin trong các bảng bên dưới.

- Preview and create (Xem lại và tạo): Kiểm tra cấu hình, sau đó chọn Create alarm để tạo Alarm.

Cách bắt đầu tạo Alarm:

Truy cập theo đường dẫn:

CloudWatch -> Alarms -> All alarms -> Create alarm -> Select metric

![alt text](image-21.png)

![alt text](image-22.png)

4.1 Messaging alarms (7)
SQS and SNS publish metrics only while there is traffic, so for these seven alarms set Missing data treatment to Treat missing data as good (not breaching). Skip this group if messaging is off (EnableMessaging is false).

DLQ depth (3 alarms). Metric path: SQS -> Queue Metrics, metric name ApproximateNumberOfMessagesVisible, QueueName = the DLQ name. Create one alarm per row.

Alarm name	QueueName (dimension)	Alarm description
ridenow-prod-matching-dlq-depth	ridenow-prod-matching-dlq	A message is waiting in ridenow-prod-matching-dlq.
ridenow-prod-payment-dlq-depth	ridenow-prod-payment-dlq	A message is waiting in ridenow-prod-payment-dlq.
ridenow-prod-notifications-dlq-depth	ridenow-prod-notifications-dlq	A message is waiting in ridenow-prod-notifications-dlq.
For each: Statistic Maximum, Period 1 minute (60 s), Conditions Greater than 0, Datapoints to alarm 1 out of 1.

Queue age (3 alarms). Metric path: SQS -> Queue Metrics, metric name ApproximateAgeOfOldestMessage, QueueName = the work queue name.

Alarm name	QueueName (dimension)	Alarm description
ridenow-prod-matching-queue-age	ridenow-prod-matching	The oldest message in ridenow-prod-matching is older than the threshold.
ridenow-prod-payment-queue-age	ridenow-prod-payment	The oldest message in ridenow-prod-payment is older than the threshold.
ridenow-prod-notifications-queue-age	ridenow-prod-notifications	The oldest message in ridenow-prod-notifications is older than the threshold.
For each: Statistic Maximum, Period 1 minute, Conditions Greater than 300 (QueueAgeThresholdSeconds), Datapoints to alarm 3 out of 3.

SNS delivery failures (1 alarm). Metric path: SNS -> Topic Metrics, metric name NumberOfNotificationsFailed, TopicName = ridenow-prod-events (the event topic from 05-messaging.md, not the alarm topic).

Field	Value
Alarm name	ridenow-prod-events-delivery-failed
Alarm description	SNS topic ridenow-prod-events failed to deliver a notification.
Statistic	Sum
Period	5 minutes (300 s)
Conditions	Greater than 0
Datapoints to alarm	1 out of 1

