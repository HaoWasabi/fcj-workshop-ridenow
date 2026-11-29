---
title : "KMS key, EKS cluster, Fargate profiles"
date : 2024-01-01
weight : 1
chapter : false
pre : " <b> 5.8.1. </b> "
---


In this section, we will create and configure the necessary AWS resources for EKS, including KMS Key, EKS Cluster, IAM Roles for Service Accounts (IRSA), and Fargate Profiles.

## 5.8.1 Create KMS key
AWS Key Management Service (AWS KMS) is AWS's encryption key management service. In EKS, KMS is used to encrypt Kubernetes Secrets, helping protect sensitive information such as credentials, tokens, and passwords stored in the cluster.

Access Key Management Service in the AWS Console.

![Access Key Management Service in AWS Console](/fcj-workshop-ridenow/images/5-Workshop/5.8-Eks/5.8.1-kms-console.png)

This is the interface for managing KMS Keys in AWS.

![KMS Keys management interface](/fcj-workshop-ridenow/images/5-Workshop/5.8-Eks/5.8.1-kms-keys-list.png)

We will create a new KMS Key with the following settings:

| Setting | Value |
|---|---|
| Key type | `Symmetric` |
| Key usage | `Encrypt and decrypt` |
| Alias | `Alias ridenow-prod-eks-secrets` |
| Description | `ridenow-prod EKS secrets encryption key` |


![Select Key type as Symmetric](/fcj-workshop-ridenow/images/5-Workshop/5.8-Eks/5.8.1-kms-key-type.png)

![Select Key usage as Encrypt and decrypt](/fcj-workshop-ridenow/images/5-Workshop/5.8-Eks/5.8.1-kms-key-usage.png)

![Enter Alias for KMS key](/fcj-workshop-ridenow/images/5-Workshop/5.8-Eks/5.8.1-kms-alias.png)

![Configure Key administrators](/fcj-workshop-ridenow/images/5-Workshop/5.8-Eks/5.8.1-kms-key-admins.png)

![Configure Key usage permissions](/fcj-workshop-ridenow/images/5-Workshop/5.8-Eks/5.8.1-kms-key-users.png)

![Review and create KMS key](/fcj-workshop-ridenow/images/5-Workshop/5.8-Eks/5.8.1-kms-review.png)

After creating the Key, we need to configure the Key Policy to define which IAM Principals are allowed to use and manage the KMS Key.

Use the following JSON policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowAccountAdmin",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::<ACCOUNT_ID>:root"
      },
      "Action": "kms:*",
      "Resource": "*"
    }
  ]
}
```

This policy grants KMS Key management at the account level. IAM Users and Roles still need appropriate IAM permissions to perform corresponding operations.


![Edit Key Policy](/fcj-workshop-ridenow/images/5-Workshop/5.8-Eks/5.8.1-kms-edit-policy.png)

![Update Key Policy JSON](/fcj-workshop-ridenow/images/5-Workshop/5.8-Eks/5.8.1-kms-policy-json.png)

![Save Key Policy changes](/fcj-workshop-ridenow/images/5-Workshop/5.8-Eks/5.8.1-kms-save-policy.png)

Next, enable Automatic Key Rotation for the KMS Key.

This feature allows AWS to automatically create new cryptographic key material versions periodically, helping reduce risk when using an encryption key for a long period.

Key rotation does not affect the ability to decrypt data encrypted with older key versions. AWS KMS still retains the necessary key material versions to decrypt previous data.

Enable Automatic Key Rotation in the KMS Key configuration section.

![Access Key rotation tab](/fcj-workshop-ridenow/images/5-Workshop/5.8-Eks/5.8.1-kms-rotation-tab.png)

![Edit Key rotation configuration](/fcj-workshop-ridenow/images/5-Workshop/5.8-Eks/5.8.1-kms-edit-rotation.png)

![Enable Automatic key rotation](/fcj-workshop-ridenow/images/5-Workshop/5.8-Eks/5.8.1-kms-enable-rotation.png)

![Confirm Key rotation is enabled](/fcj-workshop-ridenow/images/5-Workshop/5.8-Eks/5.8.1-kms-rotation-enabled.png)

## 5.8.2 Create EKS Cluster

Amazon Elastic Kubernetes Service (Amazon EKS) is a managed Kubernetes service by AWS. EKS is responsible for managing the Kubernetes Control Plane, including the API Server, Scheduler, and Kubernetes orchestration components.

In this section, we will create an EKS Cluster named ridenow-prod, using Kubernetes version 1.34, deployed on Private Subnets, and using AWS KMS to encrypt Kubernetes Secrets.

Access Amazon Elastic Kubernetes Service (EKS) in the AWS Console and select Create Cluster.

![Access Amazon EKS Console](/fcj-workshop-ridenow/images/5-Workshop/5.8-Eks/5.8.1-eks-console.png)


Configure the following settings:

- **Configuration options:** Select `Custom configuration`.
- **Use EKS Auto Mode:** Disable.

We use Custom configuration to manage the Cluster configuration ourselves and choose how to deploy Compute through Fargate Profiles in the next step. Therefore, we do not use EKS Auto Mode.

Next, configure the Cluster information:

| Setting | Value |
|---|---|
| Name | `ridenow-prod` |
| Cluster IAM role | `ridenow-prod-eks-cluster-role` |

**Cluster IAM role** is the IAM Role that allows EKS Control Plane to call necessary AWS APIs to manage resources and operate the Cluster.

![Configure Cluster name and IAM role](/fcj-workshop-ridenow/images/5-Workshop/5.8-Eks/5.8.1-eks-name-role.png)

Configure the following settings:

| Setting | Value |
|---|---|
| Kubernetes version | `1.34` |
| Upgrade policy | `Standard` |

![Select Kubernetes version and Upgrade policy](/fcj-workshop-ridenow/images/5-Workshop/5.8-Eks/5.8.1-eks-k8s-version.png)


Next, configure access and encryption:

- **Bootstrap cluster administrator access:** Keep `Allow cluster administrator access`.
- **Cluster authentication mode:** Keep `EKS API and ConfigMap`.
- **Turn on envelope encryption of Kubernetes secrets using KMS:** Enable.
- **KMS key:** Select alias `ridenow-prod-eks-secrets`.

After completion, select **Next**.

![Configure Authentication and Encryption with KMS](/fcj-workshop-ridenow/images/5-Workshop/5.8-Eks/5.8.1-eks-auth-encryption.png)


Networking determines how the EKS Cluster connects to the VPC, Subnets, and sources that can access the Kubernetes API Server.

Configure the following settings:

| Setting | Value |
|---|---|
| VPC | `ridenow-prod-vpc` |
| Subnets | `ridenow-prod-private-1`, `ridenow-prod-private-2` |
| Security groups | `ridenow-prod-cluster-sg` |
| Cluster IP address family | `IPv4` |

In the **Subnets** section, deselect all Subnets except:

- `ridenow-prod-private-1`
- `ridenow-prod-private-2`

![Select VPC, Subnets and Security groups](/fcj-workshop-ridenow/images/5-Workshop/5.8-Eks/5.8.1-eks-networking.png)

Next, configure **Cluster endpoint access**:

| Setting | Value |
|---|---|
| Cluster endpoint access | `Public and private` |
| Public access source allowlist | `0.0.0.0/0` |

Expand **Advanced settings** and keep **Public access source allowlist** at `0.0.0.0/0`.

After completion, select **Next**.

![Configure Cluster endpoint access](/fcj-workshop-ridenow/images/5-Workshop/5.8-Eks/5.8.1-eks-endpoint-access.png)



**Control Plane Logging** allows EKS to send Kubernetes Control Plane activity logs to Amazon CloudWatch Logs.

In the **Configure observability** section, disable all Control Plane Logs types.

In this Lab environment, we disable these logs to avoid unnecessary CloudWatch Logs costs.

Then, select **Next**.

![Disable Control Plane Logging](/fcj-workshop-ridenow/images/5-Workshop/5.8-Eks/5.8.1-eks-logging.png)


EKS Add-ons are extension components that help the Kubernetes Cluster perform basic functions such as DNS management, networking, and network proxy.

In the **Select add-ons** section, keep the following Add-ons selected:

- `kube-proxy`
- `CoreDNS`
- `Amazon VPC CNI`

**Explanation:**

- **kube-proxy:** Manages networking rules to support communication between Kubernetes Services and Pods.
- **CoreDNS:** Provides internal DNS service for the Kubernetes Cluster, allowing Pods and Services to resolve domain names.
- **Amazon VPC CNI:** Allows Kubernetes Pods to use IP addresses from the VPC and communicate with AWS resources through the VPC network.

These are important components for the Cluster to operate Kubernetes Workloads.

After completion, select **Next**.

![Select EKS Add-ons](/fcj-workshop-ridenow/images/5-Workshop/5.8-Eks/5.8.1-eks-addons.png)


In the **Configure selected add-ons settings** section, keep the default configurations for all three Add-ons.

Select **Next** to continue.

![Configure settings for Add-ons](/fcj-workshop-ridenow/images/5-Workshop/5.8-Eks/5.8.1-eks-addons-settings.png)

Review all the configured settings. If the parameters are correct, select **Create** to start creating the EKS Cluster.

![Review and Create EKS Cluster](/fcj-workshop-ridenow/images/5-Workshop/5.8-Eks/5.8.1-eks-review-create.png)

AWS will proceed to create the necessary resources for the Kubernetes Control Plane and configure related components.

![EKS Cluster is being created](/fcj-workshop-ridenow/images/5-Workshop/5.8-Eks/5.8.1-eks-creating.png)
![EKS Cluster creation process](/fcj-workshop-ridenow/images/5-Workshop/5.8-Eks/5.8.1-eks-creating-progress.png)

The creation process typically takes about 10–15 minutes. Wait until the **Status** changes to `Active`.

![EKS Cluster in Active status](/fcj-workshop-ridenow/images/5-Workshop/5.8-Eks/5.8.1-eks-active.png)


Once the Cluster has `Active` status, we have completed the EKS Control Plane initialization.

## 5.8.3 Create Fargate profile

Amazon EKS Fargate is a service that allows running Kubernetes Pods on AWS Fargate without having to manage EC2 Worker Nodes yourself.

**Fargate Profile** defines which Kubernetes Pods will be deployed on Fargate through Namespace and Labels Selector.


In this Workshop, we will create 3 Fargate Profiles to organize Pods by purpose:

| Fargate Profile | Namespace | Purpose |
|---|---|---|
| `ridenow-prod-system` | `kube-system`, `external-secrets` | Run System Pods and External Secrets |
| `ridenow-prod-app` | `ridenow` | Run RideNow Application Pods |
| `ridenow-prod-observability` | `aws-observability` | Run Observability Pods |



First, we will create a Fargate Profile for system components and External Secrets.

Navigate to:

**EKS → Clusters → `ridenow-prod` → Compute → Fargate profiles → Add Fargate profile**.

![Access Compute tab in EKS Cluster](/fcj-workshop-ridenow/images/5-Workshop/5.8-Eks/5.8.1-eks-compute-tab.png)

![Select Add Fargate profile](/fcj-workshop-ridenow/images/5-Workshop/5.8-Eks/5.8.1-fargate-add.png)

![Fargate profile creation page](/fcj-workshop-ridenow/images/5-Workshop/5.8-Eks/5.8.1-fargate-create-page.png)


Configure the following settings:

| Setting | Value |
|---|---|
| Name | `ridenow-prod-system` |
| Pod execution role | `ridenow-prod-eks-fargate-pod-execution-role` |
| Subnets | `ridenow-prod-private-1`, `ridenow-prod-private-2` |


After completion, select **Next**.

![Configure system Fargate profile](/fcj-workshop-ridenow/images/5-Workshop/5.8-Eks/5.8.1-fargate-system-config.png)


Next, configure **Pod selectors**.

We will add two Selectors:

| Namespace | Match labels |
|---|---|
| `kube-system` | Leave empty |
| `external-secrets` | Leave empty |

Select **Add selector** to add the `external-secrets` Namespace, then select **Next**.


![Configure Pod selectors for system profile](/fcj-workshop-ridenow/images/5-Workshop/5.8-Eks/5.8.1-fargate-system-selectors.png)

Select **Create** to create the Fargate Profile.

![Review and Create Fargate profile](/fcj-workshop-ridenow/images/5-Workshop/5.8-Eks/5.8.1-fargate-system-review.png)


Wait about 1–2 minutes until the **Status** changes to `Active`.

Only proceed to create the next Fargate Profile after the current Profile has reached `Active` status.

![Fargate profile in Active status](/fcj-workshop-ridenow/images/5-Workshop/5.8-Eks/5.8.1-fargate-system-active.png)

**Create Fargate Profile `ridenow-prod-app`**

This Fargate Profile is for the RideNow system Application Pods.

Perform the same steps as above and configure the following settings:

| Setting | Value |
|---|---|
| Name | `ridenow-prod-app` |
| Pod execution role | `ridenow-prod-eks-fargate-pod-execution-role` |
| Subnets | `ridenow-prod-private-1`, `ridenow-prod-private-2` |

In the **Pod selectors** section, configure:

| Namespace | Match labels |
|---|---|
| `ridenow` | Leave empty |

Select **Next** and **Create** to complete.


**Create Fargate Profile `ridenow-prod-observability`**

The final Fargate Profile is for Observability components.

Perform the same steps and configure the following settings:

| Setting | Value |
|---|---|
| Name | `ridenow-prod-observability` |
| Pod execution role | `ridenow-prod-eks-fargate-pod-execution-role` |
| Subnets | `ridenow-prod-private-1`, `ridenow-prod-private-2` |

In the **Pod selectors** section, configure:

| Namespace | Match labels |
|---|---|
| `aws-observability` | Leave empty |

The `aws-observability` Namespace is used for components related to Observability configuration and data collection in the EKS environment.

Select **Next** and **Create** to complete.
