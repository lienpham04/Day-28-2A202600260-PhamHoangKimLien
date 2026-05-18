---
artifact: 1 — Track & Big Ask + 2 — Tool Breakdown
bai-tap: Frame — nghe đúng đề rồi tách nhỏ
phase: Double Diamond vòng 1 · ◇ giãn (nghe rộng, chưa chốt)
time: ~12 phút (xem deck để biết khung giờ chính xác trong buổi)
input: 00-context.md · track card · prompts/01-breakdown.md
nop-cuoi: Không — file trung gian (bản chốt phase này ở 3-FINAL-problem-framing.md)
---

# 1 — Intake & Breakdown: nghe đúng đề, tách nhỏ

Mục tiêu: cả nhóm hiểu giống nhau "công cụ lớn stakeholder muốn", rồi tách nó thành 5–8 use case nhỏ làm được riêng. Đây là nửa "giãn ra" của [Double Diamond](https://www.thefountaininstitute.com/blog/what-is-the-double-diamond-design-process) vòng 1 — nghe rộng, tách rộng, chưa chọn.

Lý do làm bước này: hai cái bẫy chết người ở đây. Một, nhận đề literal ("làm con chatbot") rồi nhảy vào build — trong khi yêu cầu mơ hồ thường chỉ là triệu chứng. Hai, ôm cả công cụ lớn đi pitch "build cả platform" → trượt Gate 1 ngay. Tách nhỏ là động tác bắt buộc để từ "một ý tưởng to" sang "danh sách phần làm được".

Quy tắc: **nghe trước, tách trước, chưa chọn.** Bước này không được chốt Quick Win (việc đó ở file `2`).

## Bước 0 — Đọc track card + 00-context (2 phút)

Đọc track card được giao và `00-context.md` (mục 2 đã điền). Đừng lướt.

## Quy trình 12 phút

```text
2 phút  — Bước 0: đọc track card + context
4 phút  — Phần A: phát biểu lại Big Ask bằng lời nhóm
6 phút  — Phần B: tách 5–8 use case + check độc lập
```

---

## Phần A — Phát biểu lại Big Ask bằng lời nhóm

Đừng chép lại đề. Cả nhóm nói lại "công cụ lớn stakeholder muốn" bằng lời mình. Nếu 3 người nói 3 kiểu khác nhau → chưa hiểu giống nhau, bàn thêm.

Câu hỏi phụ (tự trả lời):

- Stakeholder nói họ muốn gì, và họ thực sự *cần* gì — có khác nhau không?
- "Tại sao bây giờ?" — ở quy mô ~500 người, cái gì đang đau khiến phải làm công cụ này lúc này?
- Ai là người dùng đầu tiên thật sự, không phải "cả khóa"?

### Trả lời

- **Big Ask, viết lại bằng lời nhóm (2–3 câu)**: Ở quy mô ~500 học viên, mỗi buổi live có hàng chục đến hàng trăm câu hỏi trên Discord mà instructor không thể theo dõi hết trong khi đang giảng. Stakeholder muốn có một agent AI đứng ở giữa: gom câu hỏi, phát hiện chỗ lớp đang kẹt, tạo recap — để instructor tập trung dạy thay vì đọc chat.
- **Tại sao bây giờ**: Khóa chuẩn bị bước vào 6 tuần thực chiến (~500 người), tần suất buổi live tăng, Discord ngày càng nhiễu. Recap và FAQ hiện đang làm thủ công hoặc bị bỏ luôn sau buổi — học viên không có tài liệu ôn lại, instructor không biết lớp đang hiểu sai ở đâu.
- **Người dùng đầu tiên cụ thể**: Instructor đang đứng lớp live (không phải "cả khóa") — người đang bị đau nhất vì phải vừa giảng vừa đọc chat.

## Phần B — Tách công cụ lớn thành 5–8 use case

Nhìn mục **Big Vision Modules** trong track card. Mỗi dòng = 1 use case làm được riêng, viết dạng *"AI làm X cho ai để họ Y"* — không phải tính năng mơ hồ. Cần 5–8 dòng (ít hơn 5 = chưa tách đủ; nhiều hơn 8 = đang liệt kê vụn).

| # | Use case (AI làm gì · cho ai · để họ làm được gì) | Người dùng | Làm được độc lập? |
|---|---|---|---|
| 1 | AI gộp câu hỏi Discord real-time thành nhóm concept cho instructor để instructor thấy ngay lớp đang kẹt ở topic nào | Instructor | Có |
| 2 | AI phát cảnh báo "confusion spike" cho instructor khi nhiều câu hỏi cùng 1 topic xuất hiện dồn dập để instructor điều chỉnh ngay giữa buổi | Instructor | Không — phụ thuộc #1 |
| 3 | AI tạo recap sau buổi live (key ideas + câu hỏi mở + action items) cho học viên để họ ôn lại mà không cần xem lại toàn bộ recording | Học viên | Có |
| 4 | AI sinh FAQ sau buổi từ câu hỏi đã gom cho học viên để tra cứu sau khi buổi kết thúc | Học viên | Không — phụ thuộc #1 |
| 5 | AI sinh poll nhanh từ nội dung slide vừa giảng cho instructor để kiểm tra độ hiểu lớp real-time | Instructor | Có |
| 6 | AI lọc và chuyển câu hỏi cần follow-up chuyên sâu cho coach để coach biết học viên nào cần hỗ trợ thêm sau buổi | Coach | Không — phụ thuộc #1 |
| 7 | AI tạo ghi chú cấu trúc (agenda + timestamp + key points) từ transcript buổi live cho instructor để có tài liệu lưu trữ và tái sử dụng | Instructor | Có |

Cần ít nhất **4 use case thật sự độc lập** (làm được mà không cần cái khác xong trước). Nếu nhiều cái phụ thuộc nhau → gộp hoặc viết lại cho tách bạch.

---

## Phát hiện ban đầu

- Use case #1 (gộp câu hỏi real-time) là nền tảng cho #2, #4, #6 — nếu chọn làm trước thì mở được nhiều use case sau.
- Use case #3 (recap sau buổi) và #5 (poll) có thể làm hoàn toàn độc lập, không cần #1 xong trước.
- Instructor là người dùng đau nhất và trực tiếp nhất — coach và học viên hưởng lợi gián tiếp.

## Câu hỏi mở (mang sang bước chọn Quick Win)

- Real-time clustering (gộp câu hỏi ngay trong buổi) có đủ tốc độ để instructor xử lý kịp không, hay chỉ nên làm sau buổi?
- Nhóm có đủ data Discord thật (hoặc mẫu đủ đại diện) để test ngay trong pilot không?
- Ai trong AI20k có quyền cho phép bot đọc Discord channel của lớp live?

---

## Tổng kiểm tra trước khi sang `2-quick-win.md`

| Hạng mục | Xong? |
|---|---|
| Cả nhóm phát biểu lại Big Ask giống nhau, không cần nhìn card | Có |
| Có 5–8 use case dạng "AI làm X cho ai để Y" | Có — 7 use case |
| Có ≥4 use case thật sự độc lập | Có — #1, #3, #5, #7 độc lập hoàn toàn |
| Nhóm KHÔNG còn ý định pitch "build cả platform" | Có |

Sau bước này, mở `2-quick-win.md` — chấm điểm chọn 1 lát cắt làm trước.

*Liên quan: handbook §A1+§A2 · `prompts/01-breakdown.md` · `00-context.md`*
