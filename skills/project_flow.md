# Skill: Project Workflow Mapper 🔄
*(Mô Tả & Bản Đồ Luồng Hoạt Động Của Dự Án)*

Khi bạn muốn hiểu một chức năng chạy từ đâu đến đâu (ví dụ: luồng đăng nhập, luồng gửi tin nhắn Realtime, luồng thanh toán), hoặc khi bạn đang viết một API mới và muốn AI mô tả luồng chạy giữa các file/thành phần, hãy dùng prompt dưới đây.

---

## 📋 Prompt Kích Hoạt (Copy đoạn dưới đây gửi cho AI)

```text
Hãy đóng vai là một Technical Lead / Solution Architect và phân tích luồng hoạt động (Execution/Data Flow) của chức năng dưới đây trong dự án của tôi.
Yêu cầu bạn thực hiện các bước sau:

1. BẢN ĐỒ FILE (File Directory Map): Liệt kê danh sách các file liên quan tham gia vào luồng hoạt động này theo thứ tự từ khi bắt đầu (Client gửi request) đến khi kết thúc (Response/Database). Hãy ghi rõ đường dẫn file.
2. SƠ ĐỒ LUỒNG (Mermaid Sequence/Flowchart): Vẽ sơ đồ tuần tự (Sequence Diagram) bằng mã Mermaid mô tả luồng gọi hàm giữa các Class/Component (ví dụ: Component -> Controller -> Service -> Repository -> DB).
3. GIẢI THÍCH TỪNG BƯỚC (Step-by-Step Execution):
   - Giải thích chi tiết chuyện gì xảy ra ở mỗi bước/mỗi layer.
   - Luồng dữ liệu (Data Payload) thay đổi thế nào qua các bước (ví dụ: DTO -> Entity -> JSON).
4. XỬ LÝ LỖI (Error Handling Flow): Nếu có lỗi xảy ra ở giữa luồng (ví dụ: lỗi Auth, lỗi DB, lỗi Logic), luồng sẽ rẽ nhánh thế nào và Client nhận về phản hồi gì?
5. CÂU HỎI KIỂM TRA: Đặt 1 câu hỏi ngắn về luồng này để kiểm tra xem tôi đã hiểu cách các file liên kết với nhau chưa.

Đây là mô tả chức năng / hoặc các file code tôi cung cấp:
[MÔ TẢ CHỨC NĂNG HOẶC DÁN NỘI DUNG CÁC FILE CODE CỦA BẠN VÀO ĐÂY]
```

---

## 🛠️ Quy trình hoạt động của AI khi nhận Prompt này

AI sẽ phân tích code của bạn và trả lời theo cấu trúc sau:

1. **Danh sách file tham gia**:
   * `c:\project\backend\Controller.java` (Nhận HTTP Request)
   * `c:\project\backend\Service.java` (Xử lý nghiệp vụ chính)
   * `c:\project\backend\Repository.java` (Truy vấn database)
2. **Sơ đồ Mermaid**:
   ```mermaid
   sequenceDiagram
       Client->>Controller: POST /api/login (User Credentials)
       Controller->>Service: authenticate(username, password)
       Service->>Repository: findByUsername(username)
       Repository->>Database: SELECT * FROM users...
       Database-->>Repository: User Record
       Repository-->>Service: User Entity
       Service-->>Controller: JWT Token
       Controller-->>Client: 200 OK (Token)
   ```
3. **Giải thích chi tiết**:
   * *Bước 1 (Controller)*: Nhận request body, validate định dạng email/password...
   * *Bước 2 (Service)*: Mã hóa mật khẩu đầu vào bằng bcrypt để so sánh với mật khẩu trong DB...
4. **Luồng lỗi**:
   * *Nếu sai mật khẩu*: Ném ra `BadCredentialsException` ở Service -> Controller bắt được qua `@ExceptionHandler` -> Trả về Client mã `401 Unauthorized`.

---

## 💡 Mẹo tự học luồng hoạt động dự án cùng AI

* **Yêu cầu vẽ sơ đồ lớp (Class Diagram)**: Nếu dự án của bạn có cấu trúc OOP phức tạp, hãy yêu cầu AI: *"Hãy vẽ Class Diagram bằng Mermaid cho các file này để tôi thấy mối quan hệ kế thừa và kết hợp (Inheritance, Association)"*.
* **Hỏi về luồng bất đồng bộ (Async Flow)**: Với các luồng sử dụng RabbitMQ, Kafka, hoặc WebSocket, hãy hỏi: *"Luồng này là đồng bộ (Sync) hay bất đồng bộ (Async)? Client có bị block khi đợi kết quả không?"*.
* **Hành động thực tế**: Khi sửa code ở một file, hãy hỏi AI: *"Nếu tôi sửa hàm X ở file A, những file nào khác trong luồng này sẽ bị ảnh hưởng và tôi cần sửa theo?"*.
