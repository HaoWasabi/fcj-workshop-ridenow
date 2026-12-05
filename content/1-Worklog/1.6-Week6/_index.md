---
title: "Week 6 Worklog"
date: 2026-11-16
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives:

* Prepare an Amazon EKS cluster on AWS Fargate for the RideNow services.
* Grant each workload only the AWS permissions its service account needs.
* Deploy the seven services and check their routes through an Application Load Balancer.

| Day | Task | Start Date | Completion Date | Reference Material |
| :-: | :--- | :----------: | :-------------: | :--- |
| 2 | - Create the Amazon EKS cluster, its AWS KMS key for secret encryption and three Fargate profiles. <br> - Check that the cluster is ready for the RideNow workloads. | 23/11/2026 | 23/11/2026 | [Amazon EKS](https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html) <br> [AWS KMS](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html) |
| 3 | - Set the cluster's internal DNS workload to run on AWS Fargate. <br> - Create an IAM OIDC identity provider and scope IAM roles for service accounts to the `ridenow` namespace. | 24/11/2026 | 24/11/2026 | [IAM roles for service accounts](https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html) |
| 4 | - Configure workload access to values in AWS Secrets Manager and set up request routing through an Application Load Balancer. <br> - Allow Amazon RDS traffic on port 5432 and ElastiCache for Valkey traffic on port 6379 in the security groups. | 25/11/2026 | 25/11/2026 | [AWS Secrets Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html) <br> [Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html) <br> [Amazon RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Overview.RDSSecurityGroups.html) <br> [ElastiCache for Valkey](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/WhatIs.html) |
| 5 | - Deploy the seven services to Amazon EKS and check that their workloads become ready. <br> - Investigate and fix workloads that stay Pending or restart. | 26/11/2026 | 26/11/2026 | [Amazon EKS](https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html) |
| 6 | - Configure an Ingress for each service and check that the Application Load Balancer routes requests correctly. <br> - Run the API test and record the deployment steps that worked. | 27/11/2026 | 27/11/2026 | [Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html) |

### Week 6 Achievements:

&emsp;◉ Monday:
<br>&emsp;&emsp;○ Created the Amazon EKS cluster, its AWS KMS key and three Fargate profiles. The control plane took about ten minutes to become ready.

&emsp;◉ Tuesday:
<br>&emsp;&emsp;○ Moved the cluster's internal DNS workload to AWS Fargate. The IAM OIDC identity provider was then created, and the service-account roles were scoped to `ridenow`.

&emsp;◉ Wednesday:
<br>&emsp;&emsp;○ Set up workload access to AWS Secrets Manager and configured request routing through an Application Load Balancer. Database and cache traffic was limited to the required ports.

&emsp;◉ Thursday:
<br>&emsp;&emsp;○ Deployed the seven services and fixed workloads that stayed Pending or restarted. One service account name did not match its IAM role.

&emsp;◉ Friday:
<br>&emsp;&emsp;○ Checked each service's Ingress and confirmed the API test passed through the Application Load Balancer. The working deployment steps were recorded for the workshop.