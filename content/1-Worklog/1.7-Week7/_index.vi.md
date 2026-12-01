---
title: "Worklog Tuần 7"
date: 2026-11-23
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

* Host frontend trên S3 và CloudFront và thiết lập cách triển khai nó.
* Làm cho môi trường dễ xóa và dựng lại.
* Biến những gì đã dựng thành các guide từng bước trên console và giao phần cho cả nhóm.

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| :-: | :--- | :----------: | :-------------: | :--- |
| 2 | - Tạo S3 bucket riêng tư, origin access control và CloudFront distribution. <br> - Định tuyến `/api/*` và `/live*` tới load balancer. | 23/11/2026 | 23/11/2026 | [Amazon CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html) |
| 3 | - Thiết lập quy trình publish với nhà cung cấp danh tính OIDC của IAM và trust policy giới hạn ở môi trường prod. <br> - Cấu hình role để publish không cần access key. <br> - Thử publish và rollback. | 24/11/2026 | 24/11/2026 | [IAM OIDC identity providers](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_create_oidc.html) |
| 4 | - Viết thứ tự xóa tài nguyên và thử trên một môi trường đầy đủ. <br> - Dựng lại toàn bộ từ đầu để chứng minh các bước lặp lại được. | 25/11/2026 | 25/11/2026 | |
| 5 | - Viết tám guide trên console, mỗi tầng một guide, từ các template CloudFormation của mình. <br> - Giao guide: Nhi lo IAM, network và ECR, Hào lo data, Thuận lo messaging, Đào lo EKS cluster và add-ons. | 26/11/2026 | 26/11/2026 | [AWS CloudFormation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html) |
| 6 | - Viết script kiểm tra guide để lỗi lộ ra sớm. <br> - Trả lời những câu hỏi đầu tiên của các bạn khi bắt đầu viết trang của mình. | 27/11/2026 | 27/11/2026 | |

### Kết quả tuần 7:

&emsp;◉ Thứ Hai:
<br>&emsp;&emsp;○ Site mở được qua CloudFront ngay lần đầu sau khi mình sửa origin path.

&emsp;◉ Thứ Ba:
<br>&emsp;&emsp;○ Quy trình publish xác thực với nhà cung cấp danh tính OIDC của IAM và assume role giới hạn ở môi trường prod. Không cần key. Mình thích cảm giác gọn gàng đó.

&emsp;◉ Thứ Tư:
<br>&emsp;&emsp;○ Lần xóa đầu tiên còn sót một load balancer nên không xóa được VPC. Mình sửa thứ tự và ghi chú in đậm.

&emsp;◉ Thứ Năm:
<br>&emsp;&emsp;○ Ai cũng có phần guide rõ ràng. Chia theo tầng giúp dễ nói ai sở hữu phần nào.

&emsp;◉ Thứ Sáu:
<br>&emsp;&emsp;○ Script đã bắt được vài tên bị thiếu trong các bản nháp đầu.