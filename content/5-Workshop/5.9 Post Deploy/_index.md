---
title : "Post Deploy: Cluster Add-ons, Secrets and Workloads"
date : 2024-01-01
weight : 4
chapter : false
pre : " <b> 5.9. </b> "
---


## Post-deploy steps

### 5.9.1. Verify AWS Login and Configure Kubeconfig

#### Verify AWS login
```bash

aws sts get-caller-identity
```
![AWS caller identity verification result](/fcj-workshop-ridenow/images/5-Workshop/5.9-PostDeploy/5.9-aws-caller-identity.png)

#### Configure Kubeconfig
```bash
aws eks update-kubeconfig --name ridenow-prod --region ap-southeast-1

kubectl get svc kubernetes
```

![Successfully connected to Kubernetes cluster](/fcj-workshop-ridenow/images/5-Workshop/5.9-PostDeploy/5.9-kubectl-connect.png)

You are now connected to Kubernetes.

### 5.9.2. Configure CoreDNS on Fargate

CoreDNS is the internal DNS server for Kubernetes. It helps Pods find each other through Service names, for example backend.default.svc.cluster.local.

![CoreDNS deployment in kube-system](/fcj-workshop-ridenow/images/5-Workshop/5.9-PostDeploy/5.9-coredns-deployment.png)

The goal of this CoreDNS on Fargate step is to migrate CoreDNS Pods from running on EC2 to running on AWS Fargate.

#### Check and remove EC2 compute type annotation

```bash

if kubectl get deployment coredns -n kube-system \
     -o jsonpath='{.spec.template.metadata.annotations}' | grep -q compute-type; then
  kubectl patch deployment coredns -n kube-system --type=json \
    -p='[{"op":"remove","path":"/spec/template/metadata/annotations/eks.amazonaws.com~1compute-type"}]'
fi

kubectl rollout restart deployment coredns -n kube-system
kubectl rollout status  deployment coredns -n kube-system

```

![Restart CoreDNS deployment](/fcj-workshop-ridenow/images/5-Workshop/5.9-PostDeploy/5.9-coredns-restart.png)

![CoreDNS Pods running on Fargate](/fcj-workshop-ridenow/images/5-Workshop/5.9-PostDeploy/5.9-coredns-fargate.png)

### 5.9.3. Install AWS Load Balancer Controller

Install AWS Load Balancer Controller into EKS so Kubernetes can automatically create and manage AWS Application Load Balancer (ALB).

AWS Load Balancer Controller is a Kubernetes Controller that runs inside Amazon EKS, responsible for automatically creating, configuring, and managing AWS Load Balancers based on Kubernetes resources such as Ingress and Service.

In simple terms: It is the bridge between Kubernetes and AWS Load Balancing.

This is a CLI exception: the controller is released as a Helm chart, and the policy file depends on the chart version. Install the controller using Helm, with the role ARN and VPC id from Set variables:


#### Install the controller using Helm
```bash
helm repo add eks https://aws.github.io/eks-charts && helm repo update
```
![Add Helm repo for AWS Load Balancer Controller](/fcj-workshop-ridenow/images/5-Workshop/5.9-PostDeploy/5.9-helm-add-repo.png)
```bash
helm install aws-load-balancer-controller eks/aws-load-balancer-controller \
  -n kube-system \
  --set clusterName="ridenow-prod" \
  --set serviceAccount.create=true \
  --set serviceAccount.name=aws-load-balancer-controller \
  --set "serviceAccount.annotations.eks\.amazonaws\.com/role-arn=arn:aws:iam::492767006533:role/ridenow-prod-alb-controller" \
  --set region="ap-southeast-1" \
  --set vpcId="vpc-07fb2f19095f49f95"
```

Information	Value	Where to get

Cluster Name	ridenow-prod	EKS → Clusters

AWS Account ID	492767006533	AWS Console → Account ID

IAM Role ARN	Role ARN	IAM → Roles → ridenow-prod-alb-controller

Region	ap-southeast-1	Region in AWS Console

VPC ID	vpc-07fb2f19095f49f95	VPC → Your VPCs

![Install AWS Load Balancer Controller using Helm](/fcj-workshop-ridenow/images/5-Workshop/5.9-PostDeploy/5.9-alb-controller-install.png)

You have now installed the Controller using Helm, but the Controller needs permissions to call AWS APIs to create and manage Application Load Balancer (ALB), Target Groups, Listeners and related resources.

If permissions are missing, the Controller may log AccessDenied and Ingress will not be assigned an ALB address.

```bash
helm list -n kube-system
```
Controller Version	v3.7.0

```bash
mkdir -p .tmp

CONTROLLER_VERSION="v3.7.0"

echo "controller version: $CONTROLLER_VERSION"

curl -fsSL -o .tmp/alb-controller-iam-policy.json \
  "https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/${CONTROLLER_VERSION}/docs/install/iam_policy.json"
```


Expected result: one line `controller version: v...` and the file `.tmp/alb-controller-iam-policy.json`.

![Download IAM policy for ALB Controller](/fcj-workshop-ridenow/images/5-Workshop/5.9-PostDeploy/5.9-download-iam-policy.png)

#### Create and attach policy in IAM console

1. Go to **IAM -> Policies -> Create policy -> JSON** tab. Paste the content of `.tmp/alb-controller-iam-policy.json`.
![IAM Policies page](/fcj-workshop-ridenow/images/5-Workshop/5.9-PostDeploy/5.9-iam-policies-page.png)
![Select Create policy](/fcj-workshop-ridenow/images/5-Workshop/5.9-PostDeploy/5.9-create-policy-button.png)
![Paste JSON policy for ALB Controller](/fcj-workshop-ridenow/images/5-Workshop/5.9-PostDeploy/5.9-paste-policy-json.png)

2. Name the policy `AWSLoadBalancerControllerIAMPolicy`, then create it.
![Name the policy](/fcj-workshop-ridenow/images/5-Workshop/5.9-PostDeploy/5.9-name-policy.png)
![Review and create policy](/fcj-workshop-ridenow/images/5-Workshop/5.9-PostDeploy/5.9-review-create-policy.png)
3. Go to **IAM -> Roles -> `ridenow-prod-alb-controller` -> Add permissions -> Attach policies**.

![Select Add permissions for Role](/fcj-workshop-ridenow/images/5-Workshop/5.9-PostDeploy/5.9-role-add-permissions.png)
![Select Attach policies](/fcj-workshop-ridenow/images/5-Workshop/5.9-PostDeploy/5.9-attach-policies.png)

4. Select `AWSLoadBalancerControllerIAMPolicy`, then choose **Add permissions**.
![Select AWSLoadBalancerControllerIAMPolicy](/fcj-workshop-ridenow/images/5-Workshop/5.9-PostDeploy/5.9-select-alb-policy.png)
Then restart the controller to pick up the permissions:

```bash
kubectl rollout restart deployment aws-load-balancer-controller -n kube-system
kubectl rollout status  deployment aws-load-balancer-controller -n kube-system --timeout=300s
kubectl get deploy -n kube-system aws-load-balancer-controller
```

The result should show READY in the column.
![AWS Load Balancer Controller deployment is ready](/fcj-workshop-ridenow/images/5-Workshop/5.9-PostDeploy/5.9-alb-controller-ready.png)


### 5.9.4. Install External Secrets Operator


We need to get the ARN:
- Open AWS KMS → Customer managed keys.
![List of Customer managed keys in KMS](/fcj-workshop-ridenow/images/5-Workshop/5.9-PostDeploy/5.9-kms-keys-list.png)
- Select alias ridenow-prod-rds.
- Copy the Key ARN.
![KMS key details and ARN](/fcj-workshop-ridenow/images/5-Workshop/5.9-PostDeploy/5.9-kms-key-arn.png)
#### Grant KMS Decrypt permission to IAM Role

Access AWS Console → IAM → Roles.

Find role:

ridenow-prod-external-secrets

![Find IAM Role external-secrets](/fcj-workshop-ridenow/images/5-Workshop/5.9-PostDeploy/5.9-find-external-secrets-role.png)

Perform:
- Select the Permissions tab.
- Select Add permissions → Create inline policy.
![Select Create inline policy for External Secrets](/fcj-workshop-ridenow/images/5-Workshop/5.9-PostDeploy/5.9-external-secrets-inline-policy.png)
- Switch to the JSON tab.
- Paste the following policy:

{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "kms:Decrypt",
        "kms:DescribeKey"
      ],
      "Resource": "YOUR_RDS_KMS_KEY_ARN"
    }
  ]
}

Replace YOUR_RDS_KMS_KEY_ARN with the ARN of the RDS KMS key.

![Paste JSON policy for KMS decrypt](/fcj-workshop-ridenow/images/5-Workshop/5.9-PostDeploy/5.9-kms-decrypt-policy-json.png)

Continue:
- Select Next.
- Policy name: ridenow-prod-external-secrets-kms.
- Select Create policy.
After this step, the External Secrets role has permission to decrypt secrets using KMS.


![Name and create inline policy](/fcj-workshop-ridenow/images/5-Workshop/5.9-PostDeploy/5.9-create-kms-policy.png)

After creating it, we get the ARN of the IAM Role ridenow-prod-external-secrets.

![Get ARN of External Secrets Role](/fcj-workshop-ridenow/images/5-Workshop/5.9-PostDeploy/5.9-external-secrets-role-arn.png)


This is a CLI exception: the operator is released as a Helm chart.

```bash
helm repo add external-secrets https://charts.external-secrets.io && helm repo update

# webhook.port=9443 is required on Fargate (the default 10250 clashes with the kubelet)
helm install external-secrets external-secrets/external-secrets \
  -n external-secrets --create-namespace \
  --set serviceAccount.annotations."eks\.amazonaws\.com/role-arn"="arn:aws:iam::492767006533:role/ridenow-prod-external-secrets" \
  --set webhook.port=9443 \
  --wait

kubectl get pods -n external-secrets
kubectl get crd | grep external-secrets.io
```

serviceAccount.annotations."eks\.amazonaws\.com/role-arn"="$EXTERNAL_SECRETS_ROLE_ARN" \

Expected result: three `Running` pods and `external-secrets.io` CRDs listed.


![External Secrets Pods and CRDs](/fcj-workshop-ridenow/images/5-Workshop/5.9-PostDeploy/5.9-external-secrets-pods.png)

### 5.9.5. Create Kubernetes Namespace

This is a CLI exception: namespace is a Kubernetes object taken from a manifest in the repository.

```bash
kubectl apply -f iac/k8s/00-namespace.yaml
kubectl get namespace ridenow
```

Expected result: namespace `ridenow` with `Active` status.

![Namespace ridenow has been created](/fcj-workshop-ridenow/images/5-Workshop/5.9-PostDeploy/5.9-namespace-ridenow.png)
### 5.9.6. Configure Pod Networking

#### Step 1: Create six Security Groups

Access:

EC2 → Security Groups → Create security group
![Security Groups page in EC2](/fcj-workshop-ridenow/images/5-Workshop/5.9-PostDeploy/5.9-security-groups-page.png)

Create six groups sequentially:

Security Group	Description

ridenow-prod-user-service-sg	user-service pods

ridenow-prod-driver-service-sg	driver-service pods

ridenow-prod-trip-service-sg	trip-service pods

ridenow-prod-payment-service-sg	payment-service pods

ridenow-prod-matching-service-sg	matching-service pods

ridenow-prod-notification-service-sg	notification-service pods

Common configuration:
- VPC: ridenow-prod-vpc
- Inbound rules: leave empty.
- Outbound rules: keep default All traffic.
- Tags: Name = corresponding Security Group name.

![Create Security Group for service](/fcj-workshop-ridenow/images/5-Workshop/5.9-PostDeploy/5.9-create-service-sg.png)
![Review created Security Group](/fcj-workshop-ridenow/images/5-Workshop/5.9-PostDeploy/5.9-service-sg-created.png)
#### Step 2: Allow Database Access

Access:

EC2 → Security Groups → ridenow-prod-db-sg → Inbound rules → Edit inbound rules
![Select database Security Group](/fcj-workshop-ridenow/images/5-Workshop/5.9-PostDeploy/5.9-select-db-sg.png)
![Edit Inbound rules of database SG](/fcj-workshop-ridenow/images/5-Workshop/5.9-PostDeploy/5.9-edit-db-inbound-rules.png)
Add six rules:
Type	Port	Source
PostgreSQL	5432	user-service SG
PostgreSQL	5432	driver-service SG
PostgreSQL	5432	trip-service SG
PostgreSQL	5432	payment-service SG
PostgreSQL	5432	matching-service SG
PostgreSQL	5432	notification-service SG

Note: Source must select the corresponding Security Group, do not enter IP address.

![Add Inbound rules for database](/fcj-workshop-ridenow/images/5-Workshop/5.9-PostDeploy/5.9-add-db-inbound-rules.png)
![Save updated Inbound rules](/fcj-workshop-ridenow/images/5-Workshop/5.9-PostDeploy/5.9-save-db-rules.png)
This is a CLI exception: `SecurityGroupPolicy` is a Kubernetes object. This block reads six group IDs and applies the policies. `EKS_CLUSTER_SG_ID` remains on all pods because DNS and Redis need it:

Replace VPC_ID with your actual VPC
```bash
export ENV=prod
export VPC_ID=vpc-07fb2f19095f49f95
export AWS_DEFAULT_REGION=ap-southeast-1


EKS_CLUSTER_SG_ID=$(aws eks describe-cluster \
  --name ridenow-${ENV} \
  --region "$AWS_DEFAULT_REGION" \
  --query 'cluster.resourcesVpcConfig.clusterSecurityGroupId' \
  --output text)

if [[ ! "$EKS_CLUSTER_SG_ID" =~ ^sg-[a-f0-9]+$ ]]; then
  echo "ERROR: Cannot get EKS Cluster Security Group ID"
  exit 1
fi

echo "EKS Cluster SG: $EKS_CLUSTER_SG_ID"

mkdir -p .tmp
: > .tmp/sgp.yaml

for SVC in user driver trip payment matching notification; do

  SG_ID=$(aws ec2 describe-security-groups \
    --region "$AWS_DEFAULT_REGION" \
    --filters \
      "Name=vpc-id,Values=$VPC_ID" \
      "Name=tag:Name,Values=ridenow-${ENV}-${SVC}-service-sg" \
    --query 'SecurityGroups[0].GroupId' \
    --output text)

  if [[ ! "$SG_ID" =~ ^sg-[a-f0-9]+$ ]]; then
    echo "MISSING: ridenow-${ENV}-${SVC}-service-sg"
    continue
  fi

  APP=${SVC}-service
  [ "$SVC" = notification ] && APP=notification-worker

  cat >> .tmp/sgp.yaml <<EOF
---
apiVersion: vpcresources.k8s.aws/v1beta1
kind: SecurityGroupPolicy
metadata:
  name: ${APP}-sgp
  namespace: ridenow
spec:
  podSelector:
    matchLabels:
      app: ${APP}
  securityGroups:
    groupIds:
      - ${SG_ID}
      - ${EKS_CLUSTER_SG_ID}
EOF

  echo "$APP -> $SG_ID + $EKS_CLUSTER_SG_ID"

done

if ! grep -q 'kind: SecurityGroupPolicy' .tmp/sgp.yaml; then
  echo "ERROR: No valid SecurityGroupPolicy generated"
  exit 1
fi


kubectl apply --dry-run=server -f .tmp/sgp.yaml || exit 1

kubectl apply -f .tmp/sgp.yaml || exit 1

kubectl get namespace ridenow
kubectl get securitygrouppolicy -n ridenow
```
Expected result: six lines `<name> -> sg-...` and six lines `SecurityGroupPolicy`.

![SecurityGroupPolicy created for services](/fcj-workshop-ridenow/images/5-Workshop/5.9-PostDeploy/5.9-security-group-policies.png)

### 5.9.7. Configure Fargate Log Router

This is a CLI exception: the log router reads a Kubernetes ConfigMap.

```bash
kubectl apply -f - <<EOF
apiVersion: v1
kind: Namespace
metadata:
  name: aws-observability
  labels:
    aws-observability: enabled
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: aws-logging
  namespace: aws-observability
data:
  flb_log_cw: "true"
  output.conf: |
    [OUTPUT]
        Name cloudwatch_logs
        Match kube.*
        region ${AWS_REGION}
        log_group_name /aws/eks/ridenow/fargate
        log_stream_prefix fargate-
        auto_create_group true
EOF
```

Expected result: `namespace/aws-observability created` and `configmap/aws-logging created`.
![Create namespace and ConfigMap for Fargate logging](/fcj-workshop-ridenow/images/5-Workshop/5.9-PostDeploy/5.9-fargate-logging-config.png)

### 5.9.8. Configure Database Secrets
![Get ARN of RDS secrets from Secrets Manager](/fcj-workshop-ridenow/images/5-Workshop/5.9-PostDeploy/5.9-rds-secrets-arn.png)

```bash
export ENV=prod
export AWS_REGION=ap-southeast-1

export DRIVER_DB_SECRET_ARN='arn:aws:secretsmanager:ap-southeast-1:492767006533:secret:rds!db-4d26b23d-1c8d-4575-997e-bd33a7d84502-HwqWqm'

export MATCHING_DB_SECRET_ARN='arn:aws:secretsmanager:ap-southeast-1:492767006533:secret:rds!db-4e868050-7980-4654-b9fa-4b608964de09-6xTXKj'

export NOTIFICATION_DB_SECRET_ARN='arn:aws:secretsmanager:ap-southeast-1:492767006533:secret:rds!db-2f1215f7-3152-4f5c-b215-a599960a3111-WlPj5L'

export PAYMENT_DB_SECRET_ARN='arn:aws:secretsmanager:ap-southeast-1:492767006533:secret:rds!db-774591fb-cb6e-4b96-bf5a-5ddbb7a935a2-RKYZau'

export TRIP_DB_SECRET_ARN='arn:aws:secretsmanager:ap-southeast-1:492767006533:secret:rds!db-3baf561c-9c96-4beb-8934-ecf0b23381f2-WXfbFz'

export USER_DB_SECRET_ARN='arn:aws:secretsmanager:ap-southeast-1:492767006533:secret:rds!db-88302dac-eff1-492c-92ee-804a7992f010-VOhQru'

```
This is a CLI exception: `ExternalSecret` is a Kubernetes object, populated from a manifest in the repository. This step requires six `*_DB_SECRET_ARN` variables from Set variables (all with values) and the External Secrets installation from step 4.

```bash
sed -e "s|[<]REGION[>]|$AWS_REGION|g" \
    -e "s|[<]ENV[>]|$ENV|g" \
    -e "s|[<]USER_SECRET_ARN[>]|$USER_DB_SECRET_ARN|g" \
    -e "s|[<]DRIVER_SECRET_ARN[>]|$DRIVER_DB_SECRET_ARN|g" \
    -e "s|[<]TRIP_SECRET_ARN[>]|$TRIP_DB_SECRET_ARN|g" \
    -e "s|[<]PAYMENT_SECRET_ARN[>]|$PAYMENT_DB_SECRET_ARN|g" \
    -e "s|[<]MATCHING_SECRET_ARN[>]|$MATCHING_DB_SECRET_ARN|g" \
    -e "s|[<]NOTIFICATION_SECRET_ARN[>]|$NOTIFICATION_DB_SECRET_ARN|g" \
    iac/k8s/10-external-secrets.yaml | kubectl apply -f -

kubectl get externalsecret -n ridenow
```

Expected result: six lines with `SecretSynced` and READY `True`. If a line shows `SecretSyncedError`, read the reason:

```bash
kubectl logs -n external-secrets deploy/external-secrets --tail=50 | grep -i "error\|denied"
```
![ExternalSecret successfully synced](/fcj-workshop-ridenow/images/5-Workshop/5.9-PostDeploy/5.9-external-secrets-synced.png)

### 5.9.9. Build and Push Docker Images
``` bash

export ENV=prod
export AWS_REGION=ap-southeast-1

echo "ENV=$ENV"
echo "AWS_REGION=$AWS_REGION"

for ROLE in alb-controller external-secrets trip-service payment-service matching-service notification-worker; do
  echo "Checking ridenow-${ENV}-${ROLE}"

  aws iam get-role \
    --role-name "ridenow-${ENV}-${ROLE}" \
    --query 'Role.AssumeRolePolicyDocument.Statement[0].Condition.StringEquals' \
    --output json \
  | jq -r --arg r "$ROLE" \
    'to_entries[] | select(.key | endswith(":sub")) | "\($r)  \(.value)"'
done

```
![Check Trust Policy of IAM Roles](/fcj-workshop-ridenow/images/5-Workshop/5.9-PostDeploy/5.9-check-trust-policies.png)

If you have already pushed images in section 5.5 with the same `IMAGE_TAG`, skip this step. If not, run this command block when Docker is running:

```bash
export AWS_REGION=ap-southeast-1
export ENV=prod

export ACCOUNT_ID=$(aws sts get-caller-identity \
  --query Account \
  --output text)

export IMAGE_TAG=latest


REGISTRY="${ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com"
aws ecr get-login-password --region "$AWS_REGION" \
  | docker login --username AWS --password-stdin "$REGISTRY"
for SVC in user-service driver-service trip-service payment-service \
           matching-service notification-worker realtime-gateway; do
  docker buildx build --platform linux/amd64 \
    -t "$REGISTRY/ridenow/$SVC:$IMAGE_TAG" \
    --push "./$SVC"
done
```

Expected result: `Login Succeeded`, followed by seven successful pushes.
![Build and push Docker images to ECR](/fcj-workshop-ridenow/images/5-Workshop/5.9-PostDeploy/5.9-docker-push-images.png)

### 5.9.10. Set Workload Variables

The seven manifests contain values that you fill in with variables. Look up the database, queue, and cache values that the previous pages created:
```bash

# ==========================================
# ENVIRONMENT
# ==========================================

export ENV=prod
export AWS_REGION=ap-southeast-1
export AWS_DEFAULT_REGION="$AWS_REGION"
export CLUSTER_NAME=ridenow-prod
export ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text 2>/dev/null)
export IMAGE_TAG=latest

# ==========================================
# IAM ROLE ARNs
# ==========================================

export TRIP_SERVICE_ROLE_ARN="arn:aws:iam::${ACCOUNT_ID}:role/ridenow-prod-trip-service"
export PAYMENT_SERVICE_ROLE_ARN="arn:aws:iam::${ACCOUNT_ID}:role/ridenow-prod-payment-service"
export MATCHING_SERVICE_ROLE_ARN="arn:aws:iam::${ACCOUNT_ID}:role/ridenow-prod-matching-service"
export NOTIFICATION_WORKER_ROLE_ARN="arn:aws:iam::${ACCOUNT_ID}:role/ridenow-prod-notification-worker"

# ==========================================
# RDS ENDPOINTS
# ==========================================

export USER_DB_ENDPOINT=$(aws rds describe-db-instances \
  --db-instance-identifier "${CLUSTER_NAME}-user-db" \
  --query 'DBInstances[0].Endpoint.Address' --output text 2>/dev/null)

export DRIVER_DB_ENDPOINT=$(aws rds describe-db-instances \
  --db-instance-identifier "${CLUSTER_NAME}-driver-db" \
  --query 'DBInstances[0].Endpoint.Address' --output text 2>/dev/null)

export TRIP_DB_ENDPOINT=$(aws rds describe-db-instances \
  --db-instance-identifier "${CLUSTER_NAME}-trip-db" \
  --query 'DBInstances[0].Endpoint.Address' --output text 2>/dev/null)

export PAYMENT_DB_ENDPOINT=$(aws rds describe-db-instances \
  --db-instance-identifier "${CLUSTER_NAME}-payment-db" \
  --query 'DBInstances[0].Endpoint.Address' --output text 2>/dev/null)

export MATCHING_DB_ENDPOINT=$(aws rds describe-db-instances \
  --db-instance-identifier "${CLUSTER_NAME}-matching-db" \
  --query 'DBInstances[0].Endpoint.Address' --output text 2>/dev/null)

export NOTIFICATION_DB_ENDPOINT=$(aws rds describe-db-instances \
  --db-instance-identifier "${CLUSTER_NAME}-notification-db" \
  --query 'DBInstances[0].Endpoint.Address' --output text 2>/dev/null)

# ==========================================
# SQS QUEUES
# ==========================================

export MATCHING_QUEUE_URL=$(aws sqs get-queue-url \
  --queue-name "${CLUSTER_NAME}-matching" \
  --query QueueUrl --output text 2>/dev/null)

export PAYMENT_QUEUE_URL=$(aws sqs get-queue-url \
  --queue-name "${CLUSTER_NAME}-payment" \
  --query QueueUrl --output text 2>/dev/null)

export NOTIFICATIONS_QUEUE_URL=$(aws sqs get-queue-url \
  --queue-name "${CLUSTER_NAME}-notifications" \
  --query QueueUrl --output text 2>/dev/null)

# ==========================================
# REDIS
# ==========================================

export REDIS_ENDPOINT=$(aws elasticache describe-replication-groups \
  --replication-group-id "${CLUSTER_NAME}-redis" \
  --query 'ReplicationGroups[0].NodeGroups[0].PrimaryEndpoint.Address' \
  --output text 2>/dev/null)

# ==========================================
# FRONTEND ORIGIN
# ==========================================

export ORIGIN_URL="https://app.example.com"

# ==========================================
# VALIDATE VARIABLES
# ==========================================

MISSING=()

for V in ACCOUNT_ID AWS_REGION ENV IMAGE_TAG ORIGIN_URL \
  USER_DB_ENDPOINT DRIVER_DB_ENDPOINT TRIP_DB_ENDPOINT \
  PAYMENT_DB_ENDPOINT MATCHING_DB_ENDPOINT NOTIFICATION_DB_ENDPOINT \
  MATCHING_QUEUE_URL PAYMENT_QUEUE_URL NOTIFICATIONS_QUEUE_URL \
  REDIS_ENDPOINT TRIP_SERVICE_ROLE_ARN PAYMENT_SERVICE_ROLE_ARN \
  MATCHING_SERVICE_ROLE_ARN NOTIFICATION_WORKER_ROLE_ARN; do

  VALUE="${!V}"

  if [[ -z "$VALUE" || "$VALUE" == "None" || "$VALUE" == "null" ]]; then
    echo "MISSING: $V"
    MISSING+=("$V")
  fi
done

if [[ "$ORIGIN_URL" != https://* ]]; then
  echo "INVALID: ORIGIN_URL must start with https://"
  MISSING+=("ORIGIN_URL")
fi

# ==========================================
# BUILD SUBST
# ==========================================

if [[ ${#MISSING[@]} -gt 0 ]]; then
  echo ""
  echo "STOP: ${#MISSING[@]} variable(s) are missing."
  echo "Check the AWS resources and IAM role names above."
else
  SUBST=()

  for P in ACCOUNT_ID:ACCOUNT_ID REGION:AWS_REGION ENV:ENV IMAGE_TAG:IMAGE_TAG APP_ORIGIN:ORIGIN_URL \
    REDIS_ENDPOINT:REDIS_ENDPOINT USER_DB_ENDPOINT:USER_DB_ENDPOINT DRIVER_DB_ENDPOINT:DRIVER_DB_ENDPOINT \
    TRIP_DB_ENDPOINT:TRIP_DB_ENDPOINT PAYMENT_DB_ENDPOINT:PAYMENT_DB_ENDPOINT \
    MATCHING_DB_ENDPOINT:MATCHING_DB_ENDPOINT NOTIFICATION_DB_ENDPOINT:NOTIFICATION_DB_ENDPOINT \
    MATCHING_QUEUE_URL:MATCHING_QUEUE_URL PAYMENT_QUEUE_URL:PAYMENT_QUEUE_URL \
    NOTIFICATIONS_QUEUE_URL:NOTIFICATIONS_QUEUE_URL TRIP_SERVICE_ROLE_ARN:TRIP_SERVICE_ROLE_ARN \
    PAYMENT_SERVICE_ROLE_ARN:PAYMENT_SERVICE_ROLE_ARN MATCHING_SERVICE_ROLE_ARN:MATCHING_SERVICE_ROLE_ARN \
    NOTIFICATION_WORKER_ROLE_ARN:NOTIFICATION_WORKER_ROLE_ARN; do

    K=${P%%:*}
    V=${P#*:}
    SUBST+=(-e "s|<${K}>|${!V}|g")
  done

  echo ""
  echo "SUCCESS: All workload variables are ready."
  echo "SUBST has been created."
fi
![Verify and set environment variables](/fcj-workshop-ridenow/images/5-Workshop/5.9-PostDeploy/5.9-workload-variables.png)

```
```bash
USER_DB_ENDPOINT=$(aws rds describe-db-instances --db-instance-identifier "${CLUSTER_NAME}-user-db" --query 'DBInstances[0].Endpoint.Address' --output text 2>/dev/null)
DRIVER_DB_ENDPOINT=$(aws rds describe-db-instances --db-instance-identifier "${CLUSTER_NAME}-driver-db" --query 'DBInstances[0].Endpoint.Address' --output text 2>/dev/null)
TRIP_DB_ENDPOINT=$(aws rds describe-db-instances --db-instance-identifier "${CLUSTER_NAME}-trip-db" --query 'DBInstances[0].Endpoint.Address' --output text 2>/dev/null)
PAYMENT_DB_ENDPOINT=$(aws rds describe-db-instances --db-instance-identifier "${CLUSTER_NAME}-payment-db" --query 'DBInstances[0].Endpoint.Address' --output text 2>/dev/null)
MATCHING_DB_ENDPOINT=$(aws rds describe-db-instances --db-instance-identifier "${CLUSTER_NAME}-matching-db" --query 'DBInstances[0].Endpoint.Address' --output text 2>/dev/null)
NOTIFICATION_DB_ENDPOINT=$(aws rds describe-db-instances --db-instance-identifier "${CLUSTER_NAME}-notification-db" --query 'DBInstances[0].Endpoint.Address' --output text 2>/dev/null)
MATCHING_QUEUE_URL=$(aws sqs get-queue-url --queue-name "${CLUSTER_NAME}-matching" --query QueueUrl --output text 2>/dev/null)
PAYMENT_QUEUE_URL=$(aws sqs get-queue-url --queue-name "${CLUSTER_NAME}-payment" --query QueueUrl --output text 2>/dev/null)
NOTIFICATIONS_QUEUE_URL=$(aws sqs get-queue-url --queue-name "${CLUSTER_NAME}-notifications" --query QueueUrl --output text 2>/dev/null)
REDIS_ENDPOINT=$(aws elasticache describe-replication-groups --replication-group-id "${CLUSTER_NAME}-redis" --query 'ReplicationGroups[0].NodeGroups[0].PrimaryEndpoint.Address' --output text 2>/dev/null)
```

The services only accept requests from one browser origin, and this value is never `*`. This is a Manual_Value. You get it from the frontend page, because the CloudFront domain only exists after you create it. Copy the origin from section 5.10 (CloudFront domain, written as `https://` followed by domain) into `<APP_ORIGIN>` in the next command block. If you haven't done section 5.10 yet, use `https://app.example.com` and reapply the manifests after section 5.10.

```bash
ORIGIN_URL="<APP_ORIGIN>"
[[ "$ORIGIN_URL" == https://* ]] || echo "STOP: ORIGIN_URL must start with https://. Replace the placeholder with your origin."

SUBST=()
for P in ACCOUNT_ID:ACCOUNT_ID REGION:AWS_REGION ENV:ENV IMAGE_TAG:IMAGE_TAG APP_ORIGIN:ORIGIN_URL \
         REDIS_ENDPOINT:REDIS_ENDPOINT USER_DB_ENDPOINT:USER_DB_ENDPOINT DRIVER_DB_ENDPOINT:DRIVER_DB_ENDPOINT \
         TRIP_DB_ENDPOINT:TRIP_DB_ENDPOINT PAYMENT_DB_ENDPOINT:PAYMENT_DB_ENDPOINT \
         MATCHING_DB_ENDPOINT:MATCHING_DB_ENDPOINT NOTIFICATION_DB_ENDPOINT:NOTIFICATION_DB_ENDPOINT \
         MATCHING_QUEUE_URL:MATCHING_QUEUE_URL PAYMENT_QUEUE_URL:PAYMENT_QUEUE_URL \
         NOTIFICATIONS_QUEUE_URL:NOTIFICATIONS_QUEUE_URL TRIP_SERVICE_ROLE_ARN:TRIP_SERVICE_ROLE_ARN \
         PAYMENT_SERVICE_ROLE_ARN:PAYMENT_SERVICE_ROLE_ARN MATCHING_SERVICE_ROLE_ARN:MATCHING_SERVICE_ROLE_ARN \
         NOTIFICATION_WORKER_ROLE_ARN:NOTIFICATION_WORKER_ROLE_ARN; do
  K=${P%%:*}
  V=${P#*:}
  [ -n "${!V}" ] && [ "${!V}" != "None" ] || echo "STOP: $V is empty. Create that resource first, then run this block again."
  SUBST+=(-e "s|<${K}>|${!V}|g")
done
```

Expected result: no `STOP` lines.

### 5.9.11. Deploy Seven Workloads

Deploy in this order: payment before trip, and driver before matching. Fargate starts a node for each pod, so a rollout can take a few minutes. The files are `23-payment-service.yaml`, `20-user-service.yaml`, `21-driver-service.yaml`, `22-trip-service.yaml`, `24-matching-service.yaml`, `25-notification-worker.yaml` and `26-realtime-gateway.yaml`, all located in `iac/k8s/`.

```bash
for F in 23-payment-service 20-user-service 21-driver-service 22-trip-service \
         24-matching-service 25-notification-worker 26-realtime-gateway; do
  sed "${SUBST[@]}" iac/k8s/$F.yaml | kubectl apply -f -
  kubectl rollout status deployment/${F#*-} -n ridenow --timeout=900s
done
```

Expected result: seven lines `deployment "<service>" successfully rolled out`. If a rollout fails, run `kubectl describe pod -n ridenow -l app=<service>` and `kubectl logs -n ridenow deployment/<service> --tail=50`. Timeout to PostgreSQL or Redis means missing inbound rules in steps 1 and 2, or missing pod networking in section 5.8.
![Deploy payment-service](/fcj-workshop-ridenow/images/5-Workshop/5.9-PostDeploy/5.9-deploy-payment-service.png)
![Deploy user-service and driver-service](/fcj-workshop-ridenow/images/5-Workshop/5.9-PostDeploy/5.9-deploy-user-driver-services.png)

![Deploy trip-service and matching-service](/fcj-workshop-ridenow/images/5-Workshop/5.9-PostDeploy/5.9-deploy-trip-matching-services.png)

![Deploy notification-worker and realtime-gateway](/fcj-workshop-ridenow/images/5-Workshop/5.9-PostDeploy/5.9-deploy-notification-realtime.png)
### 5.9.12. Configure ALB Ingress and Perform Smoke Test

Deploy the seven services from 5.9 first. The HTTP 200 check command below only succeeds after the services are running. Payment must run first, because trip-service calls it when creating trips. This is a CLI exception: Ingress is a Kubernetes object, and the controller in step 3 creates the load balancer from it.

```bash
kubectl apply -f iac/k8s/30-ingress.yaml
kubectl get ingress ridenow -n ridenow
```
Rerun the second command until the ADDRESS column shows a host name. Then run the smoke test:
![Ingress created with ALB DNS name](/fcj-workshop-ridenow/images/5-Workshop/5.9-PostDeploy/5.9-ingress-alb-dns.png)


```bash
ALB_DNS_NAME=$(kubectl get ingress ridenow -n ridenow -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
echo "ALB_DNS_NAME=$ALB_DNS_NAME"
curl -s -o /dev/null -w "HTTP %{http_code}\n" "http://${ALB_DNS_NAME}/api/drivers"
kubectl logs -n ridenow deploy/matching-service --tail=20
kubectl logs -n ridenow deploy/notification-worker --tail=20
```

Expected result: a host name, `HTTP 200`, and logs from matching and notification showing SQS consumer and Valkey have connected. Keep `ALB_DNS_NAME`, as 5.10 uses it as the API origin for CloudFront.

`503` means the load balancer has no healthy targets. Run `kubectl get pods -n ridenow` and wait until all pods are `Ready`. A pod stuck at `0/1` is usually due to incorrect database endpoint, secret, security group, or Redis endpoint. Run `kubectl describe pod` on that pod to see the reason.

![Smoke test successful - HTTP 200](/fcj-workshop-ridenow/images/5-Workshop/5.9-PostDeploy/5.9-smoke-test-success.png)
The next page is 5.10 Frontend. Do this after Ingress `ridenow` has an ALB address.
