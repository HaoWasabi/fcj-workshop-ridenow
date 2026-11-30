---
title : "Frontend"
date : 2024-01-01
weight : 10
chapter : false
pre : " <b> 5.10. </b> "
---

This page publishes the web application. The page creates a private S3 bucket, a CloudFront distribution that serves the website and forwards `/api/*` and `/live*` to the load balancer, and an optional IAM role for GitHub Actions to use when publishing. Do this page last, after the `ridenow` Ingress has an ALB address (5.8) and the seven workloads are running (5.9). The distribution needs that ALB address as the API origin.

## Set variables

Run this command block in a new shell. The block repeats common variables from 5.2 and looks up the ALB address of the `ridenow` Ingress from 5.8:

```bash
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
AWS_REGION=$(aws configure get region)
export AWS_DEFAULT_REGION="$AWS_REGION"
ENV=prod

[ -n "$ACCOUNT_ID" ] || echo "STOP: ACCOUNT_ID is empty. Check your AWS credentials."
[ -n "$AWS_REGION" ] || echo "STOP: AWS_REGION is empty. Set a default region for your AWS CLI profile."

BUCKET="ridenow-${ENV}-frontend-${ACCOUNT_ID}-${AWS_REGION}"

ALB_DNS_NAME=$(kubectl get ingress ridenow -n ridenow -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
[ -n "$ALB_DNS_NAME" ] || echo "STOP: ALB_DNS_NAME is empty. The ridenow Ingress has no ALB address yet. Finish 5.8 first."

echo "ACCOUNT_ID=$ACCOUNT_ID"
echo "AWS_REGION=$AWS_REGION"
echo "ENV=$ENV"
echo "BUCKET=$BUCKET"
echo "ALB_DNS_NAME=$ALB_DNS_NAME"
```

Expected result (account ID redacted):

```text
ACCOUNT_ID=123456789012
AWS_REGION=ap-southeast-1
ENV=prod
BUCKET=ridenow-prod-frontend-123456789012-ap-southeast-1
ALB_DNS_NAME=k8s-ridenow-ridenow-0abc1234.elb.amazonaws.com
```

If a line starts with `STOP`, fix that error and run the block again. Don't proceed when `ALB_DNS_NAME` is empty, because the distribution cannot call the API without this value.

Two values on this page cannot be looked up by any command, so they are Placeholders:

- `<GITHUB_REPO>` is the owner and name of your GitHub repository, in the format `owner/name`. You only need this value if creating the optional deploy role. Copy the value from your repository's address bar on GitHub (the part after `github.com/`) and save it to your notes.
- `<APP_ORIGIN>` is the website address. This value doesn't exist until you create the distribution. You copy it from the values to record at the end of Create the resources, then paste it into 5.9.

## What it creates

| Template logical ID | AWS resource type | Resolved name |
|---|---|---|
| `SiteBucket` | S3 bucket | `ridenow-prod-frontend-<account id>-ap-southeast-1` (your account ID is in the name) |
| `SiteBucketPolicy` | S3 bucket policy | on the bucket above |
| `OriginAccessControl` | CloudFront origin access control | `ridenow-prod-frontend-oac` |
| `SpaRewriteFunction` | CloudFront function | `ridenow-prod-spa-rewrite` |
| `Distribution` | CloudFront distribution | comment `RideNow prod frontend` |
| `DeployRole` | IAM role (optional) | `ridenow-prod-frontend-deploy` |

The bucket is always private. Only the distribution can read the bucket, through origin access control. The function rewrites paths without file extensions to `/index.html`, so the single-page app router works when reloading the page. The distribution has two origins: the bucket (`site`) and the ALB (`backend`). The distribution forwards `/api/*` and `/live*` (server-sent events from `realtime-gateway`) to the ALB, and all other paths to the bucket.

Only create the deploy role if you want GitHub Actions to publish the website. If you publish from your own machine, skip steps 6 and 7.

## Depends on

5.1 through 5.9. You need the following before starting:

| Resource | Name | Created in | Used for |
|---|---|---|---|
| Ingress with ALB address | `ridenow` in namespace `ridenow` | 5.8 and 5.9 | Distribution `backend` origin |
| Running workloads | seven services in namespace `ridenow` | 5.9 | Respond to `/api/*` and `/live*` |

## Create the resources

Open the AWS console in Region Asia Pacific (Singapore) `ap-southeast-1`. Create resources in this order: bucket, origin access control, function, distribution, bucket policy, then optional OIDC provider and role.

### 1. S3 bucket (`SiteBucket`)

**Create bucket**

1. Go to **S3 -> Buckets -> Create bucket**.
![S3 console](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/s3-buckets-console.png)
![Create bucket button](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/s3-create-bucket-button.png)
2. Set **Bucket type** to `General purpose`.
3. Set **Bucket name** to the value of `BUCKET` (run `echo "$BUCKET"` to print it).
4. Set **AWS Region** to `Asia Pacific (Singapore) ap-southeast-1`.
5. Under **Object Ownership**, select `ACLs disabled (recommended)`.
![Object Ownership configuration](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/s3-object-ownership.png)
6. Under **Block Public Access settings for this bucket**, check **Block all public access** (enable all four boxes).
7. Set **Bucket Versioning** to `Enable`.
![Block Public Access and Bucket Versioning settings](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/s3-versioning-settings.png)
8. Under **Default encryption**, select `Server-side encryption with Amazon S3 managed keys (SSE-S3)`. Keep **Bucket Key** as default.
![Default encryption configuration](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/s3-encryption-settings.png)
9.  Select **Create bucket**.  
![Create bucket final button](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/s3-create-bucket-final.png)

**Add lifecycle rule**

1. Open the bucket, select the **Management** tab -> **Lifecycle rules** -> **Create lifecycle rule**.
![Management tab and Lifecycle rules](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/s3-lifecycle-rules.png)
2. Set **Lifecycle rule name** to `expire-old-versions`.
3. Under **Choose a rule scope**, select **Apply to all objects in the bucket**.
4. Check **I acknowledge that this rule will apply to all objects in the bucket**.
5. Under **Lifecycle rule actions**, check **Permanently delete noncurrent versions of objects**.
![Lifecycle rule actions configuration](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/s3-lifecycle-actions.png)
6. Set **Days after objects become noncurrent** to `30`.
![Days setting for deleting old versions](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/s3-lifecycle-days.png)
7. Select **Create rule**.
![Create rule button](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/s3-create-rule.png)

### 2. Origin access control (`OriginAccessControl`)

1. Go to **CloudFront -> Security -> Origin access -> Create control setting**.
![CloudFront Origin access control interface](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/cloudfront-origin-access-control.png)
2. Set **Name** to `ridenow-prod-frontend-oac`.
3. Leave **Description** empty.
4. Set **Origin type** to `S3`.
5. Set **Signing behavior** to `Sign requests (recommended)`.
![Origin access control configuration](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/cloudfront-oac-signing.png)
6. Select **Create**.
![Create origin access control button](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/cloudfront-oac-create.png)

### 3. SPA rewrite function (`SpaRewriteFunction`)

1. Go to **CloudFront -> Functions -> Create function**.
![CloudFront Functions interface](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/cloudfront-functions-console.png)
2. Set **Name** to `ridenow-prod-spa-rewrite`.
3. Set **Description** to `Rewrite extensionless paths to /index.html for the SPA router`.
4. Set **Runtime** to `cloudfront-js-2.0`.
![CloudFront Function configuration](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/cloudfront-function-runtime.png)
5. Select **Create function**.
![Create function button](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/cloudfront-create-function.png)
6. In the **Build** tab, under **Function code**, select all, delete, and paste the code below.
```javascript
function handler(event) {
  var request = event.request;
  var lastSegment = request.uri.split('/').pop();
  if (lastSegment.indexOf('.') === -1) {
    request.uri = '/index.html';
  }
  return request;
}
```
![Enter JavaScript code for function](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/cloudfront-function-code.png)
7. Select **Save changes**.
![Save changes button](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/cloudfront-function-save.png)
8. Open the **Publish** tab and select **Publish function**. The distribution can only use the function after you publish it.
![Publish tab](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/cloudfront-function-publish-tab.png)
![Publish function button](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/cloudfront-function-publish-button.png)

### 4. CloudFront distribution (`Distribution`)

**Create distribution**

1. Go to **CloudFront -> Distributions -> Create distribution**.
  ![CloudFront Distributions interface](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/cloudfront-distributions-console.png) 
  ![Create distribution button](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/cloudfront-create-distribution-button.png)
2. Set **Distribution name** to `ridenow-prod-frontend-cdn`.
3. Set **Distribution type** to `Single website or app`, then select **Next**.
![Distribution type configuration](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/cloudfront-distribution-type.png)
4. Set **Origin type** to `Amazon S3`.
5. Under **S3 origin**, select **Browse S3** and choose your frontend bucket (select the bucket, not the website endpoint).
6. Under **Origin settings**, keep `Use recommended origin settings`. The wizard will create an origin access control for you. Select **Next**.
![S3 origin configuration](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/cloudfront-s3-origin-settings.png)
7.  Under **Enable security**, do not enable AWS WAF protections. Select **Next**.
![Enable security protections page](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/cloudfront-waf-security.png)
![Next button after Enable security](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/cloudfront-security-next.png)
8. On the review page, select **Create distribution**.
![Review page and Create distribution button](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/cloudfront-distribution-review.png)

The wizard creates its own origin access control and may overwrite the bucket policy. You'll fix both below. The distribution needs 5 to 10 minutes to deploy, and you can edit it while waiting.

**Edit S3 origin**

1. Open the distribution, select the **Origins** tab. Select the S3 origin and select **Edit**.
![Origins tab and Edit button](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/cloudfront-origins-tab.png)
2. Set **Name** to `site`.
3. Set **Origin access** to `Origin access control settings (recommended)`.
4. Set **Origin access control** to `ridenow-prod-frontend-oac` (from step 2).
![Origin access control configuration](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/cloudfront-origin-access-settings.png)
5. Select **Save changes**.
![Save changes button for origin](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/cloudfront-origin-save.png)

**Add ALB origin**

1. Under the **Origins** tab, select **Create origin**.
![Create origin button](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/cloudfront-create-origin.png)
2. Set **Origin domain** to the value of `ALB_DNS_NAME` (plain DNS name, no `http://`, no path).
3. Set **Protocol** to `HTTP only`.
4. Set **HTTP port** to `80`.
5. Set **Name** to `backend`.
6. Set **Origin access** to `Public`.
7. Under **Additional settings**, set **Response timeout** to `60`.
8. Set **Keep-alive timeout** to `60`.
9. Select **Create origin**.
![ALB origin backend configuration](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/cloudfront-alb-origin-config.png)

**Edit default behavior**

1. Open the **Behaviors** tab, select **Default (*)** and select **Edit**.
![Behaviors tab](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/cloudfront-behaviors-tab.png)
2. Set **Origin and origin groups** to `site`.
3. Set **Compress objects automatically** to `Yes`.
4. Set **Viewer protocol policy** to `Redirect HTTP to HTTPS`.
5. Set **Allowed HTTP methods** to `GET, HEAD, OPTIONS`.
6. Set **Cache HTTP methods** to only `GET, HEAD` (do not check OPTIONS).
7. Under **Cache key and origin requests**, set **Cache policy** to `CachingOptimized` (Managed).
8. Leave **Origin request policy** empty.
9.  Under **Function associations**, set **Viewer request** with **Function type** to `CloudFront Functions` and **Function ARN / name** to `ridenow-prod-spa-rewrite`.
10. Leave all other function associations empty.
![Default behavior configuration](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/cloudfront-default-behavior-config.png)
![Function associations configuration](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/cloudfront-function-associations.png)
11. Select **Save changes**.

**Create behavior `/api/*`**

1. Under the **Behaviors** tab, select **Create behavior**.
![Create behavior button](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/cloudfront-create-behavior.png)
2. Set **Path pattern** to `/api/*`.
3. Set **Origin and origin groups** to `backend`.
4. Set **Compress objects automatically** to `No`.
5. Set **Viewer protocol policy** to `Redirect HTTP to HTTPS`.
6. Set **Allowed HTTP methods** to `GET, HEAD, OPTIONS, PUT, POST, PATCH, DELETE`.
7. Set **Cache HTTP methods** to only `GET, HEAD`.
8. Set **Cache policy** to `CachingDisabled` (Managed).
9.  Set **Origin request policy** to `AllViewerExceptHostHeader` (Managed).
10. Leave **Function associations** empty.
11. Select **Create behavior**.
![API behavior configuration](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/cloudfront-api-behavior-config.png)

**Create behavior `/live*`** (server-sent events from `realtime-gateway`)

1. Under the **Behaviors** tab, select **Create behavior**.
2. Set **Path pattern** to `/live*`.
![Live behavior pattern form](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/cloudfront-live-behavior-pattern.png)
3. Set **Origin and origin groups** to `backend`.
4. Set **Compress objects automatically** to `No`.
5. Set **Viewer protocol policy** to `Redirect HTTP to HTTPS`.
6. Set **Allowed HTTP methods** to `GET, HEAD, OPTIONS`.
7. Set **Cache HTTP methods** to only `GET, HEAD`.
8. Set **Cache policy** to `CachingDisabled`.
9.  Set **Origin request policy** to `AllViewerExceptHostHeader`.
10. Leave **Function associations** empty.
11. Select **Create behavior**.
12. Check the order in the **Behaviors** list: `/api/*` first, `/live*` second, **Default (*)** last.
![Behaviors list with correct order](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/cloudfront-behaviors-order.png)

**Edit general settings**

1. Open the **General** tab, select **Settings -> Edit**.
![General tab and Settings](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/cloudfront-general-settings.png)
2. Set **Description** to `RideNow prod frontend`.
3. Set **Price class** to `Use only North America and Europe`.
4. Set **Supported HTTP versions** to `HTTP/2` and `HTTP/3` (check both).
![Price class and HTTP versions configuration](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/cloudfront-price-class-http.png)
5. Set **IPv6** to `On`.
6. Set **Default root object** to `index.html`.
7. Set **Standard logging** to `Off`.
8. Leave **AWS WAF web ACL** empty.
9.  Set **Distribution state** to `Enabled`.
![Logging and distribution state configuration](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/cloudfront-logging-state.png)
10. Select **Save changes**.
11. Leave the **Error pages** tab empty, because the function already handles single-page app routes.

Now look up the distribution ID and domain name. The following steps use them:

```bash
CLOUDFRONT_ID=$(aws cloudfront list-distributions --query "DistributionList.Items[?Comment=='RideNow prod frontend'].Id | [0]" --output text)
CLOUDFRONT_DOMAIN=$(aws cloudfront list-distributions --query "DistributionList.Items[?Comment=='RideNow prod frontend'].DomainName | [0]" --output text)
[ -n "$CLOUDFRONT_ID" ] && [ "$CLOUDFRONT_ID" != "None" ] || echo "STOP: CLOUDFRONT_ID is empty. Create the distribution first."
[ -n "$CLOUDFRONT_DOMAIN" ] && [ "$CLOUDFRONT_DOMAIN" != "None" ] || echo "STOP: CLOUDFRONT_DOMAIN is empty. Create the distribution first."
echo "CLOUDFRONT_ID=$CLOUDFRONT_ID"
echo "CLOUDFRONT_DOMAIN=$CLOUDFRONT_DOMAIN"
```

Expected result (values redacted):

```text
CLOUDFRONT_ID=E1ABC....
CLOUDFRONT_DOMAIN=d1abc....cloudfront.net
```

### 5. Bucket policy (`SiteBucketPolicy`)

Print the policy. The policy contains your bucket, account, and distribution, so you don't have to type manually:

```bash
cat <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowCloudFrontRead",
      "Effect": "Allow",
      "Principal": { "Service": "cloudfront.amazonaws.com" },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::${BUCKET}/*",
      "Condition": {
        "StringEquals": {
          "AWS:SourceArn": "arn:aws:cloudfront::${ACCOUNT_ID}:distribution/${CLOUDFRONT_ID}"
        }
      }
    },
    {
      "Sid": "DenyInsecureTransport",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::${BUCKET}",
        "arn:aws:s3:::${BUCKET}/*"
      ],
      "Condition": {
        "Bool": { "aws:SecureTransport": "false" }
      }
    }
  ]
}
EOF
```

1. Go to **S3 -> Buckets** and open your frontend bucket.
![S3 buckets list](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/s3-bucket-list.png)
2. Open the **Permissions** tab, select **Bucket policy -> Edit**.
![Permissions tab and Bucket policy](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/s3-bucket-policy-edit.png)
3. Select all, delete, and paste the JSON that the command block just printed.
![Bucket policy edit form](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/s3-bucket-policy-json.png)
4. Select **Save changes**.
![Save changes button for bucket policy](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/s3-bucket-policy-save.png)

### 6. GitHub OIDC provider (optional, only when publishing via GitHub)

Check if the provider already exists in your account:

```bash
aws iam list-open-id-connect-providers --query "OpenIDConnectProviderList[?contains(Arn, 'token.actions.githubusercontent.com')].Arn" --output text
```

Expected result: an ARN if the provider already exists, or an empty line if not. If there's an ARN, skip to step 7. If not, create the provider:

1. Go to **IAM -> Identity providers -> Add provider**.
![IAM Identity providers interface](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/iam-identity-providers.png)
2. Set **Provider type** to `OpenID Connect`.
3. Set **Provider URL** to `https://token.actions.githubusercontent.com`. Select **Get thumbprint** if shown.
4. Set **Audience** to `sts.amazonaws.com`.
![OIDC provider configuration](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/iam-oidc-configuration.png)
5. Select **Add provider**.
![Add provider button](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/iam-add-provider.png)

### 7. Deploy role (`DeployRole`, optional)

Copy `<GITHUB_REPO>` from your GitHub repository address (see Set variables) before running the next command block. The trust policy only allows jobs from that repository running in GitHub Environment `prod`. Print both policies:

```bash
cat <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::${ACCOUNT_ID}:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
          "token.actions.githubusercontent.com:sub": "repo:<GITHUB_REPO>:environment:${ENV}"
        }
      }
    }
  ]
}
EOF
cat <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListBucket",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::${BUCKET}"
    },
    {
      "Sid": "WriteObjects",
      "Effect": "Allow",
      "Action": ["s3:PutObject", "s3:DeleteObject"],
      "Resource": "arn:aws:s3:::${BUCKET}/*"
    },
    {
      "Sid": "Invalidate",
      "Effect": "Allow",
      "Action": "cloudfront:CreateInvalidation",
      "Resource": "arn:aws:cloudfront::${ACCOUNT_ID}:distribution/${CLOUDFRONT_ID}"
    }
  ]
}
EOF
```

The first document is the trust policy, the second document is the permissions policy.

**Create role**

1. Go to **IAM -> Roles -> Create role**.
![IAM Roles interface](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/iam-roles-console.png)
2. Set **Trusted entity type** to `Custom trust policy`.
3. Paste the first document (trust policy). Select **Next**.
![Enter Custom trust policy](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/iam-custom-trust-policy.png)
4. Under **Add permissions**, don't select anything. Select **Next**.
![Add permissions page](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/iam-add-permissions.png)
5. Set **Role name** to `ridenow-prod-frontend-deploy`.
6. Set **Description** to `Assumed by GitHub Actions (OIDC) to publish the RideNow frontend.`
![Role name and Description configuration](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/iam-role-name-description.png)
7. Select **Create role**.
![Create role button](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/iam-create-role.png)

**Add inline policy**

1. Open the role, select the **Permissions** tab -> **Add permissions -> Create inline policy** -> **JSON**.
![Role Permissions tab](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/iam-role-permissions-tab.png)
![Add permissions menu and Create inline policy](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/iam-create-inline-policy.png)
2. Paste the second document (permissions policy). Select **Next**.
![Enter JSON for inline policy](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/iam-inline-policy-json.png)
3. Set **Policy name** to `publish-frontend`.
4. Select **Create policy**.
![Policy name and Create policy button](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/iam-policy-name-create.png)

**Set session duration**

1. Under the role **Summary**, select **Maximum session duration -> Edit**.
![Role Summary and Maximum session duration](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/iam-role-session-duration.png)
2. Set to `1 hour`.
![Maximum session duration setting](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/iam-session-duration-edit.png)
3. Select **Save changes**.

## Values to record

Run this command block now. The block reads the deploy role ARN if the role exists, and prints all values from this page:

```bash
DEPLOY_ROLE_ARN=$(aws iam get-role --role-name "ridenow-${ENV}-frontend-deploy" --query Role.Arn --output text 2>/dev/null)
[ -n "$DEPLOY_ROLE_ARN" ] && [ "$DEPLOY_ROLE_ARN" != "None" ] || echo "NOTE: DEPLOY_ROLE_ARN is empty. This is fine if you skipped the optional deploy role."

echo "CLOUDFRONT_ID=$CLOUDFRONT_ID"
echo "CLOUDFRONT_DOMAIN=$CLOUDFRONT_DOMAIN"
echo "DEPLOY_ROLE_ARN=$DEPLOY_ROLE_ARN"
echo "APP_ORIGIN to copy into 5.9: https://$CLOUDFRONT_DOMAIN"
```

Expected result (values redacted):

```text
CLOUDFRONT_ID=E1ABC....
CLOUDFRONT_DOMAIN=d1abc....cloudfront.net
DEPLOY_ROLE_ARN=arn:aws:iam::123456789012:role/ridenow-prod-frontend-deploy
APP_ORIGIN to copy into 5.9: https://d1abc....cloudfront.net
```

| Value | Type | What it holds | Used by |
|---|---|---|---|
| `CLOUDFRONT_ID` | Auto_Variable | Distribution ID | Steps 5 and 7, Post-deploy steps, Verify |
| `CLOUDFRONT_DOMAIN` | Auto_Variable | Distribution domain name | Post-deploy steps, Verify |
| `DEPLOY_ROLE_ARN` | Auto_Variable | ARN of `ridenow-prod-frontend-deploy` (empty if you skipped the role) | GitHub variable `AWS_DEPLOY_ROLE_ARN` |
| `<APP_ORIGIN>` | Placeholder | `https://` followed by the value of `CLOUDFRONT_DOMAIN` | 5.9, where services only accept requests from this origin |
| `<GITHUB_REPO>` | Placeholder | Your repository, in format `owner/name` | Step 7 and GitHub setup section below |

Why these two values are Placeholders: `<APP_ORIGIN>` is the only value 5.9 needs from this page, and 5.9 comes earlier in the execution order, so you bring it back manually. Copy the value from the last line of the command block above to your notes, then paste it into `<APP_ORIGIN>` in 5.9. `<GITHUB_REPO>` is a repository you choose yourself, so no command can look it up. Copy it from the repository address on GitHub.

## Post-deploy steps

Run these steps from the root directory of the RideNow repository, in the shell where you ran the command blocks above. You need `pnpm` to build. The GitHub setup section also needs the `gh` CLI logged into your account.

### 1. First publish

Build with the CloudFront domain as API base, upload `assets/*` with long cache time and the rest with `no-cache`, then invalidate `/index.html`:

```bash
( cd frontend && pnpm install --frozen-lockfile && VITE_API_BASE_URL="https://$CLOUDFRONT_DOMAIN" pnpm build )
aws s3 sync frontend/dist/ "s3://$BUCKET/" \
  --exclude "*" --include "assets/*" \
  --cache-control "public,max-age=31536000,immutable"
aws s3 sync frontend/dist/ "s3://$BUCKET/" \
  --exclude "assets/*" \
  --cache-control "no-cache" \
  --delete
aws cloudfront create-invalidation --distribution-id "$CLOUDFRONT_ID" --paths "/index.html" \
  --query 'Invalidation.[Id,Status]' --output text
```

Expected result: build completes, the two sync commands list uploaded files, and the last line is the invalidation ID with `InProgress`.

### 2. GitHub setup (only if you created the deploy role)

Copy `<GITHUB_REPO>` from your repository address (see Set variables) before running this command block. The block creates GitHub Environment `prod` with you as required reviewer, then sets two variables that the publish workflow reads:

```bash
REVIEWER_ID=$(gh api user --jq .id)
jq -n --argjson id "$REVIEWER_ID" '{reviewers: [{type: "User", id: $id}]}' \
  | gh api -X PUT "repos/<GITHUB_REPO>/environments/${ENV}" --input - --jq '.name'
gh variable set AWS_DEPLOY_ROLE_ARN --env "$ENV" --repo "<GITHUB_REPO>" --body "$DEPLOY_ROLE_ARN"
gh variable set AWS_REGION --env "$ENV" --repo "<GITHUB_REPO>" --body "$AWS_REGION"
gh variable list --env "$ENV" --repo "<GITHUB_REPO>"
```

Expected result: `prod`, then a list with `AWS_DEPLOY_ROLE_ARN` and `AWS_REGION`.

Required reviewer needs a public repository or paid GitHub plan. The workflow job must run in GitHub Environment `prod`, because the role trust policy only accepts that subject.

### 3. Roll back

The bucket has versioning enabled and each publish never deletes files in `assets/`, so rollback only needs to restore `index.html`.

List versions of `index.html`, newest first:

```bash
aws s3api list-object-versions --bucket "$BUCKET" --prefix index.html \
  --query "Versions[?Key=='index.html'].[VersionId,LastModified,IsLatest]" --output table
```

The second row is the previous release. Copy that version over the current object, then invalidate the cache so viewers get the new version:

```bash
PREV=$(aws s3api list-object-versions --bucket "$BUCKET" --prefix index.html \
  --query "Versions[?Key=='index.html'].VersionId | [1]" --output text)
aws s3api copy-object --bucket "$BUCKET" --key index.html \
  --copy-source "$BUCKET/index.html?versionId=$PREV" \
  --query 'VersionId' --output text
aws cloudfront create-invalidation --distribution-id "$CLOUDFRONT_ID" --paths "/index.html" \
  --query 'Invalidation.[Id,Status]' --output text
```

Expected result: a new version ID, then the invalidation ID with `InProgress`. Noncurrent versions expire after 30 days. To roll back further, checkout an older commit and repeat the first publish step.

## Verify

Run these commands in the same shell:

```bash
curl -s -o /dev/null -w "HTTP %{http_code}\n" "https://${CLOUDFRONT_DOMAIN}/"
curl -s -o /dev/null -w "HTTP %{http_code}\n" "https://${CLOUDFRONT_DOMAIN}/api/drivers"
aws cloudfront get-distribution-config --id "$CLOUDFRONT_ID" --query 'DistributionConfig.CacheBehaviors.Items[].PathPattern' --output json
aws s3api get-public-access-block --bucket "$BUCKET" --query 'PublicAccessBlockConfiguration' --output json
```

Expected result: `HTTP 200` for the website, `HTTP 200` for `/api/drivers`, list `["/api/*", "/live*"]`, and all four public access settings are `true`.

- `HTTP 403` on the website means the bucket is empty (run first publish) or the bucket policy points to a different distribution (print and reapply step 5).
- `HTTP 000` means the distribution is still deploying. Wait a few minutes.
- `502` or `504` on `/api/drivers` means CloudFront cannot reach the ALB. Open the distribution, select **Origins**, edit `backend` and set **Origin domain** to the current `ALB_DNS_NAME`.
- The page shows an old version means the cache still holds the previous `index.html`. Wait for the invalidation to complete.
![Website verification result](/fcj-workshop-ridenow/images/5-Workshop/5.10-Frontend/website-verification-result.png)

The next page is 5.11 Cleanup.
