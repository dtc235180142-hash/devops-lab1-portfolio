# DevOps Lab 1 — My First CI/CD Pipeline (Portfolio)

- **Sinh viên:** Nguyễn Hồng Phúc
- **MSSV:** DTC235180142
- **Lớp:** KTPM.K22B
- **Học phần:** Vận hành và Bảo trì Phần mềm (DevOps)
- **Website Live (GitHub Pages):** https://dtc235180142-hash.github.io/devops-lab1-portfolio/
- **GitHub Repository:** https://github.com/dtc235180142-hash/devops-lab1-portfolio

---

## 1. Cấu trúc Dự án

```text
devops-lab1-portfolio/
├── .github/
│   └── workflows/
│       └── deploy.yml    ← Định nghĩa GitHub Actions CI/CD Pipeline
├── index.html            ← Trang Portfolio cá nhân
└── README.md             ← Báo cáo kết quả & So sánh DevOps vs Truyền thống
```

---

## 2. Bước 4.1 — Bảng So sánh DevOps vs Truyền thống

| Tiêu chí | Cách THỦ CÔNG (Traditional) | Cách DEVOPS (CI/CD Pipeline) |
|----------|-----------------------------|------------------------------|
| **Làm sao để deploy?** | Build trên máy cá nhân, nén file, mở FTP/SSH copy thủ công lên server rồi cấu hình web server | `git push origin main` lên GitHub → pipeline tự chạy từ đầu đến cuối |
| **Mất bao lâu?** | 15 – 30 phút (hoặc hàng giờ nếu gặp lỗi cấu hình môi trường) | ~10 – 15 giây |
| **Ai làm deploy?** | Developer hoặc SysAdmin thao tác tay từng bước | GitHub Actions runner thực thi tự động theo kịch bản YAML |
| **Có bị sai sót không?** | Dễ sai sót (copy thiếu file, nhầm thư mục, quên bước kiểm tra) | Không — pipeline chạy tự động, lặp lại nhất quán 100% |
| **Rollback nếu lỗi?** | Phải tìm bản backup cũ, xóa bản lỗi và upload đè lại thủ công | `git revert <commit>` + `git push` → pipeline tự động deploy lại bản ổn định |
| **Làm sao biết deploy thành công?** | Phải tự SSH kiểm tra log server và bấm F5 test thủ công | GitHub Actions báo trạng thái trực quan (✅ Success / ❌ Failure) kèm log chi tiết từng bước |

---

## 3. Bước 4.2 — Sơ đồ DevOps Workflow Đã Trải Nghiệm

```mermaid
flowchart LR
    A["Developer sửa code (index.html)"] --> B["git commit & git push origin main"]
    B --> C["GitHub Repository nhận sự kiện push"]
    C --> D["GitHub Actions kích hoạt deploy.yml"]
    D --> E["Step 1: Checkout Code (actions/checkout@v4)"]
    E --> F["Step 2: Validate HTML (kiểm tra index.html & thẻ HTML)"]
    F --> G["Step 3: Deploy lên nhánh gh-pages (peaceiris/actions-gh-pages@v3)"]
    G --> H["Website Live tại GitHub Pages (*.github.io)"]
```

---

## 4. Bước 4.3 — Trả lời Câu hỏi Thảo luận

1. **DevOps workflow tự động hóa những bước nào mà cách thủ công phải làm bằng tay?**
   - Tự động lấy mã nguồn mới nhất (`Checkout Code`), tự động kiểm tra tính hợp lệ của mã nguồn/tệp `index.html` (`Validate HTML` — đóng vai trò CI), và tự động phát hành mã nguồn lên nhánh `gh-pages` để xuất bản ra môi trường Web thực tế (`Deploy to GitHub Pages` — đóng vai trò CD).

2. **Nếu bạn deploy sai (website bị lỗi), làm sao để quay lại phiên bản cũ?**
   - Chỉ cần dùng lệnh `git revert <commit_id>` (hoặc `git reset --hard <commit_cũ>` khi cần) rồi `git push origin main`. Ngay lập tức GitHub Actions sẽ tự động kích hoạt lại pipeline và xuất bản phiên bản ổn định trước đó lên GitHub Pages trong khoảng 10 giây.

3. **GitHub Actions pipeline đã giúp bạn tiết kiệm bao nhiêu thời gian so với cách thủ công?**
   - Cách thủ công thường tốn **15–30 phút** cho mỗi lần cập nhật (chuẩn bị file, kết nối server, upload, phân quyền, kiểm tra). Với GitHub Actions CI/CD, toàn bộ quy trình từ lúc `git push` đến khi website cập nhật trực tuyến chỉ mất **~10–15 giây**, tiết kiệm hơn 95% thời gian và loại bỏ hoàn toàn thao tác lặp lại nhàm chán.
