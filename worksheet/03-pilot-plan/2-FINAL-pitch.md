---
artifact: 8 — 5-slide Pitch + AI Support Log (bản nộp cuối lab)
bai-tap: Pilot Plan — dồn thành pitch, sẵn sàng phản biện
phase: Double Diamond vòng 2 · ◆ output (bản nộp cuối + present)
time: ~5 phút (xem deck để biết khung giờ chính xác trong buổi)
input: 1-pilot-plan.md + toàn bộ 01-frame + 02-solution · templates/5-slide-pitch.md
nop-cuoi: Có — bản nộp cuối lab (Part E · 5-slide Pitch + AI Support Log)
---

# 2 — FINAL: 5-slide Pitch + AI Support Log

Mục tiêu: dồn cả A3 Working Canvas thành 5 slide pitch (5 phút), chuẩn bị trả lời 3 câu phản biện, và ghi AI Support Log. Đây là bản nộp cuối cùng của lab.

Lý do làm bước này: nguyên tắc *demo đơn giản + lập luận chặt > demo đẹp + lập luận yếu*. Slide đẹp mà không trả lời được "số này lấy ở đâu" thì hỏng. Pitch không phải kể chuyện — là đưa evidence để stakeholder ra được một quyết định.

Quy tắc: **slide cuối phải là một lời xin rõ ràng** (xin gì · đổi lại hứa gì). Không có lời xin = stakeholder không biết approve cái gì.

## Quy trình 5 phút

```text
3 phút  — Dồn 5 slide (mỗi slide 1 thông điệp)
1 phút  — Chuẩn bị 3 câu phản biện
1 phút  — AI Support Log
```

---

## Phần A — 5 slide (mỗi slide 1 thông điệp)

Kéo nguyên liệu từ các file đã làm, đừng viết mới. Khung đầy đủ: `templates/5-slide-pitch.md`.

| # | Slide | Lấy từ | Nội dung 1–2 gạch đầu dòng | Ai nói |
|---|---|---|---|---|
| 1 | Problem & user | 01-frame/3-FINAL | • Instructor mất ~45 phút/buổi viết recap thủ công sau live, hoặc bỏ luôn (🧮) · • ~500 học viên không có tài liệu ôn lại — phải xem lại recording 1.5–2 giờ | Liên |
| 2 | Breakdown & Quick Win | 01-frame/1,2 | • Track 5 có 7 use case; chọn Quick Win #3 (Recap sau buổi) vì Feasibility 5/5 + Evidence nhanh 5/5, demo được ngay · • Không chọn #1 (real-time clustering): feasibility thấp, risk fail cao trong 6 tuần | Liên |
| 3 | Solution + bản vẽ trực quan | 02-solution/2-FINAL | • **Boost**: Discord log + transcript → Claude API + prompt template → recap nháp → Instructor review 5–10' → post · • Human checkpoint bắt buộc: không có nội dung nào đến học viên mà không qua instructor approve | Bình |
| 4 | AI Pilot Plan | 03-pilot-plan/1 | • 6 tuần · 2–3/20 instructor tình nguyện · Phase 1 setup (2 tuần) + Phase 2 pilot thật (4 tuần) · • Budget: ~$0.06 API + ~10.5 giờ người — chi phí thật là thời gian instructor review | Thành |
| 5 | Metric · exit criteria · **lời xin** | 03-pilot-plan/1 | • Đo: recap time ≤15'/buổi · ≥80% buổi có recap · satisfaction ≥4/5 · Dừng nếu: sai concept >2 lần HOẶC review >20'/buổi · • **Lời xin**: 2–3 instructor tình nguyện + quyền dùng Discord log làm input; hứa giao evidence sau 6 tuần + dừng nếu metric fail | Thành |

## Phần B — Chuẩn bị 3 câu phản biện

Business owner/instructor sẽ hỏi mỗi nhóm 1–2 câu. Viết sẵn câu trả lời:

1. *"Số liệu / giả định này lấy ở đâu?"* → Tất cả số trong bài đều đánh dấu 🧮 giả định — 45 phút/buổi và 30–40% buổi có recap là ước tính điển hình, chưa đo thật. Baseline thật sẽ được đo trong 2 tuần đầu Phase 1 bằng cách hỏi trực tiếp 2–3 instructor tham gia. API cost ($0.003/buổi) tính từ Claude Haiku pricing công khai tại thời điểm viết bài.

2. *"Nếu giả định quan trọng nhất của bạn sai thì sao?"* → Giả định quan trọng nhất: instructor sẵn sàng review recap trong 5–10 phút. Nếu sai — review mất >20 phút, tức là dùng AI tốn hơn làm tay — nhóm kích hoạt exit Nghiêm trọng, dừng pilot ngay và ghi lại bài học. Không cố chạy tiếp khi tool làm chậm hơn workflow cũ.

3. *"Tình huống nào sẽ khiến bạn dừng pilot?"* → Hai điều kiện dừng đã định trước và được ghi vào exit criteria: (1) Recap AI sai concept quan trọng >2 lần sau khi đã sửa → dừng ngay; (2) Instructor mất >20 phút review/buổi → dừng ngay. Quyền dừng thuộc Lead instructor và Lãnh đạo chương trình — không phải nhóm tự quyết.

## Phần C — AI Support Log

| Câu hỏi | Trả lời |
|---|---|
| AI giúp được gì trong lab này? | Gợi ý use case breakdown cho Track 5; nghiên cứu tiền lệ (Otter.ai, Fireflies, tl;dv); cảnh báo pattern thất bại của meeting summary tools (adoption thấp, tóm sai ý); dự thảo nội dung 9 mục Problem Framing, 4 tầng deep research, 10 mục Pilot Plan. |
| AI đưa output nào nghe hợp lý nhưng nhóm phải sửa? | AI ban đầu thiên về Quick Win #1 (real-time clustering) vì impact cao — nhóm phản biện lại bằng feasibility 3/5 và risk fail cao trong 6 tuần, chốt #3 (recap) thay thế. AI ước tính baseline 45 phút/buổi — nhóm đánh dấu 🧮 thay vì dùng như fact và bổ sung kế hoạch đo thật trong Phase 1. |
| Phần nào nhóm tự lập luận, KHÔNG copy AI? | (1) Quyết định chốt Quick Win #3 thay #1 — lập luận về feasibility vs impact trade-off trong context 6 tuần; (2) Exit criteria gắn với người có quyền thực thi thật trong AI20k (Lead instructor + Lãnh đạo chương trình); (3) Scope pilot 2–3/20 instructor dựa trên thông tin thật về cơ cấu khóa (20 giảng viên luân phiên / 28 buổi / 3 lớp). |

---

## Tổng kiểm tra trước khi nộp

| Hạng mục | Xong? |
|---|---|
| 5 slide, mỗi slide 1 thông điệp, đã phân ai nói slide nào | Có — Liên (1,2) · Bình (3) · Thành (4,5) |
| Slide 5 có lời xin rõ ràng (xin gì · hứa gì) | Có — xin 2–3 instructor + Discord log; hứa evidence 6 tuần + dừng nếu fail |
| Có câu trả lời sẵn cho cả 3 câu phản biện | Có |
| AI Support Log điền đủ 3 dòng | Có |
| Tất cả file worksheet/ đã commit + push, link dán vào Discord | Chưa — cần tạo repo GitHub và push |

Đây là file cuối. Pitch 5 phút + nhận phản biện theo bảng 5 Gate (`templates/rubric-gate-sheet.md`).

*Liên quan: handbook §A9 · `templates/5-slide-pitch.md` · `templates/ai-support-log.md`*
