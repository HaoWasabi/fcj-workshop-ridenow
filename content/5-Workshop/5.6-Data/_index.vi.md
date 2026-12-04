---
title : "Database: KMS Key và các RDS PostgreSQL Instance"
date : 2024-01-01
weight : 6
chapter : false
pre : " <b> 5.6. </b> "
---

Trang này tạo tầng dữ liệu của môi trường `prod`: một khoá KMS, một DB subnet group và sáu instance PostgreSQL được mã hoá trên Amazon RDS, mỗi service một instance. RDS tự tạo và lưu mật khẩu master trong AWS Secrets Manager, nên bạn không phải gõ hay lưu mật khẩu. Mỗi service sở hữu database riêng và không database nào tham chiếu đến database khác.

## 5.6.1. Create the resources

Mở bảng điều khiển AWS (console) ở region Asia Pacific (Singapore) `ap-southeast-1`. Làm ba bước theo thứ tự.

### 5.6.1.1. KMS key (`DbKmsKey`, `DbKmsAlias`)

1. Vào **KMS -> Customer managed keys -> Create key**.

![KMS](/fcj-workshop-ridenow/images/5-Workshop/5.6-Data/kms-create-form-160537.png)

2. Đặt **Key type** là `Symmetric`.
3. Đặt **Key usage** là `Encrypt and decrypt`.
4. Trong **Advanced options**, đặt **Key material origin** là `KMS`.
5. Trong **Advanced options**, đặt **Regionality** là `Single-Region key`.
6. Chọn **Next**.

![KMS](/fcj-workshop-ridenow/images/5-Workshop/5.6-Data/kms-create-form-160637.png)

7. Đặt **Alias** là `ridenow-prod-rds`. Console hiển thị là `alias/ridenow-prod-rds`.
8. Đặt **Description** là `ridenow-prod RDS encryption key`.
9. Chọn **Next**.

![KMS](/fcj-workshop-ridenow/images/5-Workshop/5.6-Data/kms-create-form-163901.png)

10. Trong **Key administrators**, chọn IAM user hoặc role của chính bạn.
11. Giữ nguyên **Allow key administrators to delete this key** đã chọn, rồi chọn **Next**.

![KMS](/fcj-workshop-ridenow/images/5-Workshop/5.6-Data/kms-create-form-160908.png)

12. Trong **Key users**, không chọn gì, rồi chọn **Next**.
13. Ở **Review**, chọn **Finish**.

![KMS](/fcj-workshop-ridenow/images/5-Workshop/5.6-Data/kms-create-form-165227.png)

14. Mở khoá vừa tạo và vào **Key policy -> Edit**.

![KMS](/fcj-workshop-ridenow/images/5-Workshop/5.6-Data/kms-create-form-161038.png)

15. Chạy lệnh bên dưới trong shell, sao chép JSON được in ra và dán đè lên toàn bộ policy.

```bash
cat <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowAccountAdmin",
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::${ACCOUNT_ID}:root" },
      "Action": "kms:*",
      "Resource": "*"
    }
  ]
}
EOF
```
![KMS](/fcj-workshop-ridenow/images/5-Workshop/5.6-Data/kms-create-form-161220.png)

16. Chọn **Save changes**.
17. Vào tab **Key rotation** và chọn **Edit**.
18. Chọn **Enable automatic key rotation**, rồi chọn **Save**.

![KMS](/fcj-workshop-ridenow/images/5-Workshop/5.6-Data/kms-create-form-161127.png)

Lệnh in ra policy với ID tài khoản của chính bạn. Wizard tự ghi một policy mặc định, nên phần thay thế này là phần khớp với template.

### 5.6.1.2. DB subnet group (`DbSubnetGroup`)

1. Vào **RDS -> Subnet groups -> Create DB subnet group**.
2. Đặt **Name** là `ridenow-prod-db-subnet-group`.
3. Đặt **Description** là `ridenow-prod RDS private subnets`.
4. Đặt **VPC** là `ridenow-prod-vpc`.
5. Trong **Availability Zones**, chọn hai zone của `ridenow-prod-private-1` và `ridenow-prod-private-2`.
6. Trong **Subnets**, chọn hai private subnet. Kiểm tra CIDR trong **VPC -> Subnets** và không chọn `ridenow-prod-public-*`.
7. Chọn **Create**.

![RDS Subnet groups](/fcj-workshop-ridenow/images/5-Workshop/5.6-Data/dbsubnet-create-form-155724.png)

![RDS Subnet groups](/fcj-workshop-ridenow/images/5-Workshop/5.6-Data/dbsubnet-create-form-155829.png)

![RDS Subnet groups](/fcj-workshop-ridenow/images/5-Workshop/5.6-Data/dbsubnet-create-form-155850.png)

### 5.6.1.3. Sáu RDS instance

Tạo sáu database lần lượt từng cái. Mỗi database có một đề mục riêng bên dưới với đầy đủ giá trị. Mỗi instance mất 10 đến 20 phút để tạo, nên hãy bắt đầu instance tiếp theo khi instance trước đang ở trạng thái Creating.

#### Quy trình thực hiện

Lần lượt khởi tạo các database *user_service, driver_service, trip_service, payment_service, matching_service, notification_service.* theo quy trình.

![RDS Instance](/fcj-workshop-ridenow/images/5-Workshop/5.6-Data/rds-create-form-121117.png)

1. **Khởi tạo & Engine:** Vào RDS -> Databases -> Create database -> Standard create. Chọn PostgreSQL bản 17.x mới nhất, template Dev/Test.

![RDS Instance](/fcj-workshop-ridenow/images/5-Workshop/5.6-Data/rds-create-form-115714.png)

2. **Availability & Instance:** Chọn `Multi-AZ DB instance` (không chọn DB cluster); instance class `Burstable classes` -> `db.t4g.micro.` (hoặc `db.t3g.micro.`).

![RDS Instance](/fcj-workshop-ridenow/images/5-Workshop/5.6-Data/rds-create-form-115732.png)

![RDS Instance](/fcj-workshop-ridenow/images/5-Workshop/5.6-Data/rds-create-form-120153.png)

3. **Storage:** Chọn `General Purpose SSD (gp3)`, 20 GiB, tắt storage autoscaling.

![RDS Instance](/fcj-workshop-ridenow/images/5-Workshop/5.6-Data/rds-create-form-144332.png)

4. **Connectivity:** Không gắn EC2, mạng IPv4, VPC: `ridenow-prod-vpc`, DB subnet group: `ridenow-prod-db-subnet-group`, Public access: `No`. Chọn SG `ridenow-prod-db-sg`, xoá SG `default`, Availability Zone: `No preference`.

![RDS Instance](/fcj-workshop-ridenow/images/5-Workshop/5.6-Data/rds-create-form-120228.png)

![RDS Instance](/fcj-workshop-ridenow/images/5-Workshop/5.6-Data/rds-create-form-144919.png)

5. **Authentication & Monitoring:** Chọn `Password authentication`; tắt `Performance Insights` và `Enhanced monitoring`.

![RDS Instance](/fcj-workshop-ridenow/images/5-Workshop/5.6-Data/rds-create-form-145426.png)

![RDS Instance](/fcj-workshop-ridenow/images/5-Workshop/5.6-Data/rds-create-form-120511.png)


6. **Additional configuration & Tạo:**
    - **Đặt Initial database name** theo bảng trên (ví dụ: user_service).
    - **Settings:** chọn Managed in AWS Secrets Manager, secret encryption key `alias/ridenow-prod-rds`.
    - **Backup & Encryption:** bật automated backups (30 ngày), bật encryption với KMS key `alias/ridenow-prod-rds`, giữ Enable auto minor version upgrade, tắt deletion protection.
    - Nhấn **Create database.**

![RDS Instance](/fcj-workshop-ridenow/images/5-Workshop/5.6-Data/rds-create-form-120833.png)

![RDS Instance](/fcj-workshop-ridenow/images/5-Workshop/5.6-Data/rds-create-form-120858.png)

![RDS Instance](/fcj-workshop-ridenow/images/5-Workshop/5.6-Data/rds-create-form-120550.png)

> Với **NotificationDb:** Giữ mặc định cho mọi mục không được liệt kê. Khi xoá instance sau này, hãy giữ **Create final snapshot** được chọn.

## 5.6.2. Values to record

Hãy chạy khối thứ hai của phần Set variables ngay bây giờ. Các giá trị dưới đây được tra cứu tự động, nên bạn không phải sao chép gì bằng tay. Các trang sau lặp lại cùng các lệnh tra cứu ở đầu trang.

| Biến | Giá trị | Dùng ở |
|---|---|---|
| `RDS_KMS_KEY_ARN` | ARN của khoá phía sau `alias/ridenow-prod-rds` | 5.8 (policy cho phép External Secrets giải mã secret database) |
| `USER_DB_ENDPOINT`, `DRIVER_DB_ENDPOINT`, `TRIP_DB_ENDPOINT`, `PAYMENT_DB_ENDPOINT`, `MATCHING_DB_ENDPOINT`, `NOTIFICATION_DB_ENDPOINT` | Tên host của từng instance | 5.9 (kết nối database của từng workload) |
| `USER_DB_SECRET_ARN`, `DRIVER_DB_SECRET_ARN`, `TRIP_DB_SECRET_ARN`, `PAYMENT_DB_SECRET_ARN`, `MATCHING_DB_SECRET_ARN`, `NOTIFICATION_DB_SECRET_ARN` | ARN của secret master do RDS quản lý của từng instance | 5.8 (secret database do External Secrets đọc) |

Cả mười ba giá trị đều có lệnh tra cứu, nên không giá trị nào là Manual_Value. Console hiển thị cùng dữ liệu ở **RDS -> Databases -> instance -> Connectivity & security** (endpoint) và **Configuration** (master credentials ARN).

## 5.6.3. Post-deploy steps

Trang này không cần bước nào sau khi triển khai. Rule inbound cho phép cluster truy cập database qua cổng 5432 được tạo ở 5.9.

## 5.6.4. Verify

Chạy các lệnh sau trong cùng shell:

```bash
aws rds describe-db-instances \
  --query "DBInstances[?starts_with(DBInstanceIdentifier,'ridenow-prod-')].[DBInstanceIdentifier,DBInstanceStatus,StorageEncrypted,MultiAZ,PubliclyAccessible,BackupRetentionPeriod]" \
  --output table
aws kms get-key-rotation-status --key-id "alias/${CLUSTER_NAME}-rds" --query KeyRotationEnabled --output text
```

Kết quả mong đợi: sáu dòng, mỗi dòng có `available`, `True`, `True`, `False` và `30`; sau đó là `True` cho key rotation. 

![Verify](/fcj-workshop-ridenow/images/5-Workshop/5.6-Data/verify-170541.png)

Nếu thiếu dòng hoặc trạng thái chưa là `available`, hãy mở **RDS -> Databases -> instance đó -> Logs & events**.

```bash
aws rds describe-db-instances \
  --query "DBInstances[?starts_with(DBInstanceIdentifier,'ridenow-prod-')].VpcSecurityGroups[].VpcSecurityGroupId" \
  --output text | tr '\t' '\n' | sort -u
echo "DB_SG_ID=$DB_SG_ID"
aws secretsmanager describe-secret --secret-id "$USER_DB_SECRET_ARN" --query KmsKeyId --output text
```

Kết quả mong đợi: dòng đầu là ID security group trùng với `DB_SG_ID` (chỉ một dòng), và dòng cuối là key ARN của `alias/ridenow-prod-rds`:

```text
sg-0fff...
DB_SG_ID=sg-0fff...
arn:aws:kms:ap-southeast-1:123456789012:key/1234abcd-...
```

