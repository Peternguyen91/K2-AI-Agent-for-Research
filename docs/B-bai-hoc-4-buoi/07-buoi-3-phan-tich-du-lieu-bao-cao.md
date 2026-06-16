[⬅️ Buổi 2](06-buoi-2-tong-quan-ebook-tu-tao-skill.md)

# 📊 Buổi 3 — Phân Tích Dữ Liệu & Viết Báo Cáo

> Làm sạch CSV, chạy kiểm định, viết báo cáo và làm mượt văn **có khai báo dùng AI**.

| Thông tin | Chi tiết |
|---|---|
| **Chương trình** | Bộ kỹ năng AI cho nghiên cứu tiến sĩ |
| **Đối tượng** | Người mới, không cần biết lập trình |
| **Buổi học** | Buổi 3 / 4 |
| **Thời lượng** | ~90 phút tại lớp + 90–120 phút bài tập |
| **Phiên bản** | Cập nhật 15/06/2026 |

---

## 🎯 Buổi 3 này bạn sẽ làm gì?

Buổi 3 bạn nhờ Claude **làm sạch một bộ dữ liệu khảo sát CSV**, chạy thống kê và kiểm định, rồi viết một **báo cáo dữ liệu hoàn chỉnh** theo template. Cuối buổi bạn làm mượt văn của mình bằng skill *humanizer* và thêm dòng **khai báo có dùng AI**.

Bạn **không cần biết thống kê chuyên sâu**, nhưng cần đọc và hiểu được kết quả mà AI đưa ra.

> ⚠️ **Cảnh báo đạo đức (đọc trước khi bắt đầu):** chỉ dùng *humanizer* để làm mượt văn của **CHÍNH BẠN**, và luôn kèm câu khai báo có dùng AI. **KHÔNG** dùng để qua mặt máy dò AI, **KHÔNG** dùng để đánh lừa hội đồng hay tạp chí.

### Tư duy cốt lõi

- Dữ liệu thật gần như luôn **"bẩn"**; làm sạch một cách **trung thực và có ghi chép** là nền tảng của mọi kết quả đáng tin.
- Con số chỉ có giá trị khi được **diễn giải đúng mức** — phân biệt rõ "có liên hệ" với "nhân quả", và không nói quá.
- Dùng AI để **làm rõ tiếng nói của mình**, không phải để giả mạo nó; **minh bạch (khai báo dùng AI)** là một phần của liêm chính học thuật.

### Những điều cần nắm

- Các loại lỗi dữ liệu thường gặp (thiếu, ngoại lai, trùng, không nhất quán) và cách xử lý.
- Ý nghĩa cơ bản của độ tin cậy thang đo (Cronbach's alpha), hồi quy và trung gian — đủ để đọc hiểu kết quả.
- Ranh giới đạo đức khi dùng công cụ làm mượt văn và cách viết một câu khai báo dùng AI.

### Sau buổi 3, bạn sẽ tự làm được

- Làm sạch một bộ dữ liệu khảo sát (xử lý giá trị thiếu, ngoại lai, trùng lặp).
- Chạy độ tin cậy thang đo (Cronbach's alpha), hồi quy và kiểm định trung gian.
- Viết một báo cáo dữ liệu theo template, văn phong khách quan.
- Làm mượt văn bằng *humanizer* đúng đạo đức và thêm câu khai báo dùng AI.

### Toàn cảnh quy trình phân tích dữ liệu

```mermaid
flowchart TD
    A["Nạp dữ liệu CSV"] --> B["Kiểm tra chất lượng dữ liệu"]
    B --> C["Thống kê mô tả"]
    C --> D["Kiểm định giả thuyết"]
    D --> E["Diễn giải kết quả"]
    E --> F["Viết báo cáo"]
    B --> G["Làm sạch dữ liệu"]
    G --> C
    D --> H["Cronbach alpha - Hồi quy - Trung gian"]
    H --> E
```

---

## 🧰 Phần 1 — Chuẩn bị (khoảng 5 phút)

### Bạn cần chuẩn bị gì trước

| Thứ cần có | Ghi chú |
|---|---|
| VS Code + Claude Code (đã thấy skill `data-analysis`) | Gõ "liệt kê skill" để kiểm tra |
| File dữ liệu CSV | `du-lieu-mau/khao-sat/khao-sat-doi-moi-dnnvv.csv` |
| Đề bài + mô tả dữ liệu | `DE_BAI_THUC_HANH.md` và `MO_TA_DU_LIEU.md` cùng thư mục |
| Skill custom bạn tạo ở Buổi 2 | Để áp vào việc thật ở cuối buổi |

> ℹ️ **Lưu ý:** bộ CSV này là dữ liệu giả lập, **cố tình cài sẵn lỗi** (ô trống, giá trị ngoài thang 1–5…) để bạn tập làm sạch. Đừng ngạc nhiên khi thấy giá trị vô lý.

> 📂 **Dữ liệu và đề bài đầy đủ ở `du-lieu-mau/khao-sat/`** (kèm bảng mô tả dữ liệu và kết quả mong đợi để tự chấm).

### Hai cấp độ thực hành

- **Cơ bản:** đính kèm file, gõ yêu cầu tiếng Việt, đọc kết quả. Đủ làm trọn báo cáo.
- **Chuyên sâu:** tự cài *humanizer* và xuất kết quả ra file để chỉnh tay.

⏱️ **Thời lượng dự kiến:** ~90 phút tại lớp + 90–120 phút bài tập.

### Các bước chuẩn bị

**BƯỚC 1.** Mở **VS Code**, mở thư mục dự án, mở panel **Claude Code**.

**BƯỚC 2.** Mở sẵn ba file để tiện đối chiếu: dữ liệu `khao-sat-doi-moi-dnnvv.csv`, đề bài `DE_BAI_THUC_HANH.md`, mô tả dữ liệu `MO_TA_DU_LIEU.md` (đều trong `du-lieu-mau/khao-sat/`).

**BƯỚC 3.** Mỗi lần hỏi, **đính kèm file CSV** vào panel Claude Code trước khi gõ prompt.

> 💡 **Mẹo:** nếu Claude trả số liệu không khớp đề bài, thường là nó chưa đọc đúng file. Nêu rõ đường dẫn `du-lieu-mau/khao-sat/khao-sat-doi-moi-dnnvv.csv` hoặc mở thư mục đó trong VS Code trước.

---

## 🔬 Phần 2 — Phân tích dữ liệu

Năm bước dưới đây tương ứng **Đề 1 → Đề 5** trong file đề bài. Làm tuần tự; sau mỗi bước đối chiếu với "Kết quả mong đợi".

### BƯỚC 1 — Làm sạch và thống kê mô tả

```text
Hãy dùng skill data-analysis.

Tôi gửi kèm file du-lieu-mau/khao-sat/khao-sat-doi-moi-dnnvv.csv. Hãy:

1) Kiểm tra chất lượng dữ liệu: giá trị thiếu, ngoại lai vô lý, giá trị
   không nhất quán ở cột phân loại, dòng trùng lặp.
2) Đề xuất và thực hiện làm sạch, giải thích cách xử lý từng loại lỗi.
3) Lập bảng thống kê mô tả cho biến nhân khẩu và biến số.

Ngôn ngữ: tiếng Việt, có bảng rõ ràng.
```

> ✅ **Kết quả mong đợi:** tổng **320 quan sát**; phát hiện **14 ô trống (missing)** và **4 giá trị ngoài thang 1–5** (R045 DL3=0, R110 KS1=0, R077 IP2=7, R203 IP4=9). Sau khi làm sạch theo cách listwise còn **302 quan sát**.

### BƯỚC 2 — Cronbach's alpha cho 3 thang đo

```text
Trên dữ liệu đã làm sạch, hãy tính Cronbach's alpha cho ba thang đo:

- Lãnh đạo số (Digital Leadership): DL1, DL2, DL3, DL4
- Chia sẻ tri thức (Knowledge Sharing, biến trung gian): KS1, KS2, KS3, KS4
- Hiệu quả đổi mới (Innovation Performance): IP1, IP2, IP3, IP4

Với mỗi thang cho biết alpha tổng và alpha nếu loại từng item. Nhận xét
thang nào đạt độ tin cậy tốt (thường yêu cầu alpha >= 0.7).
```

> ✅ **Kết quả mong đợi:** DL ≈ **0.81**, KS ≈ **0.81**, IP ≈ **0.83** — cả ba thang đều đạt (≥ 0.7).

### BƯỚC 3 — Hồi quy DL lên IP

```text
Tạo điểm trung bình mỗi thang đo (DL, KS, IP). Chạy hồi quy tuyến tính
đơn: IP phụ thuộc DL. Báo cáo hệ số, sai số chuẩn, t, p-value, R bình
phương, và diễn giải ý nghĩa hệ số.
```

> ✅ **Kết quả mong đợi:** hệ số DL (tổng tác động DL→IP) b ≈ **0.53** (beta chuẩn hóa ≈ **0.51**), **p < 0.001**, R bình phương ≈ **0.26**.

### BƯỚC 4 — Kiểm định trung gian của KS

```text
Hãy kiểm định vai trò trung gian (mediation) của KS trong quan hệ
DL -> IP, dùng khoảng tin cậy bootstrap 95% (Preacher-Hayes/PROCESS)
làm phương pháp chính. Có thể nhắc Baron & Kenny chỉ như khung diễn
giải trực giác về các đường a, b, c, c'.

- Đường a: hồi quy KS theo DL.
- Đường b và c': hồi quy IP theo DL và KS.
- So sánh hệ số tổng c với hệ số trực tiếp c'.
- Tính hiệu ứng gián tiếp a*b kèm khoảng tin cậy bootstrap 95% và
  nhận định loại trung gian (nếu khoảng tin cậy không chứa 0 thì
  hiệu ứng gián tiếp có ý nghĩa).
```

> ✅ **Kết quả mong đợi:** DL→KS a ≈ **0.48**; KS→IP b ≈ **0.32**; trực tiếp c′ ≈ **0.37**; gián tiếp a×b ≈ **0.15** (khoảng tin cậy bootstrap 95% không chứa 0). Kết luận: **trung gian một phần** — KS giải thích một phần tác động của DL lên IP.

### BƯỚC 5 — Viết báo cáo theo template

```text
Hãy dùng skill data-analysis và academic-writing.

Dựa trên toàn bộ kết quả phân tích ở trên, viết báo cáo gồm: mô tả mẫu,
độ tin cậy thang đo, kết quả kiểm định, diễn giải. Văn phong học thuật,
khách quan, không phóng đại.
```

> ✅ **Kết quả mong đợi:** một báo cáo có đủ các phần (mô tả mẫu, độ tin cậy, kiểm định, diễn giải), văn khách quan — tránh từ "chứng minh", ưu tiên "cho thấy", "có liên hệ".

---

## 🗂️ Phần 3 — Cấu trúc báo cáo dữ liệu (template)

Báo cáo nên có **7 phần** dưới đây. Bạn có thể nhờ Claude điền từng phần bằng prompt tương ứng. Bảng trống chi tiết để điền nằm trong tài liệu mẫu `TEMPLATE_BAO_CAO_DU_LIEU.md` (thư mục `du-lieu-mau`).

### Sơ đồ cấu trúc báo cáo dữ liệu

```mermaid
flowchart TD
    R["Báo cáo dữ liệu"] --> P1["1. Mô tả mẫu"]
    R --> P2["2. Thống kê mô tả"]
    R --> P3["3. Độ tin cậy thang đo"]
    R --> P4["4. Hồi quy"]
    R --> P5["5. Trung gian"]
    R --> P6["6. Diễn giải"]
    R --> P7["7. Hạn chế"]
    P7 --> P8["Khai báo dùng AI"]
```

### Bảy phần của báo cáo

| Phần | Nội dung | Prompt gợi ý |
|---|---|---|
| **1. Mô tả mẫu** | Cỡ mẫu sau làm sạch, đặc điểm nhân khẩu | "Lập bảng mô tả mẫu theo các biến nhân khẩu, kèm tần suất và phần trăm." |
| **2. Thống kê mô tả** | Trung bình, độ lệch chuẩn, min, max | "Tính trung bình và độ lệch chuẩn cho từng biến và mỗi thang đo." |
| **3. Độ tin cậy** | Cronbach's alpha từng thang | "Tính Cronbach's alpha cho DL, KS, IP, nêu item nên cân nhắc loại." |
| **4. Hồi quy** | Tương quan và hồi quy giữa các biến | "Chạy tương quan rồi hồi quy DL→KS, DL→IP, DL+KS→IP; báo cáo beta, p, R²." |
| **5. Trung gian** | Hiệu ứng trực tiếp/gián tiếp/tổng | "Kiểm định trung gian KS trong DL→IP, kèm khoảng tin cậy bootstrap 95%." |
| **6. Diễn giải** | Giải thích kết quả, gắn với giả thuyết | "Diễn giải thận trọng, phân biệt 'có liên hệ' với 'nhân quả'." |
| **7. Hạn chế** | Cắt ngang, mẫu thuận tiện, dữ liệu giả lập | "Nêu các hạn chế trung thực của thiết kế nghiên cứu này." |

> 📌 **Quan trọng:** văn phong **khách quan, KHÔNG nói quá**. Mô hình nghiên cứu: Năng lực lãnh đạo số (DL) → Chia sẻ tri thức (KS) → Hiệu quả đổi mới (IP), với **KS là biến trung gian**.

---

## ⚖️ Phần 4 — Làm mượt văn & khai báo dùng AI (đạo đức)

### BƯỚC 6 — Làm mượt một đoạn bằng humanizer

*humanizer* giúp văn bản đọc tự nhiên hơn, bớt "giọng máy". Cài bằng cách clone vào thư mục skill, rồi khởi động lại Claude Code:

```bash
git clone https://github.com/blader/humanizer.git ~/.claude/skills/humanizer
```

Sau đó dùng để làm mượt **đoạn văn của chính bạn**:

```text
Hãy dùng skill humanizer để làm tự nhiên đoạn diễn giải kết quả sau (đây
là văn của tôi, tôi sẽ khai báo có dùng AI). Giữ nguyên số liệu và ý nghĩa:

[dán đoạn văn của tôi]
```

> ✅ **Kết quả mong đợi:** đoạn văn mạch lạc hơn nhưng **giữ nguyên số liệu và ý nghĩa**. Nếu thấy số liệu bị đổi, yêu cầu giữ nguyên và làm lại.

### Quy trình làm mượt văn & khai báo dùng AI

```mermaid
flowchart TD
    A["Bạn tự viết đoạn văn"] --> B["Dùng humanizer làm mượt"]
    B --> C["Kiểm tra: số liệu và ý nghĩa giữ nguyên?"]
    C -->|"Không"| D["Yêu cầu giữ nguyên và làm lại"]
    D --> B
    C -->|"Có"| E["Thêm câu khai báo dùng AI ở cuối"]
    E --> F["Tác giả chịu trách nhiệm hoàn toàn"]
```

### Ranh giới đạo đức: dùng đúng và dùng sai

**✅ Dùng ĐÚNG:** làm mượt đoạn văn do chính bạn viết còn cứng; sửa cho mạch lạc, đúng giọng học thuật; giúp người không phải bản ngữ diễn đạt trôi chảy hơn ý của mình; thống nhất giọng văn giữa các phần bạn đã viết.

**❌ Dùng SAI:** qua mặt công cụ dò AI để giấu việc đã dùng AI; đánh lừa hội đồng/tạp chí về việc ai đã viết; biến văn do AI sinh ra thành "như người viết" để né quy định; che giấu đạo văn.

> ⚠️ **Cảnh báo:** nguyên tắc cốt lõi — công cụ này để **làm rõ tiếng nói của bạn**, không phải để **giả mạo nó**. Nếu mục đích là qua mặt một hệ thống hay một con người, đó là dùng sai.

### BƯỚC 6b — Thêm câu khai báo dùng AI

Thêm vào cuối báo cáo một dòng khai báo. Mẫu tiếng Việt:

```text
Trong quá trình thực hiện nghiên cứu/bài viết này, tác giả có sử dụng
công cụ trí tuệ nhân tạo (cụ thể: [tên công cụ]) để hỗ trợ [chỉnh sửa
văn phong, lập dàn ý, tóm tắt tài liệu, hỗ trợ phân tích dữ liệu...].
Toàn bộ nội dung, lập luận, dữ liệu và kết luận đã được tác giả kiểm tra,
hiệu chỉnh và chịu trách nhiệm hoàn toàn. Công cụ AI không được liệt kê
là tác giả.
```

> ℹ️ **Lưu ý:** luôn kiểm tra quy định **CỤ THỂ** của trường/tạp chí bạn nộp, vì cách diễn đạt và mức độ chi tiết yêu cầu có thể khác nhau.

---

## 🔁 Phần 5 — Áp skill custom của bạn vào việc thật

### BƯỚC 7 — Dùng skill riêng nối tiếp Buổi 2

Đưa skill custom bạn tạo ở Buổi 2 vào một việc thật, kết hợp với `data-analysis`:

```text
Hãy dùng skill [tên skill custom của tôi] kết hợp data-analysis để xử lý
dữ liệu đề tài của tôi theo mục tiêu nghiên cứu đã đặt.
```

> ✅ **Kết quả mong đợi:** skill riêng của bạn chạy và phối hợp được với `data-analysis` trên dữ liệu/đề tài của chính bạn. Đây là bước "tự động hóa" quy trình riêng cho đề tài.

### BƯỚC 8 (Chuyên sâu) — Xuất kết quả ra file

Nhờ Claude lưu bảng kết quả và báo cáo thành file, rồi mở trong VS Code chỉnh tay:

```text
Hãy lưu báo cáo và các bảng kết quả thành file bao-cao-buoi3.md trong thư
mục hiện tại.
```

---

## 📝 Phần 6 — Bài tập về nhà

**Tổng thời lượng ước tính:** 90–120 phút.
**Dữ liệu:** `du-lieu-mau/khao-sat/khao-sat-doi-moi-dnnvv.csv`.
**Đáp án tự chấm** ở `DE_BAI_THUC_HANH.md`; **codebook** ở `MO_TA_DU_LIEU.md`.

### Bài 1 — Phân tích trọn vẹn Đề 1 đến Đề 4 (khoảng 50 phút)

Đính kèm file CSV, làm tuần tự bốn đề và đối chiếu từng bước với kết quả mong đợi (dùng các prompt ở **Phần 2**).

> ✅ **Kết quả mong đợi (tự chấm):** 320 quan sát, 14 ô trống, 4 giá trị ngoài thang 1–5, còn 302 quan sát sau làm sạch; alpha DL/KS/IP ≈ 0.81/0.81/0.83; tổng tác động DL→IP b ≈ 0.53 (p < 0.001, R² ≈ 0.26); gián tiếp a×b ≈ 0.15 → kết luận trung gian một phần.

📦 **Sản phẩm cần nộp:** kết quả 4 đề kèm một dòng tự nhận xét "khớp / lệch nhẹ / lệch nhiều".

### Bài 2 — Viết báo cáo có làm mượt văn và khai báo AI (khoảng 40 phút)

Dựa trên kết quả Bài 1, viết báo cáo hoàn chỉnh theo template (**Phần 3**), làm mượt phần diễn giải bằng *humanizer*, và thêm dòng khai báo AI ở cuối.

📦 **Sản phẩm cần nộp:** báo cáo hoàn chỉnh, phần diễn giải đã làm mượt, có dòng khai báo AI.

### Bài 3 — Phản biện chính nghiên cứu của bạn (khoảng 20 phút)

Tập nhìn ra điểm yếu trước khi hội đồng nhìn ra:

```text
Hãy dùng skill critical-review để chỉ ra 3 điểm yếu trong thiết kế nghiên
cứu này (dữ liệu cắt ngang, cỡ mẫu, đo lường) và đề xuất cách khắc phục
cho từng điểm.
```

📦 **Sản phẩm cần nộp:** bảng 3 điểm yếu kèm cách khắc phục, viết lại bằng lời của bạn ít nhất một điểm.

---

## 🏁 Phần 7 — Cuối buổi & chuẩn bị buổi sau

### Cuối buổi bạn nên có

- Một **báo cáo phân tích dữ liệu hoàn chỉnh** theo template (mô tả mẫu, độ tin cậy, kiểm định, diễn giải).
- Phần diễn giải đã được **làm mượt bằng humanizer**.
- Một dòng **khai báo có dùng AI** ở cuối báo cáo.

### Chuẩn bị cho buổi sau

- Gom đủ **bốn sản phẩm** vào một chỗ: research gap (Buổi 1), chương ebook và skill custom (Buổi 2), báo cáo dữ liệu (Buổi 3). Buổi 4 sẽ đưa hết vào trang **portfolio**.
- Chuẩn bị thông tin cá nhân học thuật: tên, chức danh, đề tài, công bố (nếu có), một CV ngắn.

---

➡️ Tiếp theo: [Buổi 4](08-buoi-4-capstone-portfolio.md)
