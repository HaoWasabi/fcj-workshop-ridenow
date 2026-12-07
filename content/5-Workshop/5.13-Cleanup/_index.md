---
title : "Clean Up: Delete All RideNow Resources"
date : 2024-01-01
weight : 13
chapter : false
pre : " <b> 5.13. </b> "
---

In this section, we delete everything built in 5.3 to 5.11 so that the hourly charges stop. We work in the **reverse order of creation**: a resource can only be deleted after everything that uses it is gone.

Open the AWS console and choose the region **Asia Pacific (Singapore)** `ap-southeast-1` in the top-right corner.

> **Warning:** The EKS Ingress created an **Application Load Balancer** inside your VPC. If it is not deleted (step 2), the VPC and the NAT gateways cannot be deleted, and they keep charging.

## 5.13.1. Delete the resources

### 5.13.1.1. CloudWatch (5.11)

- **CloudWatch > Alarms**: select all `ridenow-prod-*` alarms, then **Actions > Delete**.
- **CloudWatch > Dashboards**: delete the RideNow dashboard.
- **CloudWatch > Logs Insights > Saved queries**: delete the two saved queries.
- **SNS > Topics**: delete `ridenow-prod-alarms` and its email subscription.
- **CloudWatch > Log groups**: delete the log groups under `/aws/eks/ridenow-prod/` (optional, logs cost little).

### 5.13.1.2. EKS and the load balancer (5.8, 5.9)

**1.** Open **EKS > Clusters > `ridenow-prod` > Compute** and delete the three Fargate profiles **one at a time**, waiting for each to finish: `ridenow-prod-observability`, `ridenow-prod-app`, `ridenow-prod-system`.

**2.** Go back to **Clusters**, select `ridenow-prod`, and choose **Delete**. All pods, Ingress and Helm add-ons are removed with the cluster.

**3.** Open **EC2 > Load Balancers** and delete the load balancer created by the Ingress (it has the tag `elbv2.k8s.aws/cluster = ridenow-prod`).

**4.** Open **EC2 > Target Groups** and delete the target groups whose names start with `k8s-`.

**5.** Open **EC2 > Security Groups** and delete the groups whose names start with `k8s-` (created by the load balancer controller).

> If `kubectl` still works, you can run `kubectl delete ingress --all -n ridenow` before step 2. The controller then removes the load balancer for you.

### 5.13.1.3. IAM for EKS (5.8, 5.9)

- **IAM > Roles**: delete the six IRSA roles `ridenow-prod-alb-controller`, `ridenow-prod-external-secrets`, `ridenow-prod-trip-service`, `ridenow-prod-payment-service`, `ridenow-prod-matching-service`, `ridenow-prod-notification-worker`.
- **IAM > Identity providers**: delete the OIDC provider of the cluster.
- **IAM > Policies**: delete `AWSLoadBalancerControllerIAMPolicy`.
- **KMS > Customer managed keys**: select the key with alias `ridenow-prod-eks-secrets`, then **Key actions > Schedule key deletion** (7 days minimum).

### 5.13.1.4. Frontend (5.10)

**1.** **CloudFront > Distributions**: select `RideNow prod frontend`, choose **Disable**, wait until **Last modified** shows a date, then choose **Delete**.

**2.** **CloudFront > Functions**: delete `ridenow-prod-spa-rewrite`. **CloudFront > Origin access**: delete `ridenow-prod-frontend-oac`.

**3.** **S3 > Buckets**: select `ridenow-prod-frontend-<account id>-<region>`, choose **Empty**, then **Delete**.

**4.** **IAM > Roles**: delete `ridenow-prod-frontend-deploy` (only if you created it).

### 5.13.1.5. Messaging and cache (5.7)

- **ElastiCache > Valkey caches**: delete `ridenow-prod-redis`. Then open **Subnet groups** and delete the Valkey subnet group.
- **SNS > Subscriptions**: delete the three subscriptions. Then **Topics**: delete `ridenow-prod-events`.
- **SQS > Queues**: delete `ridenow-prod-matching`, `ridenow-prod-payment`, `ridenow-prod-notifications`, then their three DLQs.

### 5.13.1.6. Database (5.6)

**1.** **RDS > Databases**: delete the six `ridenow-prod-<service>-db` instances. Skip the final snapshot if you do not need one.

**2.** After all six are gone, open **RDS > Subnet groups** and delete the DB subnet group.

**3.** **KMS > Customer managed keys**: schedule the deletion of the key with alias `ridenow-prod-rds`.

### 5.13.1.7. Container images (5.5)

**ECR > Repositories**: select the seven `ridenow/<service>` repositories and choose **Delete** (the images are deleted with them).

### 5.13.1.8. Network (5.4)

Delete in this order:

**1.** **EC2 > Security Groups**: delete the six `ridenow-prod-<service>-service-sg` groups, `ridenow-prod-redis-sg`, then `ridenow-prod-db-sg` and `ridenow-prod-cluster-sg`. If a group is still referenced by another group's rule, remove that rule first.

**2.** **VPC > NAT gateways**: delete both gateways and wait for **Deleted**. Then open **Elastic IPs** and **Release** both addresses.

**3.** **VPC > Route tables**: delete the public route table and the two private route tables.

**4.** **VPC > Subnets**: delete the four subnets.

**5.** **VPC > Internet gateways**: **Detach** the gateway from the VPC, then delete it.

**6.** **VPC > Your VPCs**: delete `ridenow-prod-vpc`.

### 5.13.1.9. Identity (5.3)

**IAM > Roles**: delete the two EKS roles (cluster and Fargate pod execution). **IAM > Policies**: delete the app-access policy and the four messaging policies.

> If a deletion fails with a dependency message, the message names the resource that still uses it. Delete that resource first.

## 5.13.2. Verify

Open each console below and confirm that the list has no RideNow resource:

| Console | What to check |
|---|---|
| EKS > Clusters | No `ridenow-prod` |
| EC2 > Load Balancers | No load balancer |
| VPC > NAT gateways, Elastic IPs | No NAT gateway, no unattached address |
| VPC > Your VPCs | No `ridenow-prod-vpc` |
| RDS > Databases | No `ridenow-prod-*` instance |
| ElastiCache > Valkey caches | No `ridenow-prod-redis` |
| CloudFront, S3 | No RideNow distribution or bucket |

KMS keys scheduled for deletion stay visible for 7 days and cost nothing after the deletion is scheduled. To be sure, open **Billing > Bills** the next day and confirm that no new charges appear.