---
title: "Worklog Tuần 7"
date: 2026-11-23
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

* Lưu frontend trong Amazon S3 bucket riêng tư và phân phối qua CloudFront.
* Ghi lại và kiểm thử cách xóa, dựng lại môi trường AWS.
* Soạn guide trên console từ AWS CloudFormation template và chia việc với cả nhóm.

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| :-: | :--- | :----------: | :-------------: | :--- |
| 2 | - Tạo Amazon S3 bucket riêng tư và CloudFront distribution với origin access control cùng function xử lý route cho single-page app. <br> - Định tuyến request `/api/*` và `/live*` tới Application Load Balancer. | 30/11/2026 | 30/11/2026 | [Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html) <br> [Amazon CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html) <br> [Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html) |
| 3 | - Cấu hình quy trình publish đảm nhận IAM role qua nhà cung cấp danh tính OIDC của IAM, giới hạn trust policy ở môi trường `prod` và audience `sts.amazonaws.com`. <br> - Kiểm thử publish mà không dùng access key dài hạn. | 01/12/2026 | 01/12/2026 | [IAM role trust policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-idp.html) |
| 4 | - Ghi lại thứ tự xóa tài nguyên, trong đó Application Load Balancer được xóa trước VPC. <br> - Dựng lại môi trường để kiểm tra các bước có thể thực hiện lại. | 02/12/2026 | 02/12/2026 | [Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html) |
| 5 | - Viết tám guide trên console dựa trên AWS CloudFormation template, mỗi tầng hạ tầng một guide. <br> - Chia guide: Nhi phụ trách IAM, network và ECR; Hào phụ trách data; Thuận phụ trách messaging; Đào phụ trách EKS cluster và add-on. | 03/12/2026 | 03/12/2026 | [AWS CloudFormation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html) |
| 6 | - Rà soát bản nháp guide để tìm thông tin còn thiếu. <br> - Trả lời câu hỏi của các bạn trong lúc viết nội dung. | 04/12/2026 | 04/12/2026 | |

### Kết quả tuần 7:

&emsp;◉ Thứ Hai:
<br>&emsp;&emsp;○ Kết nối Amazon S3 bucket riêng tư với CloudFront và sửa origin path. Sau đó site tải đúng như mong đợi.

&emsp;◉ Thứ Ba:
<br>&emsp;&emsp;○ Trust policy của nhà cung cấp danh tính OIDC của IAM được giới hạn ở môi trường `prod` và audience `sts.amazonaws.com`. Quy trình publish chạy được mà không cần access key dài hạn.

&emsp;◉ Thứ Tư:
<br>&emsp;&emsp;○ Lần đầu xóa tài nguyên, Application Load Balancer bị bỏ sót nên VPC chưa thể xóa. Thứ tự được điều chỉnh và môi trường được kiểm thử lại.

&emsp;◉ Thứ Năm:
<br>&emsp;&emsp;○ Guide được chia theo từng tầng hạ tầng. Cả nhóm phụ trách các phần IAM, network, ECR, data, messaging và EKS cluster.

&emsp;◉ Thứ Sáu:
<br>&emsp;&emsp;○ Rà soát bản nháp đầu tiên để tìm thông tin còn thiếu và trả lời câu hỏi của cả nhóm.