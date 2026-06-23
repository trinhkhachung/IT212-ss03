## BÀI 1: Phân tích & Lựa chọn

### 1. Đáp án lựa chọn

**Phương án B** là prompt tối ưu nhất và áp dụng hoàn hảo cấu trúc 5 thành phần cốt lõi.

---

### 2. Phân tích chi tiết phương án tối ưu (Phương án B)

Phương án B đã cung cấp đầy đủ và tường minh cả 5 thành phần cấu trúc của một prompt chuyên nghiệp, giúp AI hiểu sâu và sinh mã nguồn chính xác 100% ngay từ lần đầu tiên:

- **Role (Vai trò):** _"Hãy đóng vai trò là một Java Developer chuyên nghiệp."_
  - _Vai trò:_ Kích hoạt vùng tri thức chuyên sâu về lập trình Java, tư duy thiết kế hệ thống và áp dụng các best practices (clean code, OOP) của một lập trình viên thực thụ.
- **Goal (Mục tiêu):** _"Nhiệm vụ của bạn là viết class UserService xử lý đăng ký tài khoản (registerUser)."_
  - _Vai trò:_ Xác định rõ ràng sản phẩm đầu ra mong muốn là một class cụ thể (`UserService`) và một hàm nghiệp vụ cụ thể (`registerUser`), tránh việc AI sinh mã chung chung hay đặt tên tùy tiện.
- **Context (Bối cảnh):** _"Dự án sử dụng Spring Boot 3.x và Java 17."_
  - _Vai trò:_ Giúp AI sử dụng đúng cú pháp, thư viện và các tính năng tối ưu thuộc phiên bản Java 17 (như Records, Text Blocks nếu cần) và Spring Boot 3.x (ví dụ: các gói cấu hình bảo mật `jakarta.persistence` thay vì `javax.persistence`).
- **Constraint (Ràng buộc):** _"Phải kiểm tra trùng email qua userRepository.existsByEmail(), nếu trùng ném ra DuplicateEmailException; mật khẩu phải được mã hóa bằng PasswordEncoder."_
  - _Vai trò:_ Đây là phần cốt lõi của nghiệp vụ. Ràng buộc chặt chẽ này ép AI phải gọi đúng tên hàm, ném đúng tên Custom Exception và áp dụng đúng cơ chế mã hóa bảo mật theo yêu cầu hệ thống hiện tại.
- **Format (Định dạng đầu ra):** _"Hãy trình bày kết quả dưới dạng khối mã nguồn Java kèm chú thích tiếng Việt rõ ràng ở từng bước."_
  - _Vai trò:_ Đảm bảo AI hiển thị mã nguồn trong block code sạch sẽ, dễ copy-paste và có giải thích bằng ngôn ngữ đích (tiếng Việt), giúp lập trình viên dễ dàng đọc hiểu và tích hợp.

---

### 3. Phân tích tại sao các phương án còn lại chưa đạt chuẩn

#### Phương án A

- **Thành phần bị thiếu:** Thiếu **Role** (Vai trò), **Context** (Bối cảnh công nghệ) và **Format** (Định dạng). Thành phần _Goal_ và _Constraint_ được viết cực kỳ sơ sài, chung chung.
- **Hệ quả đối với phản hồi của AI:**
  - Vì thiếu _Context_, AI có thể viết mã nguồn chạy trên các phiên bản cũ (Java 8, Spring Boot 2.x).
  - Vì thiếu _Constraint_ chi tiết, AI sẽ tự chế ra tên hàm check email (ví dụ: `findByEmail` thay vì `existsByEmail`) và tự chọn một Exception có sẵn (như `IllegalArgumentException`) thay vì sử dụng `DuplicateEmailException`. Điều này buộc lập trình viên phải sửa lại code bằng tay rất nhiều.
  - Thiếu _Format_ khiến AI có thể không chú thích bằng tiếng Việt hoặc giải thích lan man bằng tiếng Anh.

#### Phương án C

- **Thành phần bị thiếu:** Thiếu **Role** (Vai trò) và **Context** (Phiên bản công nghệ Java/Spring Boot). Phần _Constraint_ bị thiếu mất yêu cầu cực kỳ quan trọng là mã hóa mật khẩu bằng `PasswordEncoder`.
- **Hệ quả đối với phản hồi của AI:**
  - Việc thiếu đi ràng buộc mã hóa mật khẩu sẽ dẫn đến một lỗ hổng bảo mật nghiêm trọng (lưu mật khẩu text thô vào DB) — AI sẽ bỏ qua bước này vì prompt không hề đề cập.
  - Tương tự phương án A, việc thiếu bối cảnh công nghệ cụ thể khiến AI có thể sử dụng các thư viện lỗi thời, không đồng bộ được với dự án Java 17 và Spring Boot 3.x thực tế.
