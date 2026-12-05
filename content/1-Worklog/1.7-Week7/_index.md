---
title: "Week 7 Worklog"
date: 2026-11-23
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives:

* Host the frontend in a private Amazon S3 bucket and serve it through CloudFront.
* Document and test how to remove and rebuild the AWS environment.
* Prepare console guides from AWS CloudFormation templates and share them with the team.

| Day | Task | Start Date | Completion Date | Reference Material |
| :-: | :--- | :----------: | :-------------: | :--- |
| 2 | - Create a private Amazon S3 bucket and a CloudFront distribution with origin access control and a function for single-page app routes. <br> - Route `/api/*` and `/live*` requests to the Application Load Balancer. | 30/11/2026 | 30/11/2026 | [Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html) <br> [Amazon CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html) <br> [Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html) |
| 3 | - Configure the publish workflow to assume an IAM role through an IAM OIDC identity provider, scoped to the `prod` environment and `sts.amazonaws.com` audience. <br> - Test publishing without long-lived access keys. | 01/12/2026 | 01/12/2026 | [IAM role trust policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-idp.html) |
| 4 | - Document the resource teardown order, including deleting the Application Load Balancer before the VPC. <br> - Rebuild the environment to check that the steps work again. | 02/12/2026 | 02/12/2026 | [Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html) |
| 5 | - Write eight console guides from AWS CloudFormation templates, one for each infrastructure layer. <br> - Assign the guides: Nhi takes IAM, network and ECR; Hào takes data; Thuận takes messaging; Đào takes the EKS cluster and add-ons. | 03/12/2026 | 03/12/2026 | [AWS CloudFormation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html) |
| 6 | - Check the draft guides for missing details. <br> - Answer teammates' questions as they write their pages. | 04/12/2026 | 04/12/2026 | |

### Week 7 Achievements:

&emsp;◉ Monday:
<br>&emsp;&emsp;○ Connected the private Amazon S3 bucket to CloudFront and corrected the origin path. The site then loaded as expected.

&emsp;◉ Tuesday:
<br>&emsp;&emsp;○ Scoped the IAM OIDC identity provider trust policy to the `prod` environment and `sts.amazonaws.com` audience. The publish workflow worked without long-lived access keys.

&emsp;◉ Wednesday:
<br>&emsp;&emsp;○ The first teardown left an Application Load Balancer behind, so the VPC could not be deleted. The order was corrected and the rebuild was tested.

&emsp;◉ Thursday:
<br>&emsp;&emsp;○ Assigned each infrastructure-layer guide to a teammate. The team covered IAM, network, ECR, data, messaging and the EKS cluster.

&emsp;◉ Friday:
<br>&emsp;&emsp;○ Checked the first guide drafts for missing details and answered the team's questions.