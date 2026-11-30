---
title: "6. Tự đánh giá"
weight: 6
---

### Kết quả theo mục tiêu

| Mục tiêu | Kết quả từ bản lab | Phần cần kiểm chứng thêm |
| --- | --- | --- |
| Tiếp nhận và truy vết bằng chứng | Portal và SES đưa báo cáo vào cùng luồng Ingest. Mã sự cố dùng để tra phiên bản bằng chứng, execution và hồ sơ xử lý. H01–H03 có minh chứng cho gửi lặp, cách ly reporter và lỗi định dạng key. | Kiểm tra khả năng phục hồi với nhiều lỗi giữa chừng và đo thời gian khôi phục. |
| Giải thích kết quả bằng chứng cụ thể | Trang chi tiết hiển thị luật khớp, dữ liệu trích được và nguồn playbook khi có. H09 kiểm ảnh thiếu dữ liệu, H11 minh họa nhánh cần chuyên viên xem. | Đánh giá trên tập có nhãn độc lập, theo dõi riêng ảnh OCR kém và báo cáo từ kênh email. |
| Kiểm soát quyết định và vận hành | Bản demo mô phỏng xử lý qua admin. H14 có minh chứng hồ sơ quá hạn và phản hồi 409. Workshop ghi cách xem alarm, dự toán và thu dọn. | Kiểm chứng việc gửi cảnh báo khi alarm đổi trạng thái và đo chi phí theo phạm vi dự án. |

### Bài học

Phần quan trọng nhất khi kiểm tra workflow là truy vết một mã sự cố xuyên suốt các thành phần. Trạng thái Step Functions giúp xác nhận execution kết thúc, còn hồ sơ và audit cho biết kết quả nghiệp vụ cụ thể. Mỗi kết luận về phân quyền, lưu bằng chứng hay phê duyệt cần được đối chiếu ở nơi ghi nhận kết quả tương ứng. [Kịch bản demo](../5-workshop/verify/demo/)

Kết quả trên chín mẫu development giúp hiệu chỉnh luật. Tập này có mẫu đã dùng để chỉnh policy, nên bước tiếp theo là lập tập kiểm thử độc lập và so sánh tỷ lệ báo nhầm, bỏ sót, thời gian phân loại và tỷ lệ chuyển người xem với quy trình hiện tại. [Phạm vi và giới hạn kiểm thử](../5-workshop/verify/acceptance/)
