# Lab Assignment Day 17 — Test Cheaper

Dự án: PaperPulse


## Bước 0 — JTBD Checkpoint

| Câu hỏi | Điền |
| --- | --- |
| **Core JTBD** | Nắm bắt đủ landscape của một chủ đề nghiên cứu mới để xác định hướng đi và bắt đầu viết trong thời gian giới hạn |
| **Current workflow** | Google Scholar tìm paper → đọc abstract thủ công → ChatGPT hỏi tóm tắt → Zotero lưu reference → tự tổng hợp trong Google Docs → viết literature review |
| **Pain step đau nhất** | **Locate** (không biết paper nào foundational, mất 1–2 tiếng lọc) + **Conclude** (đọc xong 15–20 paper vẫn không biết tổ chức thế nào, liệt kê thay vì synthesize) |
| **AI leverage point** | SPEC đang build nặng nhất ở Conclude → verification pipeline (Steps ⑦⑧⑨, ~4 tuần). Day 16 xác định Locate là pain đau nhất. Hypothesis Day 17 phải bridge cả hai: verify để researcher *dám dùng* output ở bước Conclude |
| **Điểm mơ hồ nhất** | A5 từ Day 16 vẫn chưa validate: giảng viên hướng dẫn có chấp nhận AI-generated literature review không — dù claims đều có quote từ bài gốc? Nếu không → verification pipeline build xong cũng vô nghĩa |

**3 câu tự check:**

- Bỏ AI đi thì job vẫn tồn tại → ✅ (họ đang làm thủ công)
- Pain nằm đúng 1–2 bước không quá rộng → ✅ (Locate + Conclude)
- Hypothesis sắp chọn bám vào bước đó → ✅

---

## Bước 1 — Hypothesis Quan Trọng

> **"Sinh viên thesis sẽ sẵn sàng nộp literature review của PaperPulse cho giảng viên — không cần tự đọc lại bài gốc — nếu mỗi claim có quote trích trực tiếp từ full text bài gốc kèm verification badge"**
> 

| Câu hỏi | Điền |
| --- | --- |
| **Thuộc phần nào của dự án** | Core value proposition của bước Conclude — cụ thể là Steps ⑦⑧⑨ (claim extract → 3-tier verify → human review routing) |
| **Nếu nó sai thì gì sập** | Toàn bộ verification pipeline (phần kỹ thuật phức tạp nhất — ~4 tuần code: arxiv_fetcher, citation_verifier, 3-tier logic, ClaimVerifier UI) build xong nhưng user vẫn không dám dùng output trong paper thật → product fails ở adoption, không phải technical |
| **Vì sao chọn hypothesis này** | Đây là bet lớn nhất chưa được test. Day 16 đã liệt kê A5 là assumption nguy hiểm nhất (institutional acceptance) nhưng chưa validate. Nếu giảng viên không chấp nhận dù có quote thật → hướng build hiện tại sai từ gốc |

---

## Bước 2 — Current Approach Snapshot

| Câu hỏi | Điền |
| --- | --- |
| **Dự án đang định làm gì** | Build đủ 10 steps: search Semantic Scholar → citation snowballing → SPECTER v2 embed → MMR outline → per-theme hybrid search → LLM generate → claim extract → 3-tier verify (snippet/arXiv/abstract) → human review UI → export PDF có APA 7 + PDF links |
| **Cần build gì lớn** | FastAPI 8 service files + ChromaDB + SPECTER2 local model 500MB + React frontend 6 components (ProgressStepper, ThemeOutline, ReviewEditor, ClaimVerifier, PDFLinksSection, PaperGraph) |
| **Tốn gì** | ~6 tuần, Phase 1–5 xong mới có output để test với user thật; SPECTER2 adapter 500MB cần load khi server start; ar5iv fetcher dependency external; Semantic Scholar API rate limit |
| **Vì sao đắt/chậm** | Test hypothesis "user trust verified output" đòi hỏi pipeline chạy xong end-to-end. Với roadmap hiện tại, output đầu tiên có quotes + badges chỉ xuất hiện sau Phase 4 (tuần 4–5). Tức là mình sẽ biết hypothesis đúng hay sai sau khi đã code xong phần nặng nhất |
| **Câu hỏi tự ép** | Có cách nào test "user có trust quote verified không + giảng viên có accept không" mà không cần build cả pipeline không? |

**Câu bắt buộc:** Còn cách nào rẻ hơn để test hypothesis này không?

---

## Bước 3 — 3 Cách Test Rẻ Hơn

### Cách A — "WoZ Quote Review"

*Wizard-of-Oz: mình làm hết thủ công phía sau, user thấy output như thật*

| **Loại artifact** | Wizard-of-Oz + Google Doc sample output |
| --- | --- |
| **User thấy gì** | 1 file Google Docs: literature review 1 trang về 1 topic thật (VD: "Retrieval-Augmented Generation"), có 5 claims được nhóm theo 2 themes, mỗi claim gồm: nội dung claim + (Author, Year) + badge "✅ Verified via full text" + quote 2–3 câu trích từ bài gốc + link PDF |
| **Phía sau làm gì** | Tìm 3 bài thật trên Semantic Scholar → đọc abstract + mở arXiv PDF → viết 5 claims → copy-paste quote thật từ bài gốc → format thủ công trong Google Doc. Dùng Claude để draft claim, tự verify bằng cách đọc bài |
| **Vì sao rẻ hơn** | Không cần code gì. 
Không cần pipeline. 
Không cần SPECTER2, ChromaDB, FastAPI. 
Chỉ cần 2–3 tiếng làm thủ công 
→ test với 2–3 sinh viên thesis + 1 giảng viên |
| **Học được gì** | Sinh viên có trust output đủ để nộp không? Giảng viên có accept format này không (A5)? Quote đủ dài chưa? Badge "Verified" có đủ signal hay cần thêm gì? |
| **Chưa học được gì** | Scale: chỉ 5 claims thủ công cho 1 topic. Không biết behavior thay đổi thế nào khi có 50+ claims hoặc topic lạ hơn. Không test được Locate step (chỉ test Conclude) |

---

### Cách B — "Before/After: Có quote vs. Không có quote"

*Static comparison — test preference và trust threshold*

| **Loại artifact** | Before/After flow — Google Slides hoặc HTML 2 màn hình |
| --- | --- |
| **User thấy gì** | **Màn hình A:** Đoạn literature review 3–4 câu với citations thuần kiểu `(Nguyen & Tran, 2023)` — giống output hiện tại của ChatGPT/Elicit. **Màn hình B:** Cùng đoạn đó nhưng mỗi claim có thêm block quote 2 câu từ bài gốc + badge nhỏ "📄 arXiv verified" hoặc "⚠️ abstract only — cần review". Cùng 1 topic, cùng 5 claims |
| **Phía sau làm gì** | Thiết kế 2 slide tĩnh. Dùng 1 claim thật, 1 bài thật, 1 quote thật. Không cần backend hay database |
| **Vì sao rẻ hơn** | 1–2 tiếng design. Không code. Có thể test qua Google Meet bằng cách share screen và hỏi trực tiếp. Link share được với bất kỳ sinh viên nào |
| **Học được gì** | Sinh viên prefer version nào và vì sao? Source type badge (arXiv vs. abstract only) có quan trọng không? Độ dài quote bao nhiêu là đủ để trust (2 câu vs. 5 câu)? Họ có click link PDF để check không hay chỉ nhìn badge? |
| **Chưa học được gì** | Static → không test được behavior thực tế trong workflow. Không biết họ có thực sự gửi cho giảng viên không (chỉ biết họ nói preference). Không test được giảng viên side |

---

### Cách C — "Advisor Interview + Script"

*Phỏng vấn giảng viên hướng dẫn — test thẳng A5 assumption*

| **Loại artifact** | Interview script 5 câu + 1-page sample output PDF (dùng lại artifact từ Cách A) |
| --- | --- |
| **User thấy gì** | Giảng viên hướng dẫn nhận được 1 trang "sample output" của tool (cùng Google Doc từ Cách A) + 5 câu hỏi phỏng vấn có cấu trúc |
| **Phía sau làm gì** | Chuẩn bị script: 
"Nếu sinh viên nộp literature review dạng này, thầy/cô có accept không?"
"Điều kiện gì để chấp nhận?"
"Quote từ full text có đủ không hay cần thêm gì?"
"Điều gì sẽ khiến thầy/cô từ chối ngay?"
"Thầy/cô có nghĩ sinh viên khác trong lớp sẽ dùng tool này không?" 
→ Interview 2–3 giảng viên |
| **Vì sao rẻ hơn** | Không code. Tốn chủ yếu là thời gian setup cuộc hẹn (~1–2 ngày). Artifact tái dùng từ Cách A. Trả lời trực tiếp câu hỏi có được accept hay không |
| **Học được gì** | Institutional acceptance thật sự ở mức nào (không phải giả định). Điều kiện cụ thể giảng viên cần (VD: cần cite số trang không? Cần disclosure "AI-generated"?). Có sự khác biệt giữa ngành KHTN vs. KHXH không? |
| **Chưa học được gì** | Sample size nhỏ (2–3 người). Giảng viên nói trong phỏng vấn có thể khác với quyết định thực tế khi nhận bài. Không test được sinh viên side trust |

---

## Bước 4 — So Sánh Nhanh 3 Cách

| **Tiêu chí** | **Cách A (WoZ)** | **Cách B (Before/After)** | **Cách C (Advisor Interview)** |
| --- | --- | --- | --- |
| **Nhanh hơn current** | Không cần Phase 1–4, có output trong 1 ngày | Nhanh nhất — design 2 tiếng | Nhanh về execution nhưng phụ thuộc lịch giảng viên |
| **Rẻ hơn current** | Zero code, chỉ tốn thời gian đọc thủ công | Zero code, zero data | Zero code, zero tech dependency |
| **Gần hành vi thật** | Gần nhất — user phải quyết định "có nộp không?" | Xa hơn — chỉ nói preference, không commit | Moderate — giảng viên phản ứng với artifact thật |
| **Học rõ nhất** | Student trust behavior + giảng viên reaction | Format/length preference của student | Institutional acceptance condition (A5) |
| **Giới hạn lớn nhất** | Sample 2–3 người, 1 topic, 5 claims thủ công | Static, không test action thật | Giảng viên nói vs. làm có thể khác nhau |

**Chốt nhanh:**

- **Thuyết phục nhất khi present:** Cách A — có real output người khác nhìn vào được, không chỉ là mockup
- **Dễ bị phản biện nhất:** Cách C — "2 giảng viên không đại diện đủ cho institutional context khác nhau"

**Gợi ý thứ tự nên làm:** C trước A — tốn ít nhất, trả lời câu hỏi nguy hiểm nhất (A5) trước khi đầu tư thêm vào WoZ. Nếu giảng viên không accept format nào → phải rethink hypothesis trước khi test với sinh viên.

---

## Bước 5 — Present Board Layout

```markdown
┌─────────────────────────────────────────────────────────────────┐
│  Hypothesis: Verified quote → sinh viên dám nộp cho GV          │
│  (A5 từ Day 16 — assumption nguy hiểm nhất, chưa validate)      │
├───────────────────────────────┬─────────────────────────────────┤
│  Current approach             │  Vì sao đang đắt/chậm           │
│  Build 10-step pipeline       │  Test được sau tuần 4–5         │
│  6 tuần, SPECTER2 500MB       │  Khi đã code phần nặng nhất rồi │
├───────────────────────────────┼─────────────────────────────────┤
│  A: WoZ Quote Review          │  B: Before/After Slide          │
│  [Google Doc 1 trang thật]    │  [2 màn hình so sánh]           │
├───────────────────────────────┼─────────────────────────────────┤
│  C: Advisor Interview         │  Trade-off nhanh:               │
│  [Script + sample output]     │  A→behavior, B→preference, C→A5 │
└───────────────────────────────┴─────────────────────────────────┘
```

**Opening 30 giây:**

> "PaperPulse đang build verification pipeline nặng 4 tuần để solve hallucination — nhưng hypothesis chưa test là: có verified quote thì sinh viên có dám nộp cho giảng viên không? Hôm nay mình muốn show 3 cách test điều đó mà không cần build gì."

**2 câu muốn lớp phản biện:**

1. Cách C (interview giảng viên) có nên làm trước Cách A (WoZ) không — hay nên làm song song?
2. Nếu giảng viên nói "cần thêm disclosure rằng AI-generated" thì hypothesis có sập hoàn toàn không hay chỉ cần pivot format?
