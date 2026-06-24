# BÀI 4: Phân tích & Lựa chọn Prompt yêu cầu thêm test case

## 1. Đáp án lựa chọn

**Chọn phương án B.**

Phương án B là prompt tốt nhất vì mô tả rõ vai trò, công nghệ kiểm thử, phạm vi test, ràng buộc bắt buộc và các trường hợp biên cần bao phủ.

---

## 2. Vì sao phương án B tối ưu?

Phương án B tối ưu vì áp dụng tốt các kỹ năng đặt prompt kiểm thử logic:

### Xác định rõ vai trò

Prompt yêu cầu AI đóng vai **Senior QA Engineer**, giúp AI tập trung vào tư duy kiểm thử, bao phủ lỗi và edge cases.

### Xác định rõ framework

Prompt chỉ rõ cần dùng:

```text
JUnit 5
Assertions
Parameterized Test
@ParameterizedTest
@ValueSource
```

Nhờ đó, AI ít có khả năng sinh test sai framework hoặc dùng cú pháp cũ của JUnit 4.

### Bao phủ logic nghiệp vụ

Prompt nêu rõ quy tắc mật khẩu hợp lệ:

* Độ dài từ 8 đến 20 ký tự.
* Có chữ hoa.
* Có chữ thường.
* Có chữ số.
* Có ký tự đặc biệt.

### Bao phủ edge cases

Prompt yêu cầu kiểm thử các trường hợp quan trọng:

* `null`
* Chuỗi rỗng
* Có khoảng trắng
* Quá ngắn 7 ký tự
* Quá dài 21 ký tự
* Thiếu chữ hoa
* Thiếu số
* Thiếu ký tự đặc biệt

Điều này giúp bộ test không chỉ kiểm thử trường hợp đúng, mà còn phát hiện lỗi ở dữ liệu biên.

### Định dạng đầu ra rõ ràng

Prompt yêu cầu:

```text
Mã nguồn Java JUnit 5 hoàn chỉnh kèm giải thích tiếng Việt
```

Vì vậy, kết quả dễ đọc, dễ nộp và có thể chạy thử.

---

## 3. Lý do loại trừ các phương án còn lại

### Phương án A

```text
"Hãy viết unit test cho class PasswordValidator của tôi, test các trường hợp mật khẩu hợp lệ và không hợp lệ."
```

Nhược điểm:

* Quá chung chung.
* Không chỉ rõ dùng JUnit 5.
* Không yêu cầu Parameterized Test.
* Không liệt kê edge cases.
* AI có thể chỉ viết vài test đơn giản, thiếu kiểm thử biên.
* Không nhắc đến `null`, độ dài 7/21 ký tự, thiếu từng thành phần bắt buộc.

### Phương án C

```text
"Hãy viết lại hàm PasswordValidator sử dụng regex ngắn hơn để tôi không phải viết unit test."
```

Nhược điểm:

* Sai mục tiêu đề bài vì yêu cầu là viết unit test, không phải viết lại logic.
* “Không phải viết unit test” là tư duy nguy hiểm trong kiểm thử phần mềm.
* Regex ngắn hơn không đồng nghĩa với đúng hơn hoặc dễ bảo trì hơn.
* Không kiểm chứng được các trường hợp biên.
* Có thể làm thay đổi hành vi class ban đầu.

---

## 4. Mã nguồn JUnit 5 test class dựa trên prompt tối ưu

```java
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.NullSource;
import org.junit.jupiter.params.provider.ValueSource;

import static org.junit.jupiter.api.Assertions.*;

class PasswordValidatorTest {

    private final PasswordValidator passwordValidator = new PasswordValidator();

    @ParameterizedTest
    @ValueSource(strings = {
            "Abcdef1@",
            "StrongPass1#",
            "Valid123$",
            "Aabcdef1%",
            "Abcdefghij12345@X"
    })
    @DisplayName("Should return true for valid passwords")
    void shouldReturnTrueForValidPasswords(String password) {
        assertTrue(passwordValidator.isValid(password));
    }

    @ParameterizedTest
    @NullSource
    @ValueSource(strings = {
            "",
            " ",
            "Abc1@",
            "Abcdef1",
            "abcdef1@",
            "ABCDEF1@",
            "Abcdefgh@",
            "Abcdef12",
            "Abc def1@",
            "Abcdefghijklmnopqrs1@"
    })
    @DisplayName("Should return false for invalid passwords")
    void shouldReturnFalseForInvalidPasswords(String password) {
        assertFalse(passwordValidator.isValid(password));
    }

    @Test
    @DisplayName("Should return true for password with exactly 8 characters")
    void shouldReturnTrueForPasswordWithExactly8Characters() {
        assertTrue(passwordValidator.isValid("Abcdef1@"));
    }

    @Test
    @DisplayName("Should return true for password with exactly 20 characters")
    void shouldReturnTrueForPasswordWithExactly20Characters() {
        assertTrue(passwordValidator.isValid("Abcdefghijklmnopq1@"));
    }

    @Test
    @DisplayName("Should return false for password with 7 characters")
    void shouldReturnFalseForPasswordWith7Characters() {
        assertFalse(passwordValidator.isValid("Abcd1@x"));
    }

    @Test
    @DisplayName("Should return false for password with 21 characters")
    void shouldReturnFalseForPasswordWith21Characters() {
        assertFalse(passwordValidator.isValid("Abcdefghijklmnopqr1@x"));
    }
}
```

---

## 5. Giải thích ngắn gọn test case

Bộ test trên kiểm thử cả trường hợp hợp lệ và không hợp lệ. Các test quan trọng gồm mật khẩu đúng chuẩn, `null`, chuỗi rỗng, thiếu chữ hoa, thiếu chữ thường, thiếu số, thiếu ký tự đặc biệt, có khoảng trắng, độ dài đúng biên 8 và 20 ký tự, quá ngắn 7 ký tự và quá dài 21 ký tự.

Nhờ sử dụng `@ParameterizedTest`, nhiều input được kiểm thử trong cùng một test method, giúp code test gọn hơn và dễ mở rộng.
