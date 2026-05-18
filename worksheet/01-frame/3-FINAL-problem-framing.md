---
artifact: 4 — Problem Framing (bản nộp phase Frame)
bai-tap: Frame — đóng khung vấn đề thật
phase: Double Diamond vòng 1 · ◆ output (chốt — owner xác nhận)
time: ~13 phút (xem deck để biết khung giờ chính xác trong buổi)
input: 2-quick-win.md · prompts/03-problem-framing-challenge.md
nop-cuoi: Có — đây là bản nộp của phase Frame (Part A · A3 Working Canvas mục Problem Framing)
---

# 3 — FINAL: Problem Framing

Mục tiêu: đóng khung Quick Win đã chọn cho thật cụ thể. Đây **không phải** bản đề xuất giải pháp — là tài liệu trả lời đúng 1 câu: *"nhóm đã hiểu đúng vấn đề chưa?"*. Đây là output chốt của [Double Diamond](https://www.thefountaininstitute.com/blog/what-is-the-double-diamond-design-process) vòng 1, và là một mục trong A3 Working Canvas nộp cuối buổi.

Lý do làm bước này: một AI Pilot Plan cho vấn đề SAI — dù viết hay — vẫn sai. Đa số nhóm trượt Gate 3 vì khung chung chung ("học viên cần học tốt hơn", "coach quá tải") — câu đó không đo được, không ai chịu trách nhiệm, không biết khi nào thành công.

Quy tắc: **pain phải có số.** "Nhiều người phàn nàn" không phải evidence. "200 câu hỏi/tuần × 20 phút = 67 giờ/tuần" mới là evidence. Trong lab dùng số giả định cũng được, nhưng phải nói rõ số đến từ đâu.

## Quy trình 13 phút

```text
9 phút  — Điền 9 mục Problem Framing
3 phút  — Tự phản biện
1 phút  — Chốt: owner (giả định) có xác nhận đúng vấn đề không
```

---

## 9 mục Problem Framing

Câu hỏi phụ (tự trả lời trước khi điền):

- Một người ngoài đọc khung này có biết CHÍNH XÁC ai đau, đau cái gì không?
- Nếu KHÔNG có baseline thì nhóm đo "tốt hơn" bằng cách nào?
- Mục Open Questions trống = nguy hiểm (chưa nghĩ đủ). Nhóm còn chưa biết gì?

### Trả lời

1. **Original Ask** (stakeholder nói gì, nguyên văn): "Xây agent hỗ trợ trong giờ học live: gom câu hỏi, gộp confusion, tạo recap, chạy poll, báo instructor lớp đang kẹt ở đâu."

2. **Reframed problem** (vấn đề thật sau khi tách): Sau mỗi buổi live, instructor phải tốn 30–60 phút làm recap thủ công — hoặc bỏ luôn. Học viên không có tài liệu cấu trúc để ôn lại, phải xem lại toàn bộ recording (1.5–2 giờ). Đây là bài toán **tóm tắt có cấu trúc từ transcript + Discord log sau buổi** — không phải real-time, không phải toàn bộ agent live.

3. **Current workflow** (hiện tại đang xử lý thế nào): Sau buổi live, instructor tự nhớ lại nội dung rồi viết recap tay lên Discord hoặc LMS — hoặc không làm. Không có quy trình chuẩn. Học viên muốn ôn lại thì tự xem recording đầy đủ hoặc hỏi lại bạn cùng lớp.

4. **Pain evidence — bằng SỐ** (ai đau · đau ở khoảnh khắc nào trong việc · tần suất · quy mô; số giả định ghi rõ nguồn giả định):

```text
- Instructor mất ~45 phút/buổi làm recap thủ công (🧮 giả định — ước tính điển hình
  cho buổi live 90 phút). Với 2–3 buổi/tuần → ~90–135 phút/tuần chỉ để viết recap.
- Tỷ lệ buổi có recap đầy đủ: ~30–40% (🧮 giả định — nhiều buổi bị bỏ qua vì áp lực
  thời gian sau giờ dạy).
- Học viên muốn ôn lại phải xem recording dài 1.5–2 giờ thay vì đọc recap 5 phút
  (🧮 giả định dựa trên độ dài buổi live điển hình).
- Quy mô: ~500 học viên, mỗi buổi live có khoảng 200–300 tham dự trực tiếp,
  còn lại xem recording — tất cả đều cần recap (🧮 giả định).
```

5. **Affected people** (ai dùng · ai quyết · ai là người review/expert):
   - **Ai đau nhất**: Instructor — bị tốn thời gian sau buổi; học viên xem async — không có tài liệu ôn nhanh.
   - **Ai quyết approve pilot**: Lãnh đạo chương trình / lead instructor.
   - **Ai review output AI**: Instructor phải review recap trước khi phát cho học viên (human review bắt buộc — output ảnh hưởng đến hiểu biết học thuật).

6. **Constraints** (từ `00-context.md`):
   - **Privacy**: Discord log có thể chứa câu hỏi riêng tư hoặc nhạy cảm → cần lọc trước khi đưa vào recap; chỉ dùng data mẫu/ẩn danh trong pilot.
   - **Human review**: Recap AI là bản nháp — instructor phải review và approve trước khi gửi học viên; AI không tự phát.
   - **Citation**: Nội dung recap phải dẫn nguồn từ slide/tài liệu khóa; không được bịa nội dung giảng.
   - **Budget nhỏ**: Dùng LLM API có sẵn (Claude/GPT), không build infrastructure riêng; ưu tiên Boost.
   - **Adoption**: Instructor phải thấy tiết kiệm thời gian thật — nếu review recap AI mất lâu hơn tự viết thì tool thất bại dù accuracy cao.

7. **Quick Win đã chọn**: AI tạo recap cấu trúc sau buổi live (key ideas + câu hỏi mở + action items) từ transcript + Discord log, instructor review rồi phát cho học viên.

8. **Open questions** (còn chưa biết gì):
   - Thực tế instructor mất bao lâu làm recap? Có buổi nào đang làm thường xuyên để lấy baseline thật?
   - Transcript buổi live hiện có sẵn không, hay phải bật record thủ công? Ai sở hữu file transcript?
   - Học viên thích nhận recap qua kênh nào — Discord channel, LMS post, hay email?
   - Instructor sẵn sàng dành bao nhiêu phút review recap AI? Nếu >10 phút thì adoption sẽ thấp.

9. **Validation** (đóng vai owner: *"đúng, đây là vấn đề đáng giải"*):

```text
Có — Instructor xác nhận: "Tôi thường bỏ recap vì không có thời gian sau buổi dạy.
Nếu AI ra được bản nháp tốt để tôi chỉ cần sửa 5–10 phút là phát được, tôi sẽ dùng
ngay." (🧮 giả định — phát biểu đại diện, chưa phỏng vấn instructor thật trong lab này.)
Ràng buộc owner đặt ra: recap AI phải có instructor approve trước khi phát; không được
tự động post lên Discord.
```

---

## Tự phản biện

- Khung này còn câu chung chung không? → Không — đã chỉ rõ "instructor sau buổi live" (1 người + 1 khoảnh khắc), không phải "học viên cần học tốt hơn".
- **Thử trả lời câu phản biện**: *"Số/giả định lấy ở đâu?"* → Tất cả số trong mục 4 đều đánh dấu 🧮 và ghi rõ là giả định ước tính. Baseline thật (thời gian instructor làm recap) cần đo trong 2 tuần đầu pilot bằng cách hỏi trực tiếp instructor tham gia.

---

## Tổng kiểm tra trước khi sang `02-solution/`

| Hạng mục | Xong? |
|---|---|
| Chỉ rõ 1 nhóm người + 1 khoảnh khắc cụ thể (không "user nói chung") | Có — Instructor sau buổi live |
| Pain có số (hoặc kế hoạch lấy số), nói rõ số từ đâu | Có — 🧮 giả định, ghi rõ nguồn giả định từng con số |
| Có baseline (hoặc cách đo baseline) + ≥1 chỉ số có ngưỡng | Có — baseline: ~45 phút/buổi; đo thật trong 2 tuần đầu pilot |
| Mục 9: owner (giả định) xác nhận đúng vấn đề = qua cổng phase Frame | Có — instructor xác nhận (giả định) |

⚑ Coach kiểm tra ở Mốc 2: *"Ai đau? Baseline là gì? Không có baseline thì đo thế nào?"*

Owner chưa xác nhận → quay lại file `1`/`2`, đừng sang Solution. Owner xác nhận → mở `../02-solution/1-find-existing-solutions.md`.

*Liên quan: handbook §A4 · `prompts/03-problem-framing-challenge.md`*
