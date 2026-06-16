[⬅️ Mục lục](../00-doc-truoc-tien.md)

# 🚀 Bài 01 — Giới Thiệu & Hướng Dẫn Bắt Đầu

> 👋 Chào mừng bạn đến với **Bộ Kỹ Năng AI Cho Nghiên Cứu Tiến Sĩ**!
> Đây là điểm khởi đầu của hành trình. Tài liệu này được viết cho **người mới hoàn toàn** — bạn **không cần** biết tiếng Anh, cũng **không cần** biết lập trình.

---

## 📋 Tài liệu này nói về điều gì?

| Mục | Nội dung |
|----|----|
| **Chương trình** | Bộ kỹ năng AI cho nghiên cứu tiến sĩ |
| **Đối tượng** | Người mới, không cần biết tiếng Anh hay lập trình |
| **Nội dung** | Giới thiệu · Lộ trình · Tổng quan khóa · Chuẩn bị trước khóa |
| **Phiên bản** | Cập nhật 15/06/2026 |

Tài liệu gồm 4 phần chính:

1. **Giới thiệu chương trình**
2. **Bắt đầu từ đâu**
3. **Tổng quan khóa học**
4. **Chuẩn bị trước khóa**

---

## 1. 🎯 Giới Thiệu Chương Trình

Bộ tài liệu này dùng để **học, thực hành và cài đặt** một bộ kỹ năng AI hỗ trợ nghiên cứu tiến sĩ. Tất cả tài liệu đều hướng tới học viên mới, **không chuyên kỹ thuật** và **chưa quen** với AI Agent.

> 💡 **Hiểu nhanh từ "skill":** Trong tài liệu này, **skill** nghĩa là **một kỹ năng chuyên biệt của AI**.
> Ví dụ: kỹ năng tìm tài liệu, kỹ năng thiết kế phương pháp, kỹ năng phân tích dữ liệu, kỹ năng chuẩn bị bảo vệ.

---

## 2. 🧭 Bắt Đầu Từ Đâu?

Đừng lo lắng nếu bạn thấy có nhiều tài liệu. Chỉ cần đi **đúng thứ tự** dưới đây là được.

### Lộ trình học 10 bước

```mermaid
flowchart TD
    A["Bước 1: Đọc Bắt đầu từ đây"] --> B["Bước 2: Hiểu AI Agent và Sub-agent"]
    B --> C["Bước 3: Xem Thuật ngữ cơ bản"]
    C --> D["Bước 4: Làm theo Hướng dẫn cài đặt"]
    D --> E["Bước 5: Học theo Lộ trình học tập"]
    E --> F["Bước 6: Thực hành Giáo trình 4 buổi với dữ liệu mẫu"]
    F --> G["Bước 7: Dùng Phương pháp làm việc khi làm đề tài thật"]
    G --> H["Bước 8: Xem Cách dùng từng skill"]
    H --> I["Bước 9: Đọc Chuẩn luận án tiến sĩ tại Việt Nam"]
    I --> J["Bước 10: Xem Câu hỏi thường gặp khi gặp lỗi"]
    J --> K["🎓 Làm được đề tài thật"]
```

Diễn giải từng bước:

1. Đọc **Bắt đầu từ đây**.
2. Hiểu **AI Agent và Sub-agent**.
3. Xem **Thuật ngữ cơ bản**.
4. Làm theo **Hướng dẫn cài đặt** (nạp skill vào Claude).
5. Học theo **Lộ trình học tập**.
6. Thực hành theo **Giáo trình 4 buổi** với **dữ liệu mẫu**.
7. Khi làm đề tài thật, dùng **Phương pháp làm việc**.
8. Khi cần gọi đúng kỹ năng, xem **Cách dùng từng skill**.
9. Khi viết luận án tiếng Việt, đọc **Chuẩn luận án tiến sĩ tại Việt Nam**.
10. Nếu gặp lỗi, xem **Câu hỏi thường gặp**.

> 📚 **Dạy hoặc học theo khóa 4 buổi (VS Code + Claude Code):** xem **Giáo trình 4 buổi**.
>
> 👨‍🏫 **Giảng viên hoặc người quản lý lớp** nên đọc thêm: *Đưa repo lên GitHub*, *Tổ chức kho tri thức*, *Lộ trình nâng cấp*.

### 📂 Cấu trúc thư mục

```
.
├── README.md                  # Trang giới thiệu tổng quan
├── docs/                      # Toàn bộ tài liệu đào tạo (file này nằm trong đây)
│   ├── 00-doc-truoc-tien.md   # Mục lục, đọc trước tiên
│   ├── A-huong-dan-bat-dau/   # Bài 01–04: giới thiệu, cài đặt, thuật ngữ, sổ tay skill
│   ├── B-bai-hoc-4-buoi/      # Buổi 1 → Buổi 4
│   └── C-tai-lieu-tham-khao/  # Bài 09 + đề cương mẫu
├── bo-skill/                  # 8 kỹ năng AI (mỗi kỹ năng có SKILL.md + thư mục sub-skills)
└── du-lieu-mau/               # Dữ liệu giả lập để thực hành (abstracts, khảo sát, template)
```

> ⚠️ **Lưu ý:** Giữ nguyên tên hai thư mục `bo-skill` và `du-lieu-mau`. Các câu lệnh trong bài học trỏ tới đúng hai tên này; nếu đổi tên, câu lệnh sẽ sai đường dẫn. Khi nạp skill vào Claude, bạn chép các thư mục con trong `bo-skill/` vào `~/.claude/skills/` (xem [Bài 02](02-cai-dat-va-hieu-ai-agent.md)).

### 🛠️ 8 Kỹ Năng Chính

| Kỹ năng | Tên thư mục | Dùng khi nào? |
|----|----|----|
| Tổng quan tài liệu | `literature-review` | Tìm, lọc, tổng hợp bài báo |
| Khung nghiên cứu | `research-framework` | Lý thuyết, biến, mô hình, giả thuyết |
| Phương pháp nghiên cứu | `methodology-design` | Mẫu, thang đo, bảng hỏi, phỏng vấn |
| Phân tích dữ liệu | `data-analysis` | Thống kê, kiểm định, diễn giải kết quả |
| Viết học thuật | `academic-writing` | Viết và chỉnh chương luận án, bài báo |
| Quản lý trích dẫn | `citation-manager` | APA, DOI, danh mục tài liệu |
| Phản biện nghiên cứu | `critical-review` | Review, tìm điểm yếu, research gap |
| Chuẩn bị bảo vệ | `defense-prep` | Slide, câu hỏi hội đồng, luyện trả lời |

Sơ đồ mind-map 8 kỹ năng theo hành trình nghiên cứu:

```mermaid
flowchart LR
    K["🧠 8 Kỹ Năng AI"] --> A["Tổng quan tài liệu<br/>literature-review"]
    K --> B["Khung nghiên cứu<br/>research-framework"]
    K --> C["Phương pháp nghiên cứu<br/>methodology-design"]
    K --> D["Phân tích dữ liệu<br/>data-analysis"]
    K --> E["Viết học thuật<br/>academic-writing"]
    K --> F["Quản lý trích dẫn<br/>citation-manager"]
    K --> G["Phản biện nghiên cứu<br/>critical-review"]
    K --> H["Chuẩn bị bảo vệ<br/>defense-prep"]
```

### 🎚️ Học Theo Cấp Độ

| Cấp | Dành cho ai? | Mục tiêu |
|----|----|----|
| **Cấp 1** | Học viên mới | Biết mở repo, cài skill, dùng prompt mẫu |
| **Cấp 2** | Học viên đang làm đề cương | Biết chọn skill theo từng giai đoạn nghiên cứu |
| **Cấp 3** | Học viên đang viết luận án | Biết lưu tri thức, kiểm tra nguồn, rà lỗi |
| **Cấp 4** | Giảng viên hoặc trợ giảng | Biết nâng cấp skill và phát triển sub-skill |

Sơ đồ 4 cấp độ học từ thấp đến cao:

```mermaid
flowchart TD
    C1["Cấp 1 — Học viên mới<br/>Mở repo, cài skill, dùng prompt mẫu"] --> C2["Cấp 2 — Đang làm đề cương<br/>Chọn skill theo từng giai đoạn"]
    C2 --> C3["Cấp 3 — Đang viết luận án<br/>Lưu tri thức, kiểm tra nguồn, rà lỗi"]
    C3 --> C4["Cấp 4 — Giảng viên hoặc trợ giảng<br/>Nâng cấp skill và phát triển sub-skill"]
```

> 📖 Xem chi tiết trong thư mục `docs/`.

### ✅ Nguyên Tắc Quan Trọng

> 🚨 **Hãy ghi nhớ những nguyên tắc này ngay từ đầu:**
>
> - **Không** đưa dữ liệu cá nhân hoặc dữ liệu nhạy cảm vào AI khi chưa được phép.
> - **Không** dùng AI để tạo trích dẫn giả.
> - **Không** nộp nội dung mà bạn chưa đọc, chưa hiểu hoặc chưa kiểm tra.
> - Kết quả AI là **bản nháp có cấu trúc**, không thay thế giảng viên hướng dẫn.
> - Mọi nguồn học thuật quan trọng cần được kiểm tra lại bằng **DOI, trang tạp chí, thư viện trường** hoặc cơ sở dữ liệu học thuật.

### 📨 Cách Gửi Cho Học Viên

Nếu học viên chưa biết GitHub, hãy gửi hướng dẫn 6 bước sau:

1. Mở link repo.
2. Bấm **Code**.
3. Chọn **Download ZIP**.
4. Giải nén.
5. Mở `README.md`.
6. Làm theo thư mục `docs`.

---

## 3. 📘 Bắt Đầu Từ Đây (Chi Tiết)

Phần này giúp bạn hiểu **repo dùng để làm gì**, nên học theo **thứ tự nào**, và **khi nào** cần dùng từng skill.

### Repo này dành cho ai?

Repo phù hợp với:

- 🎓 Nghiên cứu sinh đang làm đề cương, luận án hoặc bài báo khoa học.
- 📗 Học viên cao học muốn làm quen với quy trình nghiên cứu học thuật.
- 👨‍🏫 Giảng viên muốn có bộ hướng dẫn chung để học viên thực hành với AI.
- 🆕 Người mới chưa rành kỹ thuật nhưng muốn cài bộ skill về máy.

### Bạn cần chuẩn bị gì?

Trước khi cài đặt, bạn nên có:

- 💻 Máy tính cá nhân.
- 🤖 Ứng dụng AI có hỗ trợ skill hoặc plugin theo hướng dẫn của giảng viên.
- 🐙 Tài khoản GitHub nếu muốn lưu, theo dõi hoặc cập nhật repo.
- 📝 Một đề tài nghiên cứu nháp, dù chưa hoàn chỉnh.

> 💡 Nếu bạn chưa có đề tài, vẫn có thể học theo ví dụ trong tài liệu.

### Học theo thứ tự nào?

| Giai đoạn | Tài liệu cần đọc | Skill nên dùng |
|----|----|----|
| Mới bắt đầu | [Bài 01 — Giới thiệu & Bắt đầu](01-gioi-thieu-va-bat-dau.md) | Chưa cần dùng skill |
| Hiểu cơ chế AI | [Bài 02 — Cài đặt & Hiểu AI Agent](02-cai-dat-va-hieu-ai-agent.md) | Chưa cần dùng skill |
| Cài đặt | [Bài 02 — Cài đặt & Hiểu AI Agent](02-cai-dat-va-hieu-ai-agent.md) | Chưa cần dùng skill |
| Lập kế hoạch nghiên cứu | [Bài 01 — Giới thiệu & Bắt đầu](01-gioi-thieu-va-bat-dau.md) | `research-framework` |
| Tìm tài liệu | [Bài 04 — Sổ tay 8 Skill](04-so-tay-su-dung-skill.md) | `literature-review` |
| Thiết kế nghiên cứu | [Bài 04 — Sổ tay 8 Skill](04-so-tay-su-dung-skill.md) | `methodology-design` |
| Phân tích dữ liệu | [Bài 04 — Sổ tay 8 Skill](04-so-tay-su-dung-skill.md) | `data-analysis` |
| Viết luận án | [Bài 04 — Sổ tay 8 Skill](04-so-tay-su-dung-skill.md) | `academic-writing` |
| Kiểm tra chuẩn luận án tiếng Việt | [Bài 09 — Tài liệu tham khảo](../C-tai-lieu-tham-khao/09-tai-lieu-tham-khao.md) | `academic-writing` |
| Chuẩn bị bảo vệ | [Bài 04 — Sổ tay 8 Skill](04-so-tay-su-dung-skill.md) | `defense-prep` |

### 🤔 Cách nghĩ đúng khi dùng skill

Bạn **không nên** hỏi AI theo kiểu quá chung chung như:

> ❌ Hãy làm luận án cho tôi.

Thay vào đó, hãy đưa **bối cảnh rõ ràng hơn**:

> ✅ Tôi đang làm đề tài về năng lực lãnh đạo số và hiệu quả đổi mới trong doanh nghiệp vừa và nhỏ tại Việt Nam. Hãy dùng skill `research-framework` để đề xuất khung lý thuyết, biến nghiên cứu và 5 giả thuyết có cơ sở học thuật.

### ✋ Quy Tắc 5 Dòng Khi Gửi Yêu Cầu

Mỗi lần nhờ AI hỗ trợ, bạn nên cung cấp **5 dòng** sau:

```mermaid
flowchart TD
    Start["✍️ Gửi yêu cầu cho AI"] --> L1["Dòng 1: Tôi đang làm giai đoạn nào của nghiên cứu?"]
    L1 --> L2["Dòng 2: Chủ đề hoặc câu hỏi nghiên cứu là gì?"]
    L2 --> L3["Dòng 3: Tôi đã có dữ liệu hoặc tài liệu gì?"]
    L3 --> L4["Dòng 4: Tôi muốn nhận kết quả ở dạng nào?"]
    L4 --> L5["Dòng 5: Có yêu cầu đặc biệt nào của trường, giảng viên hoặc tạp chí?"]
    L5 --> Good["🎯 AI hiểu đúng và trả kết quả hữu ích"]
```

Diễn giải 5 dòng:

1. Tôi đang làm **giai đoạn nào** của nghiên cứu?
2. **Chủ đề** hoặc câu hỏi nghiên cứu là gì?
3. Tôi đã có **dữ liệu hoặc tài liệu** gì?
4. Tôi muốn nhận **kết quả ở dạng nào**?
5. Có **yêu cầu đặc biệt** nào của trường, giảng viên hoặc tạp chí không?

**Mẫu nhanh** để bạn sao chép và dùng ngay:

> **Giai đoạn:** tổng quan tài liệu.
> **Chủ đề:** AI trong giáo dục đại học.
> **Dữ liệu hiện có:** 12 bài báo PDF và 1 danh sách DOI.
> **Kết quả mong muốn:** bảng tổng hợp tài liệu và 5 research gaps.
> **Yêu cầu:** viết bằng tiếng Việt, trích dẫn APA 7.

---

## 4. 🎓 Tổng Quan Khóa Học

Đây là giáo trình chính thức của **khóa học 4 buổi**, dành cho **học viên chưa rành kỹ thuật (non-tech)** muốn dùng hệ sinh thái công cụ AI để hỗ trợ nghiên cứu khoa học: tìm tài liệu, tổng quan tài liệu, phân tích dữ liệu, viết và trình bày.

> 👨‍🏫 Khóa học dạy theo hình thức **có giảng viên hướng dẫn trực tiếp**. Mỗi buổi gồm phần giảng viên làm mẫu (demo) và phần học viên tự thực hành.

### Khóa học này khác gì phần `docs`?

| Tài liệu | Vai trò |
|----|----|
| Thư mục `docs/A-huong-dan-bat-dau/` | Cẩm nang nền tảng: thuật ngữ, khái niệm agent, cách dùng từng skill. Đọc bất cứ lúc nào. |
| Thư mục `docs/B-bai-hoc-4-buoi/` (tài liệu này) | Lịch trình lớp học 4 buổi: làm gì, theo thứ tự nào, nộp gì. |
| Thư mục `du-lieu-mau/` | Dữ liệu giả lập để thực hành an toàn. |

> 📖 Trước buổi 1, học viên nên đọc nhanh [Bài 02 — Cài đặt & Hiểu AI Agent](02-cai-dat-va-hieu-ai-agent.md) và [Bài 03 — Thuật ngữ & Cách dùng Skill](03-thuat-ngu-va-cach-dung-skill.md).

### 🧰 Công cụ trung tâm

Khóa học lấy **VS Code + Claude Code** làm nơi làm việc chính, vì đây là môi trường để: chạy bộ skill nghiên cứu, kết nối thêm công cụ (như NotebookLM), phân tích dữ liệu và tự dựng ứng dụng.

**Claude Cowork** (bản desktop dễ dùng) được giới thiệu như công cụ bổ trợ cho thao tác hằng ngày.

> 🗺️ Bản đồ đầy đủ "công cụ nào cho việc nào" nằm trong `tai-lieu-mau/CHEAT_SHEET_HE_SINH_THAI.md`.

### 🎚️ Hai cấp độ học (Quan trọng)

Để **không ai bị bỏ lại**, mỗi buổi chia thành hai cấp độ:

| Cấp độ | Dành cho | Đặc điểm |
|----|----|----|
| **Cơ bản** | Mọi học viên | Thao tác qua giao diện, mô tả yêu cầu bằng lời, ít hoặc không gõ lệnh. |
| **Chuyên sâu** | Ai muốn đi sâu | Có gõ lệnh ở terminal, cài thêm repo, tùy biến nhiều hơn. |

> ✅ Học viên hoàn thành phần **Cơ bản** là đã đạt mục tiêu khóa học. Phần **Chuyên sâu** là phần mở rộng tự chọn.

### ⏰ Cần chuẩn bị trước khóa

Học viên cần làm xong phần chuẩn bị **trước buổi 1** (checklist ngắn) — xem [Bài 01 — Giới thiệu & Bắt đầu](01-gioi-thieu-va-bat-dau.md). Hướng dẫn cài đặt từng bước — VS Code + Claude Code, nạp skill, Git, Python — nằm trong [Bài 02 — Cài đặt & Hiểu AI Agent](02-cai-dat-va-hieu-ai-agent.md).

> ⚠️ Đây là bước **tốn thời gian nhất** nên cần làm sớm, tốt nhất có trợ giảng hỗ trợ.

### 🗓️ Lộ trình 4 buổi

| Buổi | Chủ đề | Công cụ chính | Sản phẩm cuối buổi |
|----|----|----|----|
| **1** | Hệ sinh thái công cụ AI | Perplexity, NotebookLM/Gemini, Claude Code, VS Code | Bản đồ công cụ + 1 research gap có kiểm chứng nguồn |
| **2** | Literature review, ebook & tự custom skill | Claude Code, VS Code, notebooklm-py | Outline tổng quan tài liệu + 1 chương ebook + 1 skill tự tạo |
| **3** | Phân tích dữ liệu & viết báo cáo | Claude Code, VS Code, humanizer | Báo cáo phân tích dữ liệu có khai báo AI |
| **4** | Hệ thống hóa & capstone portfolio | VS Code + Claude Code (vibe coding) | Trang web portfolio nghiên cứu chạy được |

### 🏁 Mục tiêu đầu ra của khóa

Kết thúc khóa, học viên có thể:

- ✅ Biết **dùng công cụ nào cho việc nào** trong cả hành trình nghiên cứu.
- ✅ Hiểu cơ chế **agent, skill, sub-skill, sub-agent** và file chỉ dẫn dự án.
- ✅ Tự chạy bộ skill nghiên cứu trong VS Code + Claude Code.
- ✅ Tổng quan tài liệu, phân tích dữ liệu và viết báo cáo có kiểm chứng nguồn.
- ✅ **Tự tạo một skill riêng** theo mục tiêu nghiên cứu của mình.
- ✅ Dựng được một sản phẩm số (trang portfolio) phục vụ công trình nghiên cứu.

### 🧭 Nguyên tắc xuyên suốt

> 🚨 **Những nguyên tắc áp dụng cho cả khóa học:**
>
> - AI tạo bản nháp; **học viên kiểm tra và chịu trách nhiệm** nội dung học thuật.
> - Luôn **kiểm tra nguồn** bằng DOI, trang tạp chí, cơ sở dữ liệu thật.
> - **Không tải dữ liệu cá nhân/nhạy cảm** lên công cụ AI khi chưa được phép.
> - **Khai báo việc dùng AI** theo quy định của trường và tạp chí.
> - Không dùng AI để tạo trích dẫn giả hoặc che giấu nguồn gốc nội dung.

---

## 5. 📦 Chuẩn Bị Trước Khóa

Đây là **checklist ngắn** để học viên chuẩn bị trước buổi 1.

> 🔧 Cần hướng dẫn cài đặt từng bước (VS Code + Claude Code, nạp skill, Git, Python/uv)? Xem [Bài 02 — Cài đặt & Hiểu AI Agent](02-cai-dat-va-hieu-ai-agent.md).

### Việc cần làm

1. Tải repo khóa học về máy.
2. Đọc `README.md` và [Bài 01 — Giới thiệu & Bắt đầu](01-gioi-thieu-va-bat-dau.md).
3. Đọc [Bài 02 — Cài đặt & Hiểu AI Agent](02-cai-dat-va-hieu-ai-agent.md) để hiểu khái niệm nền tảng.
4. Cài hoặc đăng nhập công cụ AI theo hướng dẫn của giảng viên.
5. Kiểm tra có thể mở thư mục `bo-skill/` và `du-lieu-mau/`.

### Sản phẩm cần có trước buổi 1

- 📸 Ảnh chụp màn hình đã mở được repo.
- 💡 Một đề tài hoặc ý tưởng nghiên cứu nháp.
- ✍️ Một câu hỏi 5 dòng theo mẫu trong [Bài 01 — Giới thiệu & Bắt đầu](01-gioi-thieu-va-bat-dau.md).

---

➡️ Tiếp theo: [02 - Cài đặt & Hiểu AI Agent](02-cai-dat-va-hieu-ai-agent.md)
