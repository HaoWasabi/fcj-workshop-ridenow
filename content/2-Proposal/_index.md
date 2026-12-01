---
title: "Proposal"
date: 2026-09-09
weight: 2
chapter: false
pre: "<b>2. </b>"
---

# RideNow - Cloud-Native Ride-Sharing System

## Building a Production Infrastructure on Amazon EKS

### 1. Project Overview

RideNow is a cloud-native ride-sharing backend system built as a monorepo of **Spring Boot Microservices**. Passengers request trips, drivers accept and complete them. The system consists of seven independent services: `user-service`, `driver-service`, `trip-service`, `payment-service`, `matching-service`, `notification-worker`, and `realtime-gateway`. The business logic is intentionally simple; the focus of the project is the engineering underneath: concurrency handling, distributed messaging via SNS/SQS, real-time data with Valkey (Redis protocol), and the deployment path to **Amazon EKS**.

This proposal presents a solution for deploying RideNow on Amazon Web Services (AWS) in the **Production** environment (`prod`) in the **Asia Pacific (Singapore) - `ap-southeast-1`** Region. The solution builds infrastructure across eight layers (Identity, Network, Images, Data, Messaging & Cache, Compute, Ingress, Frontend), meeting requirements for security, scalability, asynchronous inter-service communication, and consistent redeployability.

---

### 2. Problem Statement

#### Current State

Before this proposal, RideNow was primarily developed and validated in a local environment and had not been operated on AWS infrastructure at a Production level. Specifically:

- **Local environment:** The entire system runs with `docker compose` using local substitutes (a PostgreSQL container, a Valkey container, LocalStack for SNS/SQS).
- **No Production infrastructure:** VPC networking, IAM permissions, managed databases, queues, and caches on AWS have not been set up in a consistent, coordinated way.
- **Not deployed on managed Kubernetes:** The services have not been packaged, stored in ECR, or operated on Amazon EKS, and there is no Ingress layer to route user traffic into the system.

#### Objectives

This proposal targets the following technical goals:

- Build AWS infrastructure across eight layers, with each layer configured and verified independently.
- Apply the **Least Privilege** principle to IAM and protect sensitive information with Secrets Manager and KMS.
- Separate public and private network zones: databases and workloads reside in Private Subnets; inbound traffic enters through the Application Load Balancer.
- Deploy services as containers on Amazon EKS, with each service owning its own database.
- Asynchronous communication via SNS/SQS (with dead-letter queues) and real-time data via ElastiCache for Valkey.
- Maintain the **Local-first** principle: the same application code runs locally and on AWS, with only environment variables changed.
- Host the frontend on Amazon S3 + CloudFront; clean up all resources after completion to control costs.

#### Solution

- Design the AWS infrastructure architecture for the `prod` environment.
- Set up Identity, Network, Images (Amazon ECR), and Data (RDS PostgreSQL, Secrets Manager, KMS).
- Set up Messaging & Cache (SNS, SQS, ElastiCache for Valkey).
- Deploy services to Amazon EKS (combined with AWS Fargate) and configure Ingress with ALB + AWS Load Balancer Controller.
- Distribute the frontend via S3 + CloudFront.
- Run end-to-end tests and complete deployment documentation for each phase.

#### Return on Investment

Standardising the infrastructure delivers concrete value:

- **Service isolation and independence:** The database-per-service model and event-driven communication allow each service to develop, deploy, and scale independently.
- **Better fault tolerance:** SQS with dead-letter queues, retry mechanisms, and idempotent processing ensure the system does not lose events when a component fails.
- **Better security and control:** Least Privilege IAM, credentials stored in Secrets Manager, data protected by KMS, and databases not directly exposed to the internet.
- **Reduced server management overhead:** EKS combined with Fargate lets the team focus on workload configuration rather than managing EC2 instances.
- **Consistent deployments:** The same image and per-environment configuration makes the system behave identically on a laptop, in Docker Compose, and on EKS.

---

### 3. Architecture Diagrams

#### Overall Architecture

![Architecture Diagram 1](/fcj-workshop-ridenow/images/5-Workshop/5.1-Workshop-overview/aws_architecture-01.jpg)

The infrastructure architecture is divided into eight layers:

- **Identity:** AWS IAM Roles and Policies manage access control following Least Privilege.
- **Network:** Amazon VPC, Public/Private Subnets, NAT Gateway, and Security Groups separate the public zone from the internal zone.
- **Images:** Each service is packaged as a Docker image and stored in its own ECR Repository.
- **Data:** Amazon RDS PostgreSQL stores relational data; Secrets Manager stores credentials; KMS manages encryption keys.
- **Messaging & Cache:** SNS publishes events, SQS (with dead-letter queues) distributes events to each consumer, and ElastiCache for Valkey serves real-time data.
- **Compute:** Amazon EKS combined with AWS Fargate runs and orchestrates the containers.
- **Ingress:** Application Load Balancer and AWS Load Balancer Controller route inbound traffic to the services.
- **Frontend:** Amazon S3 stores static files, Amazon CloudFront distributes content to users.

#### Deployment Architecture on Amazon EKS

![Architecture Diagram 2](/fcj-workshop-ridenow/images/5-Workshop/5.1-Workshop-overview/aws_architecture-02.jpg)

- Users access the system through the Internet Gateway and the Application Load Balancer (ALB), which routes traffic into services in the `app` namespace of the EKS Cluster.
- Each service (User, Driver, Trip, Payment) runs as a container and connects only to its own Amazon RDS database, placed in a Private Subnet.
- Services communicate asynchronously via Amazon SQS: Trip Service puts messages on the queue; Payment Service reads from it to process payments.
- Payment Service calls the external Payment Provider through the NAT Gateway and Internet Gateway.

#### Architecture Components

| AWS Service | Service Type | Role & Function in the System |
| --- | --- | --- |
| **AWS IAM** | Identity & Access Management | Manages Roles and Policies; grants minimum required permissions to each service. |
| **Amazon VPC** | Networking | Provides a virtual private network with Public/Private Subnets, Route Tables, Internet Gateway, NAT Gateway, and Security Groups. |
| **Amazon ECR** | Container Registry | Stores Docker images for each service; supports versioning and vulnerability scanning. |
| **Amazon RDS PostgreSQL** | Relational Database | AWS-managed relational database; each service owns its own database instance. |
| **AWS Secrets Manager** | Secrets Management | Stores sensitive information such as database connection credentials. |
| **AWS KMS** | Key Management | Manages encryption keys to protect data at rest. |
| **Amazon SNS** | Pub/Sub Messaging | Publishes domain events; each consumer subscribes independently and filters by event type. |
| **Amazon SQS** | Message Queue | Dedicated queue per consumer, with a dead-letter queue for failed messages. |
| **Amazon ElastiCache for Valkey** | In-memory Cache | Stores driver location, GEO index, Pub/Sub channels, location Stream, and driver profile cache-aside. |
| **Amazon EKS** | Container Orchestration | AWS-managed Kubernetes service; deploys and orchestrates services as containers. |
| **AWS Fargate** | Serverless Compute | Runs containers without directly managing EC2 instances. |
| **Application Load Balancer** | Load Balancing | Receives HTTP/HTTPS requests and distributes them to services; managed by the AWS Load Balancer Controller. |
| **Amazon S3** | Object Storage | Stores static frontend files (HTML, CSS, JavaScript). |
| **Amazon CloudFront** | Content Delivery Network (CDN) | Distributes frontend content from S3 to users through global points of presence. |
| **AWS CloudFormation** | Infrastructure as Code | Deploys infrastructure via templates, supporting repeatable and consistent provisioning. |

#### AWS Well-Architected Framework

| Pillar | Applied Solution |
| --- | --- |
| Operational Excellence | CloudFormation (Infrastructure as Code), Flyway schema management, environment-variable-driven configuration, Local-first principle |
| Security | IAM Least Privilege, Secrets Manager, KMS, Private Subnets, Security Groups |
| Reliability | SQS + dead-letter queues, retry, idempotent processing, optimistic locking for trip acceptance, consumer group for the location Stream |
| Performance Efficiency | ElastiCache for Valkey (GEO, cache-aside), asynchronous matching, CloudFront for the frontend |
| Cost Optimization | AWS Fargate (no server management), resource cleanup after the workshop is complete |
| Sustainability | On-demand workloads with Fargate, releasing unused resources after testing |

---

### 4. Timeline & Milestones

| Phase | Key Work Items |
| --- | --- |
| **Phase 1: Research & Design** | - Study the microservices architecture of RideNow, the SNS/SQS event flow, and the role of Valkey.<br>- Design the AWS infrastructure architecture and data flow diagrams. |
| **Phase 2: Local Run & Validation** | - Run the full system with `docker compose` (services, databases, Valkey, LocalStack).<br>- Run the local end-to-end test suite to confirm the system works correctly. |
| **Phase 3: Foundation & Infrastructure** | - Set up IAM and VPC (Public/Private Subnets, NAT Gateway, Security Groups).<br>- Create ECR Repositories and push Docker images.<br>- Provision RDS PostgreSQL, Secrets Manager, and KMS. |
| **Phase 4: Messaging & Cache** | - Create the SNS topic, SQS queues, subscriptions, and dead-letter queues.<br>- Set up ElastiCache for Valkey. |
| **Phase 5: EKS & Ingress** | - Create the EKS Cluster and configure Fargate.<br>- Deploy services using Kubernetes manifests.<br>- Configure the ALB and AWS Load Balancer Controller. |
| **Phase 6: Frontend, Testing & Completion** | - Host the frontend on S3 + CloudFront.<br>- Run comprehensive end-to-end tests.<br>- Clean up resources and complete deployment documentation. |

---

### 5. Estimated Budget

> *Estimates are based on AWS on-demand public pricing for Region `ap-southeast-1`, November 2026.*

System costs are driven primarily by hourly-billed resources: Amazon EKS, NAT Gateway, Application Load Balancer, RDS PostgreSQL, and ElastiCache for Valkey. The budget therefore depends heavily on how long resources are kept running.

| Service | Configuration per Current Architecture | Unit Price | Monthly Cost (720h) | ~60h Workshop Cost |
| --- | --- | --- | --- | --- |
| Amazon EKS | 1 cluster, standard support | $0.10/h | $72.00 | $6.00 |
| AWS Fargate | 7 pods × 0.25 vCPU + 0.5 GB RAM | ~$0.013/h/pod | $65.52 | $5.46 |
| Amazon RDS PostgreSQL | 6 × `db.t4g.micro` Multi-AZ, 20 GiB gp3 | $0.050/h × 6 | $216.00 | $18.00 |
| NAT Gateway | 1 gateway | $0.045/h | $32.40 | $2.70 |
| Application Load Balancer | 1 ALB | ~$0.008/h + LCU | $5.76 | $0.48 |
| Amazon ElastiCache for Valkey | 1 × `cache.t4g.small` | ~$0.034/h | $24.48 | $2.04 |
| Public IPv4 | ~5 addresses (NAT EIP, ALB…) | $0.008/IP/h × 5 | $28.80 | $2.40 |
| Amazon SNS and Amazon SQS | 1 topic, 3 queues + DLQs | Pay per use | ~$1.00 | ~$0.10 |
| Amazon S3 and CloudFront | Frontend storage and distribution | Pay per use | ~$1.00 | ~$0.10 |
| Amazon ECR, Secrets Manager, and KMS | 7 repos, 6 secrets, 1 KMS key | ~$0.40/secret/month | ~$2.90 | ~$2.90 |
| **Total estimate** | | | **~$449.86** | **~$40.18** |

**Three resources to delete immediately after the workshop to stop charges:**
1. **RDS** – accounts for ~48% of total cost; delete right after the Verify step
2. **EKS cluster** – delete workloads first, then the cluster
3. **NAT Gateway** – delete before deleting the VPC

Planned cost optimisation measures:

- Complete the workshop in a single session and perform the **resource cleanup** step at the end to avoid unexpected charges.
- Closely monitor the main cost drivers: EKS, NAT Gateway, ALB, RDS, and ElastiCache.
- Keep only the resources needed; delete or stop unused resources after testing.
- Use CloudFront to reduce load on the frontend origin.

---

### 6. Risk Assessment

#### Risk Matrix

| Risk | Likelihood | Impact |
| --- | --- | --- |
| AWS costs exceeding forecast (EKS, NAT Gateway, ALB, RDS, ElastiCache) | Medium | Medium |
| Pod or container failures | Medium | Medium |
| Database incident | Low | High |
| Sensitive information exposure | Low | Very High |
| Event loss or duplicate processing between services | Medium | High |
| Sudden traffic spike | Medium | Medium |
| Network or IAM misconfiguration preventing service connectivity | Medium | Medium |
| Errors during a new version deployment | Medium | Medium |

#### Contingency and Response Plans

- When costs increase unexpectedly, identify the service responsible and stop or adjust unnecessary resources.
- When a pod or service fails, check pod logs, ALB health check status, and Kubernetes configuration before rolling back or deploying a fix.
- For failed events, inspect the dead-letter queue; processing operations are designed to be idempotent, so they can be safely replayed.
- In the event of a data incident, prioritise data protection, assess the impact, and restore following the backup/restore procedure.
- When signs of credential exposure are detected, revoke or rotate the secret and review related IAM permissions.

---

### 7. Expected Outcomes

After completing the deployment, the system is expected to achieve the following:

- **Technical improvement:** RideNow's Production infrastructure is fully built across eight layers on AWS; services operate on Amazon EKS, communicate asynchronously via SNS/SQS, and handle real-time data via Valkey; the full flow of trip booking, matching, payment, notification, and location tracking works end-to-end.
- **Long-term value:** A reusable infrastructure foundation and deployment process for other microservices systems on AWS; a basis for adding features, increasing the number of services, or improving observability and automation in the future.

---

### 8. References

[1]: [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)

[2]: [The First Cloud Journey](https://cloudjourney.awsfcaj.com/)

[3]: [AWS Documentation](https://docs.aws.amazon.com/)

[4]: [RideNow - Project Source Code](https://github.com/alixblu/RideNow)
