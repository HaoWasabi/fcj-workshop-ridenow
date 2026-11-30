---
title : "OIDC Identity Provider and IAM Roles for Service Accounts"
date : 2024-01-01
weight : 2
chapter : false
pre : " <b> 5.8.2. </b> "
---

In this section, we will perform the following tasks:

Create an OIDC Identity Provider to establish an authentication mechanism between Kubernetes and AWS IAM.

Create IAM Roles for Service Accounts (IRSA), allowing each Kubernetes Service Account to assume the corresponding IAM Role and access AWS services according to granted permissions.

## Create OIDC Identity Provider for EKS
OIDC (OpenID Connect) Identity Provider allows AWS IAM to authenticate the identity of Kubernetes Service Accounts through OpenID Connect tokens issued by EKS.

This is a necessary step to implement **IAM Roles for Service Accounts (IRSA)**, allowing Pods to use corresponding IAM Roles to access AWS services without storing AWS Access Keys and Secret Keys directly in the application.


First, we need to retrieve the OIDC Issuer URL of the `ridenow-prod` cluster:

- Navigate to **AWS Console → Elastic Kubernetes Service (EKS) → Clusters**.
- Select the `ridenow-prod` cluster in the `ap-southeast-1` region.


![EKS Clusters List](/fcj-workshop-ridenow/images/5-Workshop/5.8-Eks/5.8.2-eks-cluster-list.png)

- In the **Overview** tab, find the **OpenID Connect provider URL** section

![OpenID Connect provider URL in EKS](/fcj-workshop-ridenow/images/5-Workshop/5.8-Eks/5.8.2-eks-oidc-url.png)
The OIDC Issuer URL has the format:

```text
https://oidc.eks.ap-southeast-1.amazonaws.com/id/XXXXXXXXXXXX
```

Copy this URL to use in the next step.


- Navigate to **AWS Console → IAM → Identity providers → Add provider**.

![Identity providers page in IAM](/fcj-workshop-ridenow/images/5-Workshop/5.8-Eks/5.8.2-iam-identity-providers.png)


- Configure the following information:
  - **Provider type:** `OpenID Connect`.
  - **Provider URL:** Paste the OIDC Issuer URL retrieved from the EKS Cluster.
  - **Audience:** `sts.amazonaws.com`.
- Select **Add provider** to create the Identity Provider.

![Configure OIDC Identity Provider](/fcj-workshop-ridenow/images/5-Workshop/5.8-Eks/5.8.2-oidc-provider-config.png)


After successful creation, IAM now has an OIDC Identity Provider corresponding to the EKS Cluster `ridenow-prod`. This provider will be used in the Trust Policy of IAM Roles in the IRSA configuration step.

## Create IAM Roles for Service Accounts (IRSA)


After creating the OIDC Identity Provider, the next step is to create IAM Roles and link them with the corresponding Kubernetes Service Accounts.

Each IAM Role will represent a Service Account and be granted AWS access permissions according to the application's function. In this section, we will create six IAM Roles for AWS Load Balancer Controller, External Secrets, and RideNow services.

**Create IAM Role for AWS Load Balancer Controller**

Navigate to **AWS Console → IAM → Roles → Create role**.

![IAM Roles page](/fcj-workshop-ridenow/images/5-Workshop/5.8-Eks/5.8.2-iam-roles-page.png)


Configure Trusted entity:

- **Trusted entity type:** `Web identity`.
- **Identity provider:** Select the OIDC Provider created in the previous step.
- **Audience:** `sts.amazonaws.com`.

Select **Next**.

![Configure Trusted entity with Web identity](/fcj-workshop-ridenow/images/5-Workshop/5.8-Eks/5.8.2-role-trusted-entity.png)

At the **Add permissions** step, select **Next** to continue.

![Add permissions step for IAM Role](/fcj-workshop-ridenow/images/5-Workshop/5.8-Eks/5.8.2-role-add-permissions.png)


At the Role naming step, configure:

- **Role name:** `ridenow-prod-alb-controller`.
- **Description:** Leave blank.

Select **Create role** to complete.

Note: This Role needs to be attached with a policy containing the necessary permissions for AWS Load Balancer Controller. If the policy has not been created yet, it needs to be added after completing the Role creation.

**Create IAM Role for External Secrets**


Perform the same Role creation steps as above, with the name:

`ridenow-prod-external-secrets`

At the **Add permissions** step, create an Inline Policy to allow External Secrets to read secrets from AWS Secrets Manager.

Select **Add permissions → Create inline policy**, switch to the **JSON** tab and enter the following policy:


![Select Create inline policy](/fcj-workshop-ridenow/images/5-Workshop/5.8-Eks/5.8.2-create-inline-policy.png)
![Enter JSON for inline policy](/fcj-workshop-ridenow/images/5-Workshop/5.8-Eks/5.8.2-inline-policy-json.png)


```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "secretsmanager:GetSecretValue",
        "secretsmanager:DescribeSecret"
      ],
      "Resource": [
        "arn:aws:secretsmanager:ap-southeast-1:<ACCOUNT_ID>:secret:ridenow-prod-*",
        "arn:aws:secretsmanager:ap-southeast-1:<ACCOUNT_ID>:secret:rds!db-*"
      ]
    }
  ]
}
```

Replace `<ACCOUNT_ID>` with your AWS Account ID.

Name the policy and save it. Then complete the Role creation with the name `ridenow-prod-external-secrets`.


**Create IAM Roles for RideNow services**


Next, create IAM Roles for the remaining services. Each Role will be attached to a Kubernetes Service Account and a corresponding Managed Policy.

| Role name | Service Account (`namespace:name`) | Permissions |
|---|---|---|
| `ridenow-prod-trip-service` | `ridenow:trip-service` | `ridenow-prod-trip-service-messaging` |
| `ridenow-prod-payment-service` | `ridenow:payment-service` | `ridenow-prod-payment-service-messaging` |
| `ridenow-prod-matching-service` | `ridenow:matching-service` | `ridenow-prod-matching-service-messaging` |
| `ridenow-prod-notification-worker` | `ridenow:notification-worker` | `ridenow-prod-notification-worker-messaging` |

Repeat the following steps for each Role in the table:

- Navigate to **IAM → Roles → Create role**.
- Select **Trusted entity type:** `Web identity`.
- Select the OIDC Provider created in the previous step.
- Set **Audience:** `sts.amazonaws.com`.
- Select **Next**.
- In the **Add permissions** section, search for and select the corresponding Managed Policy from the table.
- Select **Next**.
- Set **Role name** according to the table, leave **Description** blank.
- Select **Create role**.

After completion, we will have a total of six IAM Roles corresponding to six Service Accounts in the system.

## Update Trust Policy for IAM Roles

After creating the Roles, we need to update the Trust Policy to restrict which Service Accounts are allowed to use the corresponding IAM Role through OIDC.

Perform sequentially for all six Roles:

- Navigate to **IAM → Roles** and find the Role to update.
- Open the **Trust relationships** tab.
- Select **Edit trust policy**.
- Replace the current content with the Trust Policy corresponding to the Role.
- Select **Update policy** to save.

In the Trust Policy, two conditions need to be configured correctly:

- `aud`: Audience must be `sts.amazonaws.com`.
- `sub`: Must match the Kubernetes Service Account in the format `system:serviceaccount:<namespace>:<service-account-name>`.

For example, with the Role `ridenow-prod-trip-service`, the `sub` value must be:

```text
system:serviceaccount:ridenow:trip-service
```

![Select IAM Role to update Trust Policy](/fcj-workshop-ridenow/images/5-Workshop/5.8-Eks/5.8.2-select-role-trust-policy.png)

![Open Trust relationships tab](/fcj-workshop-ridenow/images/5-Workshop/5.8-Eks/5.8.2-trust-relationships-tab.png)
![Select Edit trust policy](/fcj-workshop-ridenow/images/5-Workshop/5.8-Eks/5.8.2-edit-trust-policy.png)
![Update Trust Policy JSON](/fcj-workshop-ridenow/images/5-Workshop/5.8-Eks/5.8.2-update-trust-policy-json.png)


```json


{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::492767006533:oidc-provider/oidc.eks.ap-southeast-1.amazonaws.com/id/86857EC8C51DAED22419908E015A2BA8"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "oidc.eks.ap-southeast-1.amazonaws.com/id/86857EC8C51DAED22419908E015A2BA8:aud": "sts.amazonaws.com",
          "oidc.eks.ap-southeast-1.amazonaws.com/id/86857EC8C51DAED22419908E015A2BA8:sub": "system:serviceaccount:ridenow:trip-service"
        }
      }
    }
  ]
}

```
The remaining Roles also need to change the `sub` accordingly based on the Service Account table above.

Role	sub
alb-controller	system:serviceaccount:kube-system:aws-load-balancer-controller
external-secrets	system:serviceaccount:external-secrets:external-secrets
trip-service	system:serviceaccount:ridenow:trip-service
payment-service	system:serviceaccount:ridenow:payment-service
matching-service	system:serviceaccount:ridenow:matching-service
notification-worker	system:serviceaccount:ridenow:notification-worker

![Trust Policy updated](/fcj-workshop-ridenow/images/5-Workshop/5.8-Eks/5.8.2-trust-policy-updated.png)


**Note:** The OIDC Provider, Audience, and Service Account in the Trust Policy must match exactly. If configured incorrectly, Pods will not be able to use the IAM Role through IRSA.
