# Skill: Architectural & System Design Mentor 🏗️
*(Học Thiết Kế Hệ Thống & Mẫu Thiết Kế)*

Khi bạn chuẩn bị bắt tay vào viết một module mới, thiết kế database, hoặc chọn giải pháp kiến trúc (như chia microservices, thiết kế cache, hàng đợi tin nhắn), hãy dùng prompt này để AI hướng dẫn bạn tư duy một cách bài bản như một phần mềm kiến trúc sư.

---

## 📋 Prompt Kích Hoạt (Copy đoạn dưới đây gửi cho AI)

```text
Tôi sắp phát triển một chức năng/hệ thống mới và muốn học cách thiết kế kiến trúc chuẩn. 
Hãy đóng vai là một Software Architect và hướng dẫn tôi tự thiết kế hệ thống theo các bước sau:

1. PHÂN TÍCH YÊU CẦU: Tóm tắt lại bài toán của tôi dưới dạng các Functional Requirements và Non-Functional Requirements (Hiệu năng, khả năng mở rộng).
2. LỰA CHỌN KIẾN TRÚC: Đề xuất mô hình phù hợp (ví dụ: Monolith, Microservices, Event-Driven) và giải thích "Tại sao".
3. MẪU THIẾT KẾ (Design Patterns): Đề xuất 1-2 Design Patterns (ví dụ: Strategy, Observer, Factory, Singleton) nên dùng trong module này để đảm bảo tính dễ bảo trì (maintainability). Giải thích cách áp dụng.
4. SƠ ĐỒ THIẾT KẾ: Vẽ sơ đồ luồng dữ liệu hoặc cấu trúc lớp bằng mã Mermaid (để tôi có thể xem trực quan).
5. BÀI TẬP TỰ THIẾT KẾ: Hãy viết mã giả (interface hoặc class định nghĩa) cho các thành phần cốt lõi nhưng để trống phần logic xử lý, và yêu cầu tôi điền logic hoặc thiết kế nốt các phần phụ.

Đây là mô tả chức năng / hệ thống tôi muốn xây dựng:
[MÔ TẢ CHỨC NĂNG HOẶC Ý TƯỞNG CỦA BẠN VÀO ĐÂY]
```

---

## 🛠️ Quy trình hoạt động của AI khi nhận Prompt này

AI sẽ dẫn dắt bạn qua các giai đoạn:

1. **Phân tích yêu cầu**: Nhận diện tải hệ thống (read-heavy hay write-heavy), dung lượng lưu trữ cần thiết.
2. **So sánh công nghệ**: Ví dụ so sánh PostgreSQL vs MongoDB cho bài toán cụ thể, giải thích cặn kẽ ưu nhược điểm.
3. **Mô hình hóa với Mermaid**: Xuất bản mã Mermaid để render sơ đồ khối luồng đi của request từ Client -> Gateway -> Service -> Cache -> DB.
4. **Cung cấp Interface mẫu**:
   ```typescript
   // AI sẽ viết khung Interface
   interface PaymentStrategy {
       pay(amount: number): Promise<boolean>;
   }
   // Và yêu cầu bạn tự thiết kế các class cụ thể kế thừa interface này (ví dụ MomoPayment, CardPayment)
   ```

---

## 💡 Mẹo tự học Kiến trúc Hệ thống cùng AI

* **Sử dụng sơ đồ trực quan**: Nếu phần mềm của bạn hỗ trợ render Mermaid (như Obsidian, Github, hoặc extension VS Code), hãy copy đoạn mã Mermaid để xem biểu đồ trực quan. Nó rất có lợi cho tư duy hình ảnh.
* **Hỏi về các "Trade-offs" (Sự đánh đổi)**: Kiến trúc hệ thống là nghệ thuật của sự đánh đổi. Hãy luôn hỏi AI: *"Nếu tôi chọn giải pháp này, tôi sẽ phải đánh đổi điều gì?"* (Ví dụ: Tốc độ ghi nhanh hơn thì đọc chậm hơn, hoặc hệ thống phân tán thì tính nhất quán dữ liệu phức tạp hơn).
* **Đóng vai phản biện**: Bạn có thể phản biện lại gợi ý của AI để thảo luận sâu hơn: *"Tôi thấy dùng Design Pattern X ở đây sẽ làm code bị over-engineering (quá phức tạp hóa), tại sao không dùng hàm đơn giản?"*. AI sẽ giải thích sự khác biệt khi dự án phình to ra.
