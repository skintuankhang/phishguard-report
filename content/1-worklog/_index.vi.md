---
title: "1. Nhật ký thực tập"
weight: 1
---

Em tham gia FCAJ từ **14/09/2026 đến 14/12/2026**. Đầu kỳ em chủ yếu đọc tài liệu AWS. Trong báo cáo này em cũng nhìn lại AEKA, ứng dụng bảng điểm Taekwondo em đã làm trước kỳ thực tập, rồi ghi lại quá trình làm PhishGuard AI cùng nhóm.

Em sắp xếp lại nội dung theo tuần từ những việc còn nhớ và tài liệu còn lưu. Những chỗ có ngày cụ thể là các mốc có thể đối chiếu trong báo cáo kiểm thử hoặc lịch sử Git.

### Tuần 1–4 · Đọc tài liệu AWS

Bốn chủ đề dưới đây là phần em tổng hợp lại từ tài liệu AWS liên quan đến PhishGuard.

- **Tuần 1.** Phần đầu là tài khoản và quyền trên AWS. Điều em cần phân biệt là user, role và policy. Khi xem cấu hình triển khai, em có thể lần từ thành phần đang chạy đến role và các quyền mà nó sử dụng. [Tài liệu IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html)
- **Tuần 2.** Em đọc về cách lưu tệp trên S3, từ bucket và object đến versioning. Điểm em quan tâm là khi một tệp có nhiều phiên bản thì vẫn có thể chỉ đúng phiên bản đã dùng. Về sau em gặp lại phần này khi đọc luồng lưu bằng chứng của PhishGuard. [Tài liệu S3 Versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html)
- **Tuần 3.** Em xem tài liệu Step Functions để hiểu cách chia một luồng xử lý thành nhiều bước và theo dõi bước đang chạy. Phần này giúp em đọc sơ đồ PhishGuard dễ hơn, nhất là khi một hồ sơ đi qua nhiều hàm trước khi có kết quả. [Tài liệu Step Functions](https://docs.aws.amazon.com/step-functions/latest/dg/welcome.html)
- **Tuần 4.** Em đọc thêm về log, metric và alarm trên CloudWatch. Khi một luồng gặp lỗi, log giúp tìm lại sự việc, còn alarm giúp biết khi nào cần mở log để kiểm tra. Em cũng xem cách dự toán trên AWS Pricing Calculator vì ở mức lab, ngoài số lượt xử lý còn có các khoản phí cố định. [Tài liệu CloudWatch](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html) · [AWS Pricing Calculator](https://calculator.aws/)

### Tuần 5–8 · Nhìn lại dự án cá nhân AEKA

AEKA là phần mềm bảng điểm cho thi đấu Taekwondo. Người điều khiển trận dùng ứng dụng để quản lý đồng hồ, hiệp đấu, điểm và điểm phạt. Điểm số được đưa lên một cửa sổ riêng để khán giả theo dõi. Em tự phát triển toàn bộ ứng dụng, chủ yếu bằng Python và dùng PyQt6 cho giao diện. Sản phẩm đã được bán cho khách hàng từ Bắc vào Nam.

- **Tuần 5.** Em xem lại phần quản lý trạng thái trận. Chỗ em cần để ý là khi chuyển hiệp, điểm của hiệp vừa xong phải được xử lý đúng trước khi đặt lại điểm cho hiệp mới. Trong AEKA, thông tin vận động viên và dữ liệu của trận được lưu trong phần trạng thái, tách khỏi các nút trên màn hình. (`core/state.py`)
- **Tuần 6.** Em xem lại phần nhận tín hiệu chấm điểm. Một lượt bấm đi qua bộ tính điểm để kiểm tra các đầu vào có đồng thuận rồi mới quyết định có cộng điểm hay không. Em tách logic này ra một mô-đun riêng để khi cần xem vì sao điểm thay đổi, có thể đọc thẳng phần tính điểm. (`core/engine.py`)
- **Tuần 7.** Em đối chiếu hai cửa sổ của ứng dụng. Bảng điều khiển có các thao tác như chạy đồng hồ, đổi hiệp và xử lý kết quả. Màn hình bảng điểm tập trung vào thông tin khán giả cần thấy và có thể đặt trên màn hình thứ hai. (`ui/control_panel.py`, `ui/scoreboard.py`)
- **Tuần 8.** Em xem lại phần cấu hình phím và log trận. Cấu hình phím được lưu thành tệp JSON để có thể chỉnh lại mà không sửa phần tính điểm. Bản lưu có các tệp log theo ngày trong tháng 7 và tháng 8/2026, giúp tra lại thao tác khi cần kiểm tra một trận. (`keymap.json`, `logs/MatchLog_*.txt`)

### Tuần 9–12 · Dự án nhóm PhishGuard AI

- **Tuần 9.** Nhóm làm một cổng nhận báo cáo nghi lừa đảo qua web hoặc email. Khi xem lại đề xuất, em theo một mã sự cố từ báo cáo ban đầu đến bản bằng chứng trong S3 và kết quả xử lý. Cách đọc theo từng sự cố giúp em hiểu sơ đồ trước khi xem cấu hình từng dịch vụ. [Đề xuất dự án](../2-proposal/) · [Sơ đồ và luồng xử lý](../5-workshop/overview/)
- **Tuần 10.** Em xem kỹ phần chờ người duyệt. Đây là phần khó theo dõi nếu chỉ nhìn thông báo: hệ thống có thể đã gửi email cho quản trị viên trong khi workflow vẫn đang chờ quyết định. Trong ca H14, hồ sơ chuyển sang quá hạn và API trả 409 khi có quyết định đến muộn. Bản kiểm kê ngày 20/11 ghi cấu hình chờ 48 giờ của stack demo. [Kiểm thử phê duyệt](../5-workshop/verify/acceptance/) · [Kiểm kê ngày 20/11](../5-workshop/verify/account/)
- **Tuần 11.** Em đối chiếu kết quả trong bản kiểm chứng ngày 23–24/11 của nhóm. Tài liệu ghi riêng kết quả Web ACL, lần đồng bộ playbook và bốn ca ảnh. Ví dụ, ảnh trống cần trả về yêu cầu bổ sung; ảnh có QR thì có thêm dữ liệu để kiểm tra. [Tài nguyên và giám sát](../5-workshop/verify/account/) · [Kiểm thử ảnh và QR](../5-workshop/verify/images/)
- **Tuần 12.** Em đưa mã nguồn báo cáo lên GitHub ngày 30/11. Link lúc đầu trả 404 dù repo đã có đủ file. Em đổi phần Source trong GitHub Pages sang GitHub Actions, chạy lại workflow rồi mở trang bằng link công khai để kiểm tra. Việc này giúp em hiểu thêm bước xuất bản sau khi đã push nội dung. [Lượt chạy triển khai](https://github.com/skintuankhang/phishguard-report/actions/runs/46421737758)
