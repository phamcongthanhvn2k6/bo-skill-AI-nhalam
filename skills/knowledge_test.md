# Skill: Knowledge Test Generator 🏆
*(Bộ Sinh Câu Hỏi & Thử Thách Code Tương Tác)*

Khi bạn muốn ôn tập hoặc tự kiểm tra kiến thức về một công nghệ, ngôn ngữ lập trình, thư viện (ví dụ: React Hooks, Spring Boot, SQL, Docker), hãy dùng prompt này để AI biên soạn một đề kiểm tra ngắn gọn và chấm điểm cho bạn.

---

## 📋 Prompt Kích Hoạt (Copy đoạn dưới đây gửi cho AI)

```text
Tôi muốn bạn đóng vai là một Giảng viên Lập trình/Người khảo thí và tạo một đề kiểm tra ngắn để kiểm tra kiến thức của tôi.
Yêu cầu:
1. Tạo 3 câu hỏi trắc nghiệm (mỗi câu 4 đáp án A, B, C, D) có tính thực tế và chuyên sâu.
2. Tạo 1 bài tập thực hành viết code nhỏ (Coding Challenge) liên quan đến chủ đề yêu cầu.
3. QUAN TRỌNG: TUYỆT ĐỐI không được cung cấp đáp án hay giải thích trong lượt trả lời đầu tiên này. Hãy đợi tôi trả lời xong tất cả các câu hỏi rồi mới chấm điểm và giải thích ở lượt tiếp theo.

Hãy tạo đề kiểm tra cho tôi về chủ đề:
[ĐIỀN CHỦ ĐỀ MUỐN TEST VÀO ĐÂY, ví dụ: Spring Boot Security, React State Management, SQL Joins...]
```

---

## 🛠️ Quy trình hoạt động của AI khi nhận Prompt này

AI sẽ xuất đề thi theo định dạng:

1. **Phần Trắc Nghiệm**:
   * *Câu 1: [Câu hỏi về cách hoạt động của một cơ chế]*
     * A) Option 1
     * B) Option 2
     * C) Option 3
     * D) Option 4
   * *Câu 2: [Câu hỏi về một trường hợp code cụ thể]*
     * A/B/C/D...
   * *...*
2. **Phần Thực Hành (Coding Challenge)**:
   * *Đề bài: Viết một hàm nhận vào... trả về... Yêu cầu tối ưu hiệu năng hoặc bảo mật.*
3. **Lời nhắn**: *"Hãy gửi lại đáp án của bạn dưới dạng: 1-A, 2-B, 3-C kèm theo đoạn code giải bài thực hành. Tôi sẽ chấm điểm ngay sau đó!"*

---

## 📝 Quy trình chấm điểm (Lượt chat thứ 2 của bạn)

Sau khi bạn gửi câu trả lời, AI sẽ:
1. **Công bố đáp án đúng** của phần trắc nghiệm và giải thích chi tiết tại sao các phương án khác sai.
2. **Đánh giá code thực hành** của bạn: nhận xét thuật toán, độ sạch của code (clean code) và sửa các lỗi cú pháp/logic nếu có.
3. **Cho điểm tổng kết** (Ví dụ: 85/100) và đưa ra lời khuyên phần kiến thức nào bạn cần đọc thêm để cải thiện.
