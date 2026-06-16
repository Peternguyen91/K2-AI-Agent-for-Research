[⬅️ Bài 02](02-cai-dat-va-hieu-ai-agent.md)

# 📖 Bài 03 — Thuật Ngữ, Cách Dùng Skill & Hỏi Đáp

> Đây là trang **tra cứu nhanh** khi bạn thực hành. Dành cho người mới, **không cần biết tiếng Anh hay lập trình**.

Trong bài này có 4 phần chính:

1. **Thuật ngữ cơ bản** — hiểu nhanh các từ hay gặp.
2. **Cách dùng từng skill** — chọn đúng skill và viết câu hỏi đủ rõ.
3. **Câu hỏi thường gặp** — gỡ rối những tình huống quen thuộc.
4. **Dùng AI tiết kiệm token** — kết hợp nhiều công cụ để dùng được lâu hơn.

---

## 1. Thuật ngữ cơ bản

Phần này giải thích các thuật ngữ thường gặp bằng tiếng Việt dễ hiểu. Học viên mới nên đọc trước khi cài đặt hoặc dùng bộ kỹ năng AI.

### 1.1. Thuật ngữ về AI

| Thuật ngữ | Giải thích dễ hiểu |
|---|---|
| **AI** | Trí tuệ nhân tạo — công cụ hỗ trợ xử lý ngôn ngữ và thông tin. |
| **AI thường (chatbot)** | AI chỉ trả lời câu hỏi, hỏi gì đáp nấy, không tự làm nhiều bước. |
| **AI Agent (trợ lý AI)** | AI biết **tự lập kế hoạch, dùng công cụ và làm nhiều bước** để hoàn thành một việc lớn. |
| **Sub-agent (trợ lý phụ)** | Trợ lý phụ mà Agent chính "thuê" để làm một phần việc, thường làm song song cho nhanh. |
| **Công cụ (tools)** | "Tay chân" của Agent: tìm web, đọc file, tạo file, tính toán. |
| **Skill (kỹ năng)** | Gói chuyên môn AI nạp khi gặp đúng việc, ví dụ tìm tài liệu hoặc phân tích dữ liệu. |
| **Sub-skill** | Một bước nhỏ nằm bên trong một skill lớn. |
| **MCP** | "Đầu nối" giúp AI kết nối thêm công cụ hoặc nguồn dữ liệu bên ngoài. |
| **Project (dự án)** | Không gian lưu tài liệu và bối cảnh riêng cho một đề tài trên Claude. |
| **Prompt** | Câu yêu cầu hoặc hướng dẫn mình gửi cho AI. |
| **Ngữ cảnh (context)** | Toàn bộ thông tin AI đang "nhớ" trong cuộc trò chuyện. |
| **Kết quả đầu ra (output)** | Kết quả AI trả về. |
| **Input** | Thông tin mình đưa vào cho AI. |
| **Workflow** | Quy trình làm việc từng bước. |
| **Template** | Mẫu có sẵn để điền thông tin. |

> 💡 **Muốn hiểu sâu hơn** ba khái niệm Agent, Skill và Sub-agent? Đọc thêm [Bài 02 — Cài đặt & Hiểu AI Agent](02-cai-dat-va-hieu-ai-agent.md).

### 1.2. Thuật ngữ về Repo (kho mã trên GitHub)

| Thuật ngữ | Giải thích dễ hiểu |
|---|---|
| **Repo** | Một thư mục dự án được lưu và chia sẻ trên GitHub. |
| **GitHub** | Trang web để lưu, chia sẻ và cập nhật repo. |
| **Download ZIP** | Tải toàn bộ repo về máy dưới dạng file nén. |
| **Commit** | Một lần lưu thay đổi trong repo. |
| **README** | Trang hướng dẫn đầu tiên nên đọc. |
| **Thư mục** | Nơi chứa nhiều file liên quan. |
| **File Markdown** | File văn bản hướng dẫn, thường có đuôi `.md`. |

### 1.3. Thuật ngữ về nghiên cứu

| Thuật ngữ | Giải thích dễ hiểu |
|---|---|
| **Đề tài nghiên cứu** | Vấn đề mình muốn nghiên cứu. |
| **Câu hỏi nghiên cứu** | Câu hỏi chính mà nghiên cứu cần trả lời. |
| **Mục tiêu nghiên cứu** | Việc nghiên cứu muốn đạt được. |
| **Tổng quan tài liệu** | Việc tìm và tổng hợp các nghiên cứu trước. |
| **Khung lý thuyết** | Nền tảng lý thuyết giải thích mô hình nghiên cứu. |
| **Biến nghiên cứu** | Yếu tố được quan sát, đo lường hoặc phân tích. |
| **Giả thuyết** | Dự đoán có căn cứ về quan hệ giữa các biến. |
| **Phương pháp nghiên cứu** | Cách thu thập và phân tích dữ liệu. |
| **Trích dẫn** | Cách ghi nguồn cho ý tưởng, dữ liệu hoặc tài liệu tham khảo. |
| **Bảo vệ luận án** | Buổi trình bày và trả lời câu hỏi trước hội đồng. |

### 1.4. Cách gọi một skill

Mẫu đơn giản để bắt đầu:

> Hãy dùng skill **[tên skill]**.
>
> Tôi đang ở giai đoạn: **[nêu giai đoạn]**.
>
> Đề tài của tôi là: **[nêu đề tài]**.
>
> Tôi đã có: **[nêu tài liệu hoặc dữ liệu]**.
>
> Tôi cần kết quả dạng: **[bảng, dàn ý, đoạn văn, checklist]**.
>
> Hãy giải thích từng bước bằng tiếng Việt dễ hiểu.

**Ví dụ thực tế:**

> Hãy dùng skill **literature-review**.
>
> Tôi đang ở giai đoạn tìm tài liệu.
>
> Đề tài của tôi là AI trong giáo dục đại học.
>
> Tôi chưa có danh sách bài báo.
>
> Tôi cần từ khóa tìm kiếm, chuỗi tìm kiếm và tiêu chí chọn tài liệu.
>
> Hãy giải thích từng bước bằng tiếng Việt dễ hiểu.

---

## 2. Cách dùng từng skill

Phần này giúp bạn **chọn đúng skill** và **viết câu hỏi đủ rõ** để nhận kết quả dùng được ngay.

### 🧭 Khi gặp việc X thì gọi skill nào?

```mermaid
flowchart TD
    A["Bạn đang ở giai đoạn nào?"] --> B["Chọn lý thuyết, mô hình, giả thuyết"]
    A --> C["Tìm và tổng hợp bài báo"]
    A --> D["Thiết kế phương pháp, bảng hỏi, chọn mẫu"]
    A --> E["Xử lý và phân tích dữ liệu"]
    A --> F["Viết và chỉnh văn phong"]
    A --> G["Phản biện hoặc đánh giá đề cương"]
    A --> H["Xử lý trích dẫn, tài liệu tham khảo"]
    A --> I["Chuẩn bị bảo vệ"]

    B --> B1["Skill: research-framework"]
    C --> C1["Skill: literature-review"]
    D --> D1["Skill: methodology-design"]
    E --> E1["Skill: data-analysis"]
    F --> F1["Skill: academic-writing"]
    G --> G1["Skill: critical-review"]
    H --> H1["Skill: citation-manager"]
    I --> I1["Skill: defense-prep"]
```

### Mẫu câu hỏi chung

Bạn có thể dùng mẫu sau cho hầu hết tình huống:

> Hãy dùng skill **[tên skill]**.
>
> Bối cảnh: **[mô tả đề tài hoặc vấn đề]**.
>
> Tôi đã có: **[dữ liệu, tài liệu, bản nháp hoặc ý tưởng]**.
>
> Tôi cần: **[kết quả mong muốn]**.
>
> Yêu cầu định dạng: **[bảng, dàn ý, đoạn văn, checklist, file Word nếu có]**.
>
> Ngôn ngữ: tiếng Việt, giải thích từng bước cho người mới.

### `research-framework`

**Dùng khi bạn cần:**

- Chọn lý thuyết nền.
- Xây mô hình nghiên cứu.
- Định nghĩa biến.
- Viết giả thuyết.

**Câu hỏi mẫu:**

> Hãy dùng skill **research-framework**.
>
> Bối cảnh: tôi nghiên cứu tác động của năng lực số đến hiệu quả đổi mới trong doanh nghiệp nhỏ và vừa tại Việt Nam.
>
> Tôi cần: đề xuất lý thuyết nền, biến nghiên cứu, mô hình nghiên cứu và 5 giả thuyết.
>
> Yêu cầu: giải thích vì sao chọn từng biến và từng giả thuyết.

### `literature-review`

**Dùng khi bạn cần:**

- Tìm bài báo.
- Lập chiến lược tìm kiếm.
- Tổng hợp tài liệu.
- Tìm khoảng trống nghiên cứu.

**Câu hỏi mẫu:**

> Hãy dùng skill **literature-review**.
>
> Chủ đề: AI trong giáo dục đại học.
>
> Tôi cần: từ khóa tìm kiếm, chuỗi tìm kiếm, tiêu chí chọn và loại tài liệu, và mẫu bảng tổng hợp 20 bài báo.
>
> Yêu cầu: ưu tiên tài liệu từ 2020 đến nay.

### `methodology-design`

**Dùng khi bạn cần:**

- Chọn phương pháp nghiên cứu.
- Thiết kế bảng hỏi hoặc phỏng vấn.
- Chọn mẫu.
- Viết chương phương pháp.

**Câu hỏi mẫu:**

> Hãy dùng skill **methodology-design**.
>
> Tôi muốn nghiên cứu định lượng về năng lực lãnh đạo số và hiệu quả đổi mới.
>
> Đối tượng khảo sát là quản lý cấp trung trong doanh nghiệp nhỏ và vừa.
>
> Hãy đề xuất thiết kế nghiên cứu, cách chọn mẫu, kích thước mẫu, thang đo và kế hoạch phân tích dữ liệu.

### `data-analysis`

**Dùng khi bạn cần:**

- Lập kế hoạch phân tích dữ liệu.
- Kiểm tra độ tin cậy thang đo.
- Kiểm định giả thuyết.
- Diễn giải bảng kết quả.

**Câu hỏi mẫu:**

> Hãy dùng skill **data-analysis**.
>
> Tôi có dữ liệu khảo sát 320 mẫu với các biến: năng lực lãnh đạo số, chia sẻ tri thức và hiệu quả đổi mới.
>
> Tôi muốn kiểm định mô hình trung gian.
>
> Hãy đề xuất quy trình phân tích và bảng kết quả cần báo cáo.

### `academic-writing`

**Dùng khi bạn cần:**

- Viết đoạn văn học thuật.
- Chỉnh văn phong.
- Viết abstract, introduction, discussion hoặc conclusion.
- Tránh nói quá kết quả.

**Câu hỏi mẫu:**

> Hãy dùng skill **academic-writing**.
>
> Tôi có đoạn văn sau trong phần thảo luận. Hãy chỉnh lại theo văn phong học thuật, giữ ý chính, làm rõ logic và kiểm tra cách dùng từ về quan hệ nhân quả.
>
> [Dán đoạn văn tại đây]

### `critical-review`

**Dùng khi bạn cần:**

- Phản biện bài báo.
- Đánh giá đề cương.
- Tìm điểm yếu trong mô hình hoặc phương pháp.
- Trả lời phản biện.

**Câu hỏi mẫu:**

> Hãy dùng skill **critical-review**.
>
> Tôi có đề cương nghiên cứu sau. Hãy đánh giá theo 6 tiêu chí: đóng góp, lý thuyết, phương pháp, phân tích dữ liệu, diễn giải và trình bày.
>
> Hãy chỉ ra điểm mạnh, điểm yếu và đề xuất chỉnh sửa.
>
> [Dán tóm tắt đề cương tại đây]

### `citation-manager`

**Dùng khi bạn cần:**

- Tạo trích dẫn.
- Chuẩn hóa tài liệu tham khảo.
- Kiểm tra thiếu DOI.
- Đổi giữa các chuẩn trích dẫn.

**Câu hỏi mẫu:**

> Hãy dùng skill **citation-manager**.
>
> Hãy định dạng danh sách tài liệu sau theo APA 7, kiểm tra thông tin còn thiếu và đánh dấu tài liệu nào cần bổ sung DOI.
>
> [Dán danh sách tài liệu tại đây]

### `defense-prep`

**Dùng khi bạn cần:**

- Chuẩn bị slide bảo vệ.
- Dự đoán câu hỏi hội đồng.
- Luyện trả lời.
- Chuẩn bị câu hỏi về việc dùng AI trong nghiên cứu.

**Câu hỏi mẫu:**

> Hãy dùng skill **defense-prep**.
>
> Tôi chuẩn bị bảo vệ đề cương trong 20 phút. Đề tài là AI trong giáo dục đại học.
>
> Hãy đề xuất cấu trúc 15 slide, 15 câu hỏi hội đồng có thể hỏi và cách trả lời ngắn gọn cho 5 câu khó nhất.

### ⚠️ Những lỗi hay gặp khi viết câu hỏi

| Câu hỏi chưa tốt | Vì sao chưa tốt | Cách sửa |
|---|---|---|
| *"Làm giúp tôi chương 2"* | Quá rộng, thiếu đề tài | Nêu đề tài, lý thuyết, biến, yêu cầu độ dài |
| *"Tìm tài liệu cho tôi"* | Thiếu phạm vi | Nêu chủ đề, năm, ngành, cơ sở dữ liệu |
| *"Phân tích dữ liệu này"* | Thiếu mục tiêu | Nêu biến, giả thuyết, phần mềm hoặc phương pháp |
| *"Viết cho hay hơn"* | Không rõ tiêu chí | Nêu cần rõ hơn, học thuật hơn, ngắn hơn hay logic hơn |

---

## 3. Câu hỏi thường gặp

### ❓ Tôi không biết dùng skill nào?

Hãy bắt đầu bằng câu hỏi:

> Tôi đang ở giai đoạn **[mô tả]**. Hãy giúp tôi chọn skill phù hợp trong bộ skill nghiên cứu tiến sĩ và giải thích lý do.

Gợi ý nhanh:

- Đang làm **mô hình hoặc giả thuyết** → chọn `research-framework`.
- Đang **tìm bài báo** → chọn `literature-review`.
- Đang **viết phương pháp** → chọn `methodology-design`.
- Đang **xử lý dữ liệu** → chọn `data-analysis`.
- Đang **viết hoặc chỉnh văn** → chọn `academic-writing`.

### ❓ Skill không hoạt động sau khi cài?

Hãy kiểm tra theo thứ tự:

1. Bạn đã sao chép đúng thư mục `bo-skill` chưa?
2. Mỗi skill có file `SKILL.md` bên trong chưa?
3. Bạn đã khởi động lại ứng dụng AI chưa?
4. Bạn có nhắc tên skill trong câu hỏi chưa?

> 💡 **Câu kiểm tra nhanh:** *"Hãy dùng skill research-framework để giải thích skill này hỗ trợ việc gì."*

### ❓ AI trả lời quá chung chung?

Thường là do đầu vào chưa đủ rõ. Hãy bổ sung:

- Chủ đề nghiên cứu.
- Đối tượng nghiên cứu.
- Bối cảnh nghiên cứu.
- Dạng kết quả mong muốn.
- Yêu cầu của giảng viên hoặc tạp chí.

### ❓ Có được dùng AI để viết luận án không?

**Bạn có thể dùng AI để hỗ trợ:**

- Lập dàn ý.
- Gợi ý cách tìm tài liệu.
- Chỉnh ngữ pháp và văn phong.
- Tạo bảng kiểm tra.
- Chuẩn bị câu hỏi phản biện.

**Bạn không nên dùng AI để:**

- Tạo dữ liệu giả.
- Tạo trích dẫn giả.
- Viết thay toàn bộ phần phân tích mà bạn không hiểu.
- Đưa thông tin cá nhân hoặc dữ liệu nhạy cảm lên hệ thống không được phép.

> ⚠️ Luôn tuân thủ quy định của trường và giảng viên hướng dẫn.

### ❓ Làm sao biết trích dẫn có thật?

**Không tin ngay** trích dẫn do AI đưa ra. Hãy kiểm tra bằng:

- DOI.
- Trang tạp chí.
- Google Scholar.
- Scopus hoặc Web of Science nếu trường có quyền truy cập.
- Thư viện của trường.

> ⚠️ Nếu không tìm được nguồn thật, **không dùng** trích dẫn đó.

### ❓ Tôi có cần biết lập trình không?

Không bắt buộc. Học viên non-tech vẫn có thể:

- Tải repo bằng file nén.
- Sao chép thư mục skill.
- Dùng câu hỏi mẫu.
- Nhờ AI giải thích từng bước.

Nếu cần phân tích dữ liệu bằng phần mềm chuyên sâu, bạn có thể nhờ AI tạo kế hoạch phân tích, nhưng vẫn nên hỏi giảng viên hoặc người có chuyên môn thống kê để kiểm tra.

### ❓ Có nên sửa file `SKILL.md` không?

Học viên mới **không nên sửa trực tiếp**. Nếu muốn cải tiến, hãy:

1. Ghi lại vấn đề gặp phải.
2. Đề xuất câu chữ cần thêm hoặc sửa.
3. Gửi cho giảng viên hoặc người quản lý repo.

Người quản lý repo sẽ cập nhật bản chính để cả lớp dùng thống nhất.

### ❓ Làm sao cập nhật phiên bản mới?

**Nếu tải bằng file nén:**

1. Tải lại file ZIP mới từ GitHub.
2. Giải nén.
3. Sao chép lại thư mục `bo-skill`.
4. Dán đè vào thư mục skill của ứng dụng.
5. Khởi động lại ứng dụng.

**Nếu dùng GitHub Desktop:**

1. Mở GitHub Desktop.
2. Chọn repo.
3. Bấm **Fetch origin**.
4. Bấm **Pull origin** nếu có cập nhật.
5. Sao chép lại thư mục `bo-skill` vào ứng dụng nếu cần.

---

## 4. Dùng AI tiết kiệm token (kết hợp công cụ)

Học viên dùng gói **Claude Pro** thường hết token khá nhanh. Cách tiết kiệm tốt nhất là **đẩy việc nặng sang công cụ khác** và **giữ mỗi phiên trò chuyện thật ngắn, đúng việc**.

### 4.1. Phân vai công cụ để tiết kiệm token

Mỗi công cụ tính vào một "túi" quota khác nhau. Hãy dồn việc **đọc** và **tìm kiếm nặng** sang các túi miễn phí hoặc riêng, để dành quota Claude Pro cho phần "làm".

| Việc | Dùng công cụ | Token tính vào đâu |
|---|---|---|
| Tìm nguồn, kiểm chứng thông tin trên web | **Perplexity** | Quota Perplexity (riêng) |
| Hỏi — đáp trên PDF / tài liệu dài của mình | **NotebookLM** | Miễn phí (tài khoản Google) |
| Chạy skill, sàng lọc, viết, phân tích file | **Claude Code / Cowork** | Quota Claude Pro |
| Nơi ngồi làm, lưu và xem file | **VS Code** | Không tốn token |

> ⚠️ **Quan trọng:** việc tốn token nhất là **dán một file PDF dài vào khung chat của Claude**. Thay vào đó, đưa PDF vào NotebookLM để hỏi — đáp, rồi chỉ mang phần kết quả đã rút gọn sang Claude.

### 4.2. Sơ đồ luồng dùng AI tiết kiệm token

```mermaid
flowchart LR
    A["Có một việc cần làm"] --> B{"Việc thuộc loại nào?"}
    B -->|"Tìm nguồn trên web"| C["Perplexity (quota riêng)"]
    B -->|"Hỏi tài liệu PDF dài"| D["NotebookLM (miễn phí)"]
    B -->|"Chạy skill, viết, phân tích"| E["Claude Code / Cowork (quota Pro)"]
    C --> F["Rút gọn kết quả"]
    D --> F
    F --> E
    E --> G["Lưu kết quả ra file trong VS Code"]
    G --> H["Mở chat mới cho việc tiếp theo"]
```

### 4.3. Bảy thói quen tiết kiệm token

1. **Một nhiệm vụ = một cuộc trò chuyện mới.** Xong một việc thì mở chat mới. Thread dài là nguyên nhân số một làm hết token, vì mỗi lần gửi là gửi lại toàn bộ lịch sử.
2. **Đẩy việc tra cứu nặng ra ngoài Claude.** Tìm nguồn web bằng Perplexity; hỏi tài liệu dài bằng NotebookLM. Đừng bắt Claude làm việc mà công cụ miễn phí làm tốt hơn.
3. **Tham chiếu file, đừng dán nội dung.** Trong Claude Code hoặc Cowork, hãy chỉ đường dẫn file để Claude tự đọc đúng phần cần, thay vì copy cả bài vào chat.
4. **Lưu kết quả trung gian ra file.** Việc sau bắt đầu từ một file nhỏ, không phải từ một transcript khổng lồ.
5. **Viết prompt rõ ngay từ đầu** (mục tiêu, dữ liệu, định dạng mong muốn) để khỏi phải sửa qua lại nhiều lượt — mỗi lượt đều tốn token.
6. **Chọn model theo việc.** Việc nhẹ như tóm tắt hay định dạng thì dùng model nhẹ; để dành model mạnh cho bước suy luận khó.
7. **Gộp các yêu cầu nhỏ liên quan vào một prompt**, nhưng tách các việc không liên quan thành những phiên riêng.

> 💡 **Mẹo:** một tài khoản Pro đủ cho cả khóa nếu bạn dồn việc đọc và tìm sang Perplexity với NotebookLM, còn quota Claude chỉ dành cho phần "làm" trong các phiên ngắn, tham chiếu file trên máy.

---

➡️ Tiếp theo: [04 - Sổ tay sử dụng Skill](04-so-tay-su-dung-skill.md)
