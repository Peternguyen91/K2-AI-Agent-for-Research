[⬅️ Bài 03](03-thuat-ngu-va-cach-dung-skill.md)

# 🧰 Bài 04 — Sổ Tay Sử Dụng 8 Skill

> **Gọi skill nào cho việc gì** — prompt mẫu, dùng xuyên suốt 4 buổi.

| | |
|------------------|------------------------------------------------------|
| **Chương trình** | Bộ kỹ năng AI cho nghiên cứu tiến sĩ |
| **Đối tượng**    | Người mới, không cần biết tiếng Anh |
| **Nội dung**     | Cách gọi skill · 8 skill · Tra cứu nhanh · Thuật ngữ |
| **Phiên bản**    | Cập nhật 15/06/2026 |

---

## 📑 Nội dung tài liệu

1. [Sổ tay này dùng để làm gì?](#1-sổ-tay-này-dùng-để-làm-gì)
2. [Cách gọi một skill (mẫu câu vạn năng)](#2-cách-gọi-một-skill-mẫu-câu-vạn-năng)
3. [Tám skill — mỗi skill là một "nghề"](#3-tám-skill--mỗi-skill-là-một-nghề)
4. [Tra cứu nhanh: việc của tôi → skill nào](#4-tra-cứu-nhanh-việc-của-tôi--skill-nào)
5. [Skill theo từng buổi (cả khóa nối thành một mạch)](#5-skill-theo-từng-buổi-cả-khóa-nối-thành-một-mạch)
6. [Mẹo viết prompt & nguyên tắc an toàn](#6-mẹo-viết-prompt--nguyên-tắc-an-toàn)
7. [Thuật ngữ tiếng Anh hay gặp](#7-thuật-ngữ-tiếng-anh-hay-gặp-giải-thích-tiếng-việt)
8. [Khi bị kẹt với skill](#8-khi-bị-kẹt-với-skill)

---

## 1. Sổ tay này dùng để làm gì?

Sổ tay này là **bản tra cứu chính** cho cả khóa: nó cho bạn biết bộ kỹ năng AI (gọi là **skill**) gồm những gì, mỗi skill làm được việc gì, và khi nào thì gọi skill nào.

Bạn **không cần biết tiếng Anh** và **không cần biết lập trình** — mọi thứ đều thao tác bằng cách gõ yêu cầu tiếng Việt.

> 💡 **Quan trọng:** Hãy hiểu một **skill** như một *"nghề" đã đóng gói sẵn* cho trợ lý AI. Bạn không phải dạy nó từ đầu; bạn chỉ cần **gọi đúng tên nghề** và mô tả việc cần làm. Tên skill viết bằng tiếng Anh (ví dụ `literature-review`) nhưng bạn chỉ cần chép đúng tên, không cần dịch.

### Cách dùng sổ tay này

- 🆕 **Mới bắt đầu:** đọc mục *"Cách gọi một skill"* ngay bên dưới một lần cho quen.
- 🔧 **Đang làm việc:** mở mục *"Tra cứu nhanh"* để biết việc của bạn nên gọi skill nào.
- 📖 **Gặp từ tiếng Anh lạ:** xem mục *"Thuật ngữ tiếng Anh hay gặp"* ở cuối, có giải thích tiếng Việt.
- 📋 Mỗi skill đều có một **prompt mẫu** (câu yêu cầu sẵn) để bạn chép — dán và sửa phần trong ngoặc vuông.

---

## 2. Cách gọi một skill (mẫu câu vạn năng)

Gọi skill nào cũng theo cùng một công thức. Bạn mở panel **Claude Code** trong VS Code, rồi gõ theo mẫu này:

```text
Hãy dùng skill [tên skill].

Bối cảnh: [đề tài / dữ liệu / đoạn văn của tôi].

Tôi cần: [việc cụ thể cần làm].

Định dạng: [bảng / dàn ý / đoạn văn...].
Ngôn ngữ: tiếng Việt, giải thích từng bước.
```

**Bốn điều giúp skill chạy đúng:**

1. **Gọi đúng tên skill** (chép nguyên tên tiếng Anh, ví dụ `data-analysis`).
2. **Nói rõ đầu vào** bạn đang có (đường dẫn file, đoạn văn, đề tài).
3. **Nói rõ việc cần** và **định dạng kết quả** mong muốn.
4. **Yêu cầu tiếng Việt** và "giải thích từng bước cho người mới".

> ✅ **Kết quả mong đợi:** Claude trả lời theo nhiều bước rõ ràng, đúng skill bạn gọi. Nếu nó trả lời chung chung, hãy nói rõ hơn đầu vào (đường dẫn file) hoặc nhắc lại tên skill.

> 💡 **Mẹo:** Nếu chưa chắc nên gọi skill nào, cứ hỏi thẳng: *"Tôi đang cần [việc của tôi], nên dùng skill nào trong bộ skill của tôi?"* — Claude sẽ gợi ý skill phù hợp.

---

## 3. Tám skill — mỗi skill là một "nghề"

Khóa học có **8 skill chính**. Mỗi skill lại gồm vài **bước nhỏ (sub-skill)** mà Claude tự dùng khi cần. Hãy hình dung chúng như 8 "nghề" trong một xưởng nghiên cứu:

```mermaid
mindmap
  root(("🧰 8 Skill<br/>= 8 nghề"))
    ("📚 literature-review")
      ("Tìm bài, từ khóa")
      ("Tìm research gap")
    ("🏗️ research-framework")
      ("Lý thuyết nền")
      ("Mô hình & giả thuyết")
    ("🔬 methodology-design")
      ("Chọn thiết kế")
      ("Mẫu, bảng hỏi")
    ("📊 data-analysis")
      ("Làm sạch dữ liệu")
      ("Kiểm định, diễn giải")
    ("✍️ academic-writing")
      ("Viết chương, ebook")
      ("Giọng học thuật")
    ("🔖 citation-manager")
      ("Định dạng trích dẫn")
      ("Kiểm tra DOI")
    ("🧐 critical-review")
      ("Tự phản biện")
      ("Tìm điểm yếu")
    ("🎓 defense-prep")
      ("Dựng slide")
      ("Luyện bảo vệ")
```

Dưới đây là từng skill: tên, nghĩa tiếng Việt, khi nào dùng, dùng ở buổi nào, và một prompt mẫu.

### 1️⃣ `literature-review` — Tổng quan tài liệu

**Dùng để:** tìm bài báo, lập từ khóa và chuỗi tìm kiếm, sàng lọc bài, tổng hợp theo chủ đề và **tìm khoảng trống nghiên cứu (research gap)**.
**Dùng nhiều ở:** Buổi 1 và Buổi 2.
**Các bước nhỏ:** tạo từ khóa → lập chuỗi tìm kiếm → sàng lọc tài liệu → lập ma trận tài liệu → tìm khoảng trống.

```text
Hãy dùng skill literature-review.

Chủ đề: [chủ đề của tôi].

Tôi cần: 8 từ khóa, 2 chuỗi tìm kiếm, và tiêu chí chọn/loại tài liệu.

Ngôn ngữ: tiếng Việt, giải thích từng bước.
```

> ✅ **Kết quả mong đợi:** danh sách từ khóa, vài chuỗi tìm kiếm và bộ tiêu chí chọn/loại bài để bạn đi tìm tài liệu thật.

### 2️⃣ `research-framework` — Khung nghiên cứu

**Dùng để:** chọn lý thuyết nền, định nghĩa các biến (biến độc lập, trung gian, phụ thuộc), vẽ mô hình nghiên cứu và viết giả thuyết.
**Phù hợp khi:** bạn dựng **Chương 2 (cơ sở lý thuyết)**.

```text
Hãy dùng skill research-framework.

Đề tài: [đề tài].
Các yếu tố tôi quan tâm: [yếu tố A], [yếu tố B], [kết quả C].

Hãy đề xuất lý thuyết nền phù hợp, mô tả mô hình nghiên cứu
(đâu là biến độc lập, trung gian, phụ thuộc) và viết các giả thuyết
kèm lập luận. Tiếng Việt.
```

> ✅ **Kết quả mong đợi:** gợi ý lý thuyết nền, một mô hình nghiên cứu mô tả rõ vai trò từng biến, và danh sách giả thuyết.

### 3️⃣ `methodology-design` — Thiết kế phương pháp

**Dùng để:** chọn thiết kế (định lượng / định tính / hỗn hợp), chọn mẫu, thiết kế bảng hỏi hoặc hướng dẫn phỏng vấn, và kiểm tra đạo đức nghiên cứu.
**Phù hợp khi:** bạn dựng **Chương 3 (phương pháp)**.

```text
Hãy dùng skill methodology-design.

Đề tài: [đề tài], theo hướng [định lượng / định tính / hỗn hợp].

Hãy đề xuất thiết kế nghiên cứu, cách chọn mẫu, công cụ đo
(bảng hỏi hoặc phỏng vấn) và các lưu ý đạo đức.
Tiếng Việt, trình bày bằng bảng.
```

> ✅ **Kết quả mong đợi:** một đề xuất phương pháp gồm thiết kế, cách lấy mẫu, công cụ đo và phần đạo đức.

### 4️⃣ `data-analysis` — Phân tích dữ liệu

**Dùng để:** làm sạch dữ liệu, thống kê mô tả, kiểm tra độ tin cậy thang đo, chạy hồi quy, kiểm định trung gian/điều tiết, và diễn giải kết quả.
**Dùng nhiều ở:** Buổi 3. Hợp với file dữ liệu dạng bảng (CSV).

```text
Hãy dùng skill data-analysis.

Tôi gửi kèm file dữ liệu [đường dẫn file .csv của tôi].

Hãy: làm sạch dữ liệu, lập bảng thống kê mô tả, tính độ tin cậy
thang đo, và chạy [hồi quy / kiểm định trung gian].
Tiếng Việt, có bảng và diễn giải thận trọng.
```

> ✅ **Kết quả mong đợi:** bảng làm sạch, bảng mô tả, hệ số độ tin cậy, kết quả kiểm định và phần diễn giải không phóng đại.

### 5️⃣ `academic-writing` — Viết học thuật

**Dùng để:** viết và chỉnh các phần của luận án/bài báo (tóm tắt, mở đầu, thảo luận…), chỉnh văn phong học thuật, và kiểm tra mức độ thận trọng trong câu chữ.
**Dùng khi:** viết ebook (**Buổi 2**) và viết báo cáo (**Buổi 3**).

```text
Hãy dùng skill academic-writing.

Hãy viết phần [mở đầu / thảo luận] cho đề tài [đề tài],
dựa trên các ý sau: [dán các ý của tôi].

Văn phong học thuật tiếng Việt, mạch lạc, không phóng đại.
```

> ✅ **Kết quả mong đợi:** một đoạn viết đúng giọng học thuật, bám ý bạn cung cấp, dùng từ thận trọng (ví dụ "cho thấy" thay vì "chứng minh").

### 6️⃣ `citation-manager` — Quản lý trích dẫn

**Dùng để:** định dạng trích dẫn và danh mục tài liệu theo chuẩn (APA, Chicago…), kiểm tra DOI và rà soát trích dẫn.
**Dùng khi:** hoàn thiện ebook, báo cáo hay luận án.

```text
Hãy dùng skill citation-manager.

Đây là danh sách tài liệu/DOI của tôi: [dán danh sách].

Hãy định dạng theo chuẩn APA 7 và chỉ ra nguồn nào đáng nghi
(DOI sai, tạp chí lạ). Nhắc tôi mục nào cần tự kiểm tra. Tiếng Việt.
```

> ✅ **Kết quả mong đợi:** danh mục tài liệu định dạng chuẩn và cảnh báo các nguồn cần tự kiểm tra lại.

### 7️⃣ `critical-review` — Phản biện nghiên cứu

**Dùng để:** tự phản biện đề cương/bài báo của mình, tìm điểm yếu trước hội đồng, tìm research gap, và kiểm tra rủi ro tạp chí kém chất lượng.
**Dùng ở:** Buổi 3 (bài tập phản biện) và khi chuẩn bị nộp bài.

```text
Hãy dùng skill critical-review.

Đây là đề cương/đoạn nghiên cứu của tôi: [dán nội dung].

Hãy chỉ ra 3 điểm yếu về lập luận và phương pháp,
kèm cách khắc phục cho từng điểm. Tiếng Việt.
```

> ✅ **Kết quả mong đợi:** danh sách điểm yếu cụ thể (không chung chung) kèm hướng khắc phục.

### 8️⃣ `defense-prep` — Chuẩn bị bảo vệ

**Dùng để:** dựng cấu trúc slide bảo vệ, dự đoán câu hỏi hội đồng, luyện trả lời, và chuẩn bị câu khai báo việc dùng AI.
**Dùng ở:** Buổi 4 (bài tập tùy chọn) và khi sắp bảo vệ đề cương/luận án.

```text
Hãy dùng skill defense-prep.

Tôi bảo vệ đề cương trong 20 phút về đề tài [đề tài].

Hãy đề xuất cấu trúc 15 slide và 15 câu hỏi hội đồng có thể hỏi,
kèm gợi ý trả lời cho 5 câu khó nhất. Tiếng Việt.
```

> ✅ **Kết quả mong đợi:** dàn ý slide + bộ câu hỏi hội đồng kèm gợi ý trả lời các câu khó.

---

## 4. Tra cứu nhanh: việc của tôi → skill nào

Khi phân vân, tìm việc gần với việc của bạn trong bảng dưới rồi gọi đúng skill.

| 🎯 Tôi đang cần... | 🧩 Gọi skill | 📅 Dùng ở buổi |
|----|----|----|
| Tìm từ khóa, sàng lọc bài, tìm khoảng trống nghiên cứu | `literature-review` | Buổi 1, 2 |
| Chọn lý thuyết, vẽ mô hình, viết giả thuyết | `research-framework` | Khi làm Chương 2 |
| Chọn phương pháp, mẫu, bảng hỏi, phỏng vấn | `methodology-design` | Khi làm Chương 3 |
| Làm sạch dữ liệu, thống kê, kiểm định, diễn giải | `data-analysis` | Buổi 3 |
| Viết/chỉnh chương, ebook, báo cáo theo giọng học thuật | `academic-writing` | Buổi 2, 3 |
| Định dạng trích dẫn, kiểm tra DOI, danh mục tài liệu | `citation-manager` | Khi hoàn thiện bài |
| Tự bắt lỗi đề cương, tìm điểm yếu, kiểm tra tạp chí | `critical-review` | Buổi 3 và khi nộp bài |
| Dựng slide, dự đoán câu hỏi, luyện bảo vệ | `defense-prep` | Buổi 4 và khi bảo vệ |

> 🛠️ **Hai công cụ ngoài bộ skill** (đã học trong khóa):
> - **humanizer** — làm mượt văn của chính bạn, luôn kèm khai báo dùng AI (Buổi 3).
> - **skill custom** — do bạn tự tạo cho đúng đề tài của mình (Buổi 2).

---

## 5. Skill theo từng buổi (cả khóa nối thành một mạch)

Cả khóa nối các skill lại thành **một mạch nghiên cứu liền mạch**: từ tìm tài liệu cho tới buổi bảo vệ.

```mermaid
flowchart TD
    A["📚 Tìm tài liệu<br/>literature-review"] --> B["🏗️ Dựng khung<br/>research-framework"]
    B --> C["🔬 Thiết kế phương pháp<br/>methodology-design"]
    C --> D["📊 Phân tích dữ liệu<br/>data-analysis"]
    D --> E["✍️ Viết học thuật<br/>academic-writing"]
    E --> F["🔖 Hoàn thiện trích dẫn<br/>citation-manager"]
    F --> G["🧐 Phản biện<br/>critical-review"]
    G --> H["🎓 Chuẩn bị bảo vệ<br/>defense-prep"]
    H --> I["✅ Bảo vệ thành công"]
```

Bảng dưới cho bạn thấy các skill được dùng xuyên suốt 4 buổi như thế nào, để bạn hình dung cả hành trình.

| 📅 Buổi | 📝 Bạn làm gì | 🧩 Skill / công cụ chính |
|----|----|----|
| **Buổi 1** — Hệ sinh thái công cụ AI | Đi từ chủ đề đến research gap có kiểm chứng nguồn | `literature-review` + Perplexity |
| **Buổi 2** — Tổng quan, Ebook & Skill riêng | Dựng tổng quan tài liệu, viết ebook, tự tạo skill | `literature-review`, `academic-writing` + NotebookLM |
| **Buổi 3** — Phân tích dữ liệu & Báo cáo | Làm sạch CSV, kiểm định, viết báo cáo, làm mượt văn | `data-analysis`, `academic-writing`, `critical-review` + humanizer |
| **Buổi 4** — Capstone Portfolio | Hệ thống hóa, dựng web portfolio, lập kế hoạch | Tổng hợp tất cả + `defense-prep` (tùy chọn) |

> 🔁 Ba skill `research-framework`, `methodology-design`, `citation-manager` **không gắn chặt một buổi**, mà dùng khi bạn bước vào **đề tài thật** của mình (dựng khung lý thuyết, thiết kế phương pháp, hoàn thiện trích dẫn).

---

## 6. Mẹo viết prompt & nguyên tắc an toàn

### ✍️ Sáu mẹo viết prompt cho người mới

1. **Nói rõ bạn muốn gì** — việc cần làm, đầu vào đang có, định dạng kết quả.
2. **Một yêu cầu một việc** — đừng nhồi quá nhiều việc khác nhau vào một câu.
3. **Luôn xin tiếng Việt** và "giải thích từng bước cho người mới".
4. **Tham chiếu file thay vì dán dài** — chỉ đường dẫn file để Claude tự đọc (đỡ tốn token).
5. **Sửa cụ thể** — thay vì "viết lại đi", hãy nói "đoạn 2 hơi dài, rút còn 3 câu".
6. **Lưu kết quả ra file** sau mỗi việc để dùng lại, khỏi làm lại từ đầu.

### 🛡️ Bảy nguyên tắc vàng (luôn ghi nhớ)

1. Luôn **kiểm tra nguồn** — AI có thể bịa tên bài, tác giả, DOI nghe rất thật.
2. **Không dán dữ liệu nhạy cảm** (thông tin cá nhân người tham gia, số liệu mật).
3. **Khai báo việc dùng AI** khi trường/tạp chí yêu cầu.
4. **AI hỗ trợ, không thay bạn tư duy** — bạn chịu trách nhiệm về nội dung.
5. **Không nói quá kết quả** — phân biệt "có liên hệ" với "chứng minh".
6. **Lưu lại prompt** đã dùng để tái lập và minh bạch.
7. **Đối chiếu nhiều nguồn** trước khi tin một khẳng định quan trọng.

> 💰 **Mẹo tiết kiệm token** (tài khoản Pro hết nhanh): mở **một cuộc trò chuyện mới cho mỗi việc**, đẩy việc tìm/đọc nặng sang Perplexity và NotebookLM, và tham chiếu file thay vì dán nội dung dài. Xem chi tiết trong tài liệu **03 - Thuật ngữ, Cách dùng Skill & Hỏi đáp**.

---

## 7. Thuật ngữ tiếng Anh hay gặp (giải thích tiếng Việt)

Bạn không cần thuộc tiếng Anh. Khi gặp từ lạ, tra ở đây.

| 🔤 Từ tiếng Anh | 💬 Nghĩa dễ hiểu |
|----|----|
| AI Agent | Trợ lý AI biết tự làm nhiều bước, không chỉ trả lời một câu |
| Skill | Một "nghề" đóng sẵn của AI; bạn gọi tên là nó làm theo |
| Sub-skill | Bước nhỏ bên trong một skill |
| Prompt | Câu yêu cầu bạn gõ cho AI |
| Research gap | Khoảng trống nghiên cứu — chỗ chưa ai làm rõ |
| Literature review | Tổng quan tài liệu — tóm lược các nghiên cứu đã có |
| Abstract | Tóm tắt một bài báo (thường ở đầu bài) |
| Search string | Chuỗi từ khóa dùng để tìm bài trên cơ sở dữ liệu |
| Theme | Chủ đề chung khi gom nhiều bài/ý lại |
| Cronbach's alpha | Hệ số đo độ tin cậy của một thang đo (thường cần ≥ 0.7) |
| Regression (hồi quy) | Cách đo một yếu tố ảnh hưởng đến yếu tố khác bao nhiêu |
| Mediation (trung gian) | Một biến đứng giữa, truyền tác động từ biến này sang biến kia |
| Moderation (điều tiết) | Một biến làm mạnh/yếu đi quan hệ giữa hai biến khác |
| Hedging | Cách viết thận trọng, không khẳng định quá mức |
| Citation / Reference | Trích dẫn và danh mục tài liệu tham khảo |
| DOI | Mã định danh của bài báo, dùng để tra bài có thật hay không |
| APA | Một chuẩn trình bày trích dẫn phổ biến |
| Peer review | Phản biện của các nhà nghiên cứu khác |
| Viva / Defense | Buổi bảo vệ luận án/đề cương trước hội đồng |
| CSV | File bảng dữ liệu (mở được bằng Excel) |
| Frontmatter | Phần khai báo ở đầu file skill (giữa hai dòng `---`) |
| Vibe coding | Tả ý bằng lời để AI viết code, bạn không tự gõ code |

---

## 8. Khi bị kẹt với skill

| ⚠️ Tình huống | 🔧 Cách thoát nhanh |
|----|----|
| Gõ "liệt kê skill" mà không thấy bộ skill của khóa | Skill chưa nằm đúng chỗ. Nhờ Claude: *"Hãy chép 8 thư mục skill trong `bo-skill/` vào `~/.claude/skills/` rồi liệt kê lại."* Sau đó đóng và mở lại VS Code. |
| Gọi skill nhưng Claude trả lời chung chung | Nói rõ đầu vào: đường dẫn file, đoạn văn, đề tài. Hoặc mở thư mục chứa file trong VS Code trước khi hỏi. |
| Không chắc nên dùng skill nào | Hỏi thẳng: *"Tôi cần [việc], nên dùng skill nào trong bộ skill của tôi?"* |
| Skill bạn tự tạo không chạy | Mở file `SKILL.md`, kiểm tra dòng `name` đúng, thư mục nằm trong `~/.claude/skills/`, có đủ hai dòng `---`. Đóng mở lại VS Code. |
| Token (lượt dùng) hết nhanh | Mở chat mới cho mỗi việc; đẩy việc tìm/đọc sang Perplexity và NotebookLM. Xem tài liệu 03. |
| Kết quả có nguồn nhưng nghi bịa | Tự tra DOI/tiêu đề trên Google Scholar trước khi đưa vào bài. Chưa kiểm tra được thì chưa dùng. |

---

➡️ Tiếp theo: [Buổi 1 - Hệ sinh thái công cụ AI](../B-bai-hoc-4-buoi/05-buoi-1-he-sinh-thai-cong-cu-ai.md)
