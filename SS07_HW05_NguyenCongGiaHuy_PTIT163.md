# BÀI 5: Thiết kế Cổng Giải mã Cấu hình Bảo mật

## 1. Ý đồ thiết kế quy trình giải mã và kiểm thử lỗi

Module `SecurityDecryptor` dùng để giải mã mật khẩu cơ sở dữ liệu đã được mã hóa AES trong hệ thống tài chính. Vì dữ liệu liên quan đến mật khẩu là thông tin nhạy cảm, quy trình thiết kế prompt cần tập trung vào 3 điểm:

* Sinh code giải mã AES đúng kỹ thuật bằng Java 17 và `javax.crypto`.
* Bẫy lỗi an toàn khi input rỗng, key null, key sai hoặc dữ liệu mã hóa không hợp lệ.
* Ghi log bảo mật, tuyệt đối không in mật khẩu gốc, chuỗi mã hóa hoặc secret key ra log.

Việc bổ sung JUnit 5 test case giúp kiểm chứng các tình huống bình thường và các kịch bản lỗi như sai khóa, input rỗng hoặc key không hợp lệ.

---

## 2. Nội dung Prompt gửi AI

```text id="prompt-security-decryptor"
Bạn hãy đóng vai trò là Senior Java Security Engineer trong một ứng dụng tài chính.

Bối cảnh:
Tôi cần xây dựng module SecurityDecryptor để giải mã mật khẩu cơ sở dữ liệu đã được mã hóa bằng AES. Chuỗi mật khẩu mã hóa có thể được truyền từ file cấu hình hoặc biến môi trường.

Yêu cầu sinh mã nguồn:
1. Viết class Java 17 tên SecurityDecryptor.
2. Có phương thức:
   public String decrypt(String encryptedPassword, String secretKey)
3. Sử dụng thuật toán AES và thư viện bảo mật mặc định của Java:
   - javax.crypto.Cipher
   - javax.crypto.spec.SecretKeySpec
   - java.util.Base64
4. encryptedPassword là chuỗi Base64 của dữ liệu đã mã hóa.
5. secretKey phải được kiểm tra hợp lệ trước khi giải mã.
6. Nếu encryptedPassword null hoặc rỗng thì ném DecryptionException.
7. Nếu secretKey null hoặc rỗng thì ném DecryptionException.
8. Nếu secretKey sai độ dài hoặc không hợp lệ thì bắt InvalidKeyException và ném DecryptionException.
9. Nếu sai khóa giải mã hoặc dữ liệu mã hóa bị hỏng thì bắt BadPaddingException, IllegalBlockSizeException hoặc IllegalArgumentException và ném DecryptionException.
10. Tích hợp Lombok @Slf4j để ghi log.
11. Log phải an toàn, không được in encryptedPassword, secretKey hoặc password sau giải mã.
12. Viết thêm custom exception DecryptionException.
13. Viết JUnit 5 test class để kiểm thử:
    - Giải mã thành công.
    - encryptedPassword null.
    - encryptedPassword rỗng.
    - secretKey null.
    - secretKey rỗng.
    - secretKey sai.
    - encryptedPassword không phải Base64.
14. Test có thể dùng helper encrypt() nội bộ để tạo dữ liệu mã hóa mẫu.
15. Trả về mã nguồn Java hoàn chỉnh và giải thích ngắn gọn.

Kịch bản What-if cần phân tích:
- Chuyện gì xảy ra nếu chuỗi mật khẩu bị rỗng?
- Chuyện gì xảy ra nếu secretKey bị null?
- Chuyện gì xảy ra nếu secretKey sai?
- Làm thế nào để bắt BadPaddingException, InvalidKeyException và ném DecryptionException?
- Làm thế nào để ghi log lỗi mà không làm rò rỉ dữ liệu nhạy cảm?
```

---

# 3. Minh chứng thực tế: Text log phản hồi AI

## 3.1. Phân tích kịch bản What-if

### Trường hợp encryptedPassword rỗng hoặc null

Nếu `encryptedPassword` bị null hoặc rỗng, hệ thống không có dữ liệu để giải mã. Nếu vẫn tiếp tục xử lý, code có thể phát sinh lỗi không rõ nghĩa như `NullPointerException` hoặc lỗi decode Base64.

Cách xử lý đúng là kiểm tra ngay từ đầu và ném `DecryptionException` với thông báo an toàn:

```text id="whatif1"
Encrypted password must not be null or blank
```

Không được log giá trị thật của `encryptedPassword`.

---

### Trường hợp secretKey null hoặc rỗng

Nếu `secretKey` null hoặc rỗng, hệ thống không thể tạo AES key. Đây là lỗi cấu hình nghiêm trọng.

Cách xử lý đúng là ném `DecryptionException` trước khi gọi `Cipher`.

```text id="whatif2"
Secret key must not be null or blank
```

Không được log giá trị thật của `secretKey`.

---

### Trường hợp secretKey sai

Nếu secret key sai nhưng vẫn đúng độ dài AES, quá trình giải mã có thể ném `BadPaddingException` hoặc `IllegalBlockSizeException`. Đây thường là dấu hiệu dữ liệu không thể giải mã bằng key hiện tại.

Cách xử lý đúng:

* Bắt `BadPaddingException`.
* Bắt `IllegalBlockSizeException`.
* Bắt `InvalidKeyException`.
* Chuyển thành `DecryptionException`.
* Log lỗi chung chung, không lộ password hoặc key.

---

## 3.2. Mã nguồn SecurityDecryptor hoàn chỉnh

```java id="security-decryptor"
package com.quickpay.security;

import lombok.extern.slf4j.Slf4j;

import javax.crypto.BadPaddingException;
import javax.crypto.Cipher;
import javax.crypto.IllegalBlockSizeException;
import javax.crypto.spec.SecretKeySpec;
import java.nio.charset.StandardCharsets;
import java.security.InvalidKeyException;
import java.util.Base64;

@Slf4j
public class SecurityDecryptor {

    private static final String AES_ALGORITHM = "AES";

    public String decrypt(String encryptedPassword, String secretKey) {
        validateInput(encryptedPassword, secretKey);

        try {
            byte[] decodedEncryptedPassword = Base64.getDecoder().decode(encryptedPassword);
            SecretKeySpec keySpec = buildSecretKey(secretKey);

            Cipher cipher = Cipher.getInstance(AES_ALGORITHM);
            cipher.init(Cipher.DECRYPT_MODE, keySpec);

            byte[] decryptedBytes = cipher.doFinal(decodedEncryptedPassword);

            log.info("Database password decrypted successfully");

            return new String(decryptedBytes, StandardCharsets.UTF_8);

        } catch (InvalidKeyException e) {
            log.error("Invalid AES key while decrypting database password");
            throw new DecryptionException("Invalid secret key for AES decryption", e);

        } catch (BadPaddingException | IllegalBlockSizeException e) {
            log.error("Failed to decrypt database password because encrypted data or key is invalid");
            throw new DecryptionException("Failed to decrypt database password", e);

        } catch (IllegalArgumentException e) {
            log.error("Encrypted password is not valid Base64");
            throw new DecryptionException("Encrypted password format is invalid", e);

        } catch (Exception e) {
            log.error("Unexpected error while decrypting database password");
            throw new DecryptionException("Unexpected decryption error", e);
        }
    }

    private void validateInput(String encryptedPassword, String secretKey) {
        if (encryptedPassword == null || encryptedPassword.isBlank()) {
            throw new DecryptionException("Encrypted password must not be null or blank");
        }

        if (secretKey == null || secretKey.isBlank()) {
            throw new DecryptionException("Secret key must not be null or blank");
        }
    }

    private SecretKeySpec buildSecretKey(String secretKey) {
        byte[] keyBytes = secretKey.getBytes(StandardCharsets.UTF_8);

        if (keyBytes.length != 16 && keyBytes.length != 24 && keyBytes.length != 32) {
            throw new DecryptionException(
                    "Invalid AES key length. Secret key must be 16, 24, or 32 bytes"
            );
        }

        return new SecretKeySpec(keyBytes, AES_ALGORITHM);
    }
}
```

---

## 3.3. Custom Exception

```java id="decryption-exception"
package com.quickpay.security;

public class DecryptionException extends RuntimeException {

    public DecryptionException(String message) {
        super(message);
    }

    public DecryptionException(String message, Throwable cause) {
        super(message, cause);
    }
}
```

---

## 3.4. JUnit 5 Test Case

```java id="security-decryptor-test"
package com.quickpay.security;

import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;

import javax.crypto.Cipher;
import javax.crypto.spec.SecretKeySpec;
import java.nio.charset.StandardCharsets;
import java.util.Base64;

import static org.junit.jupiter.api.Assertions.*;

class SecurityDecryptorTest {

    private final SecurityDecryptor securityDecryptor = new SecurityDecryptor();

    private static final String VALID_SECRET_KEY = "1234567890123456";
    private static final String WRONG_SECRET_KEY = "6543210987654321";

    @Test
    @DisplayName("Should decrypt password successfully")
    void shouldDecryptPasswordSuccessfully() throws Exception {
        String rawPassword = "dbPassword@123";
        String encryptedPassword = encrypt(rawPassword, VALID_SECRET_KEY);

        String result = securityDecryptor.decrypt(encryptedPassword, VALID_SECRET_KEY);

        assertEquals(rawPassword, result);
    }

    @Test
    @DisplayName("Should throw DecryptionException when encrypted password is null")
    void shouldThrowExceptionWhenEncryptedPasswordIsNull() {
        assertThrows(
                DecryptionException.class,
                () -> securityDecryptor.decrypt(null, VALID_SECRET_KEY)
        );
    }

    @Test
    @DisplayName("Should throw DecryptionException when encrypted password is blank")
    void shouldThrowExceptionWhenEncryptedPasswordIsBlank() {
        assertThrows(
                DecryptionException.class,
                () -> securityDecryptor.decrypt("   ", VALID_SECRET_KEY)
        );
    }

    @Test
    @DisplayName("Should throw DecryptionException when secret key is null")
    void shouldThrowExceptionWhenSecretKeyIsNull() {
        String encryptedPassword = "dummyEncryptedPassword";

        assertThrows(
                DecryptionException.class,
                () -> securityDecryptor.decrypt(encryptedPassword, null)
        );
    }

    @Test
    @DisplayName("Should throw DecryptionException when secret key is blank")
    void shouldThrowExceptionWhenSecretKeyIsBlank() {
        String encryptedPassword = "dummyEncryptedPassword";

        assertThrows(
                DecryptionException.class,
                () -> securityDecryptor.decrypt(encryptedPassword, " ")
        );
    }

    @Test
    @DisplayName("Should throw DecryptionException when secret key length is invalid")
    void shouldThrowExceptionWhenSecretKeyLengthIsInvalid() {
        String encryptedPassword = "dummyEncryptedPassword";
        String invalidLengthKey = "short-key";

        assertThrows(
                DecryptionException.class,
                () -> securityDecryptor.decrypt(encryptedPassword, invalidLengthKey)
        );
    }

    @Test
    @DisplayName("Should throw DecryptionException when secret key is wrong")
    void shouldThrowExceptionWhenSecretKeyIsWrong() throws Exception {
        String rawPassword = "dbPassword@123";
        String encryptedPassword = encrypt(rawPassword, VALID_SECRET_KEY);

        assertThrows(
                DecryptionException.class,
                () -> securityDecryptor.decrypt(encryptedPassword, WRONG_SECRET_KEY)
        );
    }

    @Test
    @DisplayName("Should throw DecryptionException when encrypted password is not Base64")
    void shouldThrowExceptionWhenEncryptedPasswordIsNotBase64() {
        String invalidBase64 = "not-a-valid-base64@@@";

        assertThrows(
                DecryptionException.class,
                () -> securityDecryptor.decrypt(invalidBase64, VALID_SECRET_KEY)
        );
    }

    private String encrypt(String rawPassword, String secretKey) throws Exception {
        SecretKeySpec keySpec = new SecretKeySpec(
                secretKey.getBytes(StandardCharsets.UTF_8),
                "AES"
        );

        Cipher cipher = Cipher.getInstance("AES");
        cipher.init(Cipher.ENCRYPT_MODE, keySpec);

        byte[] encryptedBytes = cipher.doFinal(
                rawPassword.getBytes(StandardCharsets.UTF_8)
        );

        return Base64.getEncoder().encodeToString(encryptedBytes);
    }
}
```

---

## 3.5. Giải thích mã nguồn

Class `SecurityDecryptor` dùng `Cipher` của `javax.crypto` để giải mã chuỗi mật khẩu đã mã hóa bằng AES. Dữ liệu đầu vào `encryptedPassword` được giả định là chuỗi Base64.

Các lỗi được xử lý an toàn:

* `encryptedPassword` null hoặc rỗng: ném `DecryptionException`.
* `secretKey` null hoặc rỗng: ném `DecryptionException`.
* key sai độ dài AES: ném `DecryptionException`.
* sai khóa giải mã: bắt `BadPaddingException` hoặc `IllegalBlockSizeException`.
* key không hợp lệ: bắt `InvalidKeyException`.
* chuỗi không phải Base64: bắt `IllegalArgumentException`.

Phần logging chỉ ghi trạng thái lỗi tổng quát, không in ra mật khẩu gốc, chuỗi mã hóa hoặc secret key. Điều này giúp giảm nguy cơ rò rỉ thông tin nhạy cảm trong file log.

---

## 4. Kết luận

Quy trình prompt trên giúp AI sinh mã theo hướng an toàn cho ứng dụng tài chính: kiểm tra input, xử lý lỗi giải mã, dùng exception tùy chỉnh, không rò rỉ dữ liệu nhạy cảm qua log và có JUnit 5 test case bao phủ các kịch bản lỗi quan trọng.
