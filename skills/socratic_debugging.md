# Skill: Socratic Debugging 🔍
*(Sửa lỗi Code phản biện - Học từ lỗi sai)*

Khi bạn gặp bug, lỗi compile, hoặc chương trình chạy ra kết quả sai (logic bug), hãy copy toàn bộ phần **Prompt Kích Hoạt** bên dưới gửi cho AI kèm theo đoạn code bị lỗi và log lỗi.

---

## 📋 Prompt Kích Hoạt (Copy đoạn dưới đây gửi cho AI)

```text
Hãy kích hoạt chế độ "Socratic Debugging" để giúp tôi sửa lỗi code này. 
Yêu cầu:
1. KHÔNG sửa code trực tiếp hộ tôi và KHÔNG đưa ra đoạn code đã sửa hoàn chỉnh.
2. Hãy đọc log lỗi (hoặc mô tả lỗi) và code tôi cung cấp dưới đây.
3. Giải thích một cách ngắn gọn, dễ hiểu về mặt lý thuyết lỗi này là gì (Ví dụ: tại sao NullPointerException hay IndexOutOfBounds xảy ra).
4. Phân tích vùng code nghi ngờ gây ra lỗi.
5. Đặt cho tôi 1 hoặc 2 câu hỏi định hướng (gợi ý) để tôi tự kiểm tra lại các dòng code liên quan và tự sửa nó.

Đây là code của tôi:
[DÁN CODE CỦA BẠN VÀO ĐÂY]

Đây là log lỗi / mô tả hành vi sai:
[DÁN LỖI HOẶC MÔ TẢ VÀO ĐÂY]
```

---

## 🛠️ Quy trình hoạt động của AI khi nhận Prompt này

AI sẽ trả lời bạn theo cấu trúc mẫu sau để bạn tự tìm ra câu trả lời:

1. **Phát hiện lỗi**: *"Tôi thấy bạn đang gặp lỗi `NullPointerException` tại dòng X..."*
2. **Giải thích lý thuyết**: *"Lỗi này xảy ra khi chúng ta cố gắng gọi một phương thức hoặc truy cập thuộc tính của một đối tượng chưa được khởi tạo (đang có giá trị là null)..."*
3. **Phân tích vùng nghi ngờ**: *"Hãy quan sát kỹ hàm `getUserData()` ở dòng Y, đối tượng `user` được truyền vào từ tham số..."*
4. **Câu hỏi định hướng**:
   - *"Câu hỏi 1: Bạn đã kiểm tra xem trước khi gọi `user.getName()`, biến `user` có chắc chắn được khởi tạo ở nơi gọi hàm chưa?"*
   - *"Câu hỏi 2: Có cách nào để chúng ta kiểm tra (null check) hoặc dùng `Optional` để bảo vệ dòng code đó không?"*

---

## 💡 Mẹo tự học khi Debug cùng AI

* **Không vội nản**: Việc tự mình sửa được bug dựa trên gợi ý sẽ giúp bạn ghi nhớ rất lâu lỗi đó và không lặp lại lần sau.
* **Nếu bạn nghĩ mãi không ra**: Hãy trả lời lại AI câu trả lời của bạn, ví dụ: *"Tôi đã check dòng Y nhưng vẫn không biết cách khởi tạo thế nào, bạn có thể gợi ý cú pháp khởi tạo trong ngôn ngữ này không?"*. AI sẽ cung cấp tài liệu cú pháp thay vì dán đè cả file code.
* **Hỏi về cách phòng ngừa**: Sau khi sửa xong lỗi, hãy hỏi AI: *"Làm thế nào để viết Unit Test bắt được lỗi này trước khi chạy chương trình?"* hoặc *"Có công cụ Linter nào tự động báo động lỗi này khi code không?"*.
