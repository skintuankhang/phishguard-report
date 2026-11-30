---
title: "3.2. Chờ người phê duyệt với AWS Step Functions"
weight: 2
---

PhishGuard dùng luật để xác định điểm và đề xuất hành động. Bedrock hỗ trợ giải thích kết quả bằng playbook. Nếu có đề xuất hợp lệ, workflow chuyển sang chờ admin. Nếu điểm cao mà chưa có hành động phù hợp, hồ sơ đi vào `NEEDS_REVIEW` để SecOps xem tiếp.

### Từ đề xuất đến quyết định

Task `PrepareAndWaitApproval` dùng callback của Step Functions. Hàm chuẩn bị ghi trạng thái `PENDING_APPROVAL` rồi gửi SNS và kết thúc lượt chạy. Step Functions giữ trạng thái chờ. Khi admin trả lời trên portal, API kiểm tra vai trò và trạng thái hồ sơ trước khi gửi kết quả về workflow. Bản demo ghi kết quả và audit trong phạm vi `DRY_RUN`.

### Đọc kết quả từ hai phía

Kiểm tra trạng thái workflow cùng trạng thái hồ sơ. Một execution kết thúc bình thường có thể tương ứng với `NO_ACTION`. Với H14, trang sự cố ghi `ESCALATED_TIMEOUT` và API trả 409 khi nhận quyết định muộn. Hai dấu hiệu này xác nhận việc hết hạn được phản ánh tới cả người rà soát và ứng dụng gọi API. [Kiến trúc](../../5-workshop/overview/) · [Nghiệm thu H01–H15](../../5-workshop/verify/acceptance/)
