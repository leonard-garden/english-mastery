# English Mastery — Design Doc

**Ngày:** 2026-06-06
**Trạng thái:** Đã duyệt thiết kế, chờ lập implementation plan

## 1. Bài toán

Người học (chủ app, trình độ ~A2, dev Java) đã thử Elsa, Cake, The Coach, Duolingo và sách Cambridge B2 nhưng không hiệu quả vì: nội dung rời rạc, không có lộ trình rõ "đang học gì, để làm gì, khi nào lên cấp", và tài liệu chuẩn thì dạy bằng tiếng Anh nên người mất gốc không hiểu.

Mục tiêu học: tự tin nghe – nói – viết phục vụ công việc (IT) và đời sống.

## 2. Giải pháp

Webapp học tiếng Anh theo mô hình **stage–capstone**, mô phỏng cách dev học lập trình: mỗi giai đoạn có một "project" thực tế làm đích đến, và chỉ dạy đúng lượng ngữ pháp/từ vựng cần cho project đó (just-in-time). Toàn bộ lý thuyết giải thích **bằng tiếng Việt**.

### Mô hình curriculum

6 stages, từ A2 → B1+. Mỗi stage gồm:

- **Mục tiêu "làm được gì"** — checklist năng lực cụ thể, ví dụ Stage 1: "tự giới thiệu bản thân/công việc 1 phút, viết đoạn 80 từ".
- **Bài lý thuyết** (markdown, tiếng Việt) — chỉ ngữ pháp cần cho capstone của stage. Không dạy trước thì khó (quá khứ hoàn thành…) khi chưa cần.
- **Video YouTube** nhúng, minh họa phát âm/hội thoại.
- **Bài tập quiz** có chấm điểm + giải thích đáp án bằng tiếng Việt. Gồm cả **quiz nghe hiểu**: nghe đoạn video YouTube (kèm timestamp) rồi trả lời câu hỏi.
- **Flashcard từ vựng** (~150–300 từ/stage) ôn theo SRS (thuật toán SM-2). Giới hạn **tối đa 20 từ mới/ngày** để mở stage mới không bị dội hàng trăm thẻ một lúc.
- **Capstone** — đề bài nói + viết, tự chấm theo checklist. Phần nói: v1 **không có ghi âm trong app** — người học tự nói (khuyến khích tự ghi âm bằng điện thoại) rồi đối chiếu checklist. Hoàn thành capstone mới mở stage tiếp theo.

Phác thảo 6 stages (nội dung chi tiết soạn ở giai đoạn implementation):

| Stage | Capstone | Ngữ pháp lõi |
|---|---|---|
| 1 | Tự giới thiệu bản thân & công việc (nói 1', viết 80 từ) | Hiện tại đơn, to be, cấu trúc câu cơ bản |
| 2 | Kể lại ngày làm việc hôm qua | Quá khứ đơn, trạng từ thời gian |
| 3 | Trao đổi kế hoạch, hẹn lịch | Tương lai (will/going to), modal can/should |
| 4 | Mô tả vấn đề & nhờ giúp đỡ trong công việc | Hiện tại tiếp diễn, so sánh, câu hỏi |
| 5 | Viết email công việc + small talk | Hiện tại hoàn thành, câu điều kiện loại 1 |
| 6 | Thảo luận ý kiến, nghe hiểu video không sub | Bị động cơ bản, mệnh đề quan hệ, điều kiện loại 2 |

## 3. Kiến trúc

```
english-mastery/
├── backend/    Spring Boot 3 (Java 21) + PostgreSQL — REST API, JWT auth
├── frontend/   React (Vite) + Tailwind — responsive, PWA
└── content/    Bài học JSON/Markdown — seed vào DB bằng script
```

- Frontend gọi REST API; dùng được trên cả điện thoại (PWA, cài như app) lẫn máy tính.
- Auth: 1 user, login bằng password, JWT — để mở rộng multi-user sau không phải đập lại.
- Dev local: docker-compose chạy PostgreSQL.

## 4. Mô hình dữ liệu

Tách rõ **nội dung** (seed từ file, ghi đè được) và **trạng thái người học** (không bao giờ bị seed động vào):

*Nội dung (từ `content/`):*

- **Stage** — slug ổn định, thứ tự, tên, mô tả mục tiêu, điều kiện mở khóa (capstone stage trước hoàn thành).
- **Lesson** — slug ổn định, thuộc 1 stage; `type`: `theory` | `video` | `exercise` | `capstone`; nội dung markdown hoặc JSON (quiz/đề capstone, gồm quiz nghe gắn video + timestamp).
- **VocabCard** — slug ổn định, từ, nghĩa, ví dụ, phiên âm; thuộc stage. Không chứa trạng thái SRS.

*Trạng thái người học:*

- **Progress** — user × lesson: trạng thái (chưa học / đang học / hoàn thành), điểm quiz, ngày hoàn thành.
- **CardState** — user × card: interval, ease factor, due date (trạng thái SM-2 hiện tại).
- **ReviewLog** — lịch sử ôn từng flashcard (rating, ngày).

**Quy tắc seed:** mọi entity nội dung định danh bằng slug; seed script **upsert theo slug** (tạo mới/cập nhật, không xóa-tạo lại), nên sửa nội dung và re-seed không làm mất Progress/CardState.

## 5. Tính năng v1

1. Dashboard: stage hiện tại, % hoàn thành, số từ đến hạn ôn hôm nay.
2. Xem bài lý thuyết / video.
3. Làm quiz: chấm ngay, hiện giải thích tiếng Việt cho từng câu.
4. Ôn flashcard SRS hằng ngày.
5. Capstone cuối stage: hiện đề + checklist tự chấm; xác nhận hoàn thành → mở stage mới.

**Ngoài phạm vi v1:** chấm nói/viết bằng AI, ghi âm trong app, multi-user UI, notification, social, mobile app native.

## 6. Nội dung

Claude soạn toàn bộ 6 stages (~8–12 lessons + 150–300 từ vựng mỗi stage) dưới dạng file trong `content/`, kèm link YouTube phù hợp từng bài. Seed vào DB bằng script (chạy lại được, idempotent). Người học review và chỉnh nội dung qua việc sửa file rồi re-seed.

## 7. Triển khai

- **v1:** chạy local bằng docker-compose (backend + frontend + Postgres); điện thoại truy cập qua WiFi cùng mạng (LAN). Chi phí 0đ.
- **Sau (tùy chọn):** deploy lên VPS/Fly.io/Render để học mọi nơi. Kiến trúc container hóa sẵn nên chuyển lên cloud không cần sửa code, chỉ thêm cấu hình.

## 8. Xử lý lỗi

- API lỗi trả JSON chuẩn `{code, message}` với HTTP status đúng nghĩa.
- Frontend: error boundary toàn cục + retry cho lỗi mạng; trạng thái loading/empty rõ ràng.
- Seed script: validate schema nội dung trước khi ghi DB, fail rõ ràng kèm tên file lỗi.

## 9. Testing

- Backend: JUnit cho service (đặc biệt logic SM-2 và điều kiện mở khóa stage); integration test các API chính bằng Testcontainers.
- Frontend: test logic SRS scheduling và chấm quiz.
- Smoke test luồng chính: login → học lesson → làm quiz → ôn flashcard → hoàn thành capstone → mở stage mới.

## 10. Tiêu chí thành công

- Chủ app dùng học hằng ngày trên điện thoại và máy tính, luôn trả lời được "mình đang ở stage nào, còn thiếu gì để lên stage tiếp theo".
- Hoàn thành Stage 1 end-to-end (học → quiz → flashcard → capstone → mở Stage 2) không gặp lỗi chặn.
