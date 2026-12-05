---
title: "Week 7 Worklog"
date: 2026-11-23
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives:

* I host the frontend on Amazon S3 and CloudFront and configure its routes.
* I document how to remove and rebuild the AWS environment.
* I write console guides from my CloudFormation templates and divide them among the team.

| Day | Task | Start Date | Completion Date | Reference Material |
| :-: | :--- | :----------: | :-------------: | :--- |
| 2 | - I create a private Amazon S3 bucket and a CloudFront distribution with origin access control and a function for single-page app routes. <br> - I route `/api/*` and `/live*` to the Application Load Balancer. | 30/11/2026 | 30/11/2026 | [Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html) <br> [Amazon CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html) |
| 3 | - I configure the publish workflow to use an IAM OIDC identity provider with a trust policy scoped to the `prod` environment and `sts.amazonaws.com` audience. <br> - I test publishing without long-lived access keys. | 01/12/2026 | 01/12/2026 | [IAM OIDC identity providers](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_create_oidc.html) |
| 4 | - I document and test the resource teardown order, including removing the Application Load Balancer before the VPC. <br> - I rebuild the environment to check that the steps are repeatable. | 02/12/2026 | 02/12/2026 | [Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html) |
| 5 | - I write eight console guides from my AWS CloudFormation templates, one for each layer. <br> - I assign the guides: Nhi takes IAM, network and ECR; Hào takes data; Thuận takes messaging; Đào takes the EKS cluster and add-ons. | 03/12/2026 | 03/12/2026 | [AWS CloudFormation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html) |
| 6 | - I write a script to check the guides for missing details. <br> - I answer questions from teammates as they draft their pages. | 04/12/2026 | 04/12/2026 | |

### Week 7 Achievements:

&emsp;◉ Monday:
<br>&emsp;&emsp;○ I connected the private S3 bucket to CloudFront and fixed the origin path. The site then opened as expected.

&emsp;◉ Tuesday:
<br>&emsp;&emsp;○ I scoped the IAM OIDC identity provider trust policy to the `prod` environment and `sts.amazonaws.com` audience. Publishing worked without long-lived access keys.

&emsp;◉ Wednesday:
<br>&emsp;&emsp;○ My first teardown left an Application Load Balancer behind and blocked VPC deletion. I corrected the order and tested rebuilding the environment.

&emsp;◉ Thursday:
<br>&emsp;&emsp;○ I assigned each layer's console guide to a teammate, keeping the IAM, network, ECR, data, messaging and EKS topics covered.

&emsp;◉ Friday:
<br>&emsp;&emsp;○ I checked the first guide drafts with my script and answered the team's questions.