[⬅️ Bài 01](01-gioi-thieu-va-bat-dau.md)

# ⚙️ Bài 02 — Cài Đặt & Hiểu Về AI Agent

> **Mục tiêu bài này:** Dựng xong môi trường làm việc và nắm chắc các khái niệm nền tảng để bạn tự tin bắt đầu khóa học.

|  |  |
| --- | --- |
| **Chương trình** | Bộ kỹ năng AI cho nghiên cứu tiến sĩ |
| **Đối tượng** | Người mới, không cần biết tiếng Anh hay lập trình |
| **Nội dung** | Cài đặt môi trường · AI Agent và Sub-agent · Tiết kiệm token |
| **Phiên bản** | Cập nhật 15/06/2026 |

## 📚 Nội dung tài liệu

1. **Cài đặt môi trường** (hướng dẫn chi tiết)
2. **Hiểu về AI Agent và Sub-agent**
3. **Tải skill về máy hay cài trong Cowork?** Cách tiết kiệm token

---

# Phần 1 — Cài Đặt Môi Trường (Hướng Dẫn Chi Tiết)

Tài liệu này là bản chi tiết từng bước cho học viên muốn **tự cài** môi trường trước khóa. Nếu lớp được giảng viên cài trực tiếp, bạn chỉ cần xem [Bài 01](01-gioi-thieu-va-bat-dau.md). Đây là phần tốn thời gian nhất, nên hãy làm sớm và nhờ trợ giảng nếu vướng.

Bạn sẽ cài **4 thứ**, theo đúng thứ tự sau:

| Thứ tự | Cần cài | Mức độ |
| --- | --- | --- |
| 1️⃣ | Claude Code trong VS Code | **Bắt buộc** |
| 2️⃣ | Bộ skill nghiên cứu | **Bắt buộc** |
| 3️⃣ | Git | Cần cho buổi 2 và 3 |
| 4️⃣ | Python kèm `uv` | Cần cho buổi 2 — phần Chuyên sâu |

> 💡 **Giả định trước khi bắt đầu:** bạn đã có **gói Claude trả phí** (Pro hoặc Max), đã cài sẵn **VS Code**, và có **tài khoản Google + Perplexity**. Nếu chưa có VS Code, tải tại trang chính thức [code.visualstudio.com](https://code.visualstudio.com) rồi cài như phần mềm thông thường.

## 🗺️ Toàn cảnh các bước cài đặt

```mermaid
flowchart TD
    A["Mở VS Code"] --> B["Cài extension Claude Code (Anthropic)"]
    B --> C["Đăng nhập bằng tài khoản Claude Pro/Max"]
    C --> D["Nạp 8 skill từ bo-skill/ vào ~/.claude/skills/"]
    D --> E["Cài Git"]
    E --> F["Cài Python kèm uv"]
    F --> G["Kiểm tra lại tất cả bằng Bảng kiểm trước buổi 1"]
    G --> H["Sẵn sàng học"]
```

---

## 🟦 Phần 1.1: Cài Claude Code Trong VS Code (Bắt Buộc)

Claude Code là trợ lý AI chạy ngay trong VS Code. Nó chính là **"agent"** mà bạn sẽ giao việc trong suốt khóa học.

1. Mở **VS Code**.
2. Mở mục **Extensions**: bấm biểu tượng 4 ô vuông ở thanh bên trái, hoặc nhấn `Ctrl+Shift+X` (Windows) / `Cmd+Shift+X` (macOS).
3. Gõ tìm **Claude Code**.
4. Chọn extension chính thức của **Anthropic** rồi bấm **Install**.
5. Sau khi cài, tìm **biểu tượng Claude Code ở thanh bên trái VS Code (logo Claude/Anthropic)** để mở khung trò chuyện của Claude Code.
6. Lần đầu mở, Claude Code sẽ yêu cầu **đăng nhập**. Chọn đăng nhập bằng tài khoản **Claude Pro/Max** (không cần "API key"). Làm theo cửa sổ đăng nhập hiện ra.

> ✅ **Kiểm tra thành công:** mở khung Claude Code và gõ thử câu sau:
>
> *"Xin chào, hãy cho tôi biết bạn đang làm việc trong thư mục nào."*
>
> Nếu Claude trả lời được là đã chạy.

| Lỗi thường gặp | Cách xử lý |
| --- | --- |
| Không thấy biểu tượng Claude Code | Đóng và mở lại VS Code sau khi cài extension |
| Không đăng nhập được | Kiểm tra gói Claude còn hiệu lực; thử đăng nhập lại |
| Tìm thấy nhiều extension tên giống | Chọn đúng bản của nhà phát hành **Anthropic** |

---

## 🟩 Phần 1.2: Nạp Bộ Skill Nghiên Cứu (Bắt Buộc)

Trong Claude Code, skill được nhận diện khi nằm trong thư mục `~/.claude/skills/` (thư mục `.claude` nằm trong thư mục người dùng của bạn). Mỗi skill là một thư mục con chứa file `SKILL.md`.

### Cách làm đơn giản (Cơ bản)

Cách dễ nhất: **nhờ chính Claude Code chép giúp**. Mở repo khóa học trong VS Code (menu **File → Open Folder** rồi chọn thư mục repo đã tải), sau đó gõ:

> *"Hãy chép toàn bộ 8 thư mục skill trong thư mục `bo-skill/` của dự án này vào thư mục `~/.claude/skills/` giúp tôi. Nếu thư mục `~/.claude/skills` chưa có thì tạo mới. Sau đó liệt kê lại các skill đã chép."*

Claude Code sẽ tự thực hiện và báo lại. **Khởi động lại VS Code** để chắc chắn skill được nhận.

### Cách thủ công (nếu muốn tự làm)

1. Mở thư mục người dùng của bạn.
2. Tìm (hoặc tạo) thư mục `.claude`, bên trong tạo thư mục `skills`.
3. Chép cả 8 thư mục trong `bo-skill/` của repo vào `~/.claude/skills/`.

> ✅ **Kiểm tra thành công:** mở một dự án bất kỳ trong VS Code và gõ:
>
> *"Hãy dùng skill `literature-review` để lập kế hoạch tìm tài liệu cho đề tài 'AI trong giáo dục đại học'. Tôi cần từ khóa, chuỗi tìm kiếm và tiêu chí chọn bài."*
>
> Nếu Claude trả lời theo quy trình nhiều bước (xác định phạm vi, từ khóa, chuỗi tìm kiếm, tiêu chí chọn/loại) thì skill đã hoạt động.

> 📌 **Lưu ý:** ngoài cách trên, bộ skill còn có thể nạp vào **Claude.ai / Desktop** bằng file zip — đây chỉ là phương án bổ trợ cho thao tác nhẹ. Trong khóa học này ta dùng cách filesystem ở trên (chép `bo-skill/` vào `~/.claude/skills/`) vì làm việc trong VS Code.

---

## 🟧 Phần 1.3: Cài Git (Cần Cho Buổi 2 Và 3)

Git dùng để tải các repo công cụ (`notebooklm-py`, `humanizer`) về máy.

- **Windows:** tải **Git for Windows** tại [git-scm.com](https://git-scm.com), cài với tùy chọn mặc định.
- **macOS:** mở ứng dụng **Terminal** và gõ `git --version`. Nếu chưa có, máy sẽ tự hỏi cài "Command Line Tools" — bấm đồng ý.

> ✅ **Kiểm tra thành công:** mở Terminal (hoặc Terminal trong VS Code: menu **Terminal → New Terminal**) và gõ:

```bash
git --version
```

> Hiện ra một dòng số phiên bản là được.

---

## 🟪 Phần 1.4: Cài Python Kèm `uv` (Cần Cho Buổi 2 — Chuyên Sâu)

Phần này phục vụ việc cài `notebooklm-py` ở buổi 2. Nếu bạn chỉ theo phần Cơ bản, có thể để giảng viên/trợ giảng hỗ trợ phần này tại lớp.

Chúng ta dùng **`uv`** — một công cụ giúp cài phần mềm Python gọn gàng, tránh xung đột.

### Cài `uv`

Mở Terminal và chạy **đúng một dòng** theo hệ điều hành của bạn:

**macOS / Linux:**

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

**Windows (PowerShell):**

```powershell
winget install astral-sh.uv
```

Đóng và mở lại Terminal sau khi cài.

> ✅ **Kiểm tra thành công:**

```bash
uv --version
```

> Hiện số phiên bản là được. (Bạn chưa cần cài `notebooklm-py` ở bước này — việc đó làm ở buổi 2 theo `tai-lieu-mau/CAI_DAT_NOTEBOOKLM_PY.md`.)

---

## ☑️ Bảng Kiểm Trước Buổi 1

- [ ] Mở được khung Claude Code (biểu tượng Claude Code ở thanh bên trái VS Code) và đã đăng nhập.
- [ ] Gọi thử skill `literature-review` và Claude trả lời theo quy trình.
- [ ] Gõ `git --version` ra số phiên bản.
- [ ] Gõ `uv --version` ra số phiên bản (nếu theo phần Chuyên sâu).
- [ ] Đăng nhập được Perplexity và tài khoản Google (NotebookLM).

> Nếu còn mục chưa xong, mang theo máy đến lớp **sớm 15 phút** để trợ giảng hỗ trợ.

## 🔒 Lưu Ý An Toàn

- Không dán **khóa bí mật, mật khẩu, API key** vào khung trò chuyện.
- Không tải **dữ liệu cá nhân/nhạy cảm** lên công cụ AI khi chưa được phép.
- Khi thực hành, dùng **dữ liệu mẫu** trong `../du-lieu-mau`.

---

# Phần 2 — Hiểu Về AI Agent và Sub-agent

Phần này giải thích cho người mới, chưa rành kỹ thuật, hiểu rõ ba khái niệm quan trọng nhất khi dùng bộ kỹ năng này: **AI thường**, **AI Agent (trợ lý AI biết tự làm việc)** và **Sub-agent (trợ lý phụ)**. Đọc xong, bạn sẽ hiểu *vì sao* AI làm được nhiều bước, *tại sao* phải gọi đúng skill, và *điều gì* đang diễn ra phía sau khi bạn gửi một yêu cầu.

Bạn **không cần biết lập trình** để hiểu phần này. Chúng ta dùng hình ảnh đời thường.

## 1. Ba Mức: Từ AI Thường Đến AI Agent

Hãy tưởng tượng bạn cần một người giúp việc cho nghiên cứu.

| Mức | Giống như | AI làm được gì |
| --- | --- | --- |
| **AI thường (chatbot)** | Một người **chỉ biết trả lời miệng** | Bạn hỏi, nó đáp. Hỏi câu nào trả lời câu đó. |
| **AI Agent** | Một **trợ lý có tay chân và biết tự làm nhiều bước** | Bạn giao việc, nó tự lập kế hoạch, tự tìm tài liệu, tự đọc file, tự tạo bảng, tự kiểm tra rồi trả kết quả. |
| **AI Agent + nhiều Skill** | Trợ lý đó **được đào tạo nhiều nghề chuyên môn** | Khi gặp việc tìm tài liệu, nó "đeo mũ" chuyên gia tổng quan tài liệu; khi gặp việc phân tích số liệu, nó "đeo mũ" chuyên gia thống kê. |

**Điểm khác biệt cốt lõi:**

- AI thường chỉ **nói**.
- AI Agent vừa **nói vừa làm**: nó có thể dùng công cụ (tìm trên web, đọc file bạn tải lên, tính toán, tạo file Word/Excel), và làm **nhiều bước liên tiếp** cho tới khi xong việc.

Cả bộ kỹ năng trong repo này được thiết kế cho **chế độ Agent**, tức là bạn giao một việc tương đối lớn (ví dụ *"lập kế hoạch tổng quan tài liệu cho đề tài X"*) và AI tự đi qua nhiều bước để hoàn thành.

## 2. Công Cụ (Tools) Là Gì?

"Tay chân" của Agent chính là **công cụ (tools)**. Một số công cụ thường gặp:

| Công cụ | Agent dùng để |
| --- | --- |
| Tìm kiếm web (web search) | Tra cứu thông tin, tìm bài báo, kiểm tra dữ kiện |
| Đọc file (read) | Đọc file PDF, Word, CSV mà bạn tải lên |
| Tạo/sửa file (write) | Soạn file Word, bảng Excel, file ghi chú |
| Chạy tính toán (code) | Tính thống kê, vẽ biểu đồ, kiểm định giả thuyết |

> 💡 Bạn **không cần ra lệnh dùng công cụ nào** — Agent tự chọn. Việc của bạn là **mô tả rõ mục tiêu và đưa đủ nguyên liệu** (đề tài, dữ liệu, yêu cầu định dạng).

## 3. Skill (Kỹ Năng) Là Gì Và Vì Sao Cần?

**Skill = một gói chuyên môn** mà AI Agent nạp vào khi gặp đúng loại việc.

Hãy hình dung trợ lý của bạn có một **tủ hồ sơ nghề**. Mỗi ngăn là một quyển cẩm nang:

- Ngăn `literature-review`: cẩm nang "cách làm tổng quan tài liệu chuẩn".
- Ngăn `data-analysis`: cẩm nang "cách phân tích số liệu khảo sát".
- Ngăn `defense-prep`: cẩm nang "cách chuẩn bị bảo vệ luận án".

Khi bạn nói *"Hãy dùng skill `literature-review`..."*, trợ lý mở đúng ngăn đó, đọc cẩm nang, rồi làm theo quy trình chuyên nghiệp trong đó (các bước, checklist, chuẩn PRISMA, cách tìm research gap...). Nhờ vậy kết quả **bài bản và nhất quán**, chứ không trả lời tùy hứng.

Bộ này có **8 skill**, tương ứng 8 việc lớn trong hành trình nghiên cứu. Xem bảng đầy đủ trong `README` và cách gọi từng skill trong [Bài 04 — Sổ tay 8 Skill](04-so-tay-su-dung-skill.md).

> 📌 **Một điều quan trọng:** AI **tự nhận ra** nên dùng skill nào dựa trên phần mô tả (description) của skill. Nhưng khi mới học, bạn **nên gọi tên skill rõ ràng** trong câu yêu cầu để chắc chắn AI đi đúng quy trình.

### Sơ đồ: Quan hệ "AI Agent ↔ Skill ↔ Sub-agent"

```mermaid
flowchart TD
    U["Bạn (người dùng)"] --> A["AI Agent chính (Claude)"]
    A --> S["Tủ skill (8 cẩm nang chuyên môn)"]
    S --> S1["literature-review"]
    S --> S2["data-analysis"]
    S --> S3["defense-prep"]
    A --> T["Công cụ: web, đọc file, tạo file, tính toán"]
    A --> SA["Thuê các Sub-agent (trợ lý phụ) làm song song"]
    SA --> R["Báo cáo tóm tắt trả về cho Agent chính"]
    R --> A
    A --> KQ["Kết quả cuối cùng trả cho bạn"]
```

## 3b. File Chỉ Dẫn Dự Án (CLAUDE.md / AGENTS.md)

Ngoài skill, agent còn đọc một loại file đặc biệt: **file chỉ dẫn dự án**. Hãy hình dung đây là "tờ dặn dò" bạn dán lên bàn làm việc để trợ lý nào vào cũng đọc trước.

| File | Dành cho công cụ | Vai trò |
| --- | --- | --- |
| `CLAUDE.md` | Claude Code, Claude Cowork | Ghi bối cảnh, quy ước, điều cần luôn nhớ cho cả dự án |
| `AGENTS.md` | Codex | Tương tự `CLAUDE.md`, nhưng cho công cụ Codex |
| `SKILL.md` | Mọi công cụ hỗ trợ skill | Định nghĩa **một kỹ năng** cụ thể (có dòng `name` và `description`) |

**Phân biệt nhanh:**

- **File chỉ dẫn (`CLAUDE.md` / `AGENTS.md`)** nói về *cả dự án*: "đề tài của tôi là gì, viết bằng tiếng Việt, trích dẫn APA 7, luôn kiểm tra nguồn...". Agent đọc nó cho **mọi** việc trong dự án.
- **`SKILL.md`** nói về *một kỹ năng*: "cách làm tổng quan tài liệu". Agent chỉ đọc khi gặp đúng việc đó.

Ví dụ một `CLAUDE.md` đơn giản cho luận án:

```markdown
# Dự án luận án của tôi
- Đề tài: năng lực lãnh đạo số và hiệu quả đổi mới trong DNNVV Việt Nam.
- Luôn viết tiếng Việt học thuật, trích dẫn APA 7.
- Luôn kiểm tra nguồn bằng DOI; không bịa trích dẫn.
- Khi phân tích dữ liệu, giải thích từng bước cho người không chuyên thống kê.
```

## 4. Sub-Agent (Trợ Lý Phụ) Là Gì?

Đây là phần học viên hay thấy khó hiểu nhất, nên ta đi từ hình ảnh quen thuộc.

Hãy tưởng tượng bạn giao cho **một trưởng nhóm** việc lớn: *"Tổng hợp 30 bài báo về AI trong giáo dục."* Nếu một mình làm tuần tự sẽ rất lâu. Trưởng nhóm thông minh sẽ **chia việc cho nhiều trợ lý phụ làm song song**:

```mermaid
flowchart TD
    AC["AGENT CHÍNH (trưởng nhóm): nhận việc, chia nhỏ, tổng hợp"]
    AC -->|"giao việc song song"| S1["Sub-agent 1: đọc bài 1-10"]
    AC -->|"giao việc song song"| S2["Sub-agent 2: đọc bài 11-20"]
    AC -->|"giao việc song song"| S3["Sub-agent 3: đọc bài 21-30"]
    S1 -->|"trả tóm tắt"| G["AGENT CHÍNH gộp thành một bảng tổng hợp duy nhất"]
    S2 -->|"trả tóm tắt"| G
    S3 -->|"trả tóm tắt"| G
    G --> KQ["Kết quả cuối cùng cho bạn"]
```

**Sub-agent = trợ lý phụ** mà Agent chính "thuê" để làm một phần việc, thường là để:

- **Làm song song** cho nhanh (mỗi trợ lý phụ lo một phần).
- **Tập trung một việc nhỏ** nên ít sai sót.
- **Giữ đầu óc Agent chính gọn gàng**: trợ lý phụ đọc 10 bài báo dài, nhưng chỉ gửi về bản tóm tắt ngắn, nên Agent chính không bị "quá tải".

Mỗi sub-agent xong việc sẽ **báo cáo lại** cho Agent chính. Agent chính **gộp** các báo cáo thành kết quả cuối cùng cho bạn.

## 5. Sub-Agent Khác Gì Sub-Skill?

Hai từ này nghe giống nhau nhưng **KHÁC nhau**:

| Khái niệm | Là gì | Ví dụ |
| --- | --- | --- |
| **Sub-skill** | Một *bước nhỏ* nằm trong một skill lớn (chia theo công việc) | Trong `literature-review`: bước "tạo từ khóa", bước "lập ma trận tài liệu" |
| **Sub-agent** | Một *trợ lý phụ* được giao làm một phần việc (chia theo người làm) | Một trợ lý phụ chuyên đọc và tóm tắt 10 bài báo |

> 📌 Nói gọn: **sub-skill là "việc gì", sub-agent là "ai làm việc đó".** Bản đồ sub-skill chi tiết cho 8 skill thuộc phần nâng cao (tự chọn).

## 6. Trên Claude Code Bạn Sẽ Thấy Gì?

Khóa học này dùng **Claude Code chạy trong VS Code** làm môi trường chính. Với người dùng thông thường, trải nghiệm thực tế là:

- Bạn trò chuyện với **một Agent chính** (chính là Claude Code) ngay trong khung trò chuyện của VS Code.
- Bạn **nạp 8 skill** bằng cách chép các thư mục trong `bo-skill/` vào `~/.claude/skills/` (xem phần Cài đặt môi trường ở đầu bài này). Sau đó Claude Code tự dùng skill phù hợp khi bạn yêu cầu.
- Khi gặp việc lớn, Claude Code có thể tự chia nhỏ và xử lý nhiều bước. Bạn sẽ thấy nó "suy nghĩ", tìm web, đọc file bạn tải lên, rồi tạo kết quả.

> 💡 **Claude Cowork / Claude Desktop / Claude.ai** chỉ là phương án bổ trợ cho các thao tác nhẹ (việc nhanh, không cần file trên máy); khóa học không dùng chúng làm môi trường chính.

> 💡 Cơ chế **nhiều sub-agent chạy song song** hiển thị rõ nhất khi dùng **Claude Code trong VS Code**. Học viên mới **không cần** tự dựng sub-agent; chỉ cần hiểu khái niệm để biết AI đang làm gì phía sau. Đây là phần nâng cao (tự chọn).

## 7. Một Vòng Làm Việc Điển Hình (Đọc Để Hình Dung)

Giả sử bạn gõ:

> *"Hãy dùng skill `literature-review` để lập kế hoạch tổng quan tài liệu cho đề tài 'AI trong giáo dục đại học'. Tôi cần từ khóa, chuỗi tìm kiếm và tiêu chí chọn bài."*

Phía sau, Agent thường đi qua các bước:

1. **Hiểu yêu cầu** và nhận ra cần dùng skill `literature-review`.
2. **Mở skill**, đọc quy trình 6 bước trong cẩm nang.
3. **Làm theo từng bước**: xác định phạm vi, tạo từ khóa, viết chuỗi tìm kiếm, đề xuất cơ sở dữ liệu, lập tiêu chí chọn/loại.
4. **Tự kiểm tra** bằng checklist chất lượng trong skill.
5. **Trả kết quả** có cấu trúc cho bạn (bảng, danh sách, dàn ý).

> ⚠️ Bạn nhận được một bản nháp bài bản — nhưng **vẫn phải tự đọc, kiểm tra và chỉnh sửa** trước khi dùng. AI là trợ lý, không thay thế bạn.

## 8. Những Hiểu Lầm Thường Gặp

| Hiểu lầm | Sự thật |
| --- | --- |
| "Agent tự làm hết, mình khỏi cần hiểu" | Agent làm bản nháp; bạn phải kiểm tra nguồn, số liệu, lập luận. |
| "Phải biết lập trình mới dùng được" | Không. Bạn chỉ cần mô tả rõ yêu cầu bằng tiếng Việt. |
| "Gọi nhiều skill cùng lúc sẽ tốt hơn" | Nên đi từng giai đoạn, gọi đúng một skill cho đúng việc. |
| "Sub-agent là tính năng mình phải bật" | Không. Agent tự quyết định khi cần; bạn không phải cấu hình gì. |
| "AI có sẵn bài báo thật trong đầu" | AI có thể bịa nguồn. Luôn kiểm tra DOI và trang tạp chí thật. |

## 9. Ghi Nhớ Nhanh

- **Agent** = trợ lý biết *tự làm nhiều bước* và *dùng công cụ*, không chỉ trả lời.
- **Skill** = gói chuyên môn; gọi đúng skill để có quy trình bài bản.
- **Sub-agent** = trợ lý phụ giúp Agent chính chia việc, làm song song cho nhanh.
- **Bạn là người quyết định cuối cùng**: AI làm nháp, bạn kiểm tra và chịu trách nhiệm về nội dung học thuật.

---

# Phần 3 — Tải Skill Về Máy Hay Cài Trong Cowork? Cách Tiết Kiệm Token

Học viên dùng gói **Claude Pro** thường lo "hết token nhanh". Phần này giúp bạn chọn cách cài đặt và làm việc sao cho một tài khoản Pro đủ dùng cho cả khóa.

> 🔑 **Điểm cốt lõi:** token tốn nhiều hay ít **không phụ thuộc skill được lưu ở đâu**, mà phụ thuộc **cách bạn chạy từng phiên làm việc**.

## Tải Bộ Skill Về Máy Hay Cài Trong Claude Cowork?

**Khuyến nghị:** tải bộ skill về máy và dùng qua **Claude Code trong VS Code** làm cách chính. Khi làm trên máy, bạn xử lý theo từng file, lưu kết quả ra đĩa, và mở một cuộc trò chuyện ngắn riêng cho mỗi việc — nhờ vậy Claude chỉ đọc đúng file cần, không phải "nuốt" cả tập tài liệu.

Claude Cowork rất tiện cho người không rành kỹ thuật vì truy cập thẳng vào thư mục, nhưng một phiên Cowork kéo dài sẽ tích lũy ngữ cảnh và tốn token nhanh hơn. Nếu dùng Cowork, hãy **mở phiên mới cho mỗi việc**.

> 💡 Cả hai cách dùng chung một bộ file skill, nên bạn **không phải chọn một bỏ một**.

| Cách dùng | Hợp với ai | Lưu ý token |
| --- | --- | --- |
| **Tải về máy + Claude Code (VS Code)** | Ai muốn tiết kiệm token, làm có cấu trúc | Tốt nhất: làm theo file, phiên ngắn |
| **Claude Cowork** | Người không rành kỹ thuật, cần truy cập thư mục nhanh | Mở phiên mới cho mỗi việc, đừng để một phiên quá dài |
| **Claude.ai (tải skill lên chat)** | Việc nhanh, không cần file trên máy | Đừng dán tài liệu dài vào khung chat |

## Vì Sao Cài Đủ 8 Skill Vẫn Không Tốn Token

Skill được nạp theo cơ chế **"tiết lộ dần"**. Lúc bình thường, chỉ phần **mô tả ngắn** của mỗi skill nằm trong bộ nhớ làm việc của AI; **toàn bộ nội dung chi tiết của một skill chỉ được nạp khi skill đó được gọi**.

> ✅ **Kết quả:** cứ cài đủ cả 8 skill, không lo tốn. Token chỉ thực sự bị tiêu khi bạn trò chuyện, **không phải** vì bạn cài nhiều skill.

## Quy Tắc Số Một Để Tiết Kiệm Token

> 🏆 **Một nhiệm vụ = một cuộc trò chuyện mới.** Xong một việc thì mở chat mới cho việc tiếp theo.

```mermaid
flowchart LR
    V1["Việc 1: lập kế hoạch tổng quan"] --> C1["Chat mới #1 (xong thì đóng)"]
    V2["Việc 2: phân tích số liệu"] --> C2["Chat mới #2 (xong thì đóng)"]
    V3["Việc 3: chuẩn bị bảo vệ"] --> C3["Chat mới #3 (xong thì đóng)"]
    C1 --> RE["Mỗi phiên ngắn = ít token = tài khoản Pro bền"]
    C2 --> RE
    C3 --> RE
```

> ⚠️ **Quan trọng:** thủ phạm số một làm hết token là **thread trò chuyện quá dài**. Mỗi lần bạn gửi một tin, hệ thống gửi lại **toàn bộ lịch sử** của cuộc trò chuyện đó để AI "nhớ". Thread càng dài, mỗi câu hỏi càng đắt. Tách việc ra nhiều phiên ngắn sẽ rẻ hơn nhiều so với một phiên khổng lồ.

> 📖 Phần *"Dùng AI tiết kiệm token"* trong tài liệu **03 - Thuật ngữ, Cách dùng Skill & Hỏi đáp** trình bày đầy đủ cách phân vai công cụ và **7 thói quen** cụ thể.

---

➡️ Tiếp theo: [03 - Thuật ngữ & Cách dùng Skill](03-thuat-ngu-va-cach-dung-skill.md)
