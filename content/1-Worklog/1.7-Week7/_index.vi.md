---
title: "Worklog Tuần 7"
date: 2026-11-23
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

* Em lưu trữ frontend trên Amazon S3 và CloudFront, đồng thời cấu hình các route.
* Em ghi lại cách xóa và dựng lại môi trường AWS.
* Em viết guide trên console từ các template CloudFormation và chia phần cho cả nhóm.

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| :-: | :--- | :----------: | :-------------: | :--- |
| 2 | - Em tạo Amazon S3 bucket riêng tư và CloudFront distribution với origin access control cùng function cho route của single-page app. <br> - Em định tuyến `/api/*` và `/live*` tới Application Load Balancer. | 30/11/2026 | 30/11/2026 | [Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html) <br> [Amazon CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html) |
| 3 | - Em cấu hình quy trình publish dùng nhà cung cấp danh tính OIDC của IAM với trust policy giới hạn ở môi trường `prod` và audience `sts.amazonaws.com`. <br> - Em thử publish mà không dùng access key dài hạn. | 01/12/2026 | 01/12/2026 | [IAM OIDC identity providers](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_create_oidc.html) |
| 4 | - Em ghi lại và thử thứ tự xóa tài nguyên, trong đó xóa Application Load Balancer trước VPC. <br> - Em dựng lại môi trường để kiểm tra các bước có thể lặp lại. | 02/12/2026 | 02/12/2026 | [Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html) |
| 5 | - Em viết tám guide trên console từ các template AWS CloudFormation, mỗi tầng một guide. <br> - Em chia guide: Nhi phụ trách IAM, network và ECR; Hào phụ trách data; Thuận phụ trách messaging; Đào phụ trách EKS cluster và add-on. | 03/12/2026 | 03/12/2026 | [AWS CloudFormation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html) |
| 6 | - Em viết script kiểm tra các guide để tìm thông tin còn thiếu. <br> - Em trả lời câu hỏi của các bạn khi viết bản nháp. | 04/12/2026 | 04/12/2026 | |

### Kết quả tuần 7:

&emsp;◉ Thứ Hai:
<br>&emsp;&emsp;○ Em kết nối bucket S3 riêng tư với CloudFront và sửa origin path. Sau đó site đã mở đúng như mong đợi.

&emsp;◉ Thứ Ba:
<br>&emsp;&emsp;○ Em giới hạn trust policy của nhà cung cấp danh tính OIDC của IAM ở môi trường `prod` và audience `sts.amazonaws.com`. Quy trình publish chạy được mà không cần access key dài hạn.

&emsp;◉ Thứ Tư:
<br>&emsp;&emsp;○ Lần đầu xóa tài nguyên, em để sót Application Load Balancer nên không xóa được VPC. Em sửa thứ tự và thử dựng lại môi trường.

&emsp;◉ Thứ Năm:
<br>&emsp;&emsp;○ Em chia guide trên console theo từng tầng cho các bạn, gồm IAM, network, ECR, data, messaging và EKS.

&emsp;◉ Thứ Sáu:
<br>&emsp;&emsp;○ Em dùng script kiểm tra các bản nháp đầu tiên và trả lời câu hỏi của cả nhóm.