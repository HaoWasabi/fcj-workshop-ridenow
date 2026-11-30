---
title: "Blog 1"
date: 2026-09-17
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

## Amazon ElastiCache for Valkey - Không chỉ là cache: dùng thế nào và khi nào nên dùng?

Nếu được hỏi "Redis dùng để làm gì?", có lẽ phần lớn chúng ta sẽ trả lời:

> "Để cache."

Câu trả lời đó đúng, nhưng chưa đủ. Khi xây dựng một hệ thống đặt xe dạng microservices trên AWS, nhóm mình dùng **Amazon ElastiCache for Valkey** cho năm việc khác nhau, và cache lại là việc nhỏ nhất.

Trong bài viết này, mình sẽ giới thiệu ElastiCache for Valkey là gì, các cách dùng phổ biến, và quan trọng nhất là **khi nào nên dùng, khi nào không**.

### Valkey là gì? ElastiCache là gì?

**Valkey** là một kho dữ liệu key-value nằm trong bộ nhớ (in-memory), mã nguồn mở, được cộng đồng phát triển dưới sự bảo trợ của Linux Foundation. Valkey ra đời năm 2024 dưới dạng một bản fork của Redis, sau khi Redis thay đổi giấy phép.

Điều quan trọng nhất cần biết: **Valkey tương thích với giao thức Redis**. Các thư viện Redis client, các lệnh như `SET`, `GET`, `GEOSEARCH`, `XADD`... đều dùng được mà không cần sửa code.

**Amazon ElastiCache** là dịch vụ được quản lý của AWS để chạy các kho dữ liệu in-memory. Thay vì tự cài Valkey lên EC2, tự vá lỗi, tự cấu hình replication và failover, AWS lo phần đó cho bạn. ElastiCache hiện hỗ trợ ba engine: Valkey, Redis OSS và Memcached.

Vì sao nên chọn Valkey thay vì Redis OSS trên ElastiCache?

* **Rẻ hơn.** Theo AWS, giá ElastiCache for Valkey thấp hơn Redis OSS (khoảng 20% với node-based và 33% với serverless).
* **Tương thích.** Chuyển từ Redis sang Valkey gần như không phải sửa code. Trong project của nhóm mình, chỉ cần đổi biến môi trường trỏ tới endpoint mới.
* **Mã nguồn mở thực sự**, được nhiều nhà cung cấp cloud cùng đóng góp.

### Các cách dùng Valkey

Valkey không chỉ lưu cặp key-value. Nó có nhiều cấu trúc dữ liệu, mỗi cấu trúc giải quyết một bài toán riêng. Dưới đây là năm cách nhóm mình đã dùng trong project.

![Một cụm Amazon ElastiCache for Valkey, năm vai trò](/fcj-workshop-ridenow/images/3-BlogsPosted/3.1-Blog1/valkey-five-roles.png)

*Hình 1. Năm vai trò của Valkey trong project của nhóm.*

#### 1. Cache-aside: cách dùng quen thuộc nhất

Ứng dụng đọc dữ liệu từ cache trước. Nếu không có (cache miss), ứng dụng đọc từ database rồi ghi vào cache kèm thời gian hết hạn (TTL). Khi dữ liệu thay đổi, xoá key trong cache.

```
GET driver:profile:42                         # thử đọc từ cache
SET driver:profile:42 "{...}" EX 300          # cache miss -> ghi lại, hết hạn sau 300 giây
DEL driver:profile:42                         # dữ liệu thay đổi -> xoá cache
```

Ví dụ trong project: hồ sơ tài xế được đọc rất nhiều nhưng hiếm khi đổi, nên được cache.

#### 2. Lưu trữ chính cho dữ liệu tạm thời

Có những dữ liệu không cần nằm trong database, ví dụ **vị trí hiện tại của tài xế**. Dữ liệu này thay đổi vài giây một lần và chỉ có giá trị trong thời gian ngắn. Ghi nó vào Postgres sẽ gây tải lớn mà không mang lại lợi ích gì.

Giải pháp là lưu thẳng trong Valkey, kèm TTL. Nếu dữ liệu mất, ứng dụng tài xế sẽ gửi lại vị trí mới.

#### 3. GEO: tìm kiếm theo vị trí

Valkey có sẵn chỉ mục không gian. Bài toán "tìm tài xế trong bán kính 3 km quanh điểm đón" chỉ cần hai lệnh:

```
GEOADD drivers:geo 106.70 10.77 driver:42
GEOSEARCH drivers:geo FROMLONLAT 106.69 10.78 BYRADIUS 3 km ASC COUNT 5
```

Mọi thứ nằm trong bộ nhớ nên rất nhanh, không cần database có hỗ trợ không gian.

#### 4. Pub/Sub: phát tin theo thời gian thực

Một bên `PUBLISH` tin nhắn lên một channel, mọi bên đang `SUBSCRIBE` channel đó đều nhận được ngay. Nhóm mình dùng Pub/Sub để đẩy vị trí tài xế tới hành khách đang theo dõi chuyến đi.

Lưu ý quan trọng: **Pub/Sub không phải hàng đợi**. Nó là kiểu fire-and-forget: nếu bên nhận đang tắt, tin nhắn mất vĩnh viễn, không được lưu, không retry. Điều này chấp nhận được với vị trí GPS (vị trí mới thay thế vị trí cũ), nhưng không bao giờ dùng được cho thanh toán.

#### 5. Streams: log có consumer group

Stream giống một log chỉ ghi thêm. Khác với Pub/Sub, dữ liệu **được giữ lại** cho tới khi được xác nhận đã xử lý.

```
XADD driver-locations MAXLEN ~ 10000 * driverId 42 lat 10.77 lon 106.70
XREADGROUP GROUP matching worker-1 COUNT 10 STREAMS driver-locations >
XACK driver-locations matching <entry-id>
```

Với **consumer group**, mỗi mục chỉ được giao cho một consumer. Nếu consumer chết giữa chừng, mục chưa được ack có thể được consumer khác nhận lại. Trong project, nhóm mình chuyển một mục sang dead-letter stream sau 5 lần xử lý thất bại.

Stream là lựa chọn ở giữa: bền hơn Pub/Sub, nhưng nhẹ và rẻ hơn SQS khi dữ liệu có tần suất rất cao.

### Khi nào nên dùng, khi nào không?

Đây là phần mình thấy giá trị nhất sau project. Valkey rất mạnh, nhưng không phải công cụ cho mọi bài toán.

| Nhu cầu | Nên dùng | Không nên dùng |
|---|---|---|
| Giảm tải đọc cho dữ liệu đọc nhiều, ít đổi | Valkey (cache-aside) | Cache mọi thứ "cho chắc" |
| Dữ liệu tạm, thay đổi liên tục, mất cũng được | Valkey (có TTL) | Postgres / RDS |
| Tìm kiếm theo vị trí, bảng xếp hạng | Valkey (GEO, sorted set) | Quét toàn bảng trong database |
| Đẩy cập nhật thời gian thực, chấp nhận mất | Valkey Pub/Sub | SQS |
| Cập nhật tần suất cao, không được bỏ sót | Valkey Streams | Pub/Sub (mất khi consumer tắt) |
| Công việc phải được xử lý chắc chắn, có retry | Amazon SQS (+ DLQ) | Valkey Pub/Sub |
| Một sự kiện, nhiều bên cùng nhận | Amazon SNS -> SQS | Valkey Pub/Sub |
| Dữ liệu cần bền vững lâu dài | RDS / Aurora / DynamoDB | Valkey |

Với cache, nhóm mình đặt ra một quy tắc đơn giản. Chỉ cache khi **cả ba** điều sau cùng đúng:

* Dữ liệu được đọc nhiều hơn rất nhiều so với tần suất thay đổi.
* Ứng dụng chấp nhận dữ liệu cũ trong khoảng TTL.
* Đó là đường đọc thực sự chậm, đã được đo đạc.

Nếu không, mặc định là **không cache**. Ví dụ, nhóm mình không cache trạng thái chuyến đi, vì đọc nhầm trạng thái cũ có thể khiến hai tài xế cùng nhận một chuyến.

### Lưu ý về chi phí và bảo mật

* **Node-based tính tiền theo giờ** ngay từ khi tạo, kể cả khi không có traffic. Nếu chỉ thực hành, hãy xoá cluster khi xong.
* **Luôn đặt trong private subnet** và giới hạn security group theo nguồn cụ thể.

![Security group riêng cho Valkey](/fcj-workshop-ridenow/images/3-BlogsPosted/3.1-Blog1/valkey-security-group.png)

*Hình 2. Gắn security group riêng cho Valkey (`ridenow-prod-redis-sg`), tách khỏi security group của cluster EKS.*
* **Cân nhắc backup.** Nếu dữ liệu chỉ là trạng thái tạm có thể tạo lại, có thể tắt automatic backup để tiết kiệm. Nếu Valkey giữ dữ liệu quan trọng, hãy bật.
* **Chạy local trước.** Vì tương thích giao thức Redis, bạn có thể phát triển với một container `valkey/valkey` bằng Docker, rồi trỏ sang ElastiCache khi triển khai mà không sửa code.

### Lời kết

Trước project, mình chỉ biết Redis như một lớp cache. Sau khi dùng ElastiCache for Valkey, mình nhận ra giá trị thực sự của nó nằm ở các cấu trúc dữ liệu: GEO, Pub/Sub, Streams. Chúng giúp giải quyết nhiều bài toán mà không cần thêm dịch vụ khác.

Nhưng bài học lớn nhất lại là biết **khi nào không dùng nó**. Valkey cho dữ liệu nhanh và tạm thời, SQS và SNS cho sự kiện không được phép mất, database cho dữ liệu cần bền vững. Mỗi công cụ làm đúng một việc thì hệ thống sẽ đơn giản và dễ vận hành hơn.

Hy vọng bài viết giúp các bạn có thêm một lựa chọn khi thiết kế hệ thống trên AWS.

### Tài liệu tham khảo

* [What is Amazon ElastiCache? - AWS Documentation](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/WhatIs.html)
* [Amazon ElastiCache Pricing](https://aws.amazon.com/elasticache/pricing/)
* [Valkey](https://valkey.io/)
* [Valkey Pub/Sub](https://valkey.io/topics/pubsub/)
* [Introduction to Valkey Streams](https://valkey.io/topics/streams-intro/)
* [GEOSEARCH - Valkey commands](https://valkey.io/commands/geosearch/)

### Link bài viết

[Amazon ElastiCache for Valkey - Không chỉ là cache: dùng thế nào và khi nào nên dùng?](https://web.facebook.com/groups/awsstudygroupfcj/permalink/2353377138760578/?rdid=jg1IPNKFI0uo3t6P#)
