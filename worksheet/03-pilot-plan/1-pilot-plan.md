---
artifact: 7 — AI Pilot Plan core
bai-tap: Pilot Plan — cam kết hai chiều: xin – hứa – đo – dừng
phase: Double Diamond vòng 2 · ◇ giãn → ◆ siết (liệt kê hết rồi chốt gọn)
time: ~10 phút (xem deck để biết khung giờ chính xác trong buổi)
input: 02-solution/2-FINAL-solution.md · 00-context.md · prompts/06-pilot-plan-challenge.md
nop-cuoi: Không — file trung gian (bản nộp ở 2-FINAL-pitch.md)
---

# 1 — AI Pilot Plan core

Mục tiêu: viết phần kế hoạch xin pilot — scope, người, data, budget, timeline, metric, exit criteria, adoption, lời hứa, lời xin. Bước này giãn ra (liệt kê hết những thứ cần) rồi siết lại (chốt bản gọn đủ để stakeholder quyết).

Lý do làm bước này: đây là thứ stakeholder dùng để **quyết approve hay dừng**. AI Pilot Plan **không phải proposal xin tiền** — là *cam kết hai chiều*: nhóm xin nguồn lực, đổi lại hứa giao evidence + chấp nhận dừng nếu metric fail. Demo đẹp mà không nói được "xin gì, hứa gì, đo gì, dừng khi nào" → trượt Gate 5.

Quy tắc: **budget tách từng hạng mục, không gộp 1 cục; không có mục "miscellaneous".** Exit criteria phải có người có quyền thực thi, không chỉ trên giấy.

## Quy trình 10 phút

```text
6 phút  — Điền 10 mục core (kéo nguyên liệu từ 00 + 01-frame + 02-solution)
3 phút  — Phần exit criteria + adoption (chỗ nhóm hay bỏ quên)
1 phút  — Tự phản biện
```

---

## 10 mục core

Câu hỏi phụ (tự trả lời):

- Nếu tóm vấn đề không gọn trong 1 câu → nhóm chưa hiểu vấn đề.
- Exit criteria của nhóm có ai DÁM thực thi khi sếp vẫn thích pilot không?
- Adoption: ai dùng đầu tiên — không phải "cả khóa ~500 người"?

### Trả lời

1. **Tóm vấn đề** (1 câu): Instructor mất ~45 phút/buổi làm recap thủ công sau mỗi buổi live hoặc bỏ luôn — khiến ~500 học viên không có tài liệu cấu trúc để ôn lại.

2. **Cách làm + lý do** (1 câu): Boost — dùng Claude API + prompt template cố định để tạo recap nháp (key ideas · câu hỏi mở · action items) từ Discord log + transcript, instructor review ~5–10 phút rồi post tay, vì đây không phải lợi thế cạnh tranh cốt lõi và LLM API đủ mạnh cho bài này.

3. **Scope pilot**:
   - Bối cảnh toàn khóa: ~20 giảng viên luân phiên dạy xuyên 28 buổi / 3 lớp / ~500 học viên — mỗi buổi live thường có 1–2 instructor dạy
   - Phục vụ ai trong pilot: 2–3 instructor tình nguyện trong số ~20 (10–15%), ưu tiên người có nhiều buổi live trong 6 tuần thực chiến
   - Bao nhiêu người: 2–3 instructor chạy pilot; ~200–300 học viên/buổi hưởng lợi gián tiếp qua recap
   - Bao lâu: 6 tuần (Tuần 1–2: setup + test; Tuần 3–6: chạy thật)
   - Mấy phase: 2 phase — Phase 1 Setup (2 tuần) · Phase 2 Pilot thật (4 tuần)
   - Nếu pilot thành công → scale lên 20 instructor: API cost ước tính ~$1–2/tháng (🧮), vẫn trong budget nhỏ

4. **Người**:
   - Nhóm làm: Liên (prompt engineering + setup template) · Bình (demo + bản vẽ) · Thành (metrics + theo dõi pilot)
   - Ai review output rủi ro cao: Instructor giảng buổi đó — review **100% bản nháp** trước khi post, không sample
   - Ai có quyền approve/dừng: Lead instructor (quyết cảnh báo) · Lãnh đạo chương trình (quyết dừng hoàn toàn)

5. **Data**:
   - Dùng: Discord log buổi live (ẩn danh tên người hỏi) + transcript text (nếu có) + slide agenda
   - Trong lab: dùng Discord log mẫu tự tạo từ nội dung D28 + slide D28 thật
   - Privacy: không lưu data học viên lâu dài; lọc câu hỏi cá nhân/nhạy cảm trước khi đưa vào LLM; chỉ xử lý text, không lưu audio
   - Citation: key ideas trong recap phải ghi rõ nguồn ("theo slide phần X" / "câu hỏi từ Discord buổi Y")

6. **Budget** (tách hạng mục):
   - API cost: ~$0.003/buổi × 20 buổi = **~$0.06** (Claude Haiku, 🧮 ước tính ~10,000 tokens/buổi)
   - Thời gian nhóm setup: ~8 giờ tổng (prompt engineering 3h + test iteration 3h + training instructor 2h)
   - Thời gian instructor review: ~7 phút/buổi × 20 buổi = **~2.5 giờ** instructor time trong 6 tuần
   - Hạng mục ẩn: Chỉnh prompt khi format buổi thay đổi (~2h/tháng) · xử lý trường hợp transcript không có (~1h setup fallback workflow)

7. **Timeline + cổng giữa phase**:
   - **Phase 1 — Setup (Tuần 1–2)**: Xây prompt template → test với 5 transcript mẫu → instructor review mẫu → chỉnh prompt
   - **Cổng Phase 1** (cuối Tuần 2): Instructor xác nhận ≥3/5 recap mẫu đạt pass criteria → được phép chạy thật. Không đạt → thêm 1 tuần chỉnh.
   - **Phase 2 — Pilot thật (Tuần 3–6)**: Chạy mỗi buổi live với 2–3 instructor, đo metrics hàng tuần
   - **Cổng cuối (Tuần 6)**: Review toàn bộ metrics → quyết định scale, tiếp tục, hoặc dừng

8. **Metrics** (SMART + baseline + ngưỡng + ai đo):

| Metric | Đo bằng gì · ai đo | Baseline | Ngưỡng đạt |
|---|---|---|---|
| Thời gian instructor làm recap/buổi | Instructor tự báo cáo trước & sau (form 1 câu) · Thành đo | ~45 phút/buổi (🧮) | ≤15 phút/buổi |
| Tỷ lệ buổi live có recap đầy đủ | Đếm post recap trên Discord/LMS · Liên đếm | ~30–40% buổi (🧮) | ≥80% buổi trong Tuần 3–6 |
| Instructor satisfaction với recap AI | Survey 3 câu sau mỗi buổi (thang 1–5) · Thành thu | Không có baseline | ≥4.0/5.0 trung bình |

   **Leading indicator** (biết kết quả sớm trong Tuần 3–4): Tỷ lệ instructor dùng bản nháp AI làm gốc thay vì viết lại từ đầu — nếu <50% thì prompt cần cải thiện ngay, không đợi hết Phase 2.

9. **Exit criteria** (định trước, ≥2 mức):

| Mức | Điều kiện | Hành động | Ai có quyền dừng |
|---|---|---|---|
| Cảnh báo | Sau Tuần 4: <60% buổi có recap, HOẶC satisfaction <3.5/5, HOẶC instructor dùng bản AI <50% | Họp team review, cải thiện prompt, tăng hỗ trợ instructor | Lead instructor |
| Nghiêm trọng | Recap AI sai concept quan trọng >2 lần sau khi đã sửa, HOẶC instructor mất >20 phút review/buổi (hơn làm tay) | Dừng pilot ngay, quay về làm tay, ghi lại bài học | Lead instructor + Lãnh đạo chương trình |

   *Liên hệ 2 Red Flag:*
   - *Red Flag 1 (làm ồn Discord)*: Instructor post tay nên bot không tự post → risk thấp, nhưng nếu có phàn nàn về format recap gây nhiễu → vào mức Cảnh báo.
   - *Red Flag 2 (tóm sai ý)*: Exit mức Nghiêm trọng chặn trực tiếp — sai concept >2 lần = dừng.

10. **Adoption**:
    - Ai dùng đầu tiên: 1–2 instructor tình nguyện trong tổng số ~20 instructor toàn khóa (không bắt buộc), ưu tiên người đang dạy nhiều buổi live nhất
    - Workflow đổi ở đâu: Sau buổi live, nhóm gửi file recap nháp cho instructor (qua Discord DM hoặc shared doc) → instructor review → post tay. Không thay đổi cách giảng, chỉ thay đổi bước sau buổi.
    - Ai train/support: Nhóm demo live 30 phút cho instructor tham gia trước Phase 2 · có Slack/Discord thread hỗ trợ trong suốt 6 tuần
    - Nếu không ai dùng sau 2 tuần: Thu thập lý do cụ thể (output không tốt? quá phức tạp? không fit workflow?) → quyết định pivot hoặc kích hoạt exit criteria Cảnh báo

---

## Tự phản biện

- **Budget thiếu hạng mục ẩn nào không?** → Đã tính: API cost, thời gian nhóm setup, thời gian instructor review, maintenance prompt, fallback khi không có transcript. Hạng mục có thể thiếu: chi phí nếu cần upgrade API tier khi scale lên toàn bộ instructor (🧮 ước tính thêm ~$5–10/tháng nếu dùng model mạnh hơn).
- **Exit criteria đủ mạnh để THẬT SỰ dừng không?** → Có người có quyền dừng cụ thể (Lead instructor + Lãnh đạo). Điều kiện đo được, không mơ hồ. Rủi ro: nếu lãnh đạo chương trình vẫn muốn tiếp tục dù metric fail → cần confirm trước pilot rằng exit criteria được chấp thuận.
- **Giả định quan trọng nhất sai → plan gì?** → Giả định: "Instructor sẵn sàng review recap trong 5–10 phút." Nếu sai (review mất 20+ phút) → kích hoạt exit Nghiêm trọng, điều tra lý do (prompt quá dài? output không đủ tốt?), thử rút ngắn template trước khi dừng hẳn.

---

## Tổng kiểm tra trước khi sang `2-FINAL-pitch.md`

| Hạng mục | Xong? |
|---|---|
| Tóm vấn đề trong 1 câu | Có |
| Budget tách hạng mục, không "miscellaneous" | Có — API · thời gian người · hạng mục ẩn tách riêng |
| Metric có baseline + ngưỡng + ai đo | Có — 3 metrics, baseline 🧮, ngưỡng cụ thể, ai đo rõ |
| Exit criteria có người có quyền thực thi (≥2 mức) | Có — Cảnh báo (Lead instructor) · Nghiêm trọng (Lead + Lãnh đạo) |
| Adoption: chỉ rõ ai dùng đầu tiên (không "cả khóa") | Có — 1–2 instructor tình nguyện |

⚑ Coach kiểm tra ở Mốc 4: *"Xin gì? Hứa gì? Đo gì? Dừng khi nào?"*

Sau bước này, mở `2-FINAL-pitch.md` — dồn tất cả thành 5-slide pitch + AI Support Log.

*Liên quan: handbook §A7+§A8 · `templates/ai-pilot-plan-core.md` · `prompts/06-pilot-plan-challenge.md`*
