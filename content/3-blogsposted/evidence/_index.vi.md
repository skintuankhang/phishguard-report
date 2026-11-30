---
title: "3.1. Lưu bằng chứng phishing để có thể đối chiếu"
weight: 1
---

Một báo cáo có thể bắt đầu từ ảnh chụp trong portal hoặc thư được chuyển tiếp qua Amazon SES. Để xem lại kết luận sau đó, SecOps cần tìm được đúng bản gốc đã được phân tích. Trong PhishGuard, mã sự cố gắn với khóa object, version ID khi có và SHA-256 của bằng chứng. Ingest lưu bằng chứng trước khi tạo execution, vì vậy người rà soát có thể lần từ hồ sơ trên portal đến phiên bản đã đi vào workflow.

### Tách bản gốc khỏi dữ liệu phân tích

Bucket evidence có versioning, SSE-KMS và S3 Object Lock Governance trong bảy ngày. Bản phục vụ phân tích được lưu riêng sau OCR và che PII. Chuyên viên dùng bản đã xử lý trong công việc thường ngày. Admin có thể yêu cầu URL có hạn 60 giây để mở bản gốc khi điều tra. Audit ghi việc cấp URL và người yêu cầu.

### Những điều cần kiểm chứng

Bài kiểm tra H01 gửi lại cùng yêu cầu và đối chiếu mã sự cố. H02 dùng hai reporter để kiểm tra quyền đọc theo chủ sở hữu. Khi đánh giá kết quả, hãy kiểm cả phiên bản S3 và hồ sơ nghiệp vụ. Thời hạn Governance cần được đọc cùng quyền bypass. Khi kiểm tra bản đã che PII, hãy lấy mẫu cả ảnh có OCR kém vì lỗi nhận dạng có thể làm bước che dữ liệu bỏ sót thông tin. [Kiến trúc](../../5-workshop/overview/) · [Nghiệm thu H01–H15](../../5-workshop/verify/acceptance/)
