---
title : "Tracing with X-Ray"
date : 2024-01-01
weight : 12
chapter : false
pre : " <b> 5.12. </b> "
---

In this section, we enable **distributed tracing** for the seven RideNow services using **OpenTelemetry** and **AWS X-Ray**. Then we learn how to read traces in the AWS Console to find out which services a request passes through, where it is slow, and where it fails.

## Overview

A single trip booking on RideNow passes through several services: `trip-service` receives the request, calls `payment-service` to hold the money, writes to the database, and then publishes an event to SNS. After that, `matching-service`, `payment-service` and `notification-worker` process the event from SQS. When something fails or a request is slow, the logs of each individual service do not show the whole journey of the request.

**Distributed tracing** solves this problem. Each request is given a **trace id**. Each service records a **span** (a piece of work with a start time and a duration) and passes the trace id to the next service, even across SNS and SQS. X-Ray joins the spans that share the same trace id into one complete trace.

The data flows like this:

```text
7 services (OpenTelemetry Java agent)
   │  OTLP gRPC :4317
   ▼
ADOT Collector (2 pods, namespace ridenow)
   │  HTTPS, IAM role ridenow-prod-adot-collector (IRSA)
   ▼
AWS X-Ray  ──►  CloudWatch console: Service map, Traces, Timeline
```

This setup has three benefits:

- **No code changes**: the OpenTelemetry Java agent automatically creates spans for HTTP, JDBC, Redis, SNS and SQS. The agent is attached with the `JAVA_TOOL_OPTIONS` variable in the Kubernetes manifest.
- **Only one place can write to X-Ray**: the services send spans to the ADOT Collector inside the cluster and do not need any IAM permission for X-Ray. Only the Collector has a role that can write to X-Ray.
- **Traces linked to logs**: every response has an `X-Trace-Id` header, and every log line has `trace_id=...`. From an error reported by a user, you can immediately find the matching trace and logs.

> **Cost:** X-Ray charges by the number of traces recorded and queried, and has a monthly free tier. The two ADOT Collector pods on Fargate are charged per vCPU and memory per hour. Delete them by following [5.13](../5.13-Cleanup/) when you no longer need them.

## Set up variables

**1.** Open a new Bash shell in the root of the RideNow repository and run the block below. It reassigns the shared variables and looks up the values created in the previous sections:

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

Expected result (IDs are masked):

```text
ACCOUNT_ID=123456789012
AWS_REGION=ap-southeast-1
CLUSTER_NAME=ridenow-prod
OIDC_ID=2D9B8186C99CE2FB...
ALB_DNS=k8s-ridenow-ridenow-xxxxxxxxxx-1234567890.ap-southeast-1.elb.amazonaws.com
```

`ADOT_COLLECTOR_TAG` is the image version of the ADOT Collector on Amazon ECR Public. If any line starts with `STOP`, complete the section it mentions and run the block again.

**2.** The second block looks up the role that we will create in step 2. **Do not run it now.** We will come back and run it at the start of step 3.

```bash
ADOT_COLLECTOR_ROLE_ARN=$(aws iam get-role --role-name "${CLUSTER_NAME}-adot-collector" --query Role.Arn --output text 2>/dev/null)
[ -n "$ADOT_COLLECTOR_ROLE_ARN" ] || echo "STOP: ADOT_COLLECTOR_ROLE_ARN is empty. Create the role in step 2 first."
echo "ADOT_COLLECTOR_ROLE_ARN=$ADOT_COLLECTOR_ROLE_ARN"
```

Expected result:

```text
ADOT_COLLECTOR_ROLE_ARN=arn:aws:iam::123456789012:role/ridenow-prod-adot-collector
```

## Resources created

After this section, your account and cluster have the following additional resources:

| Where | Resource | Name |
|---|---|---|
| IAM | Customer managed policy | `ridenow-prod-adot-collector-xray` |
| IAM | Role (IRSA) | `ridenow-prod-adot-collector` |
| Kubernetes `ridenow` | ServiceAccount | `adot-collector` |
| Kubernetes `ridenow` | ConfigMap | `adot-collector-config` |
| Kubernetes `ridenow` | Deployment (2 replicas) | `adot-collector` |
| Kubernetes `ridenow` | Service (ClusterIP, ports 4317 and 4318) | `adot-collector` |
| Kubernetes `ridenow` | PodDisruptionBudget | `adot-collector` |

This section does not rebuild any image or service. The seven services deployed in 5.9 already contain the OpenTelemetry agent; they only lack a Collector to receive the traces. X-Ray also does not need to be created in advance: it accepts traces as soon as the Collector sends the first one.

## Prerequisites

| Resource | Name | Created in |
|---|---|---|
| EKS cluster | `ridenow-prod` | 5.8.1 |
| OIDC identity provider of the cluster | `oidc.eks.ap-southeast-1.amazonaws.com/id/<OIDC_ID>` | 5.8.2 |
| Seven running services, Ingress and ALB | 13 pods `1/1 Running`, Ingress `ridenow` | 5.9 |
| Fargate log router (for step 12) | namespace `aws-observability` | 5.9, section 7 |
| SNS subscriptions with Raw message delivery enabled (for step 10) | 3 subscriptions of `ridenow-prod-events` | [5.7](../5.7-Messaging/) |

**1.** Check that the seven services are running:

```bash
kubectl get pods -n ridenow
```

Expected result: 13 pods in the `1/1 Running` state.

**2.** Check that the services contain the OpenTelemetry agent. The `iac/k8s/20-*.yaml` to `26-*.yaml` manifests that you applied in 5.9 already include the OpenTelemetry variables, and the images built from the repository's Dockerfiles already include the agent file at `/opt/otel/`:

```bash
kubectl get deploy trip-service -n ridenow \
  -o jsonpath='{range .spec.template.spec.containers[0].env[*]}{.name}={.value}{"\n"}{end}' | grep -E 'JAVA_TOOL_OPTIONS|OTEL_SERVICE_NAME|OTEL_EXPORTER_OTLP_ENDPOINT'
```

Expected result:

```text
JAVA_TOOL_OPTIONS=-javaagent:/opt/otel/opentelemetry-javaagent.jar
OTEL_SERVICE_NAME=trip-service
OTEL_EXPORTER_OTLP_ENDPOINT=http://adot-collector.ridenow.svc.cluster.local:4317
```

Meaning of the main variables:

| Variable | Value | Meaning |
|---|---|---|
| `JAVA_TOOL_OPTIONS` | `-javaagent:/opt/otel/opentelemetry-javaagent.jar` | Enables the agent when the JVM starts |
| `OTEL_SERVICE_NAME` | the service name | The node name on the service map |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | `http://adot-collector.ridenow.svc.cluster.local:4317` | The address of the Collector that we will create in step 3 |
| `OTEL_PROPAGATORS` | `xray,tracecontext,baggage` | Passes the trace id through HTTP headers and SQS message attributes |
| `OTEL_TRACES_SAMPLER_ARG` | `1.0` | Records 100% of requests (suitable for the workshop) |

At this point the services already create spans, but there is no Collector at the address above, so the spans are dropped. The services keep running normally. In steps 1 to 3, we create the place that receives the spans and the permission to send them to X-Ray.

> **Note:** if the command above does not print `JAVA_TOOL_OPTIONS`, your services were deployed from an older version of the repository that has no tracing. Update the repository, rebuild the images with a new `IMAGE_TAG` (ECR tags are immutable, see 5.5), and then redo the image build and workload deployment sections of 5.9.

## Part A: Deploy tracing

### 1. Create the IAM policy for X-Ray

This policy allows writing traces to X-Ray and reading the sampling rules. Only the ADOT Collector gets this policy; the services do not.

**1.** Open **IAM**, choose **Policies** in the left menu, and then choose **Create policy**.

![IAM](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-create-iam-policy.png)

**2.** In **Policy editor**, choose `JSON`. Delete all the existing JSON, and then paste the following policy:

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

The X-Ray actions for writing traces and sampling do not support resource-level restrictions, so `Resource` must be `*`.

**3.** Choose **Next**, and then fill in:

- **Policy name**: `ridenow-prod-adot-collector-xray`
- **Description**: `ADOT Collector writes traces to X-Ray and reads sampling rules.`

![IAM](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-create-policy-click-button.png)

**4.** Choose **Create policy**. The policy appears in the list with **Type** `Customer managed`.

![IAM](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-created-policy.png)

### 2. Create the IAM role for the ADOT Collector

This role uses **IRSA** (IAM Roles for Service Accounts): only a pod that runs with the ServiceAccount `ridenow/adot-collector` can assume the role.

**1.** Open **IAM**, choose **Roles**, and then choose **Create role**.

**2.** Fill in the **Select trusted entity** section:

- **Trusted entity type**: `Web identity`
- **Identity provider**: `oidc.eks.ap-southeast-1.amazonaws.com/id/<OIDC_ID>` (the `OIDC_ID` value printed in the Set up variables section)
- **Audience**: `sts.amazonaws.com`

![IAM](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-create-iam-role-for-adot.png)

**3.** Choose **Next**. In **Add permissions**, set the filter to `Customer managed`, search for `ridenow-prod-adot-collector-xray`, select that policy, and then choose **Next**.

![IAM](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-create-iam-role-1.png)

**4.** Set **Role name** to `ridenow-prod-adot-collector`, leave **Description** empty, and then choose **Create role**.

![IAM](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-create-iam-role-2.png)

**5.** In the role list, open `ridenow-prod-adot-collector`, choose the **Trust relationships** tab, and then choose **Edit trust policy**. Delete all the content and paste the policy below, after replacing `<ACCOUNT_ID>` and `<OIDC_ID>`:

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

The default trust policy created by the console only checks `aud`, which means any pod in the cluster can assume the role. The `sub` condition limits the role to exactly the ServiceAccount `adot-collector` in the `ridenow` namespace.

> **Note:** if `sub` is wrong by even one character, the Collector pod still runs, but its log reports `AccessDenied` when it sends traces to X-Ray.

### 3. Deploy the ADOT Collector

The ADOT Collector receives spans from the seven services over OTLP, batches them, and sends them to X-Ray using the role created in step 2. The Collector image comes from Amazon ECR Public, so you do not need to build anything.

**1.** Run the second block of the Set up variables section to get `ADOT_COLLECTOR_ROLE_ARN`.

**2.** Apply the Collector manifest:

```bash
sed -e "s|<REGION>|$AWS_REGION|g" \
    -e "s|<ADOT_COLLECTOR_TAG>|$ADOT_COLLECTOR_TAG|g" \
    -e "s|<ADOT_COLLECTOR_ROLE_ARN>|$ADOT_COLLECTOR_ROLE_ARN|g" \
    iac/k8s/15-adot-collector.yaml | kubectl apply -f -
kubectl rollout status deployment/adot-collector -n ridenow --timeout=600s
kubectl get pods -n ridenow -l app=adot-collector
kubectl get svc adot-collector -n ridenow
```

Expected result: five resources named `adot-collector` (`serviceaccount`, `configmap`, `deployment`, `service` and `poddisruptionbudget`) are `created`. Two pods are `1/1 Running`. The Service is of type `ClusterIP` with ports `4317/TCP,4318/TCP` and has no `EXTERNAL-IP`.

![ADOT Collector](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-manifest-of-collector.png)

The Collector's ConfigMap has four main parts:

| Component | Role |
|---|---|
| `otlp` receiver | Receives spans from the services over gRPC (4317) and HTTP (4318) |
| `filter/noise` | Drops spans from health probes and empty SQS polls, to reduce X-Ray cost |
| `batch` | Batches spans every 5 seconds before sending |
| `awsxray` exporter | Sends traces to X-Ray using the role `ridenow-prod-adot-collector` |

**3.** Check the Collector's log:

```bash
kubectl logs deploy/adot-collector -n ridenow --tail=30
```

![Log](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-log-collector.png)

Expected result: there is a line `Everything is ready. Begin running and processing data.`, and there is no `AccessDenied` or `error` line. If you see `AccessDenied`, check the trust policy in step 2 again.

**4.** Check all the pods in the namespace:

```bash
kubectl get pods -n ridenow
```

![Log](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-check-pod-of-namespace.png)

Expected result: 15 pods `1/1 Running` (13 service pods plus 2 `adot-collector` pods). The services do not need to be restarted: they send spans to the Collector as soon as it is ready.

### 4. Send requests and find the first trace

**1.** Create a user and book a trip through the ALB, and then print the `X-Trace-Id` header of the response:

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

Expected result, for example:

```text
rider: e67aa689-429c-4a21-a7dc-963dde33b819
HTTP/1.1 201
X-Trace-Id: 1-02adf0dc-78251f93861bba0555970936
```

![Request and first trace](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-request-and-first-trace.png)

Write down the value after `X-Trace-Id`. This is the `TRACE_ID` used in the later steps. If you get `503` on the first try, it is because `payment-service` has just started (cold start): send the request again.

**2.** In the console, type `CloudWatch` in the search box and open **CloudWatch**. In the left menu, choose **Application Signals (APM)** -> **Trace Map**.

![X-Ray](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-trace-map.png)

**3.** To open exactly the trace you just created, paste the following address into your browser (replace `<TRACE_ID>`):

```text
https://ap-southeast-1.console.aws.amazon.com/cloudwatch/home?region=ap-southeast-1#xray:traces/<TRACE_ID>
```

The trace appears within 1 to 2 minutes: the Collector batches spans for 5 seconds, and X-Ray needs less than a minute to index. If you still do not see it after 2 minutes, see the Troubleshooting section at the end of this page.

**4.** Generate more traffic to have data for Part B. This block creates a driver, books a trip, and then runs the whole trip lifecycle: accept, arrive, start, complete. The `trip.completed` event triggers the payment flow through SNS and SQS:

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

Expected result: four `HTTP/1.1 200` lines, each with an `X-Trace-Id`:

```text
accept: HTTP/1.1 200  X-Trace-Id: 1-624512ce-...
arrive: HTTP/1.1 200  X-Trace-Id: 1-44d0adfb-...
start: HTTP/1.1 200  X-Trace-Id: 1-76720734-...
complete: HTTP/1.1 200  X-Trace-Id: 1-a33861ef-...
```

![Add traffic](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-add-traffic.png)

Write down the trace id of the `complete` line. It is used in step 10.

## Part B: Use X-Ray in the console

X-Ray keeps traces for 30 days. Always check that the region is `ap-southeast-1` before you look: in another region, the service map is empty.

### 5. Read the service map

**1.** Open **CloudWatch** and choose **Application Signals → Trace Map**. Set the time range to **Last 30 minutes**.

![X-Ray](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-view-trace-service.png)

How to read the service map:

- **Each node is a service** or an AWS service that is called: the seven RideNow services, SNS `ridenow-prod-events`, the SQS queues, and the PostgreSQL database of each service. The node name comes from `OTEL_SERVICE_NAME`.
- **Each arrow is a call.** The arrow `trip-service → payment-service` is the synchronous call that holds the money. The arrow `trip-service → SNS` is the event publish.

**2.** Choose the `trip-service` node. The side panel shows the latency chart and the error rate of that node.

![X-Ray](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-view-trace-node-service.png)

**3.** Choose **View traces** in the panel. The **Traces** page opens with the filter `service("trip-service")` already filled in.

![X-Ray](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-selected-trace-trip-service.png)

### 6. Read the trace list

**1.** Choose **X-Ray traces → Traces**, set the time range to **Last 30 minutes**, leave the filter box empty, and then choose **Run query**.

![X-Ray](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-view-list-trace.png)

Meaning of the columns:

| Column | Meaning |
|---|---|
| **ID** | The identifier of the trace (in the form `1-...`), the same value as the `X-Trace-Id` header in the response. Choose the ID to open the details page and see the timeline of that trace. |
| **Trace status** | The result of the whole trace, calculated from the HTTP codes of the segments: `OK` (success, 2xx), `Error` (client-side error, 4xx), `Fault` (server-side error, 5xx or an exception), or `Throttle` (rate limited, 429). |
| **Timestamp** | The time the trace started, which is when the first request reached the service. Use it to find a trace by the time you sent the request. |
| **Response code** | The HTTP code that the first request returned to the caller, for example `201` when a trip is created successfully or `503` when `payment-service` is down. |
| **Response time** | The time the first service (the one that receives the request from the ALB) took to process and reply to the caller, in seconds. This is the time the user has to wait. |
| **Duration** | The total time from when the trace starts to when the last activity of the trace ends, in seconds. Duration includes work that runs asynchronously after the user has already received the reply. |
| **HTTP method** | The HTTP method of the first request, for example `GET` or `POST`. |
| **URL address** | The address of the first request, for example `/api/trips` or `/api/users`. |

**Response time and Duration are often different.** A normal trace such as `POST /api/trips` has two values that are close to each other, because `trip-service` waits for `payment-service` before it replies. For the `complete` trace (trip completed), Response time is short because `trip-service` replies right after it publishes the event to SNS, while Duration is longer because the payment work through SQS and `payment-service` keeps running afterwards. When you look for a slow request, use Response time to see how long the user waits, and use Duration to see how long all the work takes.

### 7. Read the timeline of a trace

**1.** In the **Traces** table, choose the **ID** of a `POST /api/trips` trace with status `201`.

**2.** The details page has two parts: **Trace details** at the top (the service map of this trace only) and **Segments timeline** at the bottom.

![X-Ray](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-selected-trace-status-ok.png)

How to read the timeline:

- Each row is a segment (one service) or a sub-segment (a call that the service makes). The horizontal bar shows when the call starts and how long it lasts.
- Child bars sit inside parent bars. `trip-service` waits for `payment-service` to reply, so the bar of `payment-service` is inside the bar of `trip-service`. This is the **critical path**, which determines the total time of the request.
- To find the slow part, look for the longest bar that has no long child bar.

A trip booking consists of: `trip-service` `POST /api/trips`, the call to `payment-service`, the JDBC calls to the database of each service, and the span `ridenow-events publish` with the SNS call below it.

**3.** Choose the row of the call to `payment-service`. The side panel has the tabs **Overview**, **Resources**, **Annotations**, **Metadata** and **Exceptions**.

![X-Ray](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-view-trace-metadata.png)

### 8. Filter traces with filter expressions

**1.** Type each of the following expressions into the filter box of the **Traces** page and choose **Run query**. You can combine them with `AND` and `OR`.

| Expression | Result |
|---|---|
| `service("payment-service")` | Traces that pass through payment-service |
| `http.url CONTAINS "/api/trips"` | Traces of the trip API |
| `responsetime > 2` | Traces slower than 2 seconds |
| `error` | Traces with 4xx errors |
| `fault` | Traces with 5xx errors or exceptions |
| `annotation.ridenow_event_type = "trip.completed"` | Traces with a `trip.completed` event |

![X-Ray](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-run-query.png)

![X-Ray](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-run-query-2.png)

### 9. Group traces and create a group

**1.** On the **Traces** page, group traces temporarily with **Filter Expression** and **Query Refiner**. Type directly in the search bar, or use **Refine query by**, make your selection, and then choose **Add to query**.

![X-Ray](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-filter-query.png)

**2.** To save a filter that you will reuse many times, we create a **Group**. Go to **CloudWatch** -> **Settings** -> **X-Ray traces** -> **View settings** of **Group**.

![X-Ray](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-create-group-1.png)

**3.** Choose **Create Group**.

![X-Ray](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-create-group-2.png)

- **Group name**: `ridenow-faults`
- **Filter expression**: `fault`

![X-Ray](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-create-group-3.png)

**4.** Choose **Create group**. This group has its own service map and metrics, and it stays empty until step 11.

![X-Ray](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-create-group-4.png)

### 10. Follow the payment flow through SNS and SQS

This part shows the value of distributed tracing most clearly. When a trip is completed, `trip-service` publishes `trip.completed` to SNS, the queue `ridenow-prod-payment` receives it, and `payment-service` charges the money. The two services do not call each other directly, but they are still in the same trace because the trace id is passed through message attributes.

**1.** Open the `complete` trace that you wrote down in step 4, or filter with `annotation.ridenow_event_type = "trip.completed"` and open the latest trace.

**2.** Read the timeline from top to bottom:

1. `trip-service` `POST /api/trips/{id}/complete`
2. `ridenow-events publish` (PRODUCER) and the `SNS.Publish` call below it
3. `ridenow-prod-payment process trip.completed` in `payment-service` (CONSUMER)
4. `payment.capture` and the JDBC calls to the payment database
5. `notifications process trip.completed` in `notification-worker`

![X-Ray](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-read-timeline.png)
![X-Ray](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-read-timeline-2.png)
![X-Ray](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-read-timeline-3.png)
![X-Ray](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-read-timeline-4.png)

### 11. Simulate a failure: stop payment-service

We temporarily stop `payment-service` to see how X-Ray shows an error.

**1.** Note the current number of replicas, and then stop the service:

```bash
kubectl get deployment payment-service -n ridenow -o jsonpath='{.spec.replicas}{"\n"}'
kubectl scale deployment/payment-service -n ridenow --replicas=0
kubectl wait --for=delete pod -l app=payment-service -n ridenow --timeout=120s
```

Expected result: the first command prints `2`.

![Close payment service](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-close-payment-service.png)

**2.** Send a trip booking:

```bash
curl -s -D - -o /dev/null -X POST "$BASE/api/trips" -H 'Content-Type: application/json' \
  -d "{\"passengerId\":\"$RIDER_ID\",\"rideType\":\"CAR\",\"pickupLat\":10.7769,\"pickupLng\":106.7009,\"destinationLat\":10.8231,\"destinationLng\":106.6297,\"paymentMethod\":\"SIMULATED_CARD\"}" \
  | grep -iE '^(HTTP|x-trace-id)'
```

Expected result: `HTTP/1.1 503` and one `X-Trace-Id` line. The money cannot be held, so the trip is not created.

![X-Ray](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-close-payment-service-2.png)

**3.** On the **Traces** page, filter with `fault` and the time range **Last 5 minutes**, and then open the latest trace. Choose the red row of the call to `payment-service` and open the **Exceptions** tab: you see the connection error to `payment-service:8083`.

![X-Ray](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-close-payment-service-3.png)
![X-Ray](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-close-payment-service-4.png)
![X-Ray](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-close-payment-service-5.png)

**4.** Open **Trace map** with **Last 5 minutes**. The `trip-service` node has a red part, and the call to `payment-service` is shown in red. The `ridenow-faults` group from step 9 now has data too.

![X-Ray](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-close-payment-service-6.png)

**5.** Restore `payment-service`:

```bash
kubectl scale deployment/payment-service -n ridenow --replicas=2
kubectl rollout status deployment/payment-service -n ridenow --timeout=900s
```

Expected result: `deployment "payment-service" successfully rolled out`. Send the trip booking request from step 2 again and you should get `201`. Wait about one minute and refresh the service map with **Last 5 minutes**: the circles turn green again.

![X-Ray](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-open-payment-service.png)

### 12. Find the logs of a trace

Every log line of the services has the form `trace_id=<X-Ray id> span_id=<span id>`. The `trace_id` is exactly the value of the `X-Trace-Id` header.

**1.** Find the logs by trace id with `kubectl` (replace `<TRACE_ID>`):

```bash
for S in trip-service payment-service notification-worker; do
  echo "== $S"; kubectl logs deploy/$S -n ridenow --tail=500 | grep "trace_id=<TRACE_ID>"
done
```

Expected result: the log lines of the services that processed the request. A successful request may not write logs at INFO level, but error lines always have the trace id.

![X-Ray](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-find-log.png)

## Values to record

| Variable | Value | Used by |
|---|---|---|
| `ADOT_COLLECTOR_ROLE_ARN` | ARN of the role `ridenow-prod-adot-collector` | The `15-adot-collector.yaml` manifest |

## Verify the result

**1.** In the same shell, run the following commands:

```bash
kubectl get pods -n ridenow --no-headers | grep -c ' 1/1 .*Running'
kubectl get svc adot-collector -n ridenow -o jsonpath='{.spec.type}{"\n"}'
kubectl logs deploy/adot-collector -n ridenow --tail=50 | grep -ciE 'accessdenied|error'
aws xray get-trace-summaries --start-time $(date -d '-10 min' +%s) --end-time $(date +%s) \
  --filter-expression 'service("trip-service")' --query 'length(TraceSummaries)'
```

Expected result:

```text
15
ClusterIP
0
12
```

![X-Ray](/fcj-workshop-ridenow/images/5-Workshop/5.12-Tracing/5.12-check.png)

There are 15 running pods, the `adot-collector` Service is reachable only inside the cluster (`ClusterIP`), the Collector log has no errors, and X-Ray has at least one `trip-service` trace in the last 10 minutes (your number of traces may differ). If the number of traces is `0`, send the request from step 4 again and wait one minute.

## Troubleshooting

| Symptom | Common cause | Fix |
|---|---|---|
| No traces in the console | Wrong region, time range too short, or the Collector is not running | Choose `ap-southeast-1`, widen the time range, check the 2 `adot-collector` pods in step 3 |
| The response has no `X-Trace-Id` header | The service runs an old image or manifest without the agent | See the note in the Prerequisites section |
| The Collector log has `AccessDenied` | The role is missing the policy, or the trust policy has a wrong `sub` | Check step 2 again, and then run `kubectl rollout restart deployment/adot-collector -n ridenow` |
| The trace stops at SNS | The subscription does not have Raw message delivery enabled | Enable it again in **SNS → Subscriptions** (5.7) |
| The pod is `OOMKilled` | The agent needs more memory | Increase the memory limit in the manifest and apply it again |
| The Collector pod is `Pending` | Fargate is provisioning a node | Wait a few minutes; the `ridenow` namespace needs a Fargate profile (5.8) |

If the Collector stops, the services keep running normally: the spans are dropped and no request fails.
