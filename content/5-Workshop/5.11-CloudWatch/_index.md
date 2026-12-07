---
title : "Monitoring: CloudWatch Logs, Alarms and Dashboard"
date : 2024-01-01
weight : 11
chapter : false
pre : " <b> 5.11. </b> "
---

## 5.11.1. Overview

In this section, you'll set up comprehensive monitoring for the RideNow platform with CloudWatch, including:

- **21 CloudWatch Alarms** monitoring messaging, databases, cache, and ALB
- **SNS Topic** for email notifications
- **Dashboard** displaying critical metrics
- **Log Groups** for EKS cluster and Fargate pods
- **Saved Queries** for analyzing logs by trace ID and errors

## 5.11.2. Common Conventions

These two conventions apply to **all** CloudWatch Alarms in this guide:

### 5.11.2.1. Datapoints to alarm

The CloudFormation template only sets `EvaluationPeriods`. When creating alarms in AWS Console, you need to set:

> **Datapoints to alarm = Evaluation periods**

**Example:** If Evaluation periods is `3`, set Datapoints to alarm to `3 out of 3`

**Meaning:** All 3 consecutive evaluations must breach the threshold for the alarm to transition to `In alarm` state.

### 5.11.2.2. SNS Notification Configuration

All alarms use the SNS topic: `ridenow-prod-alarms`

| Alarm State | Action |
|---|---|
| **In alarm** | ✅ Send notification to `ridenow-prod-alarms` |
| **OK** | ✅ Send notification to `ridenow-prod-alarms` |
| **Insufficient data** | ❌ No notification |

{{% notice info %}}
You'll receive emails when alarms transition to alarm state or return to normal. The `Insufficient data` state doesn't send notifications to avoid spam when alarms are newly created.
{{% /notice %}}

---

## 5.11.3. Deployment Steps

### 5.11.3.1. Step 1: Create Pod Log Group

The Fargate log router requires the log group to exist beforehand (with `auto_create_group: false`).

1. Go to **CloudWatch** → **Logs** → **Log management** → **Create log group**

   ![Create Log Group](/images/5-Workshop/5.11-CloudWatch/cloudwatch-create-log-group.png)

2. Configure the log group:
   - **Log group name:** `/aws/eks/ridenow-prod/fargate`
   - **Retention setting:** `2 weeks (14 days)`
   - **Log class:** `Standard`
   - **KMS key ARN:** _(leave empty)_

3. Add tag:
   - **Key:** `Environment`
   - **Value:** `prod`

4. Click **Create**

   ![Log Group Configuration](/images/5-Workshop/5.11-CloudWatch/cloudwatch-log-group-config.png)
   ![Log Group Created](/images/5-Workshop/5.11-CloudWatch/cloudwatch-log-group-created.png)

---

### 5.11.3.2. Step 2: Create SNS Topic

1. Go to **Amazon SNS** → **Topics** → **Create topic**

   ![Create SNS Topic](/images/5-Workshop/5.11-CloudWatch/sns-create-topic.png)

2. Configure the topic:
   - **Type:** `Standard`
   - **Name:** `ridenow-prod-alarms`
   - **Encryption:** `Disabled` _(see reason in Step 3)_

   ![SNS Topic Configuration](/images/5-Workshop/5.11-CloudWatch/sns-topic-config.png)

3. Add tag:
   - **Key:** `Environment`
   - **Value:** `prod`

4. Click **Create topic**

5. **Copy the Topic ARN** (format: `arn:aws:sns:ap-southeast-1:ACCOUNT_ID:ridenow-prod-alarms`)

   ![Topic ARN](/images/5-Workshop/5.11-CloudWatch/sns-topic-arn.png)

---

### 5.11.3.3. Step 3: Create Email Subscription

{{% notice note %}}
Skip this step if `ALARM_EMAIL` is empty. Alarms will still work and display on console/dashboard.
{{% /notice %}}

1. In the `ridenow-prod-alarms` topic, go to **Subscriptions** tab → **Create subscription**

   ![Create Subscription](/images/5-Workshop/5.11-CloudWatch/sns-create-subscription.png)

2. Configure the subscription:
   - **Topic ARN:** `ridenow-prod-alarms`
   - **Protocol:** `Email`
   - **Endpoint:** Your email address

   ![Subscription Configuration](/images/5-Workshop/5.11-CloudWatch/sns-subscription-config.png)

3. Click **Create subscription**

4. Status will be **Pending confirmation** until you confirm via email

   ![Pending Confirmation](/images/5-Workshop/5.11-CloudWatch/sns-pending-confirmation.png)
   ![Confirmation Email](/images/5-Workshop/5.11-CloudWatch/sns-confirmation-email.png)
   ![Confirm Subscription](/images/5-Workshop/5.11-CloudWatch/sns-confirm-button.png)
   ![Subscription Confirmed](/images/5-Workshop/5.11-CloudWatch/sns-subscription-confirmed.png)

---

### 5.11.3.4. Step 4: Configure SNS Topic Policy

#### Why Not Use KMS Encryption?

The SNS topic `ridenow-prod-alarms` is intentionally **Encryption Disabled** because:

- CloudWatch Alarms need permission to publish to the SNS topic
- AWS-managed KMS key (`aws/sns`) doesn't allow editing the Key Policy
- This can prevent CloudWatch from sending notifications

{{% notice info %}}
Notification content only contains alarm name, state, and metric values. **No sensitive information.**
{{% /notice %}}

If you want to enable encryption, you need:
- A **Customer-managed KMS key**
- Key Policy configured to allow `cloudwatch.amazonaws.com` to use the key

#### Configure Access Policy

1. Go to **Amazon SNS** → **Topics** → select `ridenow-prod-alarms`

   ![Select Topic](/images/5-Workshop/5.11-CloudWatch/sns-select-topic.png)
   ![Topic Details](/images/5-Workshop/5.11-CloudWatch/sns-topic-details.png)

2. Click **Edit** → expand **Access policy - optional**

3. Replace the current policy with the following JSON (replace `ACCOUNT_ID` in **3 locations**):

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

**Example:** If AWS Account ID is `492767006533`:
```
arn:aws:sns:ap-southeast-1:492767006533:ridenow-prod-alarms
```

![Access Policy](/images/5-Workshop/5.11-CloudWatch/sns-access-policy.png)

4. Click **Save changes**

   ![Save Policy](/images/5-Workshop/5.11-CloudWatch/sns-save-policy.png)

---

### 5.11.3.5. Step 5: Create CloudWatch Alarms

You'll create **21 alarms** divided into 4 groups. All use **Threshold type: Static**.

#### Alarm Creation Process

Path: **CloudWatch** → **Alarms** → **All alarms** → **Create alarm** → **Select metric**

![Create Alarm](/images/5-Workshop/5.11-CloudWatch/cloudwatch-create-alarm.png)
![Select Metric](/images/5-Workshop/5.11-CloudWatch/cloudwatch-select-metric.png)

**Steps in the wizard:**

1. **Specify metric and conditions**
   - Select metric and configure Statistic, Period
   - Set comparison condition and Threshold
   - Open **Additional configuration** to set Datapoints to alarm and Missing data treatment

2. **Configure actions**
   - **Alarm state trigger:** `In alarm`
   - **SNS topic:** `ridenow-prod-alarms`
   - Click **Add notification**, set trigger to `OK` and select the same SNS topic
   - Remove default actions (Auto Scaling, EC2, Systems Manager)

3. **Add name and description**
   - Fill in Alarm name and Alarm description from the tables below

4. **Preview and create**
   - Review configuration and click **Create alarm**

---

#### 5.1. Messaging Alarms (7 alarms)

{{% notice warning %}}
Skip this group if `EnableMessaging` is `false`
{{% /notice %}}

**Missing data treatment:** `Treat missing data as good (not breaching)`  
_(SQS and SNS only publish metrics when there's traffic)_

##### DLQ Depth (3 alarms)

**Metric path:** SQS → Queue Metrics → `ApproximateNumberOfMessagesVisible`

| Alarm name | QueueName | Alarm description |
|---|---|---|
| `ridenow-prod-matching-dlq-depth` | `ridenow-prod-matching-dlq` | Messages are waiting in ridenow-prod-matching-dlq. |
| `ridenow-prod-payment-dlq-depth` | `ridenow-prod-payment-dlq` | Messages are waiting in ridenow-prod-payment-dlq. |
| `ridenow-prod-notifications-dlq-depth` | `ridenow-prod-notifications-dlq` | Messages are waiting in ridenow-prod-notifications-dlq. |

**Common configuration:**
- **Statistic:** `Maximum`
- **Period:** `1 minute` (60s)
- **Condition:** `Greater than` `0`
- **Datapoints to alarm:** `1 out of 1`

##### Queue Age (3 alarms)

**Metric path:** SQS → Queue Metrics → `ApproximateAgeOfOldestMessage`

| Alarm name | QueueName | Alarm description |
|---|---|---|
| `ridenow-prod-matching-queue-age` | `ridenow-prod-matching` | Oldest message in ridenow-prod-matching exceeds threshold. |
| `ridenow-prod-payment-queue-age` | `ridenow-prod-payment` | Oldest message in ridenow-prod-payment exceeds threshold. |
| `ridenow-prod-notifications-queue-age` | `ridenow-prod-notifications` | Oldest message in ridenow-prod-notifications exceeds threshold. |

**Common configuration:**
- **Statistic:** `Maximum`
- **Period:** `1 minute` (60s)
- **Condition:** `Greater than` `300` (seconds)
- **Datapoints to alarm:** `3 out of 3`

##### SNS Delivery Failures (1 alarm)

**Metric path:** SNS → Topic Metrics → `NumberOfNotificationsFailed`  
**TopicName:** `ridenow-prod-events` _(event topic, not alarm topic)_

| Field | Value |
|---|---|
| **Alarm name** | `ridenow-prod-events-delivery-failed` |
| **Alarm description** | SNS topic ridenow-prod-events failed to deliver notifications. |
| **Statistic** | `Sum` |
| **Period** | `5 minutes` (300s) |
| **Condition** | `Greater than` `0` |
| **Datapoints to alarm** | `1 out of 1` |

---

#### 5.2. Database Alarms (12 alarms)

**Missing data treatment:** `Treat missing data as missing` _(default, RDS publishes continuously)_

**Metric path:** RDS → Per-Database Metrics → select metric → select row with **DBInstanceIdentifier** = `ridenow-prod-<service>-db`

**Statistic:** `Average` (for all 12 alarms)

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
| `-db-cpu` | `CPU of ridenow-prod-<service>-db exceeds threshold.` |
| `-db-free-storage` | `Free storage of ridenow-prod-<service>-db is below threshold.` |

**Thresholds:**
- CPU: 80% (`DbCpuThresholdPercent`)
- Storage: 2147483648 bytes = 2 GiB (`DbFreeStorageThresholdBytes`)

---

#### 5.3. Valkey Alarm (1 alarm)

{{% notice warning %}}
Skip this group if `EnableRedis` is `false`
{{% /notice %}}

**Missing data treatment:** `Treat missing data as missing` _(default)_

This alarm uses **metric math** to get the maximum value across both nodes (`ridenow-prod-redis-001` and `ridenow-prod-redis-002`).

**Steps to create:**

1. **Select metric:** ElastiCache → Cache Node Metrics
   - Check `DatabaseMemoryUsagePercentage` for both nodes

2. **Graphed metrics:**
   - Set **Statistic:** `Average` for both rows
   - Set **Period:** `5 minutes` for both rows
   - Auto-generated IDs: `m1` and `m2`

3. **Add math expression:**
   - Click **Add math** → **Start with empty expression**
   - **Details:** `MAX([m1,m2])`
   - **Label:** `DatabaseMemoryUsagePercentage`

4. **Select metric for alarm:**
   - Uncheck the checkboxes for `m1` and `m2`
   - Only the expression is evaluated

5. **Conditions:**
   - `Greater than` `80`
   - **Datapoints to alarm:** `3 out of 3`

6. **Alarm details:**
   - **Alarm name:** `ridenow-prod-redis-memory`
   - **Alarm description:** `Valkey memory usage of ridenow-prod-redis is above the threshold on a node.`

---

#### 5.4. ALB Alarm (1 alarm)

{{% notice warning %}}
Skip this group if `ALB_FULL_NAME` is empty
{{% /notice %}}

**Missing data treatment:** `Treat missing data as good (not breaching)`  
_(ALB only publishes metrics when there's traffic)_

**Metric path:** ApplicationELB → Per AppELB Metrics → `HTTPCode_Target_5XX_Count`  
**LoadBalancer dimension:** `ALB_FULL_NAME` (format: `app/<name>/<id>`)

{{% notice tip %}}
Get the ALB name from **EC2 Console** → **Load Balancers** (ALB is created by AWS Load Balancer Controller from Ingress)
{{% /notice %}}

| Field | Value |
|---|---|
| **Alarm name** | `ridenow-prod-alb-5xx` |
| **Alarm description** | Targets behind ALB are returning 5xx responses above threshold. |
| **Statistic** | `Sum` |
| **Period** | `1 minute` (60s) |
| **Condition** | `Greater than` `5` |
| **Datapoints to alarm** | `3 out of 3` |

---

### 5.11.3.6. Step 6: Create CloudWatch Dashboard

The `ridenow-prod` dashboard displays all critical metrics on a 24-column grid.

#### Dashboard Structure

| Row (y) | Widgets | Shown when |
|---|---|---|
| 1 (y=0, h=4) | **Alarm status** (width 24) - lists 21 alarms | Always |
| 2 (y=4, h=6) | **DLQ visible messages** (w=12) + **Oldest message age** (w=12) | Messaging enabled |
| 3 (y=10, h=6) | **RDS CPUUtilization** (w=12) + **Valkey memory %** (w=12) | RDS always, Valkey when enabled |
| 4 (y=16, h=6) | **ALB target 5xx** (w=12) | `ALB_FULL_NAME` is set |
| 5 (y=22, h=6) | **ERROR count per service** (w=24) - Logs Insights | Always |

#### Creation Steps

1. Go to **CloudWatch** → **Dashboards** → **Create dashboard**

2. **Dashboard name:** `ridenow-prod` → **Create dashboard**

3. Add each widget with the following configurations:

**Widget 1: Alarm Status**
- **Type:** Alarm status
- **Title:** `Alarm status`
- **Alarms:** Check all 21 `ridenow-prod-*` alarms

**Widget 2: DLQ Visible Messages** _(if messaging enabled)_
- **Type:** Line, Data source: Metrics
- **Title:** `DLQ visible messages`
- **Metrics:** 
  - SQS → `ApproximateNumberOfMessagesVisible` for 3 DLQs
  - **Statistic:** `Maximum`
  - **Period:** `60s`

**Widget 3: Oldest Message Age** _(if messaging enabled)_
- **Type:** Line, Data source: Metrics
- **Title:** `Oldest message age (s)`
- **Metrics:** 
  - SQS → `ApproximateAgeOfOldestMessage` for 3 work queues
  - **Statistic:** `Maximum`
  - **Period:** `60s`

**Widget 4: RDS CPUUtilization**
- **Type:** Line, Data source: Metrics
- **Title:** `RDS CPUUtilization`
- **Metrics:** 
  - RDS → `CPUUtilization` for 6 databases
  - **Statistic:** `Average`
  - **Period:** `300s`
  - **Labels:** user, driver, trip, payment, matching, notification

**Widget 5: Valkey Memory** _(if Valkey enabled)_
- **Type:** Line, Data source: Metrics
- **Title:** `Valkey memory % (max of nodes)`
- **Metrics:** 
  - ElastiCache → `DatabaseMemoryUsagePercentage` for 2 nodes
  - **Math expression:** `MAX([a,b])`
  - **Statistic:** `Average`
  - **Period:** `300s`

**Widget 6: ALB Target 5xx** _(if ALB exists)_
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

4. Drag and resize widgets according to the layout in the table above

5. Click **Save**

{{% notice tip %}}
**Faster method:** Use **Actions** → **View/edit source** to paste the JSON body directly (reference `DashboardBody` in the CloudFormation template)
{{% /notice %}}

---

### 5.11.3.7. Step 7: Create Saved Queries

Two queries for analyzing logs in `/aws/eks/ridenow-prod/fargate`.

#### Understanding Log Format

Services write logs in **plain-text** format (not JSON):
```
... logger : trace_id=<id> span_id=<id> message
```

Log router adds Kubernetes fields:

| Field | Description |
|---|---|
| `log` | Raw log line |
| `kubernetes.container_name` | Service name (e.g., `trip-service`) |
| `trace_id=` | Text token within `log` (not a separate field) |

{{% notice warning %}}
Since logs are plain text, there are **no fields** named `trace_id` or `level` in Logs Insights. Use `like` to search within `log`.
{{% /notice %}}

---

#### Query 1: By Trace ID

Find all logs by X-Ray trace ID.

1. **CloudWatch** → **Logs** → **Logs Insights**

2. **Select log group:** `/aws/eks/ridenow-prod/fargate`

3. Paste the query:

```
fields @timestamp, kubernetes.container_name as service, log
| filter log like "trace_id=1-REPLACE-ME"
| sort @timestamp asc
```

4. **Save** → **Query name:** `ridenow-prod/by-trace-id` → **Save**

{{% notice info %}}
When using, replace `1-REPLACE-ME` with the actual Trace ID from the `X-Trace-Id` response header (e.g., `1-67a1b2c3-0123456789abcdef01234567`)
{{% /notice %}}

---

#### Query 2: Errors by Service

Count ERROR logs by service.

1. In **Logs Insights**, keep log group `/aws/eks/ridenow-prod/fargate`

2. Paste the query:

```
fields @timestamp, kubernetes.container_name as service
| filter log like / ERROR /
| stats count(*) as errors by service, bin(5m)
```

3. **Save** → **Query name:** `ridenow-prod/errors-by-service` → **Save**

{{% notice tip %}}
Set time range to `1h` before **Run query** to count errors in the last hour
{{% /notice %}}

---

#### Fallback if `service` is Empty

If `kubernetes.container_name` is empty (because the filter wasn't active when first events were written), extract service from log stream name:

```
fields @timestamp, @logStream, log
| parse @logStream "kube.var.log.containers.*_ridenow_" as pod
| filter log like / ERROR /
| stats count(*) as errors by pod, bin(5m)
```

**Location:** Saved queries are stored at **Logs Insights** → **Queries** in the `ridenow-prod` folder

---

## 5.11.4. Values to Record

Save these values for use in Post-Deploy and Verify:

| Output | Value | Console location |
|---|---|---|
| `AlarmTopicArn` | `arn:aws:sns:ap-southeast-1:ACCOUNT_ID:ridenow-prod-alarms` | Amazon SNS → Topics → ridenow-prod-alarms → ARN |
| `PodLogGroupName` | `/aws/eks/ridenow-prod/fargate` | CloudWatch → Logs → Log management |
| `DashboardName` | `ridenow-prod` | CloudWatch → Dashboards |

---

## 5.11.5. Post-Deploy

Run these steps to activate logging and test alarms.

#### Setup Environment Variables

```bash
export AWS_REGION=ap-southeast-1
export ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
export TOPIC_ARN="arn:aws:sns:${AWS_REGION}:${ACCOUNT_ID}:ridenow-prod-alarms"
echo "$TOPIC_ARN"
```

**Expected output:** `arn:aws:sns:ap-southeast-1:<your-account-id>:ridenow-prod-alarms`

---

### 5.11.5.1. Apply Fargate Log Router

{{% notice info %}}
This is the **log router step** referenced in `06-eks-cluster.md` step 7. Run after:
- Log group `/aws/eks/ridenow-prod/fargate` exists
- Pod execution role has inline policy `fargate-log-router-logs`
{{% /notice %}}

```bash
kubectl apply -f iac/k8s/01-aws-logging.yaml
kubectl get configmap aws-logging -n aws-observability
kubectl get namespace aws-observability --show-labels
```

**Expected output:**
- `namespace/aws-observability created`
- `configmap/aws-logging created`
- ConfigMap `DATA` = `2`
- Namespace `Active` with label `aws-observability=enabled`

---

### 5.11.5.2. Restart Services

Restart all deployments so new pods start with the log router active:

```bash
kubectl rollout restart deploy -n ridenow
kubectl get deploy -n ridenow -o name | xargs -n1 kubectl rollout status -n ridenow --timeout=600s
```

**Expected output:**
- `deployment.apps/<name> restarted` for each deployment
- `deployment "<name>" successfully rolled out` for each deployment

{{% notice note %}}
Fargate starts a new microVM for each pod, this process takes a few minutes
{{% /notice %}}

Verify log streams exist:

```bash
aws logs describe-log-streams --log-group-name /aws/eks/ridenow-prod/fargate \
  --order-by LastEventTime --descending --max-items 5 \
  --query 'logStreams[].logStreamName' --output text
```

**Expected output:** Stream names starting with `fargate-kube.var.log.containers.` and containing service names

---

### 5.11.5.3. Confirm SNS Subscription

{{% notice warning %}}
Skip if `ALARM_EMAIL` is empty
{{% /notice %}}

1. Open email from `AWS Notifications` with subject:  
   `AWS Notification - Subscription Confirmation`

2. Click **Confirm subscription**

3. Browser displays: `Subscription confirmed!`

Verify:

```bash
aws sns list-subscriptions-by-topic --topic-arn "$TOPIC_ARN" \
  --query 'Subscriptions[].[Protocol,Endpoint,SubscriptionArn]' --output text
```

**Expected output:** `email  <your-address>  arn:aws:sns:...:ridenow-prod-alarms:<uuid>`

---

### 5.11.5.4. Test Query: Find Logs by Trace ID

Send a booking request and get the trace ID:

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

**Expected output:**
- `HTTP/1.1 201`
- `x-trace-id: 1-6650a1b2-3c4d5e6f7a8b9c0d1e2f3a4b`

Copy the trace ID and test the query:

1. **CloudWatch** → **Logs** → **Logs Insights** → **Queries**
2. Open `ridenow-prod/by-trace-id` → **Apply**
3. Replace `1-REPLACE-ME` with your trace ID
4. Time range: **Last 30 minutes** → **Run query**

**Expected output:** Logs from:
- `trip-service` (always)
- `matching-service` (usually, arrives after a few seconds)
- `payment-service` (not guaranteed, only on warning/error)
- `notification-worker` (not guaranteed)

---

### 5.11.5.5. Test Alarm: DLQ Path

Test the entire chain: alarm → SNS → email

{{% notice warning %}}
Run when no real messages are in the DLQ
{{% /notice %}}

Check DLQ is empty:

```bash
DLQ_URL=$(aws sqs get-queue-url --queue-name ridenow-prod-notifications-dlq --query QueueUrl --output text)
aws sqs get-queue-attributes --queue-url "$DLQ_URL" \
  --attribute-names ApproximateNumberOfMessages --query 'Attributes.ApproximateNumberOfMessages' --output text
```

**Expected output:** `0`

Send test message:

```bash
aws sqs send-message --queue-url "$DLQ_URL" \
  --message-body '{"test":"cloudwatch-guide alarm test"}'
```

Wait 2-4 minutes, check alarm state:

```bash
aws cloudwatch describe-alarms --alarm-names ridenow-prod-notifications-dlq-depth \
  --query 'MetricAlarms[0].StateValue' --output text
```

**Expected output:** `ALARM`

You'll receive email: `ALARM: "ridenow-prod-notifications-dlq-depth" in Asia Pacific (Singapore)`

Purge DLQ to return alarm to `OK`:

```bash
aws sqs purge-queue --queue-url "$DLQ_URL"
sleep 120
aws cloudwatch describe-alarms --alarm-names ridenow-prod-notifications-dlq-depth \
  --query 'MetricAlarms[0].StateValue' --output text
```

**Expected output:** 
- State: `OK`
- Second email: `OK: "ridenow-prod-notifications-dlq-depth" ...`

---

### 5.11.5.6. Query Control-Plane Logs

Find failed authentication in `/aws/eks/ridenow-prod/cluster`:

1. **CloudWatch** → **Logs** → **Logs Insights**
2. **Select log group:** `/aws/eks/ridenow-prod/cluster`
3. Time range: **Last 24 hours**
4. Paste query:

```
fields @timestamp, @logStream, @message
| filter @logStream like /authenticator/
| filter @message like /(?i)(access denied|not authorized|unauthorized|invalid|could not|failed)/
| sort @timestamp desc
| limit 50
```

5. **Run query**

**Expected output:** 
- No rows (healthy cluster)
- Or a few rows with `level=warning` and `access denied` (unmapped IAM)

---

## 5.11.6. Verify

### 5.11.6.1. Check Log Groups

```bash
aws logs describe-log-groups --log-group-name-prefix /aws/eks/ridenow-prod/ \
  --query 'logGroups[].[logGroupName,retentionInDays]' --output text
```

**Expected output:**
```
/aws/eks/ridenow-prod/cluster  14
/aws/eks/ridenow-prod/fargate  14
```

---

### 5.11.6.2. Check Alarms

```bash
# Count total alarms
aws cloudwatch describe-alarms --alarm-name-prefix ridenow-prod- \
  --query 'length(MetricAlarms)' --output text

# Count ALB alarm
aws cloudwatch describe-alarms --alarm-name-prefix ridenow-prod-alb- \
  --query 'length(MetricAlarms)' --output text

# Check alarms not using correct SNS topic
aws cloudwatch describe-alarms --alarm-name-prefix ridenow-prod- \
  --query "MetricAlarms[?AlarmActions[0]!='$TOPIC_ARN'].AlarmName" --output text
```

**Expected output:**
- `21` (total alarms)
- `1` (ALB alarm)
- _(empty line - all alarms use correct topic)_

---

### 5.11.6.3. Check Dashboard

```bash
aws cloudwatch get-dashboard --dashboard-name ridenow-prod \
  --query 'DashboardName' --output text

aws cloudwatch get-dashboard --dashboard-name ridenow-prod \
  --query 'DashboardBody' --output text | jq '.widgets | length'
```

**Expected output:**
- `ridenow-prod`
- `7` (with all features enabled)

---

### 5.11.6.4. Check Subscription

```bash
aws sns list-subscriptions-by-topic --topic-arn "$TOPIC_ARN" \
  --query 'Subscriptions[].SubscriptionArn' --output text

aws sns get-subscription-attributes \
  --subscription-arn "$(aws sns list-subscriptions-by-topic --topic-arn "$TOPIC_ARN" \
    --query 'Subscriptions[0].SubscriptionArn' --output text)" \
  --query 'Attributes.[PendingConfirmation,Protocol,Endpoint]' --output text
```

**Expected output:** `false  email  <your-address>`

---

## 5.11.7. Cost Considerations

{{% notice warning %}}
CloudWatch is not free beyond the free tier. Check [CloudWatch Pricing](https://aws.amazon.com/cloudwatch/pricing/) before running resources long-term.
{{% /notice %}}

| Item | Billing method | In this workshop |
|---|---|---|
| **Log ingestion** | Per GB | 7 services writing to `/aws/eks/ridenow-prod/fargate` + EKS audit logs |
| **Log storage** | Per GB/month | Stops growing after 14 days (due to retention) |
| **Logs Insights queries** | Per GB scanned | Each query run + dashboard ERROR widget |
| **Dashboards** | Per dashboard/month | 1 dashboard (within 3 free dashboards) |
| **Alarms** | Per alarm metric/month | 22 alarm metrics - 10 free = **12 billable metrics** |
| **SNS** | Per request/delivery | Negligible |

### 5.11.7.1. Understanding Alarm Pricing

- **Metric math alarm:** Charged per metric in expression (max 10), not 1 alarm = 1 charge
- **21 alarms = 22 metrics:** 20 single-metric alarms + 1 Valkey alarm (2 metrics)
- **12 billable metrics** after 10 free

### 5.11.7.2. Reducing Costs

- **Lower retention:** Adjust `LogRetentionDays` in `iac/params/prod.json` (doesn't reduce ingestion cost)
- **Limit query time range:** Shorter = less data scanned
- **Delete unused resources:** Follow Teardown guide

---

## 5.11.8. Teardown

Delete resources in order (see Teardown table in [README.md](./README.md)):

| Step | Resource | How to delete |
|---|---|---|
| **A1** | Dashboard `ridenow-prod` | CloudWatch → Dashboards → check dashboard → **Delete dashboard** |
| **A2** | 21 alarms `ridenow-prod-*` | CloudWatch → Alarms → search `ridenow-prod-` → select all → **Actions → Delete** |
| **A3** | SNS subscription + topic | SNS → Subscriptions → delete subscription → Topics → delete `ridenow-prod-alarms` |
| **A4** | Saved queries + pod log group | Logs Insights → Queries → delete 2 queries → Logs → delete `/aws/eks/ridenow-prod/fargate` |
| **10a** | Control-plane log group | Delete `/aws/eks/ridenow-prod/cluster` **after cluster is deleted** |

{{% notice danger %}}
**Order matters:**
- Delete alarms **before** SNS topic
- Delete control-plane log group **after** deleting cluster
{{% /notice %}}

#### Verify Teardown

```bash
aws cloudwatch describe-alarms --alarm-name-prefix ridenow-prod- \
  --query 'length(MetricAlarms)' --output text
  
aws cloudwatch list-dashboards --dashboard-name-prefix ridenow-prod \
  --query 'length(DashboardEntries)' --output text
  
aws logs describe-log-groups --log-group-name-prefix /aws/eks/ridenow-prod/ \
  --query 'length(logGroups)' --output text
```

**Expected output:** `0  0  0`

{{% notice info %}}
**CloudFormation users:** Order is built into `iac/scripts/teardown.sh`:
- Stack `09-observability` deletes first (pod log group, alarms, dashboard, SNS)
- Stack `06-eks-cluster` deletes after (control-plane log group)
{{% /notice %}}
