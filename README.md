# PhishGuard AI · Báo cáo thực tập FCJ

Báo cáo Hugo có 7 mục bằng tiếng Việt và tiếng Anh. Site dùng theme Hugo Learn từ [template FCJ](https://github.com/thienluhoan/fcj-workshop-template). Proposal và Workshop lấy từ bộ tài liệu PhishGuard gốc.

## Xem trên máy

Cài [Hugo](https://gohugo.io/installation/windows/) nếu máy chưa có. Workflow GitHub sử dụng Hugo Extended **0.134.3**. Mở PowerShell trong thư mục chứa file `config.toml` và chạy:

```powershell
hugo server
```

Mở [bản tiếng Việt](http://localhost:1313/vi/) hoặc [bản tiếng Anh](http://localhost:1313/). Có thể cập nhật họ tên và thông tin thực tập trong `content/_index.vi.md` và `content/_index.md`. Thêm ảnh sự kiện được phép đăng vào `static/images/events/` rồi chèn bằng cú pháp `![Chú thích]({{< asset "images/events/ten-anh.jpg" >}})` trong hai trang mục 4.

## Đưa lên GitHub Pages

Nếu PowerShell chưa nhận lệnh `git`, cài [Git for Windows](https://git-scm.com/install/windows) rồi mở lại PowerShell.

1. Trên [GitHub](https://github.com/new), tạo repo **Public** tên `phishguard-report`. Khi tạo, để trống README, .gitignore và license để repo bắt đầu rỗng. Khi đăng báo cáo, ảnh và gói lab đi kèm cũng được công khai. Hãy kiểm tra tài liệu và ảnh, nhất là ảnh chụp tài khoản AWS và ảnh sự kiện, trước khi đẩy.
2. Mở PowerShell rồi chạy các lệnh sau. Thay `TEN_GITHUB` bằng username của bạn. Nếu Git yêu cầu danh tính commit, đặt `git config user.name "Tên của bạn"` và `git config user.email "Email đã xác minh trên GitHub"`, sau đó chạy lại từ lệnh commit.

   ```powershell
   cd "C:\Users\lamtu\Downloads\New folder\phishguard-report"
   git init -b main
   git add .
   git status --short
   git commit -m "Add PhishGuard FCJ internship report"
   git remote add origin https://github.com/TEN_GITHUB/phishguard-report.git
   git push -u origin main
   ```

3. Vào repo trên GitHub, chọn **Settings → Pages → Build and deployment → Source → GitHub Actions**. Workflow đã có trong `.github/workflows/pages.yml`.
4. Mở tab **Actions → Deploy PhishGuard report → Run workflow**, chọn nhánh `main` và chạy. Nếu lượt chạy tự động đầu tiên lỗi vì Pages chưa được bật, lượt chạy này dùng cấu hình mới.
5. Khi cả hai job **build** và **deploy** đều xanh, mở URL hiển thị ở bước deploy hoặc ở **Settings → Pages**. Với tên repo trên, URL mặc định là `https://TEN_GITHUB.github.io/phishguard-report/` và bản tiếng Việt ở đường dẫn `/phishguard-report/vi/`.

Khi chỉnh nội dung về sau, chạy `git add .`, `git commit -m "Update internship report"` và `git push`. Mỗi lần đẩy lên `main`, GitHub Actions sẽ build và cập nhật site. Workflow lấy base URL từ cấu hình Pages của repo.

[Tài liệu GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site) · [Hướng dẫn Hugo trên GitHub Pages](https://gohugo.io/host-and-deploy/deploy-to-github-pages/)
