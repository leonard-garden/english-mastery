# Prompt: Đưa repo lên GitHub Pages (dùng với Claude Code)

Lưu ý: `_config.yml`, `index.md`, `.gitignore` đã có sẵn trong repo — không viết lại từ đầu, chỉ sửa nếu phát hiện lỗi.

---

**Nhiệm vụ:** Publish repo này lên GitHub Pages để đọc nội dung học trên web/điện thoại.

**Các bước:**

1. **Kiểm tra trước khi push:**
   - Xác nhận `_config.yml` hợp lệ (YAML parse được), `index.md` tồn tại, `.gitignore` đã có `**/.omc/`, `.idea/`, `.DS_Store`.
   - Kiểm tra mọi link trong `index.md` trỏ tới file thực sự tồn tại trong repo.
   - Đảm bảo không có file rác/state tool nào sẽ bị commit (`git status` sạch các pattern đã ignore).

2. **Tạo repo + push** (dùng `gh` CLI, hỏi tôi trước khi chạy lệnh tạo repo):
   - `gh repo create english-mastery --public --source=. --remote=origin`
   - Commit toàn bộ với message rõ ràng, push lên branch `master`.
   - Repo phải **public** (GitHub Pages free không chạy trên repo private).

3. **Bật GitHub Pages** qua API:
   ```
   gh api repos/{owner}/english-mastery/pages -X POST \
     -f "source[branch]=master" -f "source[path]=/"
   ```
   Nếu lệnh fail vì Pages đã bật, dùng `-X PUT` để cập nhật.

4. **Verify sau deploy (bắt buộc, không được bỏ qua):**
   - Poll `gh api repos/{owner}/english-mastery/pages` đến khi `status` = `built` (timeout 5 phút).
   - Fetch URL trang chủ, xác nhận render được tiêu đề "English Mastery" và mục lục.
   - Fetch thử 2 trang con (1 lesson lý thuyết + capstone), xác nhận: markdown render đúng, bảng hiển thị, link giữa các trang hoạt động (không 404 vì đuôi `.md`).
   - Nếu link `.md` bị 404: kiểm tra plugin `jekyll-relative-links` trong `_config.yml` và frontmatter các file đích.

5. **Báo cáo:** URL trang chủ + danh sách vấn đề render phát hiện được (nếu có) kèm đề xuất sửa. Không tự ý đổi theme hay thêm tính năng ngoài phạm vi.
