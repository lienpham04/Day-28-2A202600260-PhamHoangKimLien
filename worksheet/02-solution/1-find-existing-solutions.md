---
artifact: 5 — Solution Approach (phần khám phá)
bai-tap: Solution — tìm lời giải đã có sẵn trước khi tự xây
phase: Double Diamond vòng 2 · ◇ giãn (mở hết lựa chọn, chưa chốt)
time: ~8 phút (xem deck để biết khung giờ chính xác trong buổi)
input: 01-frame/3-FINAL-problem-framing.md · 00-context.md · prompts/04-find-solutions.md
nop-cuoi: Không — file trung gian (bản chốt ở 2-FINAL-solution.md)
---

# 1 — Find existing solutions (đừng xây lại từ số 0)

Mục tiêu: trước khi quyết Build / Buy / Boost / Partner, nhóm phải biết bài này đã có ai giải ở chỗ khác chưa, và họ giải bằng cách nào. Đây là nửa "giãn ra" của [Double Diamond](https://www.thefountaininstitute.com/blog/what-is-the-double-diamond-design-process) vòng 2 — mở hết các lời giải đang tồn tại, chưa chốt cái nào.

Lý do làm bước này: đây là chỗ nhiều nhóm hỏng mà không biết. Hỏng vì nhảy thẳng vào "tự build" cho oai, trong khi 80–90% nhu cầu nội bộ chỉ cần Boost hoặc Buy. Hỏng vì không hỏi "ai làm rồi" nên đi lại từ số 0. Gần như bài nào cũng đã có người giải ở một ngành khác — không thấy thì phí cả pilot.

Quy tắc: **không có nguồn = giả định.** Mỗi cái AI/web nói ra, hỏi lại "lấy ở đâu?". Không chỉ được nguồn thì đánh dấu 🧮 (giả định để giảng), đừng xài như fact.

## Bước 0 — Bài này thực ra là dạng bài gì? (2 phút)

Bỏ context AI20k sang một bên. Mô tả Quick Win của nhóm như một bài toán chung — không có chữ "học viên / coach / Discord". Vài ví dụ cho dễ hình dung:

- "câu hỏi của user → câu trả lời kèm nguồn" → đây là bài Q&A có citation
- "một đống văn bản lộn xộn → data có cấu trúc" → bài extraction
- "bài nộp → nhận xét theo rubric" → bài rubric grading

Dạng bài (the pattern) đó gần như chắc chắn đã có người làm ở ngành khác. Tìm ra dạng bài → tìm ra người đã giải nó.

- **Quick Win của nhóm, viết lại thành 1 dạng bài chung (không có chữ domain)**: "long-form conversation transcript + chat log → structured summary với key points, open questions, action items" — đây là bài **meeting/session summarization → structured notes**.
- **Input → output thực chất là gì**: Transcript buổi nói chuyện dài (1–2 giờ) + chat log lộn xộn → Tài liệu tóm tắt có cấu trúc cố định (key ideas · câu hỏi mở · action items), đã qua người review.
- **Ràng buộc không bỏ được**: Budget nhỏ (ưu tiên API/tool sẵn có) · human review bắt buộc trước khi phát · citation phải dẫn từ nội dung gốc · không tự động post.

## Quy trình 8 phút

```text
2 phút  — Bước 0: gọi tên dạng bài
4 phút  — Phần A: deep research 4 tầng "ai giải dạng bài này rồi"
2 phút  — Phần B: rút về 2–3 hướng khả thi, đánh dấu nguồn
```

---

## Phần A — Deep research: ai giải dạng bài này rồi, giải sao?

Không phải gõ 1 câu vào AI rồi chép. Chạy 4 tầng, **tầng sau lấy kết quả tầng trước làm input**. Khung câu lệnh ở `prompts/04-find-solutions.md`.

Câu hỏi phụ (tự trả lời — viết ra cái nhóm *tìm thấy*, không phải cái nhóm *đoán*):

- Dạng bài này giống bài nào ở một ngành hoàn toàn khác?
- Hướng nào AI gợi ý mà nhóm **không kiểm được nguồn** — vậy có nên tin không?
- Một ca thất bại của người đi trước dạy nhóm tránh đúng điều gì?
- Nhóm "đi từ mức mấy" — kế thừa được gì để khỏi bắt đầu từ 0?

### Trả lời — điền theo 4 tầng

| Tầng | Hỏi AI/web câu gì | Tìm được gì | Nguồn / 🧮 nếu là giả định |
|---|---|---|---|
| 1 · Map | "Bài meeting transcript → structured notes thường giải bằng những hướng nào? Mỗi hướng khi nào nên dùng." | 4 hướng chính: (a) Extractive — trích đoạn quan trọng nguyên văn; (b) Abstractive — LLM paraphrase + cấu trúc lại; (c) Template-based — LLM fill in template cố định từ transcript; (d) RAG-based — LLM dùng transcript + tài liệu gốc làm context để sinh recap có citation. Hướng (c) phù hợp nhất khi cần output nhất quán và có thể review nhanh. | 🧮 giả định từ kiến thức chung về NLP summarization |
| 2 · Tiền lệ | "Công ty/sản phẩm nào đã giải bài meeting summarization → structured notes ở quy mô tương tự?" | **Otter.ai** — transcription + auto summary + action items cho meeting doanh nghiệp. **Fireflies.ai** — meeting notes, highlights, action items; tích hợp Zoom/Meet. **tl;dv** (Too Long; Didn't View) — recap video meeting theo timestamp, dùng nhiều trong edtech/remote team. **Microsoft Copilot (Teams)** — post-meeting summary + action items tự động. **Zoom AI Companion** — built-in recap sau meeting. | Otter.ai: otter.ai · Fireflies: fireflies.ai · tl;dv: tldv.io · Copilot: microsoft.com/copilot |
| 3 · Phản chứng | "Ca nào làm meeting summarization thất bại? Nguyên nhân gốc là gì?" | (1) Transcript chất lượng kém (nhiều người nói cùng lúc, tiếng ồn, jargon domain) → summary vô nghĩa. (2) Output quá generic, không có action items cụ thể → người dùng không tin, bỏ không dùng. (3) Edtech (Coursera thử auto-summary bài giảng) — học viên ít đọc vì format không phù hợp cách ôn bài; adoption thấp dù accuracy cao. (4) Tự động post lên channel chung → gây nhiễu, người dùng tắt thông báo. | 🧮 giả định từ pattern thất bại phổ biến của meeting AI tools |
| 4 · Thu hẹp | "Với ràng buộc budget nhỏ · human review · cần citation từ nội dung gốc, hướng nào khả thi cho pilot 6 tuần?" | **Hướng khả thi nhất: Template-based LLM prompt (Boost)** — paste transcript + Discord log vào Claude/GPT với prompt cấu trúc cố định (key ideas · câu hỏi mở · action items) → ra bản nháp. Instructor review 5–10 phút → post. Không cần build infrastructure, demo được ngay hôm nay. Buy (Otter.ai/Fireflies) bị loại vì cần tích hợp riêng + subscription cost + không customize template cho context AI20k. | 🧮 giả định — cần verify thực tế transcript D28 có sẵn không |

---

## Phần B — Rút về 2–3 hướng khả thi

Câu hỏi phụ:

- Hướng nào *kế thừa được nhiều nhất* từ người đã làm?
- Hướng nào nghe hay nhưng nhóm **không có nguồn** để tin?

### Trả lời

| Hướng giải khả thi | Ai làm rồi (gần bài mình nhất) | Nguồn / 🧮 | Hợp ràng buộc `00-context`? |
|---|---|---|---|
| **Boost** — Template-based LLM prompt: transcript + Discord log → Claude/GPT → recap theo template cố định → instructor review → post | tl;dv (edtech meeting recap), Fireflies (template action items) | tldv.io · fireflies.ai | **Có** — budget thấp (API sẵn), human review tích hợp tự nhiên, citation dẫn từ transcript gốc, không auto-post |
| **Buy** — Otter.ai hoặc Fireflies tích hợp vào workflow AI20k | Otter.ai (doanh nghiệp), Fireflies (remote team) | otter.ai · fireflies.ai | **Không** — cần subscription + tích hợp Discord riêng + template không customize được cho format AI20k; over-engineered cho pilot 6 tuần |
| **Boost + RAG** — LLM dùng transcript + slide content làm context → recap có citation trực tiếp từ slide | Microsoft Copilot (Teams + SharePoint) | 🧮 giả định | **Có nhưng phức tạp hơn** — cần index slide trước; hợp budget nhưng cần thêm 1–2 tuần setup; không ưu tiên cho Quick Win đầu |

**"Đi từ 5 lên" — nhóm kế thừa cụ thể cái gì** (1–2 câu):

```text
tl;dv và Fireflies đã chứng minh template cố định (key points · questions · action items)
hoạt động tốt cho meeting recap ở quy mô vừa. Nhóm kế thừa đúng cấu trúc template này,
chỉ thay "meeting" bằng "buổi live AI20k" và thêm bước instructor review — không cần
build lại từ số 0.
```

---

## Phát hiện ban đầu

- Bài này đã có người giải rất kỹ (Otter, Fireflies, tl;dv) — không cần build từ số 0, chỉ cần Boost với prompt tốt + template phù hợp AI20k.
- Nguyên nhân thất bại phổ biến nhất không phải kỹ thuật mà là **adoption**: output không đúng format người dùng cần, hoặc tự động post gây nhiễu → người dùng tắt tool.
- Template-based Boost là hướng nhanh nhất để test trong 6 tuần mà không tốn budget lớn.

## Câu hỏi mở (mang sang bước chốt)

- Transcript buổi live D28 hôm nay có sẵn để test không? (cần verify với nhóm)
- Format recap nào instructor thấy dễ review nhất — bullet points hay prose ngắn?

---

## Tổng kiểm tra trước khi sang `2-FINAL-solution.md`

| Hạng mục | Xong? |
|---|---|
| Gọi được dạng bài trong 1 câu, không còn chữ domain | Có — "meeting transcript + chat log → structured notes" |
| Đủ 4 tầng deep research, tầng nào cũng có kết quả | Có |
| Mỗi kết quả có nguồn, hoặc đánh dấu 🧮 nếu là giả định | Có — các số giả định đều đánh dấu 🧮 |
| Rút về 2–3 hướng + nói được "đi từ 5 lên" cái gì | Có — kế thừa template tl;dv/Fireflies, chọn Boost |

Hàng nào chưa xong → quay lại Phần A, đừng sang bước chốt vội.

Sau bước này, mở `2-FINAL-solution.md` — chốt Build/Buy/Boost/Partner + data & ai review + bản vẽ trực quan (đây là bản nộp của phase này).

*Liên quan: handbook §A5 · `prompts/04-find-solutions.md` · `00-context.md`*
