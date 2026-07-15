# AI Learning Companion Kit 🚀
*(Bộ Cấu Hình & Prompt Huấn Luyện AI Thành Trợ Lý Dạy Học Code)*

Chào mừng bạn đến với **AI Learning Companion Kit**! Đây là bộ tài liệu, cấu hình và bản mẫu (templates) được thiết kế đặc biệt để biến các mô hình AI (như Claude, GPT, Cursor, Copilot) từ một **"máy tạo code tự động"** thành một **"người thầy dạy code phản biện (Socratic Teacher)"**. 

Mục tiêu là giúp bạn **vừa học vừa làm việc**: hiểu rõ bản chất dòng code, nâng cao tư duy thuật toán và thiết kế hệ thống, thay vì chỉ copy-paste code một cách thụ động.

---

## 📂 Cấu trúc thư mục

```text
bo-skill-AL/
├── README.md                  # Hướng dẫn này (Tổng quan & Cách cài đặt)
├── .cursorrules               # Cấu hình tự động cho Cursor / VS Code AI
├── system_instructions.md     # Chỉ dẫn hệ thống cho ChatGPT / Claude Projects
└── skills/                    # Thư mục chứa các Prompt kích hoạt kỹ năng học tập
    ├── socratic_debugging.md  # Sửa lỗi theo phương pháp phản biện (không cho code ngay)
    ├── code_review.md         # Đánh giá code, chỉ ra điểm tối ưu & giải thích "Tại sao"
    ├── system_design.md       # Học về mẫu thiết kế (Design Patterns) & kiến trúc hệ thống
    ├── project_flow.md        # Giải thích luồng chạy, vẽ sơ đồ Mermaid khi code
    └── knowledge_test.md      # Bộ sinh câu hỏi trắc nghiệm & thử thách code tương tác
```

---

## 🛠️ Hướng dẫn cài đặt & sử dụng cho từng nền tảng

### 1. Trên Cursor (Khuyên dùng cho Code Editor)
Cursor hỗ trợ đọc cấu hình tự động từ file `.cursorrules` ở thư mục gốc của dự án.
* **Cách thiết lập**: Chỉ cần copy file `.cursorrules` vào thư mục gốc của project bạn đang làm việc.
* **Kết quả**: Khi bạn chat (Ctrl+L) hoặc sửa code inline (Ctrl+K), AI của Cursor sẽ tự động tuân thủ các quy tắc trong file này để hướng dẫn bạn học tập mà không cần bạn phải nhắc lại yêu cầu.

### 2. Trên VS Code (Với GitHub Copilot / Claude Dev / Roo Code)
Nếu bạn dùng VS Code thông thường với các extension AI:
* **GitHub Copilot Chat**: Bạn có thể chỉ định file hướng dẫn bằng cách gõ `#file:system_instructions.md` ở đầu đoạn hội thoại để Copilot đọc cấu hình trước khi trả lời.
* **Roo Code / Cline**: Copy nội dung trong file `.cursorrules` và dán vào phần **Custom System Prompt** trong phần cài đặt của extension.

### 3. Trên Claude Web (Claude.ai - Tính năng Projects)
Nếu bạn có tài khoản Claude Pro:
* **Cách thiết lập**: Tạo một **Project** mới trong Claude.ai.
* **Tải lên**: Upload file `system_instructions.md` và toàn bộ thư mục `skills/` vào mục **Project Knowledge**.
* **Kết quả**: Mọi cuộc hội thoại trong Project này sẽ tự động được AI dẫn dắt theo phương pháp sư phạm, đồng thời Claude có thể truy cập các template skill khi bạn yêu cầu.

### 4. Trên ChatGPT Web (chatgpt.com)
* **Cách 1 (Custom Instructions)**: Vào Cài đặt tài khoản -> Custom Instructions (Chỉ dẫn tùy chỉnh). Copy nội dung từ file `system_instructions.md` dán vào ô *"How would you like ChatGPT to respond?"*.
* **Cách 2 (Tạo Custom GPT)**: Nếu bạn dùng gói Plus, hãy tạo một GPT cá nhân, upload file `system_instructions.md` vào phần Instructions và các file trong thư mục `skills/` làm tài liệu tham khảo (Knowledge).

---

## 🎯 Cách sử dụng các Kỹ năng (Skills Templates) khi code

Khi bạn gặp một tình huống cụ thể trong lúc code, hãy mở file tương ứng trong thư mục `skills/`, copy đoạn prompt mẫu và gửi cho AI. 

| Kỹ năng | File mẫu | Khi nào nên dùng? | Cách hoạt động |
| :--- | :--- | :--- | :--- |
| **Sửa lỗi học hỏi** | `skills/socratic_debugging.md` | Khi code bị crash, báo lỗi biên dịch hoặc logic chạy sai. | AI sẽ giải thích lỗi về mặt lý thuyết và đưa ra gợi ý/câu hỏi để bạn tự tìm ra dòng code sai, thay vì sửa hộ bạn. |
| **Đánh giá & Tối ưu** | `skills/code_review.md` | Khi bạn viết xong một chức năng và muốn biết code của mình đã tốt chưa. | AI chấm điểm code theo thang chuẩn, chỉ ra các lỗ hổng bảo mật/hiệu năng và đặt câu hỏi trắc nghiệm ngắn để test bạn. |
| **Thiết kế hệ thống** | `skills/system_design.md` | Khi bạn bắt đầu một module mới và băn khoăn nên thiết kế Class/Database thế nào. | AI sẽ giải thích các Design Pattern phù hợp, vẽ sơ đồ tư duy (Mermaid) và hướng dẫn bạn tự thiết kế cấu trúc dự án. |
| **Bản đồ luồng chạy** | `skills/project_flow.md` | Khi bạn muốn vẽ sơ đồ luồng dữ liệu hoặc tìm hiểu xem API/chức năng chạy qua các file nào. | AI sẽ liệt kê danh sách file liên quan, vẽ sơ đồ tuần tự (Mermaid Sequence), giải thích luồng lỗi và đặt câu hỏi. |
| **Kiểm tra kiến thức** | `skills/knowledge_test.md` | Khi bạn vừa học xong một công nghệ mới (ví dụ: React Hooks, Spring Boot Security) và muốn tự đánh giá. | AI sẽ tạo ra một trò chơi mini gồm trắc nghiệm và một bài tập code thực hành nhỏ, sau đó chấm điểm chi tiết cho bạn. |

---

## 💡 5 Nguyên tắc để "Vừa học vừa làm" hiệu quả với AI

1. ❌ **Không copy-paste mù quáng**: Khi AI đưa ra một đoạn code mẫu, hãy bắt buộc bản thân gõ lại (hoặc tự viết lại dựa trên ý tưởng của AI). Việc gõ lại giúp hình thành bộ nhớ cơ bắp (muscle memory) và phát hiện ra các chi tiết nhỏ trong cú pháp.
2. 🔄 **Luôn hỏi "Tại sao?"**: Khi AI gợi ý sử dụng một hàm hoặc một thư viện, hãy hỏi: *"Tại sao dùng cách này tốt hơn cách X?"*, *"Độ phức tạp thuật toán (Time/Space Complexity) ở đây là bao nhiêu?"*.
3. 🛠️ **Yêu cầu AI viết "Pseudocode" (Mã giả)**: Trước khi yêu cầu AI viết code thực tế, hãy bảo AI viết mã giả hoặc lưu đồ thuật toán bằng chữ trước. Bạn hãy tự chuyển mã giả đó thành code thực tế.
4. 🧠 **Chủ động yêu cầu giải thích dòng khó**: Gặp các đoạn code phức tạp (như Regular Expression, SQL Query đệ quy, xử lý bất đồng bộ phức tạp), hãy tô đen và yêu cầu: *"Giải thích chi tiết từng bước hoạt động của đoạn code này cho người mới học"*.
5. 📝 **Nhờ AI viết Test Case**: Thay vì nhờ AI viết code chạy chính, hãy nhờ AI viết các bộ Unit Test. Việc đọc hiểu test case sẽ giúp bạn hình dung rõ ràng input/output cần có, từ đó tự viết code logic để pass các test case đó.
