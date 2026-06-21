# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Code Tracing & AI Verification)

## 1. Phân tích lý do Prompt thô thất bại

### Prompt thô

> "Code này có chạy được không?"

### Phân tích

Prompt trên quá ngắn và không cung cấp đủ ngữ cảnh cũng như yêu cầu cụ thể nên AI thường chỉ kiểm tra ở mức cú pháp (Syntax) thay vì phân tích sâu về logic chương trình.

Các vấn đề của prompt:

- **Thiếu Role (Vai trò):** Không yêu cầu AI đóng vai chuyên gia kiểm thử (QA/Tester) nên AI không tập trung tìm lỗi biên (Edge Cases).
- **Thiếu Goal (Mục tiêu):** Chỉ hỏi "có chạy được không" nên AI chỉ xác nhận chương trình có thể biên dịch và chạy trong điều kiện bình thường.
- **Thiếu Context (Bối cảnh):** Không nói đây là nhiệm vụ kiểm tra chất lượng mã nguồn hay dò lỗi logic.
- **Thiếu Constraint (Ràng buộc):** Không yêu cầu AI kiểm tra các trường hợp như `null`, danh sách rỗng hoặc các trường hợp có thể làm chương trình bị lỗi.
- **Thiếu Format (Định dạng đầu ra):** Không yêu cầu AI giải thích lỗi, đề xuất cách sửa hoặc sinh mã kiểm thử.

### Hệ quả

AI chỉ nhận xét rằng:

- Code đúng cú pháp Java.
- Có thể biên dịch.
- Có thể tính trung bình khi danh sách có dữ liệu.

Trong khi lại bỏ sót các lỗi logic quan trọng:

- **NullPointerException**
    - Khi `numbers == null`
    - Vòng lặp `for` sẽ gây lỗi.

- **ArithmeticException / Sai kết quả**
    - Khi `numbers.isEmpty()`
    - Chia cho 0 hoặc trả về giá trị không mong muốn.

Như vậy prompt quá chung chung nên AI không thực hiện kiểm thử theo các trường hợp biên.

---

# 2. Prompt tối ưu

> Hãy đóng vai là một **Chuyên gia Kiểm thử phần mềm (QA/Tester) nhiều kinh nghiệm trong Java**.
>
> Tôi sẽ cung cấp một đoạn mã Java bên dưới.
>
> **Nhiệm vụ của bạn gồm các bước sau:**
>
> 1. Phân tích chức năng của đoạn mã.
> 2. Tìm tất cả các lỗi logic và các trường hợp biên (Edge Cases) có thể làm chương trình bị lỗi.
> 3. Giải thích nguyên nhân gây lỗi và hậu quả của từng lỗi.
> 4. Đề xuất cách sửa theo Best Practice của Java.
> 5. Sinh lại toàn bộ mã nguồn Java đã sửa hoàn chỉnh.
> 6. Viết đầy đủ JUnit 5 Test Case để kiểm thử:
     >    - Danh sách bình thường
>    - Danh sách chỉ có 1 phần tử
>    - Danh sách rỗng
>    - Danh sách bằng `null`
>    - Danh sách chứa số âm
>
> **Yêu cầu:**
>
> - Sử dụng Java 17.
> - Code sạch theo chuẩn OOP.
> - Có chú thích tiếng Việt.
> - Trả lời bằng Markdown.
> - Bao gồm:
    >   - Phân tích lỗi
>   - Code Java đã sửa
>   - JUnit Test Case

### Đoạn code cần kiểm tra

```java
public class AverageCalculator {

    public static double calculateAverage(List<Integer> numbers) {

        int sum = 0;

        for (int num : numbers) {

            sum += num;

        }

        return (double) sum / numbers.size();

    }

}
```

---

# 3. Phản hồi từ AI sau khi chạy Prompt tối ưu

````markdown
# Phân tích lỗi

## Lỗi 1: NullPointerException

Nếu:

```java
numbers == null
```

thì vòng lặp

```java
for (int num : numbers)
```

sẽ phát sinh **NullPointerException**.

---

## Lỗi 2: IllegalArgumentException

Nếu:

```java
numbers.isEmpty()
```

thì việc tính trung bình không có ý nghĩa.

Do đó cần chủ động ném ra:

```java
IllegalArgumentException
```

để thông báo dữ liệu đầu vào không hợp lệ.

---

# Code Java đã sửa

```java
import java.util.List;

public class AverageCalculator {

    public static double calculateAverage(List<Integer> numbers) {

        // Kiểm tra null
        if (numbers == null) {
            throw new IllegalArgumentException("Danh sách không được null.");
        }

        // Kiểm tra rỗng
        if (numbers.isEmpty()) {
            throw new IllegalArgumentException("Danh sách không được rỗng.");
        }

        int sum = 0;

        for (int num : numbers) {
            sum += num;
        }

        return (double) sum / numbers.size();
    }
}
```

---

# JUnit 5 Test Case

```java
import org.junit.jupiter.api.Test;

import java.util.Arrays;
import java.util.Collections;

import static org.junit.jupiter.api.Assertions.*;

class AverageCalculatorTest {

    @Test
    void testNormalList() {
        assertEquals(2.5,
                AverageCalculator.calculateAverage(Arrays.asList(2, 3)),
                0.0001);
    }

    @Test
    void testSingleElement() {
        assertEquals(10.0,
                AverageCalculator.calculateAverage(Arrays.asList(10)),
                0.0001);
    }

    @Test
    void testNegativeNumbers() {
        assertEquals(-2.0,
                AverageCalculator.calculateAverage(Arrays.asList(-1, -2, -3)),
                0.0001);
    }

    @Test
    void testEmptyList() {
        assertThrows(
                IllegalArgumentException.class,
                () -> AverageCalculator.calculateAverage(Collections.emptyList())
        );
    }

    @Test
    void testNullList() {
        assertThrows(
                IllegalArgumentException.class,
                () -> AverageCalculator.calculateAverage(null)
        );
    }

}
```

---

# Kết luận

Prompt mới đã áp dụng đầy đủ **5 thành phần cốt lõi của Prompt Engineering**:

- **Role:** Đóng vai Chuyên gia QA/Tester.
- **Goal:** Phân tích lỗi, sửa mã nguồn và sinh JUnit Test.
- **Context:** Kiểm tra hàm tính trung bình trong Java.
- **Constraint:** Phải phát hiện các trường hợp biên (`null`, danh sách rỗng, số âm, một phần tử...).
- **Format:** Trả lời bằng Markdown gồm phân tích, mã Java và JUnit Test.

Nhờ vậy, AI không chỉ kiểm tra cú pháp mà còn phát hiện lỗi logic, đề xuất cách sửa và cung cấp bộ kiểm thử đầy đủ, giúp nâng cao chất lượng mã nguồn.