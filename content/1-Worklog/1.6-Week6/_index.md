---
title: "Week 6 Worklog"
date: 2026-11-16
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives:

* Create the EKS cluster on Fargate and get it ready for real traffic.
* Give each workload only the permissions it needs.
* Deploy the seven services and expose them through one load balancer.

| Day | Task | Start Date | Completion Date | Reference Material |
| :-: | :--- | :----------: | :-------------: | :--- |
| 2 | - Create the cluster, its KMS key for encrypting secrets and the three Fargate profiles. <br> - Connect to the cluster and check what runs by default. | 16/11/2026 | 16/11/2026 | [Amazon EKS](https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html) |
| 3 | - Patch the cluster's internal DNS service to run on Fargate. <br> - Create the IAM OIDC identity provider and the IAM roles for service accounts in the ridenow namespace. | 17/11/2026 | 17/11/2026 | [IAM roles for service accounts](https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html) |
| 4 | - Install the controller that provisions an Application Load Balancer from the cluster. <br> - Install the operator that syncs Secrets Manager values into the cluster. <br> - Open the security group rules for the database port 5432 and the cache port 6379. | 18/11/2026 | 18/11/2026 | [Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html) |
| 5 | - Deploy the seven services with their manifests and check the pods. <br> - Fix the pods that stayed Pending or crashed. | 19/11/2026 | 19/11/2026 | |
| 6 | - Create the Ingress, wait for the ALB and run the API test against it. <br> - Write down every command that worked, in order. | 20/11/2026 | 20/11/2026 | |

### Week 6 Achievements:

&emsp;◉ Monday:
<br>&emsp;&emsp;○ Cluster created. The control plane takes about ten minutes and I stared at the screen for most of it.

&emsp;◉ Tuesday:
<br>&emsp;&emsp;○ The cluster's internal DNS service stayed Pending until I patched it for Fargate. This took me half a day to find.

&emsp;◉ Wednesday:
<br>&emsp;&emsp;○ The load balancer controller and the secrets operator are running. I learned that the IAM roles must exist before installing the operators.

&emsp;◉ Thursday:
<br>&emsp;&emsp;○ Pods could not read their database secrets at first. The cause was a missing security group rule and a wrong service account name.

&emsp;◉ Friday:
<br>&emsp;&emsp;○ The API test passed through the ALB. I felt proud, and then immediately thought about the bill and wrote the teardown notes.