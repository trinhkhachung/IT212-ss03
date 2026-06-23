1. Phân tích lý do thất bại của prompt thô
   Prompt thô "Code này có chạy được không?" thất bại trong việc ép AI tìm lỗi logic biên vì những lý do sau:

Thiếu vai trò chuyên gia (Role): Không định hình cho AI một tâm thế làm việc cụ thể. Nếu không yêu cầu khắt khe, AI sẽ đứng ở góc nhìn biên dịch thông thường (Compiler), chỉ quét qua cú pháp (Syntax) xem có lỗi dấu chấm phẩy, sai tên biến hay sai kiểu dữ liệu hay không. Do code đúng cú pháp hoàn toàn nên AI phản hồi là "chạy được".

Mục tiêu và câu hỏi quá mơ hồ (Ambiguous Goal): Cụm từ "chạy được không" rất chung chung. Một đoạn code có thể "chạy được" với dữ liệu lý tưởng (Happy Path) nhưng lại "sập hoàn toàn" khi gặp dữ liệu thực tế.

Thiếu bối cảnh và ràng buộc về trường hợp biên (Constraint & Context): Prompt không yêu cầu AI phải kiểm thử (Stress test/Boundary test) mã nguồn với các bộ dữ liệu đặc biệt như null hoặc danh sách rỗng (empty).

Hệ quả: AI hoạt động lười biếng theo mặc định, đưa ra câu trả lời hời hợt, bỏ qua hai lỗi nghiêm trọng: NullPointerException (khi list là null) và lỗi trả về giá trị NaN hoặc ném ArithmeticException (tùy thuộc vào kiểu dữ liệu, ở đây số thực chia cho 0.0 trong Java sẽ trả về NaN - Not a Number, gây sai lệch logic tính toán của hệ thống phía sau).

2. Thiết kế Prompt tối ưu mới áp dụng cấu trúc 5 thành phần
   Plaintext
   Hãy đóng vai trò là một Chuyên gia Kiểm thử phần mềm (QA/Senior Tester) cực kỳ sắc bén và nghiêm túc trong các dự án Java Backend.

Mục tiêu của bạn là rà soát, tìm kiếm các lỗi logic nghiêm trọng và lỗ hổng bảo mật (với các trường hợp biên nguy hiểm) trong đoạn mã nguồn Java dưới đây:

public class AverageCalculator {
public static double calculateAverage(List<Integer> numbers) {
int sum = 0;
for (int num : numbers) {
sum += num;
}
return (double) sum / numbers.size();
}
}

Ràng buộc và yêu cầu thực hiện:

1. Chỉ rõ các trường hợp dữ liệu đầu vào (Edge cases) nào có thể làm sập chương trình hoặc trả về kết quả sai lệch. Giải thích chi tiết cơ chế gây lỗi.
2. Viết lại class AverageCalculator hoàn chỉnh bằng Java, sửa triệt để các lỗi logic trên, đảm bảo xử lý an toàn (ví dụ: trả về 0.0 nếu danh sách trống hoặc null).
3. Viết các JUnit 5 test cases cụ thể để kiểm thử tối thiểu 3 trường hợp: (1) Danh sách hợp lệ, (2) Danh sách rỗng, (3) Danh sách truyền vào bị null.

Định dạng đầu ra: Hãy trình bày rõ ràng thành 3 phần rõ rệt: Báo cáo lỗi biên, Mã nguồn Java đã sửa (Clean Code), và Mã nguồn JUnit 5 test case. 3. Phản hồi từ AI sau khi chạy thử prompt tối ưu
Plaintext
[AI]: Chào bạn, với tư cách là một Chuyên gia Kiểm thử phần mềm (QA), tôi đã tiến hành rà soát mã nguồn của lớp `AverageCalculator`. Đoạn code hiện tại của bạn đang tiềm ẩn 2 lỗi logic biên hệ trọng có thể làm sai lệch dữ liệu backend hoặc gây lỗi hệ thống runtime.

### PHẦN 1: BÁO CÁO LỖI BIÊN (EDGE CASES REPORT)

1. Trường hợp danh sách bị Null (`numbers == null`):
   - **Cơ chế gây lỗi:** Khi một đối tượng `List` chưa được khởi tạo (bằng null) truyền vào hàm, vòng lặp for-each (`for (int num : numbers)`) hoặc lệnh `numbers.size()` sẽ cố gắng truy cập vào một vùng nhớ trống. Điều này ngay lập tức ném ra lỗi `NullPointerException (NPE)` và làm sập ứng dụng nếu không có khối try-catch bên ngoài đánh chặn.
2. Trường hợp danh sách bị Rỗng (`numbers.isEmpty()`):
   - **Cơ chế gây lỗi:** Khi danh sách không null nhưng không chứa phần tử nào, biến `sum` bằng 0 và `numbers.size()` bằng 0. Phép toán cuối cùng trở thành `(double) 0 / 0`. Trong ngôn ngữ Java, phép chia số thực `0.0 / 0` sẽ trả ra giá trị đặc biệt là `NaN` (Not a Number) thay vì ném ra `ArithmeticException` như số nguyên. Tuy nhiên, giá trị `NaN` này khi lưu xuống cơ sở dữ liệu hoặc trả về cho giao diện (Frontend) sẽ phá vỡ logic hiển thị và tính toán của toàn bộ hệ thống.

---

### PHẦN 2: MÃ NGUỒN JAVA ĐÃ SỬA LỖI (CLEAN CODE)

Tôi đã thêm cơ chế bảo vệ (Guard Clauses) ở ngay đầu hàm để xử lý triệt để các trường hợp biên trước khi chạy logic tính toán chính:

```java
package com.example.calculator;

import java.util.List;

public class AverageCalculator {

    /**
     * Tính toán giá trị trung bình của danh sách số nguyên.
     * @param numbers Danh sách số nguyên đầu vào
     * @return Giá trị trung bình, trả về 0.0 nếu danh sách null hoặc rỗng.
     */
    public static double calculateAverage(List<Integer> numbers) {
        // Kiểm tra trường hợp biên nguy hiểm: null hoặc trống
        if (numbers == null || numbers.isEmpty()) {
            return 0.0;
        }

        long sum = 0; // Sử dụng kiểu long để tránh lỗi tràn số (Integer Overflow) khi sum lớn
        for (Integer num : numbers) {
            if (num != null) { // Phòng trường hợp phần tử bên trong list bị null
                sum += num;
            }
        }

        return (double) sum / numbers.size();
    }
}
PHẦN 3: MÃ NGUỒN JUNIT 5 TEST CASE
Dưới đây là bộ các kịch bản kiểm thử tự động sử dụng thư viện JUnit 5 để chứng minh mã nguồn mới đã hoạt động hoàn toàn ổn định và an toàn:

Java
package com.example.calculator;

import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

import static org.junit.jupiter.api.Assertions.assertEquals;

class AverageCalculatorTest {

    @Test
    @DisplayName("Test danh sách hợp lệ có các phần tử thông thường")
    void testCalculateAverageWithValidList() {
        List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);
        double expected = 3.0;
        double actual = AverageCalculator.calculateAverage(numbers);
        assertEquals(expected, actual, "Giá trị trung bình của 1,2,3,4,5 phải bằng 3.0");
    }

    @Test
    @DisplayName("Test trường hợp biên: Danh sách bị trống (Empty List)")
    void testCalculateAverageWithEmptyList() {
        List<Integer> numbers = new ArrayList<>();
        double expected = 0.0;
        double actual = AverageCalculator.calculateAverage(numbers);
        assertEquals(expected, actual, "Danh sách trống phải trả về an toàn giá trị là 0.0");
    }

    @Test
    @DisplayName("Test trường hợp biên nguy hiểm: Danh sách bị Null")
    void testCalculateAverageWithNullList() {
        List<Integer> numbers = null;
        double expected = 0.0;
        double actual = AverageCalculator.calculateAverage(numbers);
        assertEquals(expected, actual, "Danh sách null phải trả về an toàn giá trị là 0.0, không được ném NPE");
    }
}
```
