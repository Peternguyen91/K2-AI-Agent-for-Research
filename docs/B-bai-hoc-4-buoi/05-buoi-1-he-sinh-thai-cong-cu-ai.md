[⬅️ Sổ tay Skill](../A-huong-dan-bat-dau/04-so-tay-su-dung-skill.md)

# 🛠️ Buổi 1 — Hệ Sinh Thái Công Cụ AI

> **Bộ kỹ năng AI cho nghiên cứu tiến sĩ** — Hướng dẫn chi tiết từng bước, đi từ một **chủ đề rộng** đến chỗ chỉ ra được **một khoảng trống nghiên cứu (research gap)** có nguồn thật.

| Thông tin | Chi tiết |
|---|---|
| **Chương trình** | Bộ kỹ năng AI cho nghiên cứu tiến sĩ |
| **Đối tượng** | Người mới, không cần biết lập trình |
| **Buổi học** | Buổi 1 / 4 |
| **Thời lượng** | ~90 phút tại lớp + 60–90 phút bài tập |
| **Phiên bản** | Cập nhật 15/06/2026 |

---

## 🎯 Mục tiêu & sản phẩm cuối buổi

| Mục tiêu buổi học | Sản phẩm cuối buổi |
|---|---|
| Làm quen bộ công cụ AI cho nghiên cứu | Mở được panel Claude Code và chạy được một skill |
| Đi trọn một vòng nhỏ: từ chủ đề đến research gap | Bảng sàng lọc 10 abstract (nhận/loại kèm lý do) |
| Biết công cụ nào dùng cho việc gì | Bản đồ công cụ tự điền cho đề tài riêng của bạn |
| Học kỹ năng kiểm chứng nguồn | Một câu research gap kèm ít nhất 1 link nguồn thật và năm xuất bản |

> 💡 Bạn **không cần biết lập trình**. Gần như toàn bộ việc là gõ yêu cầu bằng tiếng Việt rồi đọc kết quả.

---

## 📌 Buổi 1 này bạn sẽ làm gì?

Buổi 1 giúp bạn làm quen bộ công cụ AI cho nghiên cứu và **đi trọn một vòng nhỏ**: từ một chủ đề rộng đến chỗ chỉ ra được **một khoảng trống nghiên cứu (research gap)** có nguồn thật.

> ⚠️ **Quan trọng:** cứ làm tuần tự từ trên xuống dưới. Mỗi bước đều có sẵn câu lệnh để bạn chép và dán, kèm phần "Kết quả mong đợi" để bạn tự biết mình làm đúng chưa. Không cần hiểu hết mọi thứ ngay trong buổi đầu.

### 🧠 Tư duy cốt lõi

- Một đề tài tốt bắt đầu từ một **khoảng trống có thật** trong tài liệu, không phải từ cảm giác chủ quan.
- AI giúp bạn đi nhanh hơn, nhưng nó có thể **bịa nguồn** nghe rất thật — vì vậy **kiểm chứng nguồn** mới là kỹ năng quyết định, quan trọng hơn việc hỏi AI cho hay.
- Mỗi công cụ có một thế mạnh riêng; chọn đúng công cụ cho đúng việc thì vừa nhanh vừa đáng tin.

### Những điều cần nắm

- Khoảng trống nghiên cứu (research gap) là gì, và một phát biểu gap "có căn cứ" trông như thế nào.
- Bốn công cụ chính (Perplexity, NotebookLM, Claude Code, VS Code) khác nhau ở đâu và khi nào dùng cái nào.
- Cách nhận ra một nguồn đáng nghi và cách tự kiểm tra bằng DOI hoặc Google Scholar.

### Sau buổi 1, bạn sẽ tự làm được

- Mở được Claude Code trong VS Code và chạy một "skill" (kỹ năng AI).
- Sàng lọc một tập bài báo (abstract) để giữ bài đúng chủ đề, loại bài lạc đề.
- Phát biểu một research gap và **kiểm tra nguồn** để chắc chắn nó có thật.

### ✅ Bạn cần chuẩn bị gì trước

| Thứ cần có | Ghi chú |
|---|---|
| Máy tính đã cài VS Code | Chưa có thì tải miễn phí tại `code.visualstudio.com` |
| Claude Code trong VS Code | Biểu tượng hình tia sáng (Spark) ở thanh bên trái, đã đăng nhập gói Claude Pro hoặc Max |
| Trình duyệt mở sẵn Perplexity | Vào `perplexity.ai`, đăng nhập sẵn |
| Tài khoản Google | Để dùng NotebookLM ở buổi sau |
| Thư mục bộ tài liệu "Phd skill" | Đã tải về máy, sẽ mở trong VS Code |

> 📎 Nếu chưa cài xong: mở tài liệu **"02 - Cài đặt & Hiểu AI Agent"** làm theo trước, hoặc đến lớp sớm 15 phút nhờ trợ giảng. Đừng lo nếu máy còn thiếu Git hay Python — ở Phần 1 bạn sẽ nhờ chính Claude Code cài hộ.

### Hai cấp độ thực hành

Buổi này có hai cấp độ. Bạn chỉ cần hoàn thành phần **Cơ bản** là đạt.

- **Cơ bản:** chỉ bấm chuột và gõ yêu cầu bằng tiếng Việt. Ai cũng làm được.
- **Chuyên sâu:** gõ thêm vài lệnh đơn giản. Chỉ làm khi đã xong phần Cơ bản và còn thời gian.

> ⏱️ Thời lượng dự kiến tại lớp: khoảng 90 phút. Bài tập về nhà thêm 60–90 phút.

### 🗺️ Bản đồ quy trình thực hành

Đây là toàn bộ hành trình bạn sẽ đi trong buổi học hôm nay:

```mermaid
flowchart TD
    A["Chọn một chủ đề rộng"] --> B["Tìm tài liệu tổng quan bằng Perplexity"]
    B --> C["Đọc và tổng hợp bằng NotebookLM hoặc Gemini hoặc Claude Code"]
    C --> D["Sàng lọc và nhóm bài theo chủ đề nghiên cứu"]
    D --> E["Xác định research gap"]
    E --> F["Kiểm chứng nguồn bằng Google Scholar và DOI"]
    F --> G["Research gap có nguồn thật"]
    F -->|"Nguồn đáng nghi hoặc không có thật"| B
```

---

## 🖥️ Phần 1 — Chuẩn bị máy (khoảng 10 phút)

Mục tiêu của phần này: mở đúng chỗ làm việc và chắc chắn Claude Code đã "nhìn thấy" bộ skill của khóa học. Làm xong 4 bước dưới đây là bạn sẵn sàng vào thực hành.

### Bước 1 — Mở thư mục dự án trong VS Code

1. Mở **VS Code**.
2. Trên thanh menu, chọn **File → Open Folder…** (Tệp → Mở thư mục).
3. Tìm và chọn thư mục bộ tài liệu **"Phd skill"** bạn đã tải về, rồi bấm **Open**.

> ✅ **Kết quả mong đợi:** bên trái VS Code hiện ra cây thư mục của dự án (bạn thấy các thư mục như `bo-skill`, `du-lieu-mau`…). Đây là dấu hiệu Claude Code sẽ làm việc đúng trên bộ tài liệu này.

### Bước 2 — Mở panel Claude Code

1. Nhìn thanh dọc bên trái VS Code, bấm vào **biểu tượng tia sáng (Spark)**.
2. Một khung trò chuyện (panel) hiện ra bên phải. Đây là nơi bạn gõ yêu cầu cho AI.
3. Nếu được hỏi đăng nhập, đăng nhập bằng tài khoản Claude Pro hoặc Max của bạn.

> 🔧 Nếu chưa thấy biểu tượng Spark: bấm `Cmd/Ctrl + Shift + X` để mở Extensions, gõ tìm "Claude Code" của Anthropic, kiểm tra đã cài và đăng nhập, rồi đóng và mở lại VS Code.

### Bước 3 — Nhờ Claude Code kiểm tra và cài Git, Python (nếu thiếu)

Đây là cách dễ nhất để chuẩn bị máy: bạn không phải tự đi tìm cách cài. Trong panel Claude Code, **chép câu dưới đây và dán vào**, nhớ sửa loại máy của bạn:

```text
Hãy giúp tôi kiểm tra trên máy này đã có git và python chưa. Nếu thiếu, hãy
hướng dẫn tôi cài từng cái một, từng bước, bằng tiếng Việt, cho người không
rành kỹ thuật. Máy tôi dùng [macOS / Windows — ghi đúng loại máy của bạn].
```

Claude Code sẽ tự chạy lệnh kiểm tra và báo lại. Khi nó đề nghị chạy một lệnh cài, hãy đọc mô tả rồi bấm **Allow** (Đồng ý). Nếu hệ thống bật cửa sổ xác nhận (ví dụ macOS hỏi cài Command Line Tools), cứ bấm đồng ý.

Muốn xác nhận đã xong, dán tiếp:

```text
Bây giờ hãy kiểm tra lại và cho tôi biết phiên bản git và python đang có.
```

> ✅ **Kết quả mong đợi:** có số phiên bản git và python hiện ra (ví dụ `git version 2.x`, `Python 3.x`). Thấy số phiên bản là đạt, không cần hiểu sâu hơn.

### Bước 4 — Kiểm tra Claude Code đã nhận bộ skill chưa

Trong panel Claude Code, dán:

```text
Hãy liệt kê các skill bạn đang có và mô tả ngắn mỗi skill làm gì.
```

> ✅ **Kết quả mong đợi:** bạn thấy danh sách các skill nghiên cứu, trong đó có `literature-review`. Đây là skill bạn sẽ dùng nhiều nhất trong buổi 1.

> 🔧 **Nếu không thấy skill của khóa:** skill chưa nằm đúng chỗ. Dán câu này:
>
> ```text
> Hãy chép 8 thư mục skill trong thư mục bo-skill/ của dự án này vào
> ~/.claude/skills/ rồi liệt kê lại.
> ```
>
> Sau đó đóng và mở lại VS Code, rồi thử lại Bước 4.

---

## 🔬 Phần 2 — Thực hành: từ chủ đề đến research gap

Đây là phần chính của buổi. Chủ đề thực hành chung: **"Ứng dụng AI / ChatGPT trong giáo dục đại học"**. Bạn sẽ đi qua 6 bước (cộng 1 bước Chuyên sâu), mỗi bước có một prompt sẵn để chép — dán. Làm lần lượt, đọc kỹ phần "Kết quả mong đợi" sau mỗi bước.

> 📂 Dữ liệu dùng để thực hành là **10 abstract giả lập** nằm trong thư mục `du-lieu-mau/abstracts/` (các file `ab01.md` đến `ab10.md`). Trong đó cố tình có vài bài "bẫy" (lạc chủ đề, quá cũ, không có dữ liệu) để bạn tập sàng lọc.

### Bước 1 — Khảo sát chủ đề bằng Perplexity

Mục tiêu: nhìn bức tranh tổng quan và lấy vài nguồn thật để định hướng. Mở tab **Perplexity**, chép — dán:

```text
Tổng quan các hướng nghiên cứu chính về việc dùng ChatGPT / AI tạo sinh trong
giáo dục đại học giai đoạn 2022–2025. Nêu các chủ đề lớn, và với mỗi chủ đề cho
2–3 nguồn học thuật kèm link. Ưu tiên bài báo bình duyệt (peer-reviewed).
```

> ✅ **Kết quả mong đợi:** một danh sách các hướng nghiên cứu (ví dụ: động lực học tập, liêm chính học thuật, ý định sử dụng theo mô hình UTAUT/TAM, cá nhân hóa học tập, góc nhìn giảng viên…) kèm các nguồn có link.

> 👉 **Việc cần làm ngay:** bấm vào 2–3 link để xem nguồn có thật và đúng nội dung không. Ghi lại tên 3 hướng bạn thấy thú vị nhất.

### Bước 2 — Chạy thử skill literature-review cho quen tay

Quay lại panel **Claude Code**, chép — dán:

```text
Hãy dùng skill literature-review.
Chủ đề: ứng dụng ChatGPT trong giáo dục đại học.
Tôi cần: 8 từ khóa tìm kiếm và 2 chuỗi tìm kiếm (search string) mẫu.
Ngôn ngữ: tiếng Việt, giải thích từng bước cho người mới.
```

> ✅ **Kết quả mong đợi:** Claude trả lời theo nhiều bước rõ ràng, đưa ra danh sách từ khóa và chuỗi tìm kiếm. Nếu thấy vậy nghĩa là skill đang chạy đúng. Đây chỉ là bước làm quen, chưa cần dùng kết quả này.

### Bước 3 — Sàng lọc 10 abstract mẫu

Bây giờ làm việc thật. Trong **Claude Code**, chép — dán:

```text
Dùng skill literature-review. Hãy đọc 10 abstract trong thư mục
du-lieu-mau/abstracts/ (ab01.md đến ab10.md).
Đề tài tôi quan tâm: "Ứng dụng AI/ChatGPT trong giáo dục đại học".
Tiêu chí chọn: (1) đúng chủ đề giáo dục đại học; (2) có dữ liệu thực nghiệm;
(3) từ năm 2019 trở lại đây.
Hãy lập bảng sàng lọc gồm các cột: Mã bài, Tiêu đề rút gọn, Năm, Loại nghiên
cứu, ĐẠT/LOẠI, Lý do. Với bài bị loại, nêu rõ vi phạm tiêu chí nào.
```

> ✅ **Kết quả mong đợi:** một bảng cho thấy **7 bài ĐẠT** (`ab01`–`ab07`) và **3 bài LOẠI**: một bài lạc chủ đề (AI trong y tế), một bài quá cũ (năm 2014, trước thời ChatGPT), một bài không có dữ liệu (chỉ là bài quan điểm/editorial).

> 🔧 **Nếu kết quả của bạn khác:** Claude có thể chưa đọc đúng file. Nhắc lại đường dẫn `du-lieu-mau/abstracts/`, hoặc hỏi thẳng "Vì sao bài X bị loại?" để hiểu lý do.

### Bước 4 — Tổng hợp các bài đạt theo chủ đề nghiên cứu

Tiếp tục trong **Claude Code**:

```text
Với 7 bài đã ĐẠT ở bước trước, hãy tổng hợp theo chủ đề nghiên cứu. Nhóm các
bài có cùng hướng nghiên cứu lại. Với mỗi chủ đề nghiên cứu: nêu phát hiện
chung, điểm đồng thuận, điểm mâu thuẫn (nếu có), và bài nào thuộc chủ đề nghiên
cứu đó. Trình bày bằng bảng.
```

> ✅ **Kết quả mong đợi:** vài chủ đề nghiên cứu như "ý định/chấp nhận sử dụng", "tác động đến động lực và kết quả học tập", "liêm chính học thuật", "góc nhìn giảng viên"… kèm các mã bài được gán vào từng chủ đề nghiên cứu.

### Bước 5 — Phát biểu một research gap

```text
Dựa trên phần tổng hợp chủ đề nghiên cứu, hãy chỉ ra 3–4 khoảng trống nghiên cứu (research
gap) rõ ràng. Với mỗi gap: (1) mô tả khoảng trống; (2) cho biết nó xuất phát từ
bài nào; (3) gợi ý một câu hỏi nghiên cứu có thể lấp khoảng trống đó.
```

> ✅ **Kết quả mong đợi:** một số gap thường gặp — thiếu nghiên cứu theo dõi dọc (đa số là cắt ngang); thiếu bối cảnh Việt Nam chuyên sâu; thiếu xem xét biến điều tiết (trình độ số, ngành học).

> 👉 **Việc cần làm ngay:** chọn **1 gap khả thi nhất** với đề tài của bạn và viết nó thành một câu hỏi nghiên cứu hoàn chỉnh.

### Bước 6 — Kiểm tra nguồn (bước không được bỏ)

Đây là kỹ năng sống còn: AI rất hay "bịa" tên bài báo, tác giả hoặc DOI nghe **cực kỳ thật**. Một research gap chỉ có giá trị khi tựa trên nguồn có thật.

**Cách làm bằng tay:**

1. Lấy một bài báo mà Perplexity hoặc Claude đã giới thiệu.
2. Chép đúng tiêu đề bài, dán vào **Google Scholar** hoặc trang tạp chí.
3. Đối chiếu: tên tác giả, năm, tên tạp chí và **DOI** có khớp không.

Bạn có thể nhờ Claude rà giúp (nhưng **vẫn phải tự kiểm tra lại**):

```text
Đây là danh sách nguồn tôi định trích dẫn: [dán danh sách]. Với mỗi nguồn, hãy
chỉ ra dấu hiệu đáng nghi là nguồn bịa (DOI sai định dạng, tạp chí không tồn
tại, tác giả không khớp) và nhắc tôi những mục tôi bắt buộc phải tự kiểm tra.
```

> ⚠️ **Cảnh báo — dấu hiệu nguồn có thể bị bịa:**
> - DOI không mở được hoặc sai định dạng;
> - không tìm thấy bài trên Google Scholar dù tiêu đề rất cụ thể;
> - tên tạp chí lạ, không có website chính thức.

> 📌 **Ghi nhớ nguyên tắc:** *Chưa kiểm tra được nguồn thì chưa đưa vào bài.* Hãy dán ít nhất một link nguồn thật kèm năm vào cạnh research gap của bạn.

### Bước 7 (Chuyên sâu) — Lưu kết quả ra file

Khi đã xong phần Cơ bản, nếu còn thời gian:

```text
Hãy lưu bảng sàng lọc và research gap vừa làm thành file ket-qua-buoi1.md trong
thư mục hiện tại.
```

Mở file đó trong VS Code, đọc lại và sửa tay chỗ nào chưa ưng. Muốn xem tận mắt các thư mục skill: mở **Terminal → New Terminal** và gõ:

```bash
ls ~/.claude/skills/
```

---

## 🧭 Phần 3 — Tra cứu nhanh: công cụ nào cho việc nào?

Bạn không cần nhớ hết. Khi phân vân "việc này dùng công cụ gì?", mở phần này ra xem.

### 🗺️ Công cụ nào cho việc nào

```mermaid
flowchart LR
    Q["Bạn đang cần làm gì?"] --> T1["TÌM ngoài thế giới, có link nguồn"]
    Q --> T2["HỎI tài liệu của chính mình"]
    Q --> T3["LÀM: đọc/viết file, chạy skill, nhiều bước"]
    Q --> T4["MỘT CHỖ NGỒI làm việc và tùy biến"]
    T1 --> P["Perplexity"]
    T2 --> N["NotebookLM hoặc Gemini"]
    T3 --> C["Claude Code"]
    T4 --> V["VS Code + Claude Code"]
```

### Nhớ nhanh trong một dòng

- Cần **TÌM** ngoài thế giới, có link nguồn → **Perplexity**.
- Cần **HỎI** tài liệu của chính mình (PDF, bài báo đã tải) → **NotebookLM**.
- Cần **LÀM** (đọc/viết file, chạy skill, nhiều bước) → **Claude Code**.
- Cần **MỘT CHỖ NGỒI** làm việc và tùy biến → **VS Code + Claude Code**.

### Mỗi công cụ mạnh ở đâu

| Công cụ | Dùng để | Không dùng để |
|---|---|---|
| **Perplexity** | Tìm nguồn có trích dẫn kèm link; kiểm chứng nhanh một con số hay khẳng định | Phân tích tài liệu dài của riêng bạn |
| **NotebookLM** | Hỏi — đáp trên chính tài liệu bạn tải lên (PDF, ghi chú, dàn ý) | Tìm tài liệu mới ngoài thế giới |
| **Claude Code** | Trợ lý nghiên cứu chính: chạy 8 skill, đọc/viết file, sàng lọc abstract, viết chương | Tra cứu web tức thời như Perplexity |
| **VS Code** | Nơi làm việc: mở thư mục dự án, xem file, tạo skill riêng | (Người mới chỉ cần vài chức năng cơ bản) |

### Giai đoạn nghiên cứu → công cụ + skill nên dùng

| Giai đoạn | Việc chính | Công cụ chính | Skill nên dùng |
|---|---|---|---|
| 1. Chọn & thu hẹp đề tài | Quét chủ đề, tìm khoảng trống ban đầu | Perplexity + Claude Code | `research-framework` |
| 2. Tổng quan tài liệu | Tìm bài, sàng lọc, tổng hợp, tìm gap | Perplexity + Claude Code + NotebookLM | `literature-review`, `critical-review` |
| 3. Khung lý thuyết & giả thuyết | Dựng mô hình, biến số, giả thuyết | Claude Code | `research-framework` |
| 4. Thiết kế phương pháp | Chọn thiết kế, mẫu, công cụ đo | Claude Code | `methodology-design` |
| 5. Phân tích dữ liệu | Thống kê, độ tin cậy, hồi quy | VS Code + Claude Code | `data-analysis` |
| 6. Viết & trích dẫn | Viết chương, chuẩn văn phong, trích dẫn | Claude Code + NotebookLM | `academic-writing`, `citation-manager` |
| 7. Rà soát phản biện | Tự bắt lỗi lập luận, điểm yếu | Claude Code | `critical-review` |
| 8. Chuẩn bị bảo vệ | Dự đoán câu hỏi, khai báo dùng AI | Claude Code | `defense-prep` |

### ⭐ Bảy nguyên tắc vàng (luôn ghi nhớ)

> 1. **Luôn kiểm tra nguồn.** AI có thể bịa tên bài, tác giả, DOI nghe rất thật. Trước khi trích dẫn, mở Google Scholar hoặc trang tạp chí để xác nhận.
> 2. **Không dán dữ liệu nhạy cảm.** Không tải lên thông tin định danh người tham gia, dữ liệu mật hoặc số liệu chưa công bố khi chưa rõ chính sách bảo mật.
> 3. **Khai báo việc dùng AI.** Nhiều trường và tạp chí yêu cầu nêu rõ bạn đã dùng AI vào việc gì.
> 4. **AI hỗ trợ, không thay bạn tư duy.** Bạn vẫn chịu trách nhiệm về nội dung, lập luận và kết luận.
> 5. **Không nói quá kết quả.** Khi nhờ AI viết phần kết quả, kiểm tra để không phóng đại (ví dụ nói "chứng minh" khi chỉ là "có liên hệ").
> 6. **Lưu lại prompt và phiên bản.** Ghi lại bạn đã hỏi gì, nhận lại gì — để tái lập kết quả và minh bạch khi bị hỏi.
> 7. **Chéo — kiểm bằng nhiều công cụ.** Một khẳng định quan trọng nên được đối chiếu ở ít nhất hai nguồn khác nhau trước khi tin.

---

## 📝 Phần 4 — Bài tập về nhà

Mục tiêu: làm chắc lại quy trình từ abstract đến research gap, và bắt đầu gắn nó với **đề tài thật** của bạn. Dữ liệu vẫn là bộ 10 abstract trong `du-lieu-mau/abstracts/`. Đề bài chi tiết nằm trong `du-lieu-mau/abstracts/de-bai.md`; đáp án để tự chấm nằm trong `du-lieu-mau/abstracts/dap-an-tu-cham.md`.

> ⏱️ Tổng thời lượng ước tính: 60–90 phút.

### Bài 1 — Sàng lọc đầy đủ 10 abstract theo tiêu chí (khoảng 20 phút)

Ở lớp bạn đã sàng lọc nhanh. Giờ làm kỹ lại với 3 tiêu chí rõ ràng. Trong Claude Code, chép — dán:

```text
Hãy dùng skill literature-review.
Tôi gửi 10 abstract (ab01–ab10) trong du-lieu-mau/abstracts/ về chủ đề
AI/ChatGPT trong giáo dục đại học. Hãy sàng lọc theo 3 tiêu chí:
(1) đúng chủ đề AI/ChatGPT trong giáo dục đại học;
(2) năm từ 2019 trở lại đây;
(3) phải là nghiên cứu thực nghiệm (loại editorial).
Với mỗi abstract ghi rõ INCLUDE hay EXCLUDE và lý do. Trình bày dạng bảng.
```

> ✅ **Kết quả mong đợi (tự chấm):** INCLUDE 7 bài (`ab01`–`ab07`); EXCLUDE 3 bài — `ab08` (lạc chủ đề, AI y tế), `ab09` (quá cũ, 2014), `ab10` (editorial, không có dữ liệu).

> 📤 **Sản phẩm cần nộp:** bảng sàng lọc 10 dòng, mỗi dòng có quyết định và lý do.

### Bài 2 — Phát biểu research gap có kiểm chứng nguồn (khoảng 30–40 phút)

Từ 7 bài giữ lại, viết một đoạn research gap rồi đi tìm nguồn thật để chống lưng. Trong Claude Code:

```text
Từ 7 abstract đã include, hãy viết 1–2 đoạn (150–200 từ) phát biểu khoảng trống
nghiên cứu cho bối cảnh Việt Nam, theo văn phong học thuật tiếng Việt. Gap dựa
trên hạn chế chung của các nghiên cứu đã đọc.
```

Sau đó mở Perplexity để kiểm chứng:

```text
Tìm 3 nghiên cứu thực nghiệm (2021–2025) về ứng dụng ChatGPT trong giáo dục đại
học tại Việt Nam hoặc Đông Nam Á, kèm link nguồn và năm xuất bản.
```

Bấm vào từng link để chắc nó có thật. Dán ít nhất 2 link kèm năm vào cuối đoạn research gap.

> ✅ **Kết quả mong đợi:** 1 đoạn research gap (150–200 từ), đọc trôi, kèm tối thiểu 2 link nguồn bấm vào ra thật và có năm xuất bản.

### Bài 3 — Bản đồ công cụ cho đề tài của bạn (khoảng 20 phút)

Chọn một **đề tài thật** bạn quan tâm (sẽ dùng xuyên suốt 4 buổi). Tự điền bảng dưới — mỗi công cụ một dòng "khi nào tôi sẽ dùng cho đề tài này", viết bằng lời của bạn:

| Công cụ | Khi nào tôi sẽ dùng cho đề tài của tôi |
|---|---|
| Perplexity | |
| NotebookLM | |
| Claude Code | |
| VS Code | |

> 📤 **Sản phẩm cần nộp:** bảng đã điền đủ 4 dòng bằng lời riêng, gắn với đề tài cụ thể (không chép mô tả chung chung).

---

## 🏁 Phần 5 — Cuối buổi & chuẩn bị buổi sau

### Cuối buổi bạn nên có (tự đánh dấu)

- [ ] Mở được panel Claude Code và chạy được một skill.
- [ ] Bảng sàng lọc 10 abstract (nhận/loại kèm lý do).
- [ ] Bản đồ công cụ tự điền: 4 công cụ và một dòng "khi nào tôi sẽ dùng" cho đề tài riêng.
- [ ] Một câu research gap kèm ít nhất 1 link nguồn thật và năm xuất bản.

> 💡 **Mẹo:** giữ lại tất cả sản phẩm hôm nay vào một thư mục riêng. Buổi 2 sẽ dùng chính research gap này làm điểm xuất phát để viết tổng quan tài liệu.

### Chuẩn bị cho buổi sau

- Giữ lại **research gap** và **đề tài thật** của bạn.
- Đăng nhập thử **NotebookLM** bằng tài khoản Google để chắc chắn vào được.

---

➡️ Tiếp theo: [Buổi 2](06-buoi-2-tong-quan-ebook-tu-tao-skill.md)
