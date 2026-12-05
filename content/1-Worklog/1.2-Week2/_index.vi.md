---
title: "Worklog Tuần 2"
date: 2026-10-19
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2:

* Ôn lại CI/CD và kiến thức triển khai container phục vụ dự án.
* Phác thảo kiến trúc AWS đầu tiên cho RideNow và chọn cách chạy các service.
* Dựng ERD sơ bộ và xác định cách các service sở hữu dữ liệu.
* Cùng nhóm rà soát kiến trúc, ERD và thống nhất các bước tiếp theo.

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| :-: | :--- | :----------: | :-------------: | :--- |
| 2 | - Ôn lại Continuous Integration, Continuous Delivery và Continuous Deployment. <br> - Xem lại các bước từ lúc thay đổi code đến khi ứng dụng chạy. | 19/10/2026 | 19/10/2026 | |
| 3 | - Ôn lại GitHub Actions cùng các khái niệm workflow, runner, job và action. <br> - Tìm hiểu cách workflow tự động có thể build, test và deploy dự án. | 20/10/2026 | 20/10/2026 | [GitHub Actions](https://docs.github.com/en/actions) |
| 4 | - Ôn lại Docker image, container và Dockerfile. <br> - Build và chạy một ứng dụng trong container để nhớ lại các bước triển khai. | 21/10/2026 | 21/10/2026 | [Tài liệu Docker](https://docs.docker.com/) |
| 5 | - Ôn lại Amazon ECS và Amazon ECR, cũng như cách AWS chạy và lưu trữ container workload. <br> - So sánh EC2, AWS Fargate và Amazon EKS, rồi phác thảo kiến trúc RideNow đầu tiên gồm VPC, private subnet, Amazon ECR, Amazon RDS, ElastiCache for Valkey và Application Load Balancer. | 22/10/2026 | 22/10/2026 | [Amazon ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html) <br> [Amazon ECR](https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html) <br> [Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html) <br> [Amazon EKS trên AWS Fargate](https://docs.aws.amazon.com/eks/latest/userguide/fargate.html) <br> [Amazon VPC](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html) <br> [Amazon RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html) <br> [ElastiCache for Valkey](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/WhatIs.html) <br> [Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html) |
| 6 | - Dựng ERD đầu tiên cho RideNow và thể hiện các quan hệ dữ liệu chính theo ranh giới service. <br> - Cùng nhóm rà soát kiến trúc và ERD, chia các việc tiếp theo, rồi xem lại kế hoạch tám tuần với mentor. | 23/10/2026 | 23/10/2026 | |

### Kết quả tuần 2:

&emsp;◉ Thứ Hai:
<br>&emsp;&emsp;○ Ôn lại CI/CD và các bước từ lúc thay đổi code đến khi ứng dụng chạy.

&emsp;◉ Thứ Ba:
<br>&emsp;&emsp;○ Xem lại cách GitHub Actions tổ chức workflow, runner, job và action để tự động hóa các công việc của dự án.

&emsp;◉ Thứ Tư:
<br>&emsp;&emsp;○ Phân biệt Docker image với container, rồi build và chạy thử một ứng dụng trong container.

&emsp;◉ Thứ Năm:
<br>&emsp;&emsp;○ So sánh các lựa chọn chạy container và chọn Amazon EKS trên AWS Fargate cho bản phác thảo kiến trúc đầu tiên. Sơ đồ gồm VPC, private subnet, nơi lưu image, database, cache và load balancer.

&emsp;◉ Thứ Sáu:
<br>&emsp;&emsp;○ Dựng ERD đầu tiên cho RideNow và cùng nhóm rà soát với sơ đồ kiến trúc AWS. Cả nhóm thống nhất các việc tiếp theo và xem lại kế hoạch tám tuần với mentor.