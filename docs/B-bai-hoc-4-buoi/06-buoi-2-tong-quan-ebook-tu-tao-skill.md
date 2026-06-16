[⬅️ Buổi 1](05-buoi-1-he-sinh-thai-cong-cu-ai.md)

# 📑 Buổi 2 — Tổng Quan Tài Liệu, Viết Ebook & Tự Tạo Skill

> Từ một *research gap* (chỗ còn bỏ ngỏ trong nghiên cứu) đến ba sản phẩm thật: một **dàn ý tổng quan tài liệu**, một **chương ebook mẫu**, và một **skill do chính bạn tạo ra**.

|  |  |
|---|---|
| **Chương trình** | Bộ kỹ năng AI cho nghiên cứu tiến sĩ |
| **Đối tượng** | Người mới, không cần biết lập trình |
| **Buổi học** | Buổi 2 / 4 |
| **Thời lượng** | Khoảng 90 phút tại lớp + 90–120 phút bài tập |
| **Phiên bản** | Cập nhật 15/06/2026 |

---

## 🎯 Buổi 2 này bạn sẽ làm gì?

Buổi 2 đưa bạn đi từ một **research gap** (đã làm ở Buổi 1) đến **ba sản phẩm thật** cho chính đề tài của mình:

1. Một **dàn ý tổng quan tài liệu** theo chủ đề.
2. Một **chương ebook mẫu**.
3. Một **skill do bạn tự tạo**.

Cách làm vẫn rất nhẹ nhàng: chủ yếu bạn chỉ gõ yêu cầu bằng tiếng Việt rồi đọc kết quả.

> 💡 **Quan trọng:** Cứ làm tuần tự. Mọi bước đều có prompt sẵn để chép — dán, kèm ô "Kết quả mong đợi" để bạn tự kiểm tra. Buổi này dùng lại research gap và đề tài thật của bạn ở Buổi 1, nên hãy mở sẵn file đó.

### Tư duy cốt lõi

- Tổng quan tài liệu **không phải là liệt kê** từng bài, mà là **tổng hợp theo chủ đề** để làm lộ ra chỗ còn bỏ ngỏ.
- Khi một việc lặp đi lặp lại, bạn có thể **đóng gói nó thành một skill riêng** để AI làm đúng cách của bạn — đây là bước chuyển từ "dùng AI" sang "huấn luyện AI cho việc của mình".
- Công cụ trả lời dựa trên tài liệu bạn đưa vào (NotebookLM) thì **ít bịa hơn** công cụ tìm tự do — hãy chọn công cụ theo mức độ tin cậy bạn cần.

### Những điều cần nắm

- Sự khác nhau giữa "tìm tài liệu mới" và "hỏi sâu trên tài liệu của mình".
- Một dàn ý tổng quan tài liệu theo chủ đề (*thematic*) gồm những gì.
- Cấu trúc tối thiểu của một file `SKILL.md` (phần khai báo + phần hướng dẫn) và vì sao phần "khi nào dùng" lại quan trọng.

### Sau Buổi 2, bạn sẽ tự làm được

- Lập dàn ý tổng quan tài liệu theo chủ đề (*thematic*) cho đề tài của mình.
- Hỏi — đáp trên tài liệu bằng NotebookLM để biết chỗ nào "còn bỏ ngỏ".
- Viết một chương ebook có mô tả hình và chú thích.
- Tự tạo một skill riêng để Claude làm đúng việc bạn cần.

---

## 🧰 Phần 1 — Chuẩn bị (khoảng 5 phút)

### Bạn cần chuẩn bị gì trước

| Thứ cần có | Ghi chú |
|---|---|
| VS Code + Claude Code đã chạy được | Gõ "liệt kê skill" để kiểm tra nhanh đã thấy bộ skill chưa |
| Tab NotebookLM đã đăng nhập | Vào `notebooklm.google.com` bằng tài khoản Google |
| File research gap + đề tài thật của Buổi 1 | Mở sẵn để dán vào prompt |

> 💡 **Mẹo:** Cả Buổi 2 chỉ cần **NotebookLM bản web** là làm đủ mọi bài. Phần `notebooklm-py` (Chuyên sâu) chỉ là tùy chọn và dùng API Google không chính thức nên có thể hỏng bất kỳ lúc nào — đừng để nó làm bạn mất thời gian.

### Hai cấp độ thực hành

- **Cơ bản:** Gõ yêu cầu tiếng Việt, dùng NotebookLM trên web. Đủ để làm trọn mọi bài.
- **Chuyên sâu:** Cài thêm `notebooklm-py` và tự tay tạo file skill bằng terminal.

### Các bước chuẩn bị

**BƯỚC 1.** Mở **VS Code**, mở thư mục dự án (`File → Open Folder`), rồi mở panel **Claude Code** (biểu tượng Spark).

**BƯỚC 2.** Trong Claude Code, gõ nhanh để chắc chắn bộ skill đã sẵn sàng:

```text
Hãy liệt kê các skill bạn đang có.
```

**BƯỚC 3.** Mở một tab trình duyệt vào **NotebookLM** (`notebooklm.google.com`), đăng nhập Google.

**BƯỚC 4.** Mở file **research gap + đề tài thật** bạn đã làm ở Buổi 1 để lát nữa dán vào.

> ✅ **Kết quả mong đợi:** Claude Code liệt kê được bộ skill (có `literature-review`), NotebookLM mở được, và bạn đã có sẵn research gap để dùng.

---

## 📚 Phần 2 — Thực hành: dựng tổng quan tài liệu

Bốn bước dưới đây biến research gap của bạn thành một dàn ý tổng quan tài liệu **có căn cứ**.

```mermaid
flowchart TD
    A["Research gap từ Buổi 1"] --> B["Thu thập: từ khóa + chuỗi tìm kiếm"]
    B --> C["Sàng lọc: tiêu chí chọn / loại tài liệu"]
    C --> D["Hỏi sâu trên NotebookLM"]
    D --> E["Ma trận tổng hợp tài liệu"]
    E --> F["Rút ra các chủ đề lớn"]
    F --> G["Dàn ý tổng quan theo chủ đề"]
```

### BƯỚC 1 — Lập chiến lược tìm kiếm từ research gap

Trong **Claude Code**, chép — dán (nhớ thay phần trong ngoặc):

```text
Hãy dùng skill literature-review.

Research gap của tôi: [dán research gap từ buổi 1].

Tôi cần: 10 từ khóa, 3 chuỗi tìm kiếm, và tiêu chí chọn/loại tài liệu.

Ngôn ngữ: tiếng Việt, từng bước.
```

> ✅ **Kết quả mong đợi:** Một danh sách 10 từ khóa, 3 chuỗi tìm kiếm (*search string*) và bộ tiêu chí chọn/loại tài liệu — dùng để đi tìm bài thật.

### BƯỚC 2 — Hỏi sâu trên NotebookLM

Mở **NotebookLM**, bấm **New notebook**, rồi **Add sources** để tải lên các bài bạn tìm được (hoặc tạm dùng bộ abstract mẫu trong `du-lieu-mau/abstracts/`). Sau đó hỏi trong ô chat:

```text
Các tài liệu này trả lời và chưa trả lời điều gì về research gap của tôi?

Liệt kê riêng phần đã có bằng chứng và phần còn bỏ ngỏ.
```

> ✅ **Kết quả mong đợi:** Câu trả lời dựa **đúng trên tài liệu bạn tải lên** (ít bịa hơn), tách rõ "đã có bằng chứng" và "còn bỏ ngỏ". Hãy ghi lại các điểm "còn bỏ ngỏ" — đó chính là chỗ research gap của bạn nằm.

### BƯỚC 3 — Lập bảng tổng hợp tài liệu

Quay lại **Claude Code**:

```text
Trên các tài liệu đã chọn, hãy lập bảng tổng hợp: tác giả/năm, mục tiêu,
phương pháp, kết quả chính, hạn chế.

Sau đó rút ra 3 chủ đề lớn cho phần tổng quan.
```

> ✅ **Kết quả mong đợi:** Một bảng mỗi dòng một nghiên cứu, kèm 3 chủ đề lớn rút ra từ các hạn chế chung.

### BƯỚC 4 — Dựng dàn ý tổng quan tài liệu

```text
Dựa trên bảng tổng hợp, hãy lập dàn ý literature review theo chủ đề (thematic),
mỗi mục có ý chính và các tài liệu sẽ trích dẫn.
```

> ✅ **Kết quả mong đợi:** Một dàn ý tổng quan tài liệu chia theo chủ đề, mỗi mục ghi rõ ý chính và bài sẽ trích dẫn. **Đây là sản phẩm thứ nhất của buổi.**

---

## ✍️ Phần 3 — Viết một chương ebook

Quy trình viết một chương ebook đi từ một chủ đề đến một file đọc được:

```mermaid
flowchart TD
    A["Chọn chủ đề từ dàn ý"] --> B["Viết bản nháp chương ebook"]
    B --> C["Đề xuất hình minh họa + chú thích"]
    C --> D["Đọc lại và yêu cầu sửa cụ thể"]
    D --> E["Lưu thành file .md"]
    E --> F["Chuyển sang Word (.docx) để gửi góp ý"]
```

### BƯỚC 5 — Viết chương ebook đầu tiên

Trong **Claude Code**, chép — dán:

```text
Hãy viết một chương ebook khoảng 1500 từ về chủ đề [chủ đề của tôi],
dành cho người mới.

Cấu trúc: mở đầu, 3 phần nội dung, tóm tắt, câu hỏi ôn tập.

Với mỗi phần, đề xuất 1 hình minh họa: ghi rõ nội dung hình và chú thích (caption).

Ngôn ngữ: tiếng Việt, giọng thân thiện.
```

> ✅ **Kết quả mong đợi:** Một chương ebook có mở đầu, 3 phần, tóm tắt, câu hỏi ôn tập, và mỗi phần kèm gợi ý một hình minh họa + chú thích.

**Về hình ảnh**, bạn có ba cách (có thể kết hợp):

- Nhờ Claude gợi ý vị trí và mô tả hình để bạn tự tạo ảnh.
- Tự chụp / tự đưa biểu đồ của mình vào.
- Dùng ảnh có giấy phép tự do.

Luôn ghi rõ nguồn và chú thích.

> ⚠️ **Lưu ý bản quyền:** Không lấy ảnh trên mạng nếu không rõ giấy phép. Ưu tiên ảnh bạn tự tạo, ảnh do AI tạo (nên ghi chú là ảnh AI), hoặc ảnh giấy phép tự do có ghi nguồn. Nếu dùng biểu đồ từ bài báo khác, phải xin phép hoặc trích nguồn đúng quy định.

Khi muốn xuất chương thành file đọc được, nhờ Claude lưu rồi chuyển định dạng:

```text
Hãy lưu chương này thành file ebook/chuong-01.md.

Sau đó chuyển sang Word (.docx) để tôi dễ gửi người khác góp ý.
```

> 💡 **Mẹo:** Viết xong, đọc lại và yêu cầu sửa cụ thể, ví dụ "đoạn mở đầu hơi khô, viết lại gần gũi hơn" hay "thêm một ví dụ cho mục 2". Giữ thuật ngữ nhất quán giữa các chương.

---

## 🛠️ Phần 4 — Tự tạo một skill riêng

Đây là phần thú vị: bạn tạo một "nghề" mới cho Claude, đúng theo đề tài của mình. Một skill chỉ là **một thư mục chứa file** `SKILL.md` trong `~/.claude/skills/`. **Không cần biết lập trình.**

```mermaid
flowchart TD
    A["Thư mục skill: ~/.claude/skills/ten-skill/"] --> B["File SKILL.md"]
    B --> C["Frontmatter: name + description"]
    B --> D["Phần thân: Khi nào dùng + Các bước + Mẫu kết quả"]
    C --> E["Đóng và mở lại VS Code để nạp vào Claude"]
    D --> E
    E --> F["Gọi tên skill để dùng thử"]
    F --> G["Skill chạy đúng việc bạn cần"]
```

### BƯỚC 6 — Nhờ Claude tạo skill cho bạn

Trong **Claude Code**, chép — dán (thay phần trong ngoặc):

```text
Tôi muốn tạo một skill mới tên "tong-quan-de-tai-cua-toi" để hỗ trợ viết tổng
quan tài liệu cho đúng đề tài [đề tài của tôi], theo outline sau: [dán outline].

Hãy dựa trên skill literature-review làm mẫu, tạo cho tôi một thư mục skill mới
với file SKILL.md (có frontmatter name và description) trong ~/.claude/skills/,
và giải thích từng phần.
```

Một file `SKILL.md` tối thiểu gồm **phần khai báo** (*frontmatter*, giữa hai dòng `---`) và **phần thân hướng dẫn**:

```text
---
name: ten-skill-cua-toi
description: >
  Mô tả skill làm gì và khi nào dùng. Càng rõ "khi nào dùng" thì Claude càng
  gọi đúng skill.
---

Tên Skill

## Khi nào dùng

## Các bước thực hiện (sub-skill)

## Mẫu kết quả
```

> ⚠️ **Quan trọng:** Tên skill (`name`) chỉ dùng chữ thường và gạch nối (ví dụ `tong-quan-de-tai-cua-toi`), **KHÔNG** chứa từ "claude" hay "anthropic". Phần `description` càng nêu rõ "khi nào dùng" thì Claude càng gọi đúng lúc.

Sau khi tạo xong, **đóng và mở lại VS Code**, rồi chạy thử:

```text
Hãy dùng skill tong-quan-de-tai-cua-toi để gợi ý dàn ý chương tổng quan cho
đề tài của tôi.
```

> 💡 **Nếu chạy skill mà báo không tìm thấy:** Mở file `SKILL.md`, kiểm tra có dòng `name` đúng tên và thư mục nằm trong `~/.claude/skills/`. Đảm bảo có đủ hai dòng `---` bao quanh phần khai báo. Sau đó đóng mở lại VS Code và thử lại.

---

## 🚀 Phần 5 — Tùy chọn nâng cao (Chuyên sâu)

> 💡 Phần này dành cho ai đã xong phần Cơ bản và còn thời gian. Có thể bỏ qua mà vẫn đạt buổi học.

### Cài notebooklm-py để hỏi tài liệu bằng dòng lệnh

`notebooklm-py` cho phép dùng NotebookLM ngay trong môi trường làm việc thay vì mở web.

> ⚠️ **Cảnh báo:** Đây là thư viện **KHÔNG chính thức**, dùng API Google có thể hỏng bất cứ lúc nào. Luôn sẵn phương án dự phòng là NotebookLM web. Yêu cầu: Python 3.10–3.14.

Cách gọn nhất (dùng `uv`), mở Terminal và dán lần lượt:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
uv tool install notebooklm-py
notebooklm login
notebooklm auth check --test --json
notebooklm skill install
```

> ✅ **Kết quả mong đợi:** Lệnh `auth check` trả về JSON có dòng `"status": "ok"`. Thấy `ok` là kết nối thành công. Sau đó khởi động lại Claude Code để nhận skill.

Hướng dẫn đầy đủ và bảng lỗi thường gặp nằm trong tài liệu `CAI_DAT_NOTEBOOKLM_PY.md` (thư mục `du-lieu-mau` của khóa). Nếu bất kỳ bước nào kẹt, chuyển về NotebookLM web ngay — mọi bài vẫn làm đủ.

### Checklist chất lượng ebook trước khi phát hành

- [ ] Dàn ý rõ ràng, các chương ăn khớp; giọng văn nhất quán, dễ hiểu.
- [ ] Thuật ngữ dùng thống nhất; mỗi chương có ví dụ minh họa.
- [ ] Hình ảnh có caption và đúng bản quyền; mọi số liệu mượn đều có nguồn đã kiểm tra.
- [ ] Có mục lục, danh mục tài liệu tham khảo, và khai báo dùng AI nếu công bố.

---

## 📝 Phần 6 — Bài tập về nhà

> Tổng thời lượng ước tính: **90–120 phút**. Dữ liệu khi cần: bộ 10 abstract trong `du-lieu-mau/abstracts/`; đáp án tự chấm ở `du-lieu-mau/abstracts/DE_BAI_THUC_HANH.md` (Đề 2, 3, 4).

### Bài 1 — Ma trận trích xuất và tổng hợp theo chủ đề (khoảng 30 phút)

Lấy 7 abstract đã *include* ở Buổi 1, dựng ma trận trích xuất rồi tổng hợp theo theme. Trong Claude Code:

```text
Hãy dùng skill literature-review.

Với 7 abstract đã INCLUDE (ab01–ab07) trong du-lieu-mau/abstracts/, hãy:

1) Lập ma trận trích xuất dạng bảng, mỗi dòng một nghiên cứu, các cột: Mã,
   Tác giả & năm, Bối cảnh/Quốc gia, Loại nghiên cứu, Cỡ mẫu, Phương pháp
   phân tích, Phát hiện chính, Hạn chế.

2) Tổng hợp theo theme nổi bật, mỗi theme nêu các nghiên cứu liên quan và
   điểm đồng thuận/khác biệt.

Ngôn ngữ: tiếng Việt.
```

> ✅ **Kết quả mong đợi (tự chấm):** Cỡ mẫu đúng — `ab01=412`, `ab03=1.250`, `ab04=980`, `ab05=360`, `ab07=356`; `ab02` định tính 26 phỏng vấn; `ab06` là review 87 nghiên cứu. Nên ra 3–4 theme rõ.

**Sản phẩm cần nộp:** Bảng ma trận 7 dòng + phần tổng hợp 3–4 theme.

### Bài 2 — Dàn ý tổng quan và một chương ebook cho đề tài của bạn (khoảng 50 phút)

Dùng **đề tài thật** của bạn. Bước 1 dựng dàn ý, bước 2 viết một chương ebook 1000–1500 từ kèm mô tả hình (dùng lại prompt ở Phần 2 và Phần 3). Đọc lại và sửa chỗ nào nghe không giống bạn nói.

**Sản phẩm cần nộp:** 1 dàn ý tổng quan + 1 chương ebook (1000–1500 từ) có mô tả hình cho từng phần.

### Bài 3 — Tạo và chạy thử skill riêng (khoảng 30 phút)

Tạo một skill custom cho đề tài của bạn (dùng prompt ở Phần 4), đóng mở lại VS Code rồi chạy thử để chắc nó hoạt động.

**Sản phẩm cần nộp:** Tên skill, nội dung file `SKILL.md`, và một ảnh chụp Claude chạy đúng skill khi bạn gọi tên.

---

## 🏁 Phần 7 — Cuối buổi & chuẩn bị buổi sau

### Cuối buổi bạn nên có

- ✅ Một dàn ý tổng quan tài liệu theo chủ đề, mỗi mục có tài liệu trích dẫn.
- ✅ Một chương ebook mẫu (1000–1500 từ), có mô tả và chú thích hình cho từng phần.
- ✅ Một skill tự tạo (thư mục mới với `SKILL.md`) chạy được khi bạn gọi tên.

### Chuẩn bị cho buổi sau

- Mang theo **skill custom** của bạn — Buổi 3 sẽ áp nó vào dữ liệu thật.
- Mang theo **chương ebook** để tập làm mượt văn có khai báo AI ở Buổi 3.

---

➡️ Tiếp theo: [Buổi 3](07-buoi-3-phan-tich-du-lieu-bao-cao.md)
