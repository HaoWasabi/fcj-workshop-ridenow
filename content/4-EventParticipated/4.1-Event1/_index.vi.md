---
title: "Prove It Arena"
date: 2026-10-31
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

### Mục tiêu của sự kiện

- Đem những gì đã học từ hai buổi trước, **Day 01: Govern** (quản trị AI Agent) và **Day 02: Investigate** (truy tìm nguyên nhân gốc rễ), vào một cuộc thi thực chiến có giới hạn thời gian chặt chẽ.
- Rà soát một kiến trúc đám mây theo **5 trụ cột của AWS Well-Architected Framework** ở Vòng 1, sau đó điều tra một sự cố đang xảy ra trong môi trường chưa từng thấy ở Vòng 2.
- Luyện cách viết báo cáo kỹ thuật (**Investigation Dossier**) theo chuẩn bằng chứng gồm bốn nhãn *Verified, Inferred, Assumed, Blocked*, đồng thời tận dụng nhận xét của **AI Judge** để chỉnh sửa lập luận qua từng phiên bản.
- Hoàn tất bộ ba sản phẩm thực hành (*Portfolio Artifacts*) để nhận chứng nhận **Agentic Cloud Operator**, và cạnh tranh danh hiệu **Prove It Champion / Runner-up** cùng suất tham gia **CloudThinker Ambassador Program**.

### Nội dung nổi bật

#### Tổng quan đấu trường & Luật chơi (Prove It Arena)

- **Thông tin tổ chức:** Sự kiện diễn ra ngày **19/09/2026** tại ba điểm cầu: TP.HCM (văn phòng AWS, tầng 26 tòa Bitexco Financial Tower), Hà Nội và Đà Nẵng. Đây là buổi khép lại chuỗi workshop **CloudThinker × FCAJ**.
- **Cách thức thi đấu:**
  * Mỗi đội gồm 1–4 người, đăng nhập `arena.cloudthinker.io` bằng mã đội và nhận **hai môi trường cloud hoàn toàn mới**, không phải tự thiết lập credentials.
  * **Chỉ đọc, không được sửa:** AI Agent chỉ được xem tài nguyên, cấu hình, telemetry và log; không được thay đổi hạ tầng hay đọc Secrets. Mọi đề xuất xử lý trong báo cáo đều phải nêu rõ *owner*, tức người có thẩm quyền phê duyệt.
  * **Che thông tin nhạy cảm (*Redaction*):** Account ID, ARN, endpoint, hostname và dữ liệu khách hàng phải được ẩn trước khi nộp.
- **Lịch trình 150 phút:**
  1. **Leadership Intro & Briefing (20 phút):** khai mạc, giải thích luật, giới thiệu đồng hồ đếm ngược và bảng xếp hạng.
  2. **Community Share (30 phút):** ba đội đại diện ba thành phố trình bày báo cáo xuất sắc của Day 01 và Day 02, trong lúc các đội đăng nhập Arena.
  3. **Round 1 – Find the Gaps (25 phút · 30 điểm):** đánh giá hệ thống theo 5 trụ cột, bảng điểm công khai.
  4. **Break (10 phút):** nghỉ giải lao và đóng cổng nộp bài Vòng 1.
  5. **Round 2 – Find the Cause (45 phút · 70 điểm):** điều tra sự cố, bảng điểm bị ẩn cho đến lúc công bố.
  6. **Reveal and Close (20 phút):** mở điểm, ban tổ chức giải đáp đáp án chuẩn và vinh danh **Prove It Champion** cùng **Runner-up** của từng khu vực.

#### Cơ chế chấm điểm của AI Judge & Chiến thuật nộp bài

- **Cách AI Judge chấm:**
  * Mỗi vòng chỉ nộp **một file Markdown (`report.md`)**. Lưu nháp bằng **Save version** thì không giới hạn.
  * Việc chấm chính thức (**Mark final & grade**) được tối đa **3 lượt mỗi vòng**, giữa hai lượt phải chờ **3 phút**.
  * **AI Judge** chấm mỗi bản nộp 3 lần độc lập rồi lấy **điểm trung vị**, kèm một nhận xét ngắn. Nó không tiết lộ đáp án và không tự vào môi trường kiểm tra thay đội.
  * Điểm tính là **điểm cao nhất** trong các lượt chính thức; nếu bằng điểm, đội chốt sớm hơn được xếp trên.
- **Chiến thuật nộp bản đầu thật sớm:**
  * Nên bấm `Mark final & grade` lần đầu ở khoảng **T+10** (Vòng 1) và **T+25** (Vòng 2) thay vì chờ đến phút cuối. Nhận xét của AI Judge ở lượt đầu cho biết báo cáo còn thiếu bằng chứng chỗ nào, từ đó đội có thể cải thiện ở lượt hai và lượt ba.

#### Chi tiết 2 Vòng thi đấu & Cấu trúc Báo cáo chuẩn

- **Vòng 1: Find the Gaps (25 phút, 30% tổng điểm)**
  * **Nhiệm vụ:** khảo sát môi trường qua 5 trụ cột (*Cost Optimization, Security, Performance Efficiency, Reliability, Operational Excellence*), phân biệt rủi ro thật có *raw output* chứng minh với những cảnh báo giả.
  * **Báo cáo gồm 3 phần:**
    + `01. What we looked at`: phạm vi đã quét và các phần bị chặn quyền (**Blocked**).
    + `02. What we would fix`: các phát hiện xếp theo mức tác động giảm dần, mỗi mục nêu trụ cột, bằng chứng (*Source, Scope, Time*) và nhãn *Verified / Inferred / Assumed*.
    + `03. What needs a person`: các thay đổi cần người phê duyệt (ghi rõ *owner*) và những phát hiện chủ động loại bỏ (*dropped*) cùng lý do.
- **Vòng 2: Find the Cause (45 phút, 70% tổng điểm)**
  * **Nhiệm vụ:** bắt đầu từ triệu chứng phía người dùng, không tin vào dashboard báo *healthy*. Đội xác định cái gì hỏng, hỏng với ai, từ khi nào, lập **ít nhất 02 giả thuyết cạnh tranh (H1, H2)** và tìm phép đo hoặc truy vấn đủ sức loại bỏ giả thuyết sai.
  * **Báo cáo gồm 5 phần:**
    + `01. Question and scope`: định nghĩa sự cố và giới hạn quyền truy cập.
    + `02. Hypotheses, one ruled out`: H1, H2, kèm truy vấn và mốc thời gian dùng để loại giả thuyết sai.
    + `03. Evidence`: dữ liệu gốc (*Source, Scope, Time*) gắn nhãn chuẩn.
    + `04. Mechanism`: chuỗi nhân quả từ triệu chứng đến tài nguyên bị thay đổi, nêu rõ mắt xích chưa chứng minh được (*unproven edge*).
    + `05. Root cause and response`: xác định tài nguyên có **thay đổi cấu hình xác định được ngày (dated change)** là *Root cause*, tách khỏi các *Contributing factors*, kèm cách khắc phục, người duyệt và bước kiểm chứng sau khi sửa.

### Những kiến thức rút ra

- **Vòng lặp phản hồi nhanh (Fast Feedback Loop):** đưa ra sớm một bản đánh giá có cấu trúc để nhận phản biện, từ AI Judge hay từ đồng nghiệp, hiệu quả hơn nhiều so với việc giữ dữ liệu đến phút chót rồi mới viết. Nguyên tắc này đúng ở cả cuộc thi lẫn công việc vận hành thực tế.
- **Chất lượng hơn số lượng:** một phát hiện có *raw output* và *Source – Scope – Time* rõ ràng được chấm cao hơn nhiều nhận định suy đoán dàn trải.
- **Trung thực kỹ thuật:** ghi rõ vùng **Blocked**, mắt xích chưa chứng minh được, hoặc kết luận "chưa đủ bằng chứng" kèm log đã kiểm tra là dấu hiệu của một kỹ sư vận hành chuyên nghiệp.
- **Tách bạch Root Cause và Response:** một đề xuất xử lý hoàn chỉnh không dừng ở việc gọi tên triệu chứng. Nó phải chỉ ra thay đổi cụ thể, người có thẩm quyền phê duyệt (*owner*) và phép kiểm tra xác nhận hệ thống đã phục hồi.

### Trải nghiệm tại sự kiện
Prove It Arena (Day 03) là một trải nghiệm bùng nổ và kịch tính, gói gọn toàn bộ tinh hoa của chuỗi 3 buổi workshop vào 70 phút thi đấu trực tiếp trên đấu trường thời gian thực.

- **Điểm ấn tượng nhất:** Cảm giác chạy đua với đồng hồ trong Vòng 2 khi bảng điểm bị khóa, cả nhóm phải phân vai nhịp nhàng giữa việc điều khiển AI Agent truy vấn log, phản biện giả thuyết chéo và biên tập báo cáo Markdown để tối ưu từng điểm số từ AI Judge.

- **Thành quả đạt được:** Hoàn thành trọn vẹn chuỗi 3 ngày thực hành với đầy đủ 3 sản phẩm Portfolio Artifacts (Agentic Cloud Review, Incident Report, Investigation Dossier), nắm vững bộ phương pháp luận làm việc với AI Agent an toàn, có kiểm soát và có bằng chứng trên hạ tầng Cloud & Kubernetes.

### Hình ảnh sự kiện

![Prove It Arena - Photo 1](/images/4-EventParticipated/4.1-Event1/event1.jpg)

![Prove It Arena - Photo 2](/images/4-EventParticipated/4.1-Event1/event1a.jpg)