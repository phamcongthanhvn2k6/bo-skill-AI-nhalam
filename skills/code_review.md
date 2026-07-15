# Skill: Interactive Code Review 🚀
*(Đánh Giá Code Tương Tác - Học Cách Tối Ưu Hóa)*

Khi bạn viết xong một hàm, một class, hoặc một module và muốn kiểm tra xem code của mình đã tối ưu chưa, hãy dùng prompt dưới đây. Nó sẽ huấn luyện AI đánh giá code của bạn một cách có hệ thống và chỉ ra lý do tại sao nên viết khác đi.

---

## 📋 Prompt Kích Hoạt (Copy đoạn dưới đây gửi cho AI)

```text
Hãy đóng vai là một Tech Lead / Senior Developer và tiến hành "Interactive Code Review" cho đoạn code dưới đây của tôi.
Yêu cầu bạn đánh giá theo các tiêu chí sau:

1. CHẤM ĐIỂM (Thang điểm 1-10) và giải thích lý do ngắn gọn:
   - Readability (Độ dễ đọc, đặt tên biến/hàm, cấu trúc)
   - Performance (Hiệu năng, độ phức tạp thuật toán, tài nguyên)
   - Security (Bảo mật, lỗ hổng tiềm ẩn)
2. ƯU ĐIỂM: Điểm tốt trong đoạn code này là gì?
3. NHƯỢC ĐIỂM & CODE SMELLS: Có những anti-pattern hoặc dòng code nào chưa tối ưu? Hãy giải thích rõ "Tại sao" nó chưa tốt.
4. ĐỊNH HƯỚNG TỐI ƯU: Đưa ra gợi ý cải tiến từng bước (bằng mã giả hoặc mô tả logic).
5. MINI-QUIZ: Đặt cho tôi 1 câu hỏi trắc nghiệm hoặc 1 câu hỏi tư duy ngắn liên quan đến điểm cần cải tiến của đoạn code này để test xem tôi có hiểu bài học không.

Đây là code của tôi:
[DÁN CODE CỦA BẠN VÀO ĐÂY]
```

---

## 🛠️ Quy trình hoạt động của AI khi nhận Prompt này

AI sẽ phản hồi theo cấu trúc:

1. **Bảng điểm đánh giá**:
   * *Readability: 7/10* - Code rõ ràng nhưng hàm hơi dài và đặt tên biến `temp` chưa mô tả rõ mục đích.
   * *Performance: 6/10* - Đang sử dụng vòng lặp lồng nhau dẫn đến độ phức tạp $O(N^2)$, có thể tối ưu bằng Map thành $O(N)$.
   * *Security: 9/10* - Không thấy lỗi bảo mật lớn, nhưng cần check null cẩn thận hơn.
2. **Khen ngợi**: *"Điểm cộng là bạn đã biết dùng Stream API trong Java rất gọn gàng..."*
3. **Phân tích nhược điểm (Tại sao?)**: *"Vấn đề nằm ở việc truy vấn SQL liên tục trong vòng lặp (lỗi N+1 query). Điều này sẽ làm database quá tải khi số lượng user tăng lên vì..."*
4. **Định hướng**: *"Thay vì truy vấn từng user, bạn nên..."*
5. **Mini-quiz**: *"Để xem bạn đã nắm được lỗi N+1 chưa: Trong ORM (như Hibernate/Entity Framework), ta dùng kỹ thuật gì để nạp dữ liệu liên quan trước nhằm tránh lỗi N+1? A) Lazy Loading, B) Eager Loading/Join Fetch, C) Caching."*

---

## 💡 Mẹo tự học khi Review Code cùng AI

* **Trả lời Mini-Quiz trước**: Hãy trả lời câu hỏi trắc nghiệm mà AI đặt ra trước khi bắt đầu sửa code. Điều này giúp bạn củng cố lý thuyết.
* **Hỏi về Clean Code**: Bạn có thể hỏi thêm: *"Đoạn code này có vi phạm nguyên lý SOLID nào không và tại sao?"*.
* **Áp dụng cải tiến từng bước**: Hãy tự refactor lại code dựa trên định hướng của AI, sau đó dán code mới lên và hỏi: *"Tôi đã sửa như thế này để chuyển $O(N^2)$ thành $O(N)$, bạn hãy đánh giá lại điểm số xem đã tăng lên chưa?"*.
