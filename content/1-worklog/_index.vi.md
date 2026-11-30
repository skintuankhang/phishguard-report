---
title: "1. Nhật ký thực tập"
weight: 1
---

Thời gian chương trình FCAJ từ **14/09/2026 đến 14/12/2026**.

Đầu kỳ, em chủ yếu đọc tài liệu AWS. Sau đó em nhìn lại cách mình xây dựng AEKA, dự án cá nhân đã làm trước đó, rồi tham gia cùng nhóm phát triển PhishGuard AI. Các nhãn tuần dưới đây dùng để sắp xếp nội dung hồi cứu. Ngày cụ thể được ghi theo minh chứng của dự án và lịch sử Git.

### Tuần 1–4 · Tìm hiểu AWS

| Tuần | Chủ đề và ghi chú | Tài liệu tham khảo |
| --- | --- | --- |
| 1 | **Danh tính và quyền truy cập.** Tìm hiểu IAM user, role và policy. Khi một dịch vụ cần đọc hoặc ghi dữ liệu, cần xác định chính xác thao tác và tài nguyên mà role của nó được phép dùng. | [AWS IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html) |
| 2 | **Lưu trữ với Amazon S3.** Tìm hiểu bucket, object và versioning. Version ID cho phép chỉ tới đúng bản bằng chứng đã được xử lý, kể cả khi object có thêm phiên bản mới. | [S3 Versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html) |
| 3 | **Xử lý theo sự kiện và điều phối workflow.** Đọc cách Step Functions chuyển giữa các bước. Trong PhishGuard, workflow có thể chờ quyết định của quản trị viên sau khi Lambda đã kết thúc lượt gọi. | [AWS Step Functions](https://docs.aws.amazon.com/step-functions/latest/dg/welcome.html) · [Luồng phê duyệt PhishGuard](../5-workshop/overview/) |
| 4 | **Giám sát và dự toán.** Tìm hiểu cách dùng log để lần lỗi, metric để theo dõi diễn biến và alarm để báo khi vượt ngưỡng. Dự toán bắt đầu từ giả định về số báo cáo và lượng tài nguyên mỗi báo cáo sử dụng. | [Amazon CloudWatch](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html) · [AWS Pricing Calculator](https://calculator.aws/) |

### Tuần 5–8 · Nhìn lại dự án cá nhân AEKA

AEKA là ứng dụng bảng điểm thi đấu viết bằng Python và PyQt6. Bản lưu mã nguồn và log từ tháng 7–8/2026 là căn cứ cho phần này.

| Tuần | Nội dung đối chiếu | Minh chứng trong AEKA |
| --- | --- | --- |
| 5 | **Trạng thái trận.** AEKA lưu thông tin của từng vận động viên và trạng thái trận. Logic đặt lại điểm khi chuyển hiệp nằm cùng phần dữ liệu của trận. | `core/state.py` |
| 6 | **Xử lý điểm.** Bộ tính điểm nhận lượt nhấn, kiểm tra sự đồng thuận của các đầu vào và áp dụng điểm theo luật. Phần này nằm trong mô-đun riêng để có thể đọc quy tắc tính điểm trực tiếp từ mã nguồn. | `core/engine.py` |
| 7 | **Điều khiển và hiển thị.** Người vận hành dùng bảng điều khiển để chạy đồng hồ, đổi hiệp và xử lý kết quả. Cửa sổ bảng điểm hiển thị riêng cho người xem và có thể đặt trên màn hình thứ hai. | `ui/control_panel.py` · `ui/scoreboard.py` |
| 8 | **Phím điều khiển và nhật ký trận.** Cấu hình phím được lưu dưới dạng JSON. Bản lưu cũng có các tệp MatchLog riêng theo ngày, dùng để xem lại thao tác và kết quả của trận. | `ui/keymap_window.py` · `keymap.json` · `logs/MatchLog_*.txt` |

### Tuần 9–12 · Phát triển PhishGuard AI cùng nhóm

| Tuần | Nội dung và kết quả ghi nhận | Tài liệu đối chiếu |
| --- | --- | --- |
| 9 | **Phạm vi và kiến trúc.** Nhóm xây dựng luồng nhận báo cáo qua portal hoặc email, lưu phiên bản bằng chứng và chuyển đề xuất cho quản trị viên duyệt ở chế độ mô phỏng. | [Proposal](../2-proposal/) · [Kiến trúc Workshop](../5-workshop/overview/) |
| 10 | **Kiểm chứng luồng xử lý.** Ngày 18/11, ca H11 đi vào nhánh cần chuyên viên xem. Kiểm kê ngày 20/11 ghi nhận stack `UPDATE_COMPLETE`, chế độ `DRY_RUN` và thời hạn duyệt 48 giờ. | [Nghiệm thu H01–H15](../5-workshop/verify/acceptance/) · [Kiểm kê](../5-workshop/verify/account/) |
| 11 | **Bổ sung kết quả kiểm thử.** Tài liệu ngày 23–24/11 ghi kết quả Web ACL, một lượt đồng bộ playbook và bốn ca xử lý ảnh. Workshop lưu các kết quả này để người đọc đối chiếu khi dựng lại lab. | [Tài nguyên và giám sát](../5-workshop/verify/account/) · [Kiểm chứng ảnh](../5-workshop/verify/images/) |
| 12 | **Chuẩn bị báo cáo cá nhân.** Ngày 30/11/2026, em đưa mã nguồn báo cáo lên GitHub. Bản đầu gồm Workshop, ba bài viết kỹ thuật và các trang sự kiện kèm ảnh. | Commit `40be7f5` |
