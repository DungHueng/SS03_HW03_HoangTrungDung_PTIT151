# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Code Tracing & AI Verification)
## Phân tích lý do Prompt thô thất bại
### Prompt:
"Code này có chạy được không?"
#### Prompt này thất bại vì quá chung chung và không yêu cầu AI phân tích các trường hợp biên. AI thường chỉ kiểm tra cú pháp và luồng chạy cơ bản nên dễ kết luận rằng chương trình chạy được.

### Các vấn đề bị bỏ sót:
- numbers == null → gây NullPointerException.
- numbers.isEmpty() → phép chia cho 0, kết quả không hợp lệ.
- Không yêu cầu AI đóng vai trò kiểm thử (QA/Tester).
- Không yêu cầu tìm lỗi logic hoặc đề xuất cách sửa.

## Prompt tối ưu
### Bối cảnh
Đây là hàm tính giá trị trung bình của danh sách số nguyên trong Java.
### Ràng buộc
- Chỉ rõ tất cả lỗi tiềm ẩn.
- Giải thích nguyên nhân và hậu quả của từng lỗi.
- Kiểm tra các trường hợp:
  * numbers == null
  * numbers.isEmpty()
- Sinh phiên bản mã nguồn đã sửa lỗi hoàn chỉnh.
- Sinh JUnit Test Case để kiểm thử các trường hợp biên trên.
### Định dạng đầu ra
- Danh sách lỗi phát hiện được.
- Mã nguồn Java đã sửa.
- Mã nguồn JUnit Test.
- Giải thích ngắn gọn cho từng test case.

## Code Java đã sửa
import java.util.List;

public class AverageCalculator {

    public static double calculateAverage(List<Integer> numbers) {

        if (numbers == null || numbers.isEmpty()) {
            throw new IllegalArgumentException(
                    "Danh sách số không được null hoặc rỗng"
            );
        }

        int sum = 0;

        for (int num : numbers) {
            sum += num;
        }

        return (double) sum / numbers.size();
    }
}

## JUnit Test Case
import org.junit.jupiter.api.Test;

import java.util.Arrays;
import java.util.Collections;
import java.util.List;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;

public class AverageCalculatorTest {

    @Test
    void shouldThrowExceptionWhenListIsNull() {
        assertThrows(
                IllegalArgumentException.class,
                () -> AverageCalculator.calculateAverage(null)
        );
    }

    @Test
    void shouldThrowExceptionWhenListIsEmpty() {
        assertThrows(
                IllegalArgumentException.class,
                () -> AverageCalculator.calculateAverage(Collections.emptyList())
        );
    }

    @Test
    void shouldCalculateAverageWithValidNumbers() {
        List<Integer> numbers = Arrays.asList(10, 20, 30);

        double result = AverageCalculator.calculateAverage(numbers);

        assertEquals(20.0, result);
    }

    @Test
    void shouldCalculateAverageWithNegativeAndPositiveNumbers() {
        List<Integer> numbers = Arrays.asList(-10, 0, 10, 20);

        double result = AverageCalculator.calculateAverage(numbers);

        assertEquals(5.0, result);
    }
}
