---
title: "Week 6 Worklog"
date: 2026-11-16
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives:

* I create the Amazon EKS cluster on Fargate and prepare it for the RideNow workloads.
* I scope each workload's AWS permissions to the service account that needs them.
* I deploy the seven services and check that requests reach them through an Application Load Balancer.

| Day | Task | Start Date | Completion Date | Reference Material |
| :-: | :--- | :----------: | :-------------: | :--- |
| 2 | - I create the Amazon EKS cluster, a KMS key for cluster secrets and all three Fargate profiles. <br> - I check the cluster's default workloads. | 23/11/2026 | 23/11/2026 | [Amazon EKS](https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html) |
| 3 | - I configure the cluster's internal DNS workload to run on Fargate. <br> - I create the IAM OIDC identity provider and scope IAM roles for service accounts to the `ridenow` namespace. | 24/11/2026 | 24/11/2026 | [IAM roles for service accounts](https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html) |
| 4 | - I configure the cluster add-ons to sync AWS Secrets Manager values and provision an Application Load Balancer. <br> - I open security-group access only for Amazon RDS on port 5432 and ElastiCache for Valkey on port 6379. | 25/11/2026 | 25/11/2026 | [AWS Secrets Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html) <br> [Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html) |
| 5 | - I deploy the seven services to Amazon EKS and check their workloads. <br> - I fix workloads that remain Pending or restart. | 26/11/2026 | 26/11/2026 | [Amazon EKS](https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html) |
| 6 | - I configure an Ingress for each service and check that its Application Load Balancer routes requests correctly. <br> - I run the API test and record the working deployment steps. | 27/11/2026 | 27/11/2026 | [Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html) |

### Week 6 Achievements:

&emsp;◉ Monday:
<br>&emsp;&emsp;○ I created the cluster, its KMS key and three Fargate profiles. The control plane took about ten minutes.

&emsp;◉ Tuesday:
<br>&emsp;&emsp;○ I adjusted the internal DNS workload for Fargate, then created the IAM OIDC identity provider and scoped the service-account roles to `ridenow`.

&emsp;◉ Wednesday:
<br>&emsp;&emsp;○ I configured the add-ons to sync AWS Secrets Manager values and create an Application Load Balancer. I also limited database and cache access to the required ports.

&emsp;◉ Thursday:
<br>&emsp;&emsp;○ I deployed the seven services and fixed workloads that stayed Pending or restarted. One service account name did not match its IAM role.

&emsp;◉ Friday:
<br>&emsp;&emsp;○ I checked the service Ingresses and confirmed the API test passed through the Application Load Balancer. I recorded the deployment steps for the workshop.