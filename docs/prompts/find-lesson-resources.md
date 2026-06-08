# Prompt: Tìm tài nguyên video tối ưu cho lessons (dùng với Claude Code + WebSearch)

Copy phần dưới đây vào Claude Code. Chạy từng stage một (thay `Stage 1` bằng stage cần làm).

---

Đọc 2 file sau để nắm ngữ cảnh:
- `docs/superpowers/specs/2026-06-07-curriculum-4skills.md` (khung curriculum 4 kỹ năng)
- `docs/superpowers/specs/2026-06-06-english-mastery-design.md` (design tổng)

**Nhiệm vụ:** Dùng WebSearch tìm video YouTube và tài nguyên miễn phí tốt nhất cho từng chủ đề lesson của **Stage 1**, rồi ghi kết quả vào `content/stage-1/resources.md`.

**Quy trình bắt buộc cho MỖI chủ đề (ngữ pháp / phát âm / tình huống nghe):**
1. Search tối thiểu 3 query khác nhau (ví dụ: "present simple lesson A2", "present simple BBC learning english", "introduce yourself at work english A2").
2. So sánh 3–5 ứng viên, chọn 1 video chính + 1 dự phòng.
3. Verify từng link đã chọn: fetch URL, xác nhận video tồn tại, đúng title. KHÔNG được bịa link — nếu không verify được thì ghi rõ "chưa verify".
4. Với video dùng cho quiz nghe: xem mô tả/transcript để đề xuất đoạn timestamp 30–90 giây phù hợp trình độ.

**Tiêu chí chọn (theo thứ tự ưu tiên):**
- Đúng trình độ A2–B1 (Stage 1–2: A2; Stage 3–4: A2+/B1-; Stage 5–6: B1/B1+)
- Có phụ đề tiếng Anh; phát âm rõ, tốc độ chậm–vừa
- Độ dài 3–10 phút (video lý thuyết) hoặc có đoạn trích được 30–90s (quiz nghe)
- Kênh uy tín, ổn định lâu dài: BBC Learning English, Oxford Online English, engVid, English with Lucy, Rachel's English, EnglishClass101, Speak English With Vanessa…
- Ưu tiên ngữ cảnh công việc/IT khi có (standup, meeting, email, small talk văn phòng)

**Output:** file `content/stage-1/resources.md` dạng bảng:

| Lesson/chủ đề | Kỹ năng | Video (title + channel) | URL | Dài | Timestamp gợi ý | Verified | Lý do chọn |

Cuối file thêm mục "Dự phòng" (link backup cho mỗi chủ đề) và "Ghi chú" (chủ đề nào khó tìm, cần soạn tay).

**Không làm:** không viết nội dung bài học, không tạo quiz — chỉ tìm và verify tài nguyên.
