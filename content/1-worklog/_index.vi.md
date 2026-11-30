---
title: "1. Nhật ký thực tập"
weight: 1
---

Nhật ký tóm tắt các mốc có tài liệu hoặc kết quả kiểm chứng của PhishGuard AI. Các mốc được nhóm theo công việc. Ngày được ghi ở những lượt chạy có thời điểm trong tài liệu.

| Mốc | Công việc | Minh chứng |
| --- | --- | --- |
| **1. Xác định phạm vi thí điểm** | Làm rõ quy trình nhân viên báo cáo thư nghi lừa đảo, chuyên viên xem bản đã che PII và admin quyết định xử lý. Chốt `DRY_RUN` cho bản demo và xác định tiêu chí nghiệm thu. | [Đề xuất dự án](../2-proposal/) |
| **2. Thiết kế luồng thu thập và lưu bằng chứng** | Kết nối portal và SES với Ingest. Gắn mã sự cố với phiên bản raw evidence trong S3. Tách bản gốc khỏi nội dung phân tích để kiểm soát quyền đọc. | [Kiến trúc](../5-workshop/overview/) và [triển khai backend](../5-workshop/deploy/backend/) |
| **3. Triển khai portal, phân tích và phê duyệt** | Kết nối Cognito, CloudFront và HTTP API. Đưa OCR, QR, chấm điểm theo luật và truy xuất playbook vào workflow. Thiết lập nhánh chờ quyết định của admin và nhánh fallback khi bước tổng hợp gặp lỗi. | [Triển khai portal](../5-workshop/deploy/portal/) và [Bedrock](../5-workshop/integrations/knowledge-base/) |
| **4. Đối chiếu hành vi của bản lab** | Kiểm tra gửi lặp, quyền đọc giữa hai reporter, nhánh cần người xem và từ chối quyết định đến muộn. Bản kiểm kê ngày **20/11/2026** ghi stack `UPDATE_COMPLETE`, chế độ `DRY_RUN` và thời hạn phê duyệt 48 giờ. | [Kiểm kê tài nguyên](../5-workshop/verify/account/) và [nghiệm thu H01–H15](../5-workshop/verify/acceptance/) |
| **5. Cập nhật kết quả và hoàn thiện bàn giao** | Tài liệu ngày **23–24/11/2026** ghi kết quả kiểm tra Web ACL, đồng bộ playbook và các ca ảnh. Workshop bổ sung hướng dẫn dựng lại, đối chiếu chi phí và thu dọn tài nguyên. | [Kiểm chứng ảnh](../5-workshop/verify/images/), [chi phí](../5-workshop/cost/) và [thu dọn](../5-workshop/cleanup/) |

### Việc cần tiếp tục

- Dùng bộ dữ liệu có nhãn độc lập để đo báo nhầm, bỏ sót và tỷ lệ cần chuyên viên xem thủ công.
- Đo thời gian xử lý riêng cho văn bản và ảnh, rồi so với quy trình hiện tại của SecOps.
- Kiểm chứng một lần chuyển trạng thái alarm đi kèm thông báo và đối chiếu chi phí theo phạm vi tài nguyên của dự án.
