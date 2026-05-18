---
artifact: 5 — Solution Approach + 6 — Demo/Mockup/Flow (bản nộp phase Solution)
bai-tap: Solution — chốt cách làm + cho stakeholder nhìn thấy
phase: Double Diamond vòng 2 · ◆ siết (chốt 1 cách làm + 1 artifact trực quan)
time: ~12 phút (xem deck để biết khung giờ chính xác trong buổi)
input: 1-find-existing-solutions.md · 00-context.md · templates/demo-examples.md · prompts/05-demo-challenge.md
nop-cuoi: Có — bản nộp của phase Solution (Part B + C · A3 mục Solution Approach + Demo/Mockup/Flow)
---

# 2 — FINAL: Solution Approach + Demo/Mockup/Flow

Mục tiêu: chốt cách làm cho Quick Win (Build / Buy / Boost / Partner), nói rõ data & ai review cần có, và tạo 1 bản vẽ trực quan để stakeholder *nhìn* được. Đây là nửa "siết lại" của [Double Diamond](https://www.thefountaininstitute.com/blog/what-is-the-double-diamond-design-process) vòng 2 và là bản nộp của phase Solution.

Lý do làm bước này: hai cái bẫy. Một, "tự build" cho oai — trong khi 80–90% nhu cầu nội bộ chỉ cần Boost/Buy; tự build là quyết định khó rút lại nhất. Hai, chỉ nói bằng chữ — stakeholder không duyệt một đoạn văn, họ duyệt khi *nhìn thấy* flow. Không có bản vẽ → trượt Gate 4 dù lập luận tốt.

Quy tắc: **bản vẽ trực quan là BẮT BUỘC; demo chạy được chỉ là điểm cộng.** *Demo đơn giản + lập luận chặt > demo đẹp + lập luận yếu.*

## Quy trình 12 phút

```text
4 phút  — Phần A: chốt Build/Buy/Boost/Partner (decision tree + ego check)
3 phút  — Phần B: data & ai review cần có
5 phút  — Phần C: vẽ 1 artifact trực quan + đánh dấu chỗ người review
```

---

## Phần A — Chốt cách làm

Đi decision tree, đừng chọn theo cảm giác:

```text
Bài này có phải LỢI THẾ CẠNH TRANH CỐT LÕI không?
 ├─ CÓ  → đội có AI engineer mạnh? CÓ → Build · KHÔNG → Boost
 └─ KHÔNG (chỉ là productivity layer) → có tool sẵn?
          CÓ → Buy · KHÔNG → Boost (model sẵn + data riêng)
```

Câu hỏi phụ:

- Nhóm chọn cách này vì *cần* hay vì *thích tự build*? Một câu thành thật.
- Hướng nào ở file `1` (đã tìm được người làm rồi) khớp với cách này — "đi từ 5 lên"?

### Trả lời

- **Cách làm chốt**: **Boost** — LLM API (Claude/GPT) + prompt template cố định

- **Lý do CẦN (không phải thích), 2–3 câu**: Recap sau buổi live không phải lợi thế cạnh tranh cốt lõi của AI20k — đây là productivity layer. Nhóm không có AI engineer để train model riêng, và tl;dv/Fireflies đã chứng minh template cố định hoạt động tốt cho dạng bài này. Boost với LLM API cho phép demo ngay trong buổi hôm nay với transcript mẫu, không cần infrastructure.

- **Vì sao KHÔNG "Build từ số 0"**: Đã có sẵn LLM API đủ mạnh để summarize transcript chất lượng tốt. Build model summarization riêng tốn nhiều tháng, vượt xa ngân sách và timeline 6 tuần pilot. Không có lý do kỹ thuật nào đòi hỏi model riêng cho bài toán này.

- **Tool / API / vendor cần + ước lượng chi phí thô**:
  - Claude API (Haiku) hoặc GPT-4o-mini: ~$0.003/buổi (transcript ~10,000 tokens × $0.25/1M tokens 🧮) → 20 buổi pilot ≈ **$0.06 API cost**
  - Chi phí thật: **thời gian người** — ~3 giờ prompt engineering ban đầu + ~5–10 phút instructor review/buổi
  - Không cần subscription tool bên ngoài, không cần server riêng

## Phần B — Data & ai review (cách làm này cần gì để chạy được)

| Cần gì | Có sẵn trong AI20k? | Trong lab dùng (mẫu/giả định) | Privacy? |
|---|---|---|---|
| Data: Discord log của buổi live | Có — Discord channel lớp live | Dùng log mẫu ẩn danh (xóa tên người hỏi) | Cần lọc câu hỏi riêng tư trước khi đưa vào LLM |
| Data: Transcript / recording buổi live | Chưa chắc — cần verify instructor có bật record không | Dùng transcript mẫu tự tạo từ nội dung D28 | Transcript chứa giọng nói — chỉ dùng text, không lưu audio |
| Data: Slide agenda / outline buổi | Có — slide skeleton có sẵn trong LMS | Dùng slide D28 thật | Không nhạy cảm |

- **Output nào rủi ro cao**: Recap tóm sai nội dung giảng (key ideas sai concept) → học viên hiểu nhầm kiến thức. Đây là output rủi ro cao nhất vì ảnh hưởng trực tiếp đến học thuật.
- **Ai review + bao nhiêu mẫu + pass/fail theo gì**: Instructor giảng buổi đó review **100% bản nháp** trước khi post — không sample. Pass: key ideas đúng concept, action items có thể thực hiện được, không có câu nào bịa nội dung. Fail: sai concept, thiếu >2 key ideas quan trọng, hoặc có thông tin không có trong buổi giảng.
- **Có cần citation không**: Có — key ideas phải ghi rõ "theo slide phần X" hoặc "theo instructor tại timestamp Y" nếu có transcript; không được viết như fact độc lập.

## Phần C — Bản vẽ trực quan (BẮT BUỘC)

Chọn **1** dạng nhẹ nhất đủ rõ (xem `templates/demo-examples.md`): mockup 2–3 màn hình · user flow trước/sau · prompt flow · agent flow · 1 cặp input–output thật. Vẽ tay / ASCII / bảng đều được.

```text
USER FLOW — Recap sau buổi live (Track 5 · Quick Win #3)

TRƯỚC (current)                    SAU (với AI Boost)
─────────────────                  ──────────────────────────────────────────

[Buổi live kết thúc]               [Buổi live kết thúc]
        │                                   │
        ▼                                   ▼
[Instructor tự nhớ lại]            ┌───────────────────────┐
[viết recap thủ công]              │  INPUT (gom thủ công) │
[~45 phút hoặc bỏ qua]            │  • Discord log buổi   │
        │                          │  • Transcript/outline  │
        ▼                          │  • Slide agenda       │
[Post Discord/LMS]                 └──────────┬────────────┘
  (hoặc không post)                           │
                                              ▼
                                   ┌───────────────────────┐
                                   │  Claude API           │
                                   │  + Prompt template:   │
                                   │  • Key ideas (3–5)    │
                                   │  • Câu hỏi mở         │
                                   │  • Action items       │
                                   └──────────┬────────────┘
                                              │
                                              ▼
                                   ┌───────────────────────┐
                                   │  Recap nháp (AI)      │
                                   │  chưa được phép post  │
                                   └──────────┬────────────┘
                                              │
                           ╔══════════════════▼════════════════╗
                           ║  👤 INSTRUCTOR REVIEW (~5–10')   ║ ← HUMAN REVIEW
                           ║  Kiểm: key ideas đúng concept?  ║   (bắt buộc)
                           ║  Sửa nếu sai → Approve          ║
                           ╚══════════════════╤════════════════╝
                                              │ Approved
                                              ▼
                                   ┌───────────────────────┐
                                   │  Post Discord / LMS   │
                                   │  (instructor post tay)│
                                   └───────────────────────┘

── Cặp input–output mẫu ──────────────────────────────────────────

INPUT (1 đoạn Discord log):
  "Vì sao không tự build luôn? / Boost khác Build thế nào?
   / Quick Win là gì? / Có cần demo chạy được không?"

OUTPUT (key idea trong recap):
  "Key idea: Chọn Build/Buy/Boost theo decision tree —
   không tự build khi không phải lợi thế cạnh tranh cốt lõi.
   (Theo slide Solution phase, phần Decision Tree)"

Chỗ con người review (output rủi ro cao) nằm ở: bước INSTRUCTOR REVIEW —
trước khi bất kỳ nội dung nào được gửi đến học viên.
```

Câu hỏi phụ — một người đóng vai stakeholder nhìn 20 giây: *hiểu user làm gì, nhận lại gì, không cần giải thích thêm không? Có chỗ nào "đẹp nhưng rỗng" không?*

---

## Tổng kiểm tra trước khi sang `../03-pilot-plan/`

| Hạng mục | Xong? |
|---|---|
| Cách làm có lý do CẦN, không phải "mặc định tự build" | Có — Boost vì không phải lợi thế cốt lõi, LLM API đủ mạnh |
| Nói rõ data cần + ai review output rủi ro cao | Có — Discord log + transcript + slide; instructor review 100% |
| Có ≥1 bản vẽ trực quan, người ngoài hiểu trong ~20 giây | Có — user flow trước/sau + cặp input–output mẫu |
| Có đánh dấu chỗ con người review | Có — bước INSTRUCTOR REVIEW đánh dấu rõ trong flow |

⚑ Coach kiểm tra ở Mốc 3: *"Stakeholder nhìn vào đâu để hiểu flow? Mockup/sketch/demo đâu?"* Chỉ nói bằng chữ = chưa qua.

Sau bước này, mở `../03-pilot-plan/1-pilot-plan.md`.

*Liên quan: handbook §A5+§A6 · `templates/demo-examples.md` · `prompts/05-demo-challenge.md`*
