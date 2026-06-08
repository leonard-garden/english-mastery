# Prompt: Soạn nội dung hoàn chỉnh cho một stage (dùng với Claude Code)

Điều kiện trước khi chạy: `content/stage-X/resources.md` đã có và các link đã được người học verify tay (timestamp quiz nghe đã chốt). Thay `Stage 1` bằng stage cần làm.

---

Đọc các file sau để nắm ngữ cảnh:
- `docs/superpowers/specs/2026-06-07-curriculum-4skills.md` (khung curriculum — nguồn chân lý về mục tiêu, checklist 4 kỹ năng, capstone)
- `content/stage-1/resources.md` (video đã chọn & verify — CHỈ dùng link trong file này, tuyệt đối không tự thêm link mới)

**Nhiệm vụ:** Soạn toàn bộ nội dung học **Stage 1** vào `content/stage-1/` theo cấu trúc:

```
content/stage-1/
├── stage.md                 # mục tiêu stage, checklist 4 kỹ năng, thứ tự học đề xuất
├── lessons/
│   ├── 01-<slug>.md         # 8–12 lessons, đánh số theo thứ tự học
│   └── ...
├── quizzes/
│   └── 01-<slug>.json       # mỗi chủ đề ngữ pháp ≥1 quiz; ≥1 quiz nghe
├── vocab.csv                # ~150 từ
└── capstone.md              # đề bài + checklist chấm theo 4 kỹ năng
```

**Yêu cầu từng phần:**

*Lessons (markdown, giải thích hoàn toàn bằng tiếng Việt):*
- Mỗi lesson 1 chủ đề, dài 400–800 từ, cấu trúc: mục tiêu → giải thích → ví dụ (câu tiếng Anh + dịch) → lỗi người Việt hay mắc → bài tập nhanh 3–5 câu tự kiểm tra (đáp án cuối bài).
- Ví dụ ưu tiên ngữ cảnh IT/công việc (standup, Slack, gặp đồng nghiệp) và đời sống.
- Lesson video: nhúng link từ resources.md + hướng dẫn xem gì, chú ý gì, kèm 2–3 câu hỏi định hướng trước khi xem.
- Frontmatter mỗi file: `slug`, `stage`, `type` (theory|video|exercise|capstone), `order`, `title`.

*Quizzes (JSON):*
- Schema: `{slug, title, questions: [{id, type: "multiple_choice"|"fill_blank"|"listening", question, options?, answer, explanation_vi, video_url?, timestamp?}]}`.
- Mỗi quiz 8–12 câu; `explanation_vi` giải thích vì sao đúng/sai, không chỉ nêu đáp án.
- Quiz nghe: dùng đúng video + timestamp đã chốt trong resources.md.

*Vocab (CSV, header: `slug,word,ipa,meaning_vi,example_en,example_vi,topic`):*
- ~150 từ chia theo topic: giới thiệu bản thân, nghề nghiệp/IT, sở thích, số & thời gian, câu giao tiếp ngày đầu.
- Ví dụ phải là câu người học dùng được ngay trong tình huống Stage 1, không lấy câu sách giáo khoa chung chung.

*Capstone (markdown):*
- Đề bài theo đúng chuỗi 4 kỹ năng trong curriculum (nghe video → đọc bio → nói ghi âm → viết tin nhắn), dùng video từ resources.md.
- Checklist chấm: mỗi kỹ năng 3–5 tiêu chí cụ thể, quan sát được (ví dụ "nói đủ 1 phút không dừng quá 5 giây", không ghi "nói tốt").
- Kèm mục "Cách nhờ Claude chấm": hướng dẫn paste bài viết/transcript kèm checklist để chấm.

**Quy tắc chung:**
- Slug ổn định, kebab-case, không đổi sau này (sẽ dùng seed DB).
- Trình độ A2: câu ví dụ ngắn, từ vựng trong phạm vi ~1000 từ phổ biến + từ IT cơ bản.
- Không bịa link. Không viết nội dung cho stage khác.
- Làm xong: liệt kê các file đã tạo + tự kiểm tra lại 1 lượt (quiz JSON parse được, CSV đúng cột, mọi link đều có trong resources.md).
