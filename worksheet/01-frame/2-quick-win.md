---
artifact: 3 — Quick Win Selection
bai-tap: Frame — chọn lát cắt làm trước
phase: Double Diamond vòng 1 · ◆ siết (hội tụ về 1 lựa chọn)
time: ~10 phút (xem deck để biết khung giờ chính xác trong buổi)
input: 1-intake-breakdown.md · prompts/02-quick-win-challenge.md
nop-cuoi: Không — file trung gian (bản chốt phase này ở 3-FINAL-problem-framing.md)
---

# 2 — Quick Win: chọn lát cắt làm trước

Mục tiêu: từ 5–8 use case ở file `1`, chấm điểm nhanh và chốt **1 Quick Win** để pilot đầu tiên — kèm lý do chọn và lý do *không* chọn các phần khác. Đây là nửa "siết lại" của [Double Diamond](https://www.thefountaininstitute.com/blog/what-is-the-double-diamond-design-process) vòng 1.

Lý do làm bước này: đây là quyết định quan trọng nhất của phase Frame. Quick Win **không phải** phần dễ nhất hay nghe hay nhất — là phần *chứng minh được giá trị nhanh và có người ủng hộ*. Chọn sai → pilot fail → mất uy tín → khó xin pilot tiếp. Nhóm phải chọn được *và bảo vệ được bằng lý do*, không bằng cảm tính.

Quy tắc: **điểm số chỉ là gợi ý, không phải đáp án.** Đừng để con số quyết thay nhóm — nó chỉ giúp so sánh.

## Bước 0 — Lấy 4–6 use case mạnh nhất từ file `1` (1 phút)

## Quy trình 10 phút

```text
1 phút  — Bước 0: chọn 4–6 ứng viên
5 phút  — Phần A: chấm điểm 4 trục
3 phút  — Phần B: 1 lý do nên / 1 lý do không cho top 2
1 phút  — Phần C: chốt + ai ủng hộ + cái KHÔNG chọn
```

---

## Phần A — Chấm điểm 4 trục (1–5 mỗi trục)

Câu hỏi phụ (tự trả lời):

- "Risk" ở đây là *sai thì mất gì* — chọn đúng việc chính của user (task centrality) thì sai cũng đỡ đau; chọn việc lớn nhất thì sai rất đắt. Use case nào risk thấp thật?
- Use case nào có sẵn data + có người trong AI20k thật sự muốn dùng?

| Use case | Impact | Feasibility | Evidence nhanh | Risk (cao = an toàn) | Tổng |
|---|:--:|:--:|:--:|:--:|:--:|
| #1 — Gộp câu hỏi Discord real-time thành nhóm concept cho instructor | 5 | 3 | 4 | 3 | 15 |
| #3 — Tạo recap sau buổi live (key ideas + câu hỏi mở + action items) | 4 | 5 | 5 | 4 | 18 |
| #5 — Sinh poll nhanh từ nội dung slide vừa giảng | 3 | 4 | 4 | 4 | 15 |
| #7 — Tạo ghi chú cấu trúc từ transcript buổi live | 3 | 5 | 5 | 5 | 18 |

(Thang điểm chi tiết: `templates/quick-win-scoring.md`.)

## Phần B — 1 lý do nên / 1 lý do không, cho top 2

**Ứng viên A — #3 Recap sau buổi live**

```text
Nên chọn vì: Feasibility và Evidence nhanh đều 5/5 — có thể demo ngay với transcript
mẫu D28 trong buổi hôm nay; instructor tiết kiệm được 30–60 phút làm recap thủ công
mỗi buổi; học viên (~500 người) đều hưởng lợi trực tiếp.

Không nên vì: Impact thấp hơn #1 — recap là việc sau buổi, không giúp instructor
can thiệp kịp thời giữa buổi khi lớp đang kẹt.
```

**Ứng viên B — #1 Gộp câu hỏi real-time**

```text
Nên chọn vì: Impact cao nhất (5/5) — giải quyết đúng pain cốt lõi: instructor bị
ngập câu hỏi giữa buổi không xử lý kịp; nếu thành công thì mở được #2, #4, #6 sau.

Không nên vì: Feasibility thấp nhất (3/5) — cần xử lý real-time (độ trễ thấp),
tích hợp Discord API, clustering đủ nhanh; Risk 3/5 — nếu clustering sai thì instructor
bị mislead giữa buổi giảng, khó sửa kịp.
```

## Phần C — Chốt Quick Win

- **Quick Win nhóm chọn**: #3 — AI tạo recap sau buổi live (key ideas + câu hỏi mở + action items)
- **Vì sao chọn cái này trước** (2–4 câu, bám điểm + impact + evidence nhanh): Recap đạt điểm cao nhất (18/20) nhờ Feasibility và Evidence nhanh đều 5/5 — có thể demo ngay với transcript D28, không cần tích hợp Discord real-time phức tạp. Dù impact không cao bằng #1, recap giải quyết một pain thật và đo được: instructor hiện mất 30–60 phút làm thủ công sau mỗi buổi, hoặc bỏ luôn. Pilot nhỏ, rủi ro thấp — nếu recap AI chưa đúng, học viên vẫn có recording gốc làm fallback.
- **Ai trong AI20k sẽ ủng hộ pilot này**: Instructor — tiết kiệm thời gian đáng kể sau mỗi buổi live và có tài liệu chuẩn để chia sẻ. Coach — biết key questions sau buổi để follow-up đúng người. Học viên — có tài liệu ôn tập cấu trúc thay vì phải xem lại toàn bộ recording.
- **Nhóm KHÔNG chọn gì + vì sao**: 1. #1 (gộp real-time) — Feasibility 3/5, cần xử lý độ trễ thấp + Discord API, rủi ro pilot fail cao trong 6 tuần; nên làm sau khi #3 đã prove value.  2. #5 (sinh poll) — Impact thấp nhất (3/5), không giải quyết pain cốt lõi, chỉ là tính năng phụ trợ.

---

## Phát hiện ban đầu

- Recap (#3) và ghi chú cấu trúc (#7) cùng điểm 18 nhưng #3 có impact cao hơn rõ ràng — học viên 500 người hưởng lợi trực tiếp, không chỉ instructor.
- Use case #1 (real-time) hấp dẫn nhưng là bẫy "impact cao, feasibility thấp" — điển hình lỗi chọn Quick Win vì nghe hay.

## Câu hỏi mở (mang sang Problem Framing)

- Instructor hiện mất bao nhiêu phút làm recap thủ công sau mỗi buổi? (cần số thật hoặc giả định có căn cứ để làm baseline)
- Định dạng recap nào học viên thực sự đọc — Markdown trên Discord, PDF, hay post LMS?
- Ai có quyền phê duyệt recap trước khi gửi học viên — instructor tự approve hay cần thêm bước?

---

## Tổng kiểm tra trước khi sang `3-FINAL-problem-framing.md`

| Hạng mục | Xong? |
|---|---|
| Có bảng chấm 4 trục cho ≥4 use case | Có — 4 use case độc lập |
| Chốt 1 Quick Win, lý do bám số/impact (không "nghe hay") | Có — #3 Recap, bám Feasibility 5/5 + Evidence nhanh |
| Nêu rõ ai ủng hộ pilot này | Có — instructor, coach, học viên |
| Ghi rõ ≥2 phần KHÔNG chọn + lý do | Có — #1 (feasibility thấp) và #5 (impact thấp) |

⚑ Đây là phần coach kiểm tra ở Mốc 1: *"Vì sao không làm full tool? Vì sao chọn lát cắt này trước?"*

Sau bước này, mở `3-FINAL-problem-framing.md` — đóng khung vấn đề thật (bản nộp của phase Frame).

*Liên quan: handbook §A3 · `templates/quick-win-scoring.md` · `prompts/02-quick-win-challenge.md`*
