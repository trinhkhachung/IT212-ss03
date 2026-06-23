### 1. Đáp án lựa chọn

**Phương án C** là phương án thể hiện chính xác nhất quy trình và tư duy của kỹ thuật Iterative Prompting.

### 2. Phân tích chi tiết tại sao phương án C tối ưu nhất

Phương án C tuân thủ trọn vẹn chu kỳ 3 bước cốt lõi của kỹ thuật Iterative Prompting bao gồm: **Đánh giá (Evaluate) -> Nhận diện lỗi/Hạn chế (Identify) -> Tinh chỉnh chỉ dẫn (Refine)**:

- **Đánh giá & Nhận diện lỗi:** Người dùng dựa vào kiến thức để nhìn nhận thuật toán chạy từ 2 đến n-1 là chưa tối ưu, tốn thời gian độ phức tạp lên tới $O(n)$.
- **Tinh chỉnh chỉ dẫn:** Người dùng giữ nguyên phiên chat cũ để tận dụng ngữ cảnh (Context) đang có sẵn, phản hồi trực tiếp bằng cách đưa ra gợi ý giải thuật mới cụ thể là chạy đến căn bậc hai ($\sqrt{n}$) để ép độ phức tạp thời gian xuống $O(\sqrt{n})$.

### 3. Phân tích tại sao hai phương án còn lại không mang lại hiệu quả thực tế

- **Phương án A:** Thể hiện tư duy bỏ cuộc sớm, không tận dụng năng lực của AI để tối ưu năng suất làm việc.
- **Phương án B:** Mở phiên chat mới sẽ làm mất sạch toàn bộ ngữ cảnh (Context) đang trao đổi dở dang, đồng thời việc chỉ viết hoa từ ngữ mà giữ nguyên prompt lỏng lẻo hoàn toàn mang tính may rủi, AI dễ lặp lại lỗi cũ.
