---
title: "Week 2 Worklog"
date: 2026-10-19
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Week 2 Objectives:

* Review CI/CD and container deployment concepts for the project.
* Sketch the first AWS architecture for RideNow and choose an initial way to run its services.
* Draft the project ERD and identify how the services own their data.
* Review the architecture and ERD with the team and agree on next steps.

| Day | Task | Start Date | Completion Date | Reference Material |
| :-: | :--- | :----------: | :-------------: | :--- |
| 2 | - Review Continuous Integration, Continuous Delivery and Continuous Deployment. <br> - Trace how a code change can move from development to a running service. | 19/10/2026 | 19/10/2026 | |
| 3 | - Review GitHub Actions and its workflow, runner, job and action concepts. <br> - Note how an automated workflow can build, test and deploy the project. | 20/10/2026 | 20/10/2026 | [GitHub Actions](https://docs.github.com/en/actions) |
| 4 | - Review Docker images, containers and Dockerfiles. <br> - Build and run an application in a container to refresh the deployment steps. | 21/10/2026 | 21/10/2026 | [Docker documentation](https://docs.docker.com/) |
| 5 | - Review Amazon ECS and Amazon ECR and how AWS runs and stores container workloads. <br> - Compare EC2, AWS Fargate and Amazon EKS, then sketch the first RideNow architecture with a VPC, private subnets, Amazon ECR, Amazon RDS, ElastiCache for Valkey and an Application Load Balancer. | 22/10/2026 | 22/10/2026 | [Amazon ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html) <br> [Amazon ECR](https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html) <br> [Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html) <br> [Amazon EKS on AWS Fargate](https://docs.aws.amazon.com/eks/latest/userguide/fargate.html) <br> [Amazon VPC](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html) <br> [Amazon RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html) <br> [ElastiCache for Valkey](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/WhatIs.html) <br> [Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html) |
| 6 | - Draft the first ERD for RideNow and map the main data relationships to the service boundaries. <br> - Review the architecture and ERD with the team, divide the next tasks and check the eight-week plan with the mentor. | 23/10/2026 | 23/10/2026 | |

### Week 2 Achievements:

&emsp;◉ Monday:
<br>&emsp;&emsp;○ Reviewed CI/CD and traced the steps between changing code and running an application.

&emsp;◉ Tuesday:
<br>&emsp;&emsp;○ Reviewed how GitHub Actions organizes workflows, runners, jobs and actions for automated project tasks.

&emsp;◉ Wednesday:
<br>&emsp;&emsp;○ Distinguished between a Docker image and a container, then built and ran an application in a container.

&emsp;◉ Thursday:
<br>&emsp;&emsp;○ Compared container options and chose Amazon EKS on AWS Fargate for the first architecture sketch. The diagram included the VPC, private subnets, image storage, database, cache and load balancer.

&emsp;◉ Friday:
<br>&emsp;&emsp;○ Drafted the first RideNow ERD and reviewed it with the team alongside the AWS architecture. The next tasks were agreed on, and the eight-week plan was checked with the mentor.