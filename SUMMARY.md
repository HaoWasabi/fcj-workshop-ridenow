# RideNow — Cloud-Native Ride-Hailing Microservices Platform

> **Project:** RideNow · **Deployment region:** Asia Pacific (Singapore), `ap-southeast-1` · **Summary date:** 01 December 2026
>
> This is a text-only technical summary of the implemented project and its AWS workshop. It contains no embedded images.

## Problem Statement

RideNow is a deliberately scoped ride-sharing platform. A passenger requests a ride; nearby available drivers receive an offer; exactly one driver must be able to accept it; both parties need timely status updates and the passenger needs the driver's live location. The product is intentionally smaller than a commercial ride-hailing platform, but its backend must address the real distributed-systems problems behind that flow.

### Ride-hailing context and project objective

Ride hailing coordinates two groups whose actions happen independently: passengers need a vehicle at a specific pickup point, while drivers continually change location and availability. A useful platform must connect a request to suitable nearby drivers, preserve a consistent trip record, communicate changes to both sides and settle the fare after the journey. It must also handle slow or failed services, duplicate messages and simultaneous driver responses without losing track of a trip or charging twice.

The objective of RideNow is to build and demonstrate this workflow as a **cloud-native microservices system**, using a realistic but limited ride-hailing domain as the learning environment. The team develops the application locally, packages each service as a container and provides a repeatable AWS workshop for deploying the components on Amazon EKS. The project combines practical product behavior with backend topics such as geospatial matching, concurrency control, asynchronous messaging, payment compensation and observability.

| Participant | Need | RideNow capability |
|---|---|---|
| Passenger | Request a motorbike or car, know the fare and follow the trip. | Registration/login, pickup and destination, fare estimate, trip request, inbox updates, live driver position and trip history. |
| Driver | Make a vehicle available, receive nearby requests and update the journey. | Driver and vehicle profiles, online/offline state, location reporting, ride offers, acceptance and arrive/start/complete actions. |
| Platform operator / workshop participant | Deploy and troubleshoot the system and understand its resource cost. | Container images, AWS infrastructure templates, Kubernetes manifests, traces, logs, alarms and a documented cleanup process. |

The intended outcome is a traceable end-to-end demonstration: a request progresses from fare authorization through driver matching, assignment, live tracking and completion, with a corresponding payment and notification flow. The system is designed to allow its components to be developed, deployed and scaled separately; no production throughput or availability target has been established in the repository.

The project addresses the following problems:

| Problem | Why it matters | RideNow requirement |
|---|---|---|
| Race to accept a ride | Many drivers can press **Accept** at nearly the same time. | Persist one winner and reject every competing acceptance. |
| Durable business state versus fast-changing state | Trips and payments require durable transactions; GPS coordinates change about once per second. | Keep durable state in PostgreSQL and keep live state, GEO data, streams and cache data in Valkey. |
| Synchronous versus asynchronous work | A declined payment must stop the request immediately, while notifications and matching must not make the passenger wait. | Use HTTP only when the caller needs an immediate answer; use events for independent reactions. |
| At-least-once delivery | Queues can redeliver messages after a consumer failure. | Make consumers idempotent, retry failures and move poison messages to a DLQ. |
| Payment across service boundaries | A database transaction cannot safely span the trip and payment services. | Authorize before creating a trip; capture or release asynchronously; use explicit payment states and compensation. |
| Live tracking at scale | The passenger needs fresh location updates, but a missed GPS point is less serious than a missed payment event. | Use a short-lived SSE stream fed by Valkey Pub/Sub; allow the app to recover from REST. |
| Cloud deployment without changing business code | The team needs local development and a credible AWS target. | Keep ports, interfaces and environment variables stable; swap Compose stand-ins for AWS managed services. |

The implementation is a cloud-native learning project, not a production-ready public ride-hailing service. Registration and login exist and passwords are BCrypt-hashed, but protected API authorization and trusted user sessions are not yet implemented. Edge TLS/WAF, a transactional outbox, business metrics and mobile push notifications remain hardening work. A PayPal gateway implementation exists alongside the simulator; it needs configuration and production validation before real use.

## Proposed Solution

### RideNow product capabilities

RideNow models the full lifecycle of a ride as a set of related domain capabilities:

1. **Account and vehicle management:** `user-service` stores passenger and driver accounts, and `driver-service` stores driver and vehicle records. The application exposes registration and login, but a returned user identity is not yet proof of authorization for subsequent API calls.
2. **Driver availability and discovery:** a driver goes online with an active vehicle and sends coordinates. Live availability has a TTL in Valkey. Matching searches by vehicle type and pickup location, using the Valkey GEO index; the matching service also has a PostgreSQL-based finder for local alternatives.
3. **Trip requests and fares:** the passenger supplies pickup and destination coordinates, ride type and payment method. The trip service owns the authoritative ride record, timestamps, state and fare. The backend estimate uses straight-line distance: a motorbike costs `12,000 VND + 4,500 VND/km`, and a car costs `20,000 VND + 11,000 VND/km`. For example, a 5 km straight-line motorbike trip estimates to 34,500 VND. This is a simple demonstration fare; it does not include road routing, traffic or surge pricing, and the current final fare equals the estimate.
4. **Matching and assignment:** the matching service normally searches within 5 km and creates up to five nearest-first offers, each with a 30-second expiry timestamp. These are matching defaults, not an SLA. Trip assignment is decided by the trip service using an optimistic lock, so simultaneous accept requests cannot both win. The current accept path does not validate that the caller owns a valid, unexpired offer; enforcing that is future work.
5. **Ride progression and tracking:** trip transitions record assignment, driver arrival, journey start, completion or cancellation. Driver coordinates are delivered to the passenger through SSE, while user-facing event messages are stored in an inbox polled by the frontend.
6. **Payment:** the payment service exposes an authorization/capture/release abstraction. Cash and simulated-card operations use the simulated gateway. The code also routes `PAYPAL` to a PayPal gateway when configured, with currency conversion and buyer approval; this integration is not evidence of a production-ready payment deployment.

### Why the system is cloud-native

RideNow divides capabilities along business boundaries, rather than deploying a single application with one shared database. Each service is packaged and released independently, receives configuration through its environment, and communicates over explicit API or event contracts. The cloud deployment runs containerized services on EKS Fargate; Kubernetes provides service discovery, health probes, rolling deployments and horizontal scaling where configured. Managed RDS, Valkey, SNS and SQS provide data and messaging infrastructure, while CloudFormation makes the environment reproducible.

The design also separates resilience mechanisms by the work being performed. Payment authorization is synchronous because trip creation needs a decision; matching and notifications are asynchronous because they can run after the request commits. SQS queues isolate consumers and allow retries, while Valkey handles high-frequency location state. Observability connects an HTTP request to downstream services and messages with trace IDs. These patterns support evolution and operational visibility, but the current after-commit event publisher still has a failure window before publishing, and scaling or Multi-AZ configuration alone does not guarantee production availability.

### Architecture and service boundaries

RideNow is a Java 25 / Spring Boot 4.1 microservices monorepo. Each deployable service follows `controller -> service -> repository -> entity`, exposes DTOs at its API boundary, uses Flyway migrations and owns its data. Services never query another service's database; they use HTTP or domain events and retain foreign identifiers as UUID values.

| Component | Responsibility | Persistent owner / main dependency | Public route |
|---|---|---|---|
| `user-service` | User accounts, profiles, registration and login. | `user-db` (PostgreSQL) | `/api/users`, `/api/auth` |
| `driver-service` | Driver and vehicle records; online/offline state and GPS ingestion. | `driver-db`; Valkey for live state, profile cache, Pub/Sub and Stream publishing | `/api/drivers`, `/api/vehicles` |
| `trip-service` | Trip lifecycle, fare estimate, trip offers and acceptance race. | `trip-db`; synchronous payment authorization; SNS publisher | `/api/trips`, `/api/trip-offers` |
| `payment-service` | Idempotent authorization, capture and release. | `payment-db`; SQS payment consumer | `/api/payments` |
| `matching-service` | Nearby-driver lookup and offer creation. | `matching-db`; Valkey GEO and Stream consumer; SQS matching consumer | Internal only |
| `notification-worker` | Idempotent event consumption and per-user notification inbox. | `notification-db`; Valkey trip-pairing keys; SQS notifications consumer | `/api/notifications` |
| `realtime-gateway` | Server-sent event (SSE) delivery of a driver's live position to the paired passenger. | No database; Valkey Pub/Sub and pairing keys | `/live` |
| React/Vite frontend | Single-page client for rider and driver flows. | S3 + CloudFront in AWS | CloudFront origin |

### Communication and consistency model

```text
Driver app --> driver-service --> Valkey live state / GEO source / Pub/Sub / Stream
Passenger app --> trip-service --HTTP authorize--> payment-service
                         |
                         +-- after DB commit --> SNS topic
                                                    |
                  +---------------------------------+--------------------------------+
                  |                                  |                                |
          matching SQS + DLQ                  payment SQS + DLQ             notifications SQS + DLQ
                  |                                  |                                |
          matching-service                    payment-service             notification-worker
                  |                                  |                                |
           match.offered                   payment.* events            inbox table + pairing keys
                                                                                  |
Driver locations -- Valkey Pub/Sub --> realtime-gateway -- SSE --> paired passenger
```

- **HTTP is used when an immediate answer is required.** `driver-service` validates a user with `user-service`; `trip-service` authorizes the estimated fare with `payment-service` before a trip can exist.
- **SNS/SQS is used for domain reactions.** Publishers write to one SNS topic only after their local transaction commits. SNS routes raw event JSON to one SQS queue per consumer. `matching` receives `trip.requested`; `payment` receives `trip.completed` and `trip.cancelled`; `notifications` receives every event. Each queue has its own DLQ and `maxReceiveCount = 5`.
- **Valkey has five deliberately different jobs:** live driver location/availability, the Redis GEO index, lossy Pub/Sub for real-time delivery, a capped driver-location Stream consumed through a consumer group, and cache-aside for driver profiles. It is not used for payment or durable trip state.
- **Idempotency is explicit.** The notification ledger prevents duplicate inbox items; payment actions use the trip ID as their idempotency key; matching ignores an older driver position; payment capture/release makes a final payment state a no-op.
- **The acceptance race is solved where truth lives.** `trip-service` uses JPA `@Version` optimistic locking on the trip record. The matching service only proposes candidates. The concurrency test proves that 50 simultaneous accepts yield one winner.

### Deployment and workshop implementation

The same application code runs in three modes:

| Stage | Runtime | Infrastructure substitute |
|---|---|---|
| Service development | Spring Boot plus the service's compose file | One PostgreSQL instance as needed |
| Full local integration | Root Docker Compose | Six PostgreSQL containers, Valkey and LocalStack SNS/SQS |
| AWS target | Amazon EKS on Fargate | RDS PostgreSQL, ElastiCache for Valkey, SNS, SQS, ECR, ALB, CloudWatch, X-Ray and Secrets Manager |

The AWS workshop codifies the target in ordered CloudFormation stacks and Kubernetes manifests:

1. IAM creates EKS/Fargate roles and narrowly scoped messaging permissions.
2. Networking creates a two-AZ VPC, two public and two private subnets, and one NAT gateway per AZ.
3. ECR creates seven encrypted, scan-on-push repositories with image lifecycle rules.
4. Data creates six encrypted `db.t4g.micro` PostgreSQL RDS instances, each with 20 GiB gp3 storage, Multi-AZ failover, 30-day retention and credentials generated into Secrets Manager.
5. Messaging creates the SNS topic, three queues and three DLQs, and a two-node, Multi-AZ `cache.t4g.small` ElastiCache for Valkey replication group with encryption in transit and at rest.
6. EKS creates an encrypted control plane and Fargate profiles for system, application and observability namespaces.
7. Add-ons configure IRSA, External Secrets, AWS Load Balancer Controller, the ADOT Collector and the service manifests. An internet-facing ALB routes only public API paths and `/live`; `matching-service` remains internal.
8. Frontend deployment serves the SPA from a private S3 bucket through CloudFront, which forwards `/api/*` and `/live*` to the ALB so the browser uses one origin.
9. Observability creates a retained Fargate log group, a dashboard, 21 CloudWatch alarms, saved Logs Insights queries and an alarm SNS topic.

Security controls already represented in the workshop are private data subnets, database and cache security groups, RDS/Valkey encryption, KMS keys, Secrets Manager, OIDC/IRSA least-privilege roles, SQS-managed server-side encryption, ECR image scanning, CloudFront origin access control, and GitHub Actions OIDC instead of stored AWS access keys.

## End-to-End Workflow

### 1. Account, driver and availability setup

1. A passenger or driver creates an account through `user-service`. A driver profile and vehicle are created through `driver-service`; the driver-service synchronously validates the referenced user.
2. A driver goes online with an active vehicle. `driver-service` writes the driver's availability and latest position to Valkey, not PostgreSQL.
3. Every location update is sent to `driver-service`. It updates live state, publishes a latest-value message on a Valkey Pub/Sub channel for the gateway, and appends an update to `ridenow:stream:driver-locations` for `matching-service`.
4. `matching-service` consumes that retained Stream as a consumer group, applies only newer locations and maintains the Valkey GEO index. A restarted matching pod can catch up; an unavailable gateway may miss a GPS update without affecting matching.

### 2. Request and authorize a trip

1. The passenger calls `POST /api/trips` with pickup, destination, ride type and payment method.
2. `trip-service` estimates the fare from straight-line distance and the ride-type rate.
3. Before writing a trip, it calls `payment-service` synchronously to create an idempotent authorization.
4. If authorization is declined, the API returns `402`; if the payment dependency is unavailable, it returns `503`. In either case no trip is created and no driver is notified.
5. If authorization succeeds, `trip-service` records the trip in `SEARCHING` state. Only after commit does it publish `trip.requested` to SNS. If a payment hold might exist but the trip cannot be saved, `trip.cancelled` is published as a best-effort compensation to release the hold.

### 3. Match and offer nearby drivers

1. SNS delivers `trip.requested` to the matching SQS queue.
2. `matching-service` receives the raw event, looks up nearby available drivers through Redis GEO, creates its local offer records and publishes `match.offered`.
3. SNS also delivers the event to the notification queue. `notification-worker` records a notification in its inbox for the appropriate recipient. The frontend polls `GET /api/notifications` and can mark an item read.
4. A consumer deletes an SQS message only after successful handling. Unexpected failures are retried; after five receives the message moves to the service's DLQ for investigation.

### 4. Accept the offer and stream live location

1. A driver calls `POST /api/trips/{tripId}/accept` after receiving an offer. The current API does not itself authenticate the driver or validate the offer's expiry.
2. `trip-service` performs the state transition using optimistic locking. Exactly one competing request can commit; losers receive a conflict rather than overwriting the winner.
3. After commit, `driver.accepted` is published. `notification-worker` informs the passenger and creates short-lived Valkey pairing keys linking the trip, driver and passenger.
4. The passenger first reads the REST snapshot and then opens `GET /live/trips/{tripId}/location?userId=...`. `realtime-gateway` checks the pairing: malformed IDs yield `400`, an unpaired/ended trip yields `410`, and a user who is not the passenger yields `403`.
5. While the trip is active, the gateway relays Valkey Pub/Sub location events as SSE `location` events. It sends a comment ping every 15 seconds and permits up to three streams per trip per gateway pod. The client can reconnect and reload current state from REST if a transient event is missed.

### 5. Complete, capture or cancel

1. The driver advances the valid lifecycle: accepted -> arrived -> started -> completed, or the trip is cancelled while cancellation is valid. Each transition is persisted before an event is emitted.
2. On `trip.completed`, `payment-service` consumes the payment queue and captures the authorized amount. On `trip.cancelled`, it releases the authorization. Repeated messages cannot double-charge or double-release.
3. `payment-service` publishes `payment.succeeded` or `payment.failed`. `notification-worker` writes the resulting inbox notification.
4. At trip end, the notification worker deletes the pairing keys and publishes the trip-ended signal. `realtime-gateway` sends `trip-ended` and closes the SSE stream.

### 6. Operations and verification

- Every service has health probes and resource requests; six service deployments define HPAs with two replicas minimum and six maximum. `notification-worker` is one replica in the baseline manifests.
- The ADOT Collector has two replicas. The OpenTelemetry Java agent propagates trace context across HTTP and SNS/SQS; the collector exports traces to X-Ray. Responses and logs include trace identifiers for investigation.
- Fargate logs go to CloudWatch with 14-day retention. The supplied dashboard and alarms cover RDS CPU/free storage, Valkey memory, SQS queue age/DLQ depth, failed SNS delivery and ALB target 5xx responses.
- The repository documents local checks for payment authorization before trip creation, offer delivery, duplicate-event safety, poison-message handling, SSE pairing checks and reconnect/end behavior, and capture/release after the trip state changes. A separate concurrency test exercises 50 simultaneous accept requests. The SSE pairing check compares a supplied user ID; it is not authentication.

## Additional (Optional)

### Design rationale and trade-offs

| Decision | Why it was chosen | Explicit trade-off |
|---|---|---|
| Database per service | Prevents cross-service table coupling and makes ownership clear. | Cross-service reporting needs events/read models rather than SQL joins. |
| SNS -> SQS instead of direct worker calls | New consumers can be added without changing publishers; each consumer has independent retry and DLQ behavior. | Eventual consistency and idempotency are required. |
| Valkey Pub/Sub for the SSE hop | Location is latest-value-wins and a dropped point is acceptable. | Pub/Sub is not durable; clients must resync through REST. |
| Valkey Stream for matching | A consumer group can recover location updates after a matching pod restart without paying SQS costs for each GPS point. | A capped stream retains only a window and needs stale-update handling. |
| Optimistic locking for acceptance | One database row decides the winner, avoiding a distributed lock. | A losing request must handle a normal conflict response. |
| Fargate rather than EC2 nodes | No node group sizing, patching or node autoscaling for the workshop. | Always-on small pods and system add-ons create a meaningful steady-state cost. |
| SSE rather than WebSocket | The tracking channel is server-to-client only and reconnect support is built into SSE. | It is not a bidirectional protocol; driver updates remain ordinary HTTP requests. |
| CloudFront + private S3 | SPA assets stay private at origin and browser/API traffic has one public origin. | The backend ALB is still HTTP-only in the current implementation and needs end-to-end TLS before production. |

### Current scope versus next hardening work

Implemented behavior should not be confused with the original proposal's full product ambition. Ratings, analytics ownership, mobile push delivery and full route-based final-fare computation are not current service responsibilities. PayPal code is present, but production deployment and payment-provider readiness have not been established.

Recommended hardening order:

1. Add authenticated JWT/session controls, role-based and service-to-service authorization, and enforce valid unexpired offers at acceptance; never trust a caller-supplied user ID for inbox or SSE access. Preserve the existing BCrypt password hashing.
2. Terminate TLS at the edge, add WAF/rate limits and restrict internet exposure.
3. Add a transactional outbox to remove the commit-then-publish loss window, plus expiry cleanup for orphaned payment holds.
4. Add resilience policies to synchronous dependencies: explicit retry classification, circuit breakers, bulkheads and health semantics.
5. Emit application and business metrics; scale consumers using queue depth and the gateway using open-stream count rather than CPU alone.
6. Add per-service east-west controls, disruption budgets, quotas, backup-restore exercises, load tests and a production payment provider.

### Delivery and cleanup discipline

- CloudFormation layers deploy in dependency order; the frontend stack is deployed after the ALB exists. Deployment scripts default to a dry-run/change-set mode and require an explicit `--apply` to create billable resources.
- Teardown is intentionally reverse ordered: clean Kubernetes workloads and the ALB first, then delete CloudFormation stacks from add-ons back through IAM. RDS has deletion protection disabled for the workshop but leaves a final snapshot; that snapshot can continue to incur storage charges.
- Local integration is the safest economical environment for development: `docker compose up --build` exercises service boundaries with Postgres, Valkey and LocalStack without deploying paid AWS resources.

## Cost

### Assumptions

This is an **on-demand planning estimate in USD**, using the workshop region `ap-southeast-1` (Singapore), Linux/x86 Fargate and the current infrastructure manifests. A day means 24 continuous hours; a month means **30 days / 720 hours**, matching the workshop proposal. Monthly storage, secrets and key charges are prorated over those 30 days to show a comparable daily amount. Rates were reviewed on **01 December 2026**; tax, credits, discounts and free-tier allowances are excluded.

**Which figure applies:** the figures in this section are the authoritative estimate for the deployed workshop configuration. The [workshop proposal](fcj-workshop-ridenow/content/2-Proposal/_index.md) estimates approximately $449.86/month because it was written for a smaller design: its table assumes seven pods, one NAT gateway and one cache node. The deployment configuration (`iac/params/prod.json`, `iac/stacks`, `iac/k8s`) instead specifies 13 application pods, two ADOT pods, two NAT gateways and two cache nodes, with six Multi-AZ RDS databases. The calculations below use the deployment configuration and separately include RDS storage and public IPv4.

**Version assumption:** `iac/params/prod.json` pins Kubernetes `1.31`, whose EKS extended support ended on 26 November 2026. The estimate assumes the cluster is updated to a version in standard support at $0.10/hour. Validate the version and compatibility before deployment; extended support for eligible versions costs $0.60/hour, which would raise the control-plane line from $72.00 to $432.00/month. See the [EKS release calendar](https://docs.aws.amazon.com/eks/latest/userguide/kubernetes-versions.html) and [EKS pricing](https://aws.amazon.com/eks/pricing/).

### Fixed baseline estimate

| Service / resource | Quantity and price used | Cost per day | Cost per month |
|---|---|---:|---:|
| EKS control plane | 1 cluster × $0.10/hour | $2.40 | $72.00 |
| Fargate: 13 application pods | 13 × (0.25 vCPU × $0.05056/vCPU-hour + 1 GB × $0.00553/GB-hour) | $5.67 | $170.07 |
| Fargate: 2 ADOT Collector pods | 2 × same $0.01817/pod-hour | $0.87 | $26.16 |
| RDS PostgreSQL compute | 6 Multi-AZ `db.t4g.micro` × $0.051/hour | $7.34 | $220.32 |
| RDS PostgreSQL gp3 storage | 6 databases × 20 GiB × $0.276/GiB-month, Multi-AZ | $1.10 | $33.12 |
| ElastiCache for Valkey | 2 `cache.t4g.small` nodes × $0.0384/node-hour | $1.84 | $55.30 |
| NAT gateways | 2 gateways × $0.059/hour; data processing excluded | $2.83 | $84.96 |
| Application Load Balancer | 1 ALB × $0.0252/hour; LCU excluded | $0.60 | $18.14 |
| Public IPv4 | Assumption: 2 NAT Elastic IPs + 2 ALB public addresses × $0.005/IP-hour | $0.48 | $14.40 |
| Secrets Manager | 6 database secrets × $0.40/secret-month | $0.08 | $2.40 |
| KMS customer-managed keys | 2 keys × $1/key-month, before key rotation and API charges | $0.07 | $2.00 |
| **Fixed baseline subtotal** | **All resources above running continuously** | **$23.30** | **$698.87** |

The application count is 2 pods each for user, driver, trip, payment, matching and realtime gateway, plus 1 notification worker. Table amounts are rounded per row; the total is calculated from unrounded values. The four-address IPv4 count is an estimate: verify the actual number of public addresses for the deployed ALB and NAT gateways. [AWS public IPv4 pricing](https://aws.amazon.com/vpc/pricing/) is separate from the NAT and ALB hourly fees.

Why the Fargate memory line uses **1 GB**, not the manifest's `512Mi`: each baseline pod requests `250m` CPU and `512Mi` memory, but EKS Fargate adds 256 MB for Kubernetes components and rounds to a supported task size. The expected billed capacity is therefore `0.25 vCPU / 1 GB` per pod. See [EKS Fargate pod configuration](https://docs.aws.amazon.com/eks/latest/userguide/fargate-pod-configuration.html).

The Fargate subtotal excludes system pods: CoreDNS, AWS Load Balancer Controller and External Secrets Operator. Their pod counts and requests depend on the installed add-on versions. As a planning example, **7 extra pods** at `0.25 vCPU / 1 GB` add **$3.05/day or $91.58/month**, making the estimated infrastructure total **$26.35/day or $790.45/month**, before usage-based charges. Confirm each pod's `CapacityProvisioned` after deployment.

For a **60-hour workshop**, if all baseline resources exist for all 60 hours, the fixed subtotal is approximately **$58.24** (`$698.87 × 60 / 720`), or approximately **$65.87** including the seven assumed system pods. Resources created or removed at different times, minimum billing intervals and retained snapshots change the actual bill.

### Autoscaling and variable-cost exposure

| Cost driver | What changes the bill | Planning impact |
|---|---|---|
| HPA scale-out | Six deployments have `minReplicas: 2` and `maxReplicas: 6`; app/ADOT pods can grow from 15 to 39. | Each extra pod adds **$0.44/day or $13.08/month**. All 24 additional pods add **$10.47/day or $313.98/month**. |
| NAT data processing | Traffic through the NAT gateways, beyond their hourly charge. | At $0.059/GB, **100 GB/month adds $5.90/month**, averaging **$0.20/day**, before other transfer charges. |
| ALB capacity units | Connections, bytes, rule evaluations and SSE activity determine usage. | At $0.008/LCU-hour, an assumed average **1 LCU adds $0.19/day or $5.76/month**. Actual partial LCUs are usage-based. |
| SNS and SQS | Publish, delivery, queue polling, receive and delete requests; payloads and filtering may add charges. | Illustrative allowance from the workshop proposal: **$0.03/day or $1.00/month combined**. This is a budget placeholder, not a measured bill; empty polls also count. |
| S3 and CloudFront | Storage, requests, frontend data delivery and Internet egress. | Illustrative workshop allowance: **$0.03/day or $1.00/month combined**. Actual usage and transfer may be higher. |
| CloudWatch and X-Ray | Log ingestion/storage, alarms, dashboard, traces and sampling. | No usage quantity is specified: **not included in the subtotal**. The project retains logs for 14 days and samples traces at `1.0`. |
| CloudWatch alarms and RDS backups | 21 alarms at about $0.10/alarm-month (about $2.10/month); 30-day automated backups beyond the allocated storage. | Small, but **not included in the subtotal**; verify against the bill. |
| ECR and snapshots | Image storage, transfer and retained final/manual RDS snapshots. | No image or snapshot size is specified: **not included in the subtotal**. Lifecycle rules limit images; snapshots remain billable after teardown. |
| RDS burst credits | T4g runs in unlimited mode; sustained CPU above its baseline can add CPU-credit charges. | Monitor CPU and credits; size up rather than assuming micro instances suit a sustained production load. |

For example, adding 100 GB/month NAT processing, an average 1 ALB LCU, and the two $1 workshop allowances to the **$790.45/month** system-pod scenario produces **approximately $804.11/month or $26.80/day**. This illustrative total still excludes CloudWatch/X-Ray, ECR, snapshots, other data transfer, extra KMS/Secrets API calls and any applicable taxes. The $1 allowances are assumptions, not guaranteed usage charges.

### Cost controls

1. Use Docker Compose/LocalStack for feature work and create cloud resources only for workshop validation.
2. Set AWS Budgets, Cost Anomaly Detection and billing alarms before the first deployment; tag all resources with `Environment` and a project/cost-center tag.
3. Tear down with the documented cleanup/teardown sequence as soon as the workshop ends. Verify that the EKS control plane, both NAT gateways, RDS instances, Valkey nodes, ALB, CloudFront distribution and retained snapshots are gone or intentionally retained.
4. For non-production demonstrations, consider a separate low-cost profile: one NAT or no NAT with suitable endpoints, Single-AZ databases, fewer replicas, a smaller/single cache node and an alternative to a continuously running EKS control plane. Do not silently apply these changes to the stated highly available workshop architecture.
5. For a long-lived production workload, recalculate after measured traffic and evaluate Savings Plans/Reserved Instances, right-sized RDS classes, trace sampling and whether EKS Fargate remains the best price/operations trade-off.

### Pricing references

- [Amazon EKS pricing](https://aws.amazon.com/eks/pricing/)
- [AWS Fargate pricing](https://aws.amazon.com/fargate/pricing/)
- [Amazon RDS for PostgreSQL pricing](https://aws.amazon.com/rds/postgresql/pricing/)
- [Amazon ElastiCache pricing](https://aws.amazon.com/elasticache/pricing/)
- [Amazon VPC and NAT Gateway pricing](https://aws.amazon.com/vpc/pricing/)
- [Elastic Load Balancing pricing](https://aws.amazon.com/elasticloadbalancing/pricing/)
- [AWS Secrets Manager pricing](https://aws.amazon.com/secrets-manager/pricing/) and [AWS KMS pricing](https://aws.amazon.com/kms/pricing/)
- Regional unit-price cross-checks: [Fargate](https://instances.usage.ai/fargate?region=ap-southeast-1), [RDS instance](https://cloud-credits.org/prices/rds/db-t4g-micro), [RDS storage](https://tools.getfinops.cloud/rds-cost-calculator/), [Valkey](https://tools.getfinops.cloud/elasticache-cost-calculator/), [NAT](https://natiffy.com/nat-gateway-pricing/), and [ALB](https://cloud-credits.org/prices/alb/ap-southeast-1). These reproduce public price-list data and should be checked against AWS before deployment.
- [AWS Pricing Calculator](https://calculator.aws/#/)

The official pages are the source of record; regional rates and service terms can change. The cost values above are intended to make the project's permanent hourly resources visible before deployment, not to replace the calculator or the AWS bill.
