---
title: "Week 5 Worklog"
date: 2026-11-09
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives:

* Build the data layer: databases, secrets, encryption.
* Build the messaging layer: SNS, SQS and the cache for live driver positions.
* Check that events flow the way we designed them.
* Review and practice key AWS services used in the project: VPC, RDS, KMS, Secrets Manager, SNS, SQS and ElastiCache.

| Day | Task | Start Date | Completion Date | Reference Material |
| :-: | :--- | :----------: | :-------------: | :--- |
| 2 | - Review VPC networking basics and practice checking subnet and security group access. <br> - Create the KMS key, DB subnet group and first RDS PostgreSQL instance; verify it only accepts traffic from inside the VPC. | 09/11/2026 | 09/11/2026 | [Amazon VPC](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html) <br> [Amazon RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html) <br> [AWS KMS](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html) |
| 3 | - Review RDS and Secrets Manager, then create the other five databases. <br> - Use RDS-managed master secrets so database passwords do not need to be viewed or typed. | 10/11/2026 | 10/11/2026 | [Amazon RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html) <br> [AWS Secrets Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html) |
| 4 | - Review the SNS and SQS message flow, then create the SNS topic, three queues with dead-letter queues, and filtered subscriptions. <br> - Configure queue policies so only the topic can send messages. | 11/11/2026 | 11/11/2026 | [Amazon SNS](https://docs.aws.amazon.com/sns/latest/dg/welcome.html) <br> [Amazon SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html) |
| 5 | - Review ElastiCache for Valkey and practice checking its network access. <br> - Create the replication group for live driver state, geo lookup and the location stream, and configure its security group rules. | 12/11/2026 | 12/11/2026 | [Amazon ElastiCache](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/WhatIs.html) |
| 6 | - Practice sending test events through SNS and checking that they reach the correct SQS queues. | 13/11/2026 | 13/11/2026 | |

### Week 5 Achievements:

&emsp;◉ Monday:
<br>&emsp;&emsp;○ First database up. Multi-AZ takes a long time to create, so I learned to start it and do something else.

&emsp;◉ Tuesday:
<br>&emsp;&emsp;○ Six databases, six secrets, zero passwords in our notes.

&emsp;◉ Wednesday:
<br>&emsp;&emsp;○ A message did not arrive because my queue policy had the wrong topic ARN. The dead-letter queue helped me notice it.

&emsp;◉ Thursday:
<br>&emsp;&emsp;○ Cache reachable from the cluster security group only.

&emsp;◉ Friday:
<br>&emsp;&emsp;○ Events flow the way we drew them on the whiteboard in week 2.