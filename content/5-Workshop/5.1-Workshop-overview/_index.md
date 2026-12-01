
---
title : "Introduction: RideNow Architecture on AWS"
date : 2024-01-01
weight : 1
chapter : false
pre : " <b> 5.1. </b> "
---

# 5.1. Introduction – Building a Production Infrastructure for RideNow on AWS

## 5.1.1. Overview

**RideNow** is a cloud-native ride-sharing backend system built as a monorepo of **Spring Boot Microservices**. Passengers request trips, drivers accept and complete them. The business logic is intentionally simple; the focus of the project is the engineering underneath: concurrency handling, distributed messaging, Valkey (Redis protocol), and the deployment path to **Amazon EKS**.

For the services to run in a real environment, the application code alone is not enough — we need a full supporting infrastructure: networking, security, data storage, inter-service communication, and container deployment.

This chapter focuses on the **Production** environment (named `prod`) using the AWS Region **Asia Pacific (Singapore)** – `ap-southeast-1`. Because this is a live operating environment, the infrastructure components must be clearly organized, with access control, data protection, and operational support built in.

> **Local-first principle:** every boundary of the system is first exercised with a local substitute (a PostgreSQL container, a Valkey container, LocalStack for SNS/SQS). The **same application code** is then pointed at a managed AWS service simply by changing environment variables.

**Goals:**

- Build the infrastructure layers required by RideNow using the AWS Management Console.
- Verify each layer after configuration to confirm the resources meet system requirements.
- Deploy the services to Amazon EKS and host the frontend on S3 + CloudFront.
- Clean up all resources at the end to avoid ongoing charges.

## 5.1.2. Application Architecture

### Services

Each service is a standalone Spring Boot application that owns its **own PostgreSQL database**. Services do not read each other's databases directly; they communicate over HTTP or events, and store cross-service identifiers only as UUIDs.

| Service | Port | Role | Highlights |
| --- | --- | --- | --- |
| `user-service` | 8081 | Accounts, user profiles | – |
| `driver-service` | 8080 | Drivers, vehicles, live status | Location and availability stored in Valkey; profile reads use cache-aside |
| `trip-service` | 8082 | Trip lifecycle (state machine) | Optimistic locking ensures only one driver can accept a trip; synchronous payment authorisation before trip creation |
| `payment-service` | 8083 | Payments | Idempotent authorize → capture/release |
| `matching-service` | 8085 | Passenger–driver matching | Asynchronous processing; nearby driver search via Redis GEO; internal service |
| `notification-worker` | 8084 | Notification inbox | Consumes SQS with retry and dead-letter queue |
| `realtime-gateway` | 8086 | Live location tracking | Streams driver location to passengers via SSE; no database |

### Two main distributed boundaries

**1. Synchronous when an immediate response is needed, asynchronous everywhere else.**
When a trip's state changes, the service publishes an event to an **SNS topic**. Each consumer has its own subscription filtered by event type, and receives events through its own **SQS queue** (with a dead-letter queue):

- `trip.requested` → matching-service
- `trip.completed`, `trip.cancelled` → payment-service
- all events → notification-worker

**2. Valkey handles multiple roles.**
On the cloud, ElastiCache for Valkey is used for five purposes: storing driver location and status, a **GEO** index for nearest-driver lookups, **Pub/Sub** for live tracking, a driver location **Stream** (matching-service reads via a consumer group so it catches up after a pod restart), and **cache-aside** for driver profiles.

## 5.1.3. Infrastructure Architecture

### Overall Architecture

![AWS Architecture 01](/fcj-workshop-ridenow/images/5-Workshop/5.1-Workshop-overview/aws_architecture-01.jpg)

**Figure 1: Overall infrastructure architecture of the RideNow project**

To deploy a Microservices system on AWS, multiple services must work together. The infrastructure is divided into **eight layers**, each with a distinct role that connects to the others.

| # | Layer | AWS Services | Role |
| --- | --- | --- | --- |
| 1 | Identity | IAM Roles, IAM Policies | Least-privilege access control |
| 2 | Network | VPC, Subnets, NAT Gateway, Security Groups | Isolates public and private zones |
| 3 | Images | Amazon ECR | Stores Docker images for each service |
| 4 | Data | RDS PostgreSQL, Secrets Manager, KMS | Stores and protects data |
| 5 | Messaging & Cache | SNS, SQS, ElastiCache for Valkey | Asynchronous communication and caching |
| 6 | Compute | Amazon EKS, AWS Fargate | Runs and orchestrates containers |
| 7 | Ingress | Application Load Balancer, AWS Load Balancer Controller | Routes inbound traffic |
| 8 | Frontend | Amazon S3, Amazon CloudFront | Hosts and distributes the UI |

### Layer 1 – Identity: access management

AWS IAM defines which resources or services are permitted to perform specific actions on AWS. For example, a service that only needs to read from SQS is granted only SQS-related permissions rather than account-wide admin rights. This follows the **Least Privilege** principle: each component receives only the minimum permissions it needs.

### Layer 2 – Network: network infrastructure

Amazon VPC provides an isolated network environment for all resources. Subnets divide the network into **Public Subnets** and **Private Subnets**. NAT Gateway lets resources in Private Subnets initiate outbound internet traffic without accepting inbound connections from outside. Security Groups act as traffic filters, controlling inbound and outbound connections for each resource. Together, these components separate the public zone from the internal zone and restrict unnecessary access.

### Layer 3 – Images: container image management

Each microservice is packaged as a Docker image and stored in its own ECR repository — for example `ridenow/user-service` and `ridenow/driver-service`. Beyond storage, Amazon ECR supports versioning, access control, encryption, and vulnerability scanning, giving you a centralised, managed location for images before they are deployed to EKS.

### Layer 4 – Data: data storage and protection

Amazon RDS PostgreSQL provides a relational database managed by AWS. AWS Secrets Manager stores sensitive information such as database credentials, and AWS KMS manages encryption keys to protect data at rest. This keeps the databases separate from the application services and ensures critical information is properly protected.

### Layer 5 – Messaging & Cache: messaging and caching

SNS supports a Publish/Subscribe model to distribute a single event to multiple subscribers. SQS provides queues for asynchronous inter-service communication, reducing direct coupling. ElastiCache for Valkey provides a high-speed cache for frequently accessed data. These services are well suited to a microservices architecture because services exchange data and process work through messages rather than always calling each other directly.

### Layer 6 – Compute: application runtime

Amazon EKS is a managed Kubernetes service from AWS used to deploy and orchestrate containerised applications. AWS Fargate lets you run containers without managing the underlying EC2 instances, so the team can focus on configuring and operating workloads rather than managing servers.

### Layer 7 – Ingress: traffic management

The Application Load Balancer receives and distributes HTTP/HTTPS requests to the appropriate application components. The AWS Load Balancer Controller manages Load Balancer resources based on Kubernetes configuration, so inbound traffic is routed to the correct RideNow service.

### Layer 8 – Frontend: UI delivery

Amazon S3 stores the static files of the frontend (HTML, CSS, JavaScript). Amazon CloudFront is a CDN service that distributes content through points of presence worldwide. Combining S3 and CloudFront creates a frontend hosting and delivery setup suited to a cloud environment.

## 5.1.4. Deployment Architecture on Amazon EKS

Having covered the infrastructure layers, the diagram below shows how they combine to run RideNow on Amazon EKS inside AWS Cloud. The diagram focuses on the four core services: **User**, **Driver**, **Trip**, and **Payment**.

![RideNow Deployment Architecture on Amazon EKS](/fcj-workshop-ridenow/images/5-Workshop/5.1-Workshop-overview/aws_architecture-02.jpg)

**Figure 2: RideNow deployment architecture on Amazon EKS**

### Components in the diagram

| Component | Role |
| --- | --- |
| **Internet Gateway** | The gateway between the VPC and the internet, allowing inbound and outbound traffic |
| **Application Load Balancer** | Receives requests from users and routes them to services inside the EKS cluster |
| **EKS Cluster – namespace `app`** | Runs services as containers; the `app` namespace groups all application workloads into one logical unit |
| **User, Driver, Trip, Payment Service** | Four services packaged as containers and deployed in the `app` namespace |
| **Amazon RDS (User DB, Driver DB, Trip DB, Payment DB)** | Each service owns its own database, placed in a Private Subnet |
| **Amazon SQS** | Message queues for asynchronous inter-service communication |
| **NAT Gateway** | Lets resources in the private network initiate outbound internet connections without accepting inbound connections from outside |
| **Payment Provider** | External payment service provider outside AWS |

### Main traffic flows

1. **User request flow:** requests travel from the internet through the Internet Gateway to the Application Load Balancer, which routes them to services in the `app` namespace of the EKS Cluster.
2. **Data flow:** each service connects only to its own RDS database. The databases sit in a Private Subnet and accept no direct connections from the internet.
3. **Asynchronous flow via SQS:** Trip Service puts messages into an SQS queue; Payment Service reads from that queue to process payments, so the two services are not directly coupled. User Service and Driver Service also put messages into their respective SQS queues.
4. **Outbound call flow:** when a payment is needed, Payment Service calls the Payment Provider through the NAT Gateway and Internet Gateway (shown as a dashed line in the diagram).

### Notable design decisions

- **Database per service:** each service has its own database, allowing independent development and deployment without schema coupling.
- **Asynchronous communication:** SQS decouples services, reduces direct dependencies, and improves fault tolerance.
- **Network zone separation:** databases live in Private Subnets, outbound traffic goes through the NAT Gateway, and inbound traffic enters only through the Application Load Balancer.
- **Namespace-based workload grouping:** the `app` namespace makes it easier to manage, control access to, and monitor RideNow services.

> **Note:** the diagram above is simplified to highlight the core deployment flow. Other system components — SNS, ElastiCache for Valkey, matching-service, notification-worker, and realtime-gateway — are described in section 5.1.2 and will be deployed in the corresponding sections of this chapter.

## 5.1.5. Dependencies Between Infrastructure Layers

The layers do not operate independently — they depend on each other. Configuring one layer may require resources or values created in a previous layer, so deployment must follow a logical order:

1. **Identity and Network** are the foundation: all other resources need a VPC, subnets, and appropriate IAM permissions.
2. **Images and Data** prepare the application's raw materials: Docker images in ECR and databases in RDS (along with Secrets Manager and KMS).
3. **Messaging & Cache** provides the communication channels: SNS/SQS for events, Valkey for real-time data.
4. **Compute and Ingress** run the application: EKS workloads pull images from ECR and connect to RDS, SNS/SQS, and ElastiCache; the ALB routes user requests to each service.
5. **Frontend** completes the system: UI files are stored in S3 and distributed via CloudFront.

This is why the chapter is split into separate sections rather than creating all resources at once.

## 5.1.6. Preparation and Cost Notes

- An AWS account with permission to create resources across the eight layers above is required.
- Environment: `prod`, Region `ap-southeast-1` (Singapore).
- Some resources (EKS, NAT Gateway, RDS, ElastiCache) are billed by the hour. It is recommended to complete the workshop in one continuous session and perform the **resource cleanup** step at the end of the chapter.
