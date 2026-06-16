# 🎓 K2 — Bộ Kỹ Năng AI Cho Nghiên Cứu Chuyên ngành/ Khoa học

> Khóa học và bộ công cụ giúp **người mới** dùng **AI Agent** (Claude Code) để hỗ trợ nghiên cứu khoa học: tìm tài liệu, tổng quan, phân tích dữ liệu, viết và bảo vệ luận án.
>
> **Bạn không cần biết tiếng Anh. Bạn không cần biết lập trình.** Phần lớn công việc là gõ yêu cầu bằng tiếng Việt cho AI rồi đọc, kiểm tra kết quả.

<p align="center">
  <img alt="Tiếng Việt" src="https://img.shields.io/badge/Ng%C3%B4n%20ng%E1%BB%AF-100%25%20Ti%E1%BA%BFng%20Vi%E1%BB%87t-brightgreen">
  <img alt="Đối tượng" src="https://img.shields.io/badge/%C4%90%E1%BB%91i%20t%C6%B0%E1%BB%A3ng-Ng%C6%B0%E1%BB%9Di%20m%E1%BB%9Bi-blue">
  <img alt="Số buổi" src="https://img.shields.io/badge/Kh%C3%B3a%20h%E1%BB%8Dc-4%20bu%E1%BB%95i-orange">
  <img alt="Skill" src="https://img.shields.io/badge/Skill-8%20k%E1%BB%B9%20n%C4%83ng%20AI-purple">
</p>

---

## 🧭 1. Khóa học này là gì?

Đây là một **chương trình đào tạo có hướng dẫn** dạy nghiên cứu sinh, học viên cao học và người làm nghiên cứu cách dùng AI Agent xuyên suốt **toàn bộ hành trình nghiên cứu** — từ lúc còn một ý tưởng mơ hồ cho đến khi có sản phẩm hoàn chỉnh.

Khóa học gồm hai phần gắn liền nhau:

| Phần | Nội dung | Dành cho |
|---|---|---|
| 📘 **Tài liệu đào tạo** | Hướng dẫn từng bước + giáo trình 4 buổi (trong thư mục [`docs/`](docs/)) | Học và thực hành theo |
| 🧰 **Bộ 8 Skill** | 8 "kỹ năng AI" nạp vào Claude để hỗ trợ từng giai đoạn nghiên cứu (trong thư mục [`bo-skill/`](bo-skill/)) | Cài vào máy để dùng |

---

## 🗺️ 2. Bản đồ toàn bộ chương trình

```mermaid
flowchart TD
    START["🚀 Bắt đầu<br/>Người mới hoàn toàn"] --> A

    subgraph A["📂 A. HƯỚNG DẪN BẮT ĐẦU"]
        A1["01 · Giới thiệu & Bắt đầu"]
        A2["02 · Cài đặt & Hiểu AI Agent"]
        A3["03 · Thuật ngữ & Cách dùng Skill"]
        A4["04 · Sổ tay 8 Skill"]
        A1 --> A2 --> A3 --> A4
    end

    subgraph B["📂 B. BÀI HỌC 4 BUỔI"]
        B1["Buổi 1 · Hệ sinh thái công cụ AI"]
        B2["Buổi 2 · Tổng quan, Ebook & Tự tạo Skill"]
        B3["Buổi 3 · Phân tích dữ liệu & Báo cáo"]
        B4["Buổi 4 · Capstone Portfolio"]
        B1 --> B2 --> B3 --> B4
    end

    subgraph C["📂 C. TÀI LIỆU THAM KHẢO"]
        C1["09 · Lộ trình, phương pháp,<br/>chuẩn luận án Việt Nam"]
        C2["Đề cương mẫu"]
    end

    A --> B --> GOAL["🎓 Sản phẩm cuối khóa:<br/>Portfolio nghiên cứu + kỹ năng dùng AI"]
    B -.->|"Khi làm đề tài thật"| C
```

---

## 🎯 3. Học xong bạn làm được gì?

- ✅ Biết **dùng công cụ nào cho việc nào** trong cả hành trình nghiên cứu.
- ✅ Hiểu cơ chế **Agent · Skill · Sub-skill · Sub-agent**.
- ✅ Tự chạy bộ skill nghiên cứu trong **VS Code + Claude Code**.
- ✅ Tổng quan tài liệu, phân tích dữ liệu, viết báo cáo **có kiểm chứng nguồn**.
- ✅ **Tự tạo một skill riêng** theo đề tài của mình.
- ✅ Dựng được một **trang web portfolio** cho công trình nghiên cứu.

---

## 🧰 4. Bộ 8 Skill — 8 "nghề" của AI

Mỗi skill là một gói chuyên môn mà AI nạp vào khi gặp đúng loại việc. Xem cách gọi từng skill trong [Sổ tay 8 Skill](docs/A-huong-dan-bat-dau/04-so-tay-su-dung-skill.md).

```mermaid
flowchart LR
    LR["📚 literature-review<br/>Tổng quan tài liệu"] --> RF["🏗️ research-framework<br/>Khung nghiên cứu"]
    RF --> MD["🔬 methodology-design<br/>Phương pháp"]
    MD --> DA["📊 data-analysis<br/>Phân tích dữ liệu"]
    DA --> AW["✍️ academic-writing<br/>Viết học thuật"]
    AW --> CM["🔖 citation-manager<br/>Quản lý trích dẫn"]
    CM --> CR["🧐 critical-review<br/>Phản biện"]
    CR --> DP["🎓 defense-prep<br/>Chuẩn bị bảo vệ"]
```

| # | Skill | Dùng khi nào? |
|---|---|---|
| 1 | [`literature-review`](bo-skill/literature-review/) | Tìm, lọc, tổng hợp bài báo |
| 2 | [`research-framework`](bo-skill/research-framework/) | Lý thuyết, biến, mô hình, giả thuyết |
| 3 | [`methodology-design`](bo-skill/methodology-design/) | Mẫu, thang đo, bảng hỏi, phỏng vấn |
| 4 | [`data-analysis`](bo-skill/data-analysis/) | Thống kê, kiểm định, diễn giải kết quả |
| 5 | [`academic-writing`](bo-skill/academic-writing/) | Viết và chỉnh chương luận án, bài báo |
| 6 | [`citation-manager`](bo-skill/citation-manager/) | APA, DOI, danh mục tài liệu |
| 7 | [`critical-review`](bo-skill/critical-review/) | Review, tìm điểm yếu, research gap |
| 8 | [`defense-prep`](bo-skill/defense-prep/) | Slide, câu hỏi hội đồng, luyện trả lời |

---

## 🚦 5. Bắt đầu từ đâu? (Lộ trình đề xuất)

```mermaid
flowchart LR
    S1["1️⃣ Đọc<br/>Giới thiệu"] --> S2["2️⃣ Cài đặt<br/>môi trường"]
    S2 --> S3["3️⃣ Học<br/>Sổ tay Skill"]
    S3 --> S4["4️⃣ Học lần lượt<br/>Buổi 1 → 4"]
    S4 --> S5["5️⃣ Làm đề tài thật<br/>Tài liệu tham khảo"]
```

1. 📖 Đọc [01 · Giới thiệu & Bắt đầu](docs/A-huong-dan-bat-dau/01-gioi-thieu-va-bat-dau.md) để hiểu khóa học.
2. ⚙️ Làm theo [02 · Cài đặt & Hiểu AI Agent](docs/A-huong-dan-bat-dau/02-cai-dat-va-hieu-ai-agent.md) — bước tốn thời gian nhất, nên làm sớm.
3. 🧰 Xem [04 · Sổ tay 8 Skill](docs/A-huong-dan-bat-dau/04-so-tay-su-dung-skill.md) — gọi skill nào cho việc gì.
4. 🛠️ Học lần lượt **[Buổi 1](docs/B-bai-hoc-4-buoi/05-buoi-1-he-sinh-thai-cong-cu-ai.md) → [Buổi 4](docs/B-bai-hoc-4-buoi/08-buoi-4-capstone-portfolio.md)**.
5. 📚 Khi bắt đầu đề tài thật, mở [09 · Tài liệu tham khảo](docs/C-tai-lieu-tham-khao/09-tai-lieu-tham-khao.md).

> 💡 **Mẹo tra cứu nhanh:** lúc đang thực hành mà quên thuật ngữ, mở [03 · Thuật ngữ & Cách dùng Skill](docs/A-huong-dan-bat-dau/03-thuat-ngu-va-cach-dung-skill.md).

---

## 📚 6. Mục lục tài liệu

### 📂 [A. Hướng dẫn bắt đầu](docs/A-huong-dan-bat-dau/)
- [01 · Giới thiệu & Bắt đầu](docs/A-huong-dan-bat-dau/01-gioi-thieu-va-bat-dau.md)
- [02 · Cài đặt & Hiểu AI Agent](docs/A-huong-dan-bat-dau/02-cai-dat-va-hieu-ai-agent.md)
- [03 · Thuật ngữ, Cách dùng Skill & Hỏi đáp](docs/A-huong-dan-bat-dau/03-thuat-ngu-va-cach-dung-skill.md)
- [04 · Sổ tay sử dụng 8 Skill](docs/A-huong-dan-bat-dau/04-so-tay-su-dung-skill.md)

### 📂 [B. Bài học 4 buổi](docs/B-bai-hoc-4-buoi/)
- [Buổi 1 · Hệ sinh thái công cụ AI](docs/B-bai-hoc-4-buoi/05-buoi-1-he-sinh-thai-cong-cu-ai.md)
- [Buổi 2 · Tổng quan, Ebook & Tự tạo Skill](docs/B-bai-hoc-4-buoi/06-buoi-2-tong-quan-ebook-tu-tao-skill.md)
- [Buổi 3 · Phân tích dữ liệu & Báo cáo](docs/B-bai-hoc-4-buoi/07-buoi-3-phan-tich-du-lieu-bao-cao.md)
- [Buổi 4 · Capstone Portfolio](docs/B-bai-hoc-4-buoi/08-buoi-4-capstone-portfolio.md)

### 📂 [C. Tài liệu tham khảo](docs/C-tai-lieu-tham-khao/)
- [09 · Tài liệu tham khảo](docs/C-tai-lieu-tham-khao/09-tai-lieu-tham-khao.md) (lộ trình, phương pháp, chuẩn luận án Việt Nam)
- [Đề cương mẫu](docs/C-tai-lieu-tham-khao/de-cuong-mau/) — 10 đề cương/research outline mẫu

### 🧰 [Bộ 8 Skill](bo-skill/)

> 📄 Bắt đầu nhanh: đọc [Mục lục đọc trước tiên](docs/00-doc-truoc-tien.md).

---

## 🧠 7. Cách hỏi AI cho đúng — Quy tắc 5 dòng

Đừng hỏi chung chung kiểu *"Làm luận án giúp tôi"*. Hãy cung cấp đủ bối cảnh:

```text
1. Giai đoạn: tổng quan tài liệu.
2. Chủ đề: AI trong giáo dục đại học.
3. Dữ liệu hiện có: 12 bài báo PDF và 1 danh sách DOI.
4. Kết quả mong muốn: bảng tổng hợp tài liệu và 5 research gaps.
5. Yêu cầu: viết bằng tiếng Việt, trích dẫn APA 7.
```

---

## ⚠️ 8. Nguyên tắc quan trọng (đọc kỹ)

- 🔒 **Không** đưa dữ liệu cá nhân hoặc nhạy cảm vào AI khi chưa được phép.
- 🔍 **Không** dùng AI tạo trích dẫn giả — mọi nguồn quan trọng phải kiểm tra lại bằng **DOI** hoặc trang tạp chí.
- 📝 **Khai báo việc dùng AI** theo quy định của trường và tạp chí.
- 👤 Kết quả AI chỉ là **bản nháp có cấu trúc**, không thay thế giảng viên hướng dẫn — **bạn chịu trách nhiệm** về nội dung học thuật.
- 🚫 **Không nộp** nội dung mà bạn chưa đọc, chưa hiểu hoặc chưa kiểm tra.

---

## 📥 9. Cách tải về dùng

Nếu bạn chưa quen Git:

1. Bấm nút **Code** (màu xanh) ở đầu trang.
2. Chọn **Download ZIP**.
3. Giải nén ra một thư mục.
4. Mở `README.md` (file này) và làm theo phần **Bắt đầu từ đâu**.

Nếu bạn dùng Git:

```bash
git clone <địa-chỉ-repo>.git
cd "K2 - AI Agent for Research"
```

---

<p align="center"><i>Phiên bản tài liệu: cập nhật 15/06/2026 · 100% Tiếng Việt · Dành cho người mới</i></p>
