---
title: "3.3. Đọc dự toán và chi phí quan sát trên AWS"
weight: 3
---

Dự toán tháng của PhishGuard bắt đầu từ **300 báo cáo trong 30 ngày**, trong đó có 90 ảnh và 60 email đến. Từ khối lượng này, bảng tính quy ra lượt Lambda, số lần chuyển trạng thái Step Functions, dung lượng lưu và lượng xử lý của Bedrock. Bảng cũng tính các khoản theo cấu hình của kỳ workshop như WAF và hosted zone. Tổng dự toán là **9,37 USD** trước thuế và phí gia hạn tên miền.

### Vì sao hai bảng dự toán chênh nhau

Bản đối chiếu AWS Pricing Calculator sau khi bổ sung các khoản tính riêng là **9,21 USD**. Một phần chênh lệch đến từ cách áp dụng hạn mức. Ví dụ, bảng ngân sách tính đơn giá cho 3.600 lần chuyển trạng thái, còn Calculator ghi 0 USD khi tài khoản còn đủ hạn mức. Bảng tính giữ cả số lượng, đơn giá và giả định để người đọc thay thông số khi tải thay đổi.

### Đọc số quan sát đúng phạm vi

Bản xuất Cost Explorer giai đoạn **01–23/11/2026** làm tròn thành **0,00 USD**. File xuất nhóm theo dịch vụ và thiếu bộ lọc tag gắn riêng cho dự án. Để tính chi phí PhishGuard, bước tiếp theo là đối chiếu theo tài nguyên hoặc tag phân bổ và kiểm tra cách hóa đơn ghi nhận credit. [Bảng tính và dữ liệu CSV](../../5-workshop/cost/)
