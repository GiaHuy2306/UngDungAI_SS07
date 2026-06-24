# BÀI 2: Tối ưu Prompt giải nghĩa Stack Trace và gỡ lỗi

## 1. Nội dung Prompt sau khi tối ưu

```text
Bạn hãy đóng vai trò là một Java Debugger có kinh nghiệm gỡ lỗi Spring Boot.

Bối cảnh:
Tôi đang chạy thử lớp PaymentProcessor trong dự án Java/Spring Boot và chương trình bị lỗi NullPointerException.

Mã nguồn gây lỗi:

import java.util.Map;

public class PaymentProcessor {

    private Map<String, Double> exchangeRates; // Chưa được khởi tạo

    public double processPayment(String currency, double amount) {
        double rate = exchangeRates.get(currency);
        return amount * rate;
    }
}

Stack Trace thực tế:

Exception in thread "main" java.lang.NullPointerException: Cannot invoke "java.util.Map.get(Object)" because "this.exchangeRates" is null
    at PaymentProcessor.processPayment(PaymentProcessor.java:7)
    at Main.main(Main.java:8)

Yêu cầu:
1. Phân tích Stack Trace và chỉ ra dòng gây lỗi.
2. Giải thích nguyên nhân gốc rễ của lỗi.
3. Đề xuất cách sửa an toàn nhất.
4. Khởi tạo exchangeRates bằng ConcurrentHashMap.
5. Không phá vỡ tính bao đóng của OOP, không để field public.
6. Cung cấp phương thức thêm hoặc cập nhật tỷ giá một cách có kiểm soát.
7. Kiểm tra currency không được null/rỗng và amount phải lớn hơn 0.
8. Nếu currency chưa có tỷ giá, ném IllegalArgumentException rõ nghĩa.
9. Trả về mã nguồn Java hoàn chỉnh và phần giải thích ngắn gọn.
```

---

## 2. Mã nguồn Java đã sửa hoàn chỉnh và giải thích lỗi do AI sinh ra

```java
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

public class PaymentProcessor {

    private final Map<String, Double> exchangeRates = new ConcurrentHashMap<>();

    public void addOrUpdateExchangeRate(String currency, double rate) {
        if (currency == null || currency.isBlank()) {
            throw new IllegalArgumentException("Currency must not be null or blank");
        }

        if (rate <= 0) {
            throw new IllegalArgumentException("Exchange rate must be greater than 0");
        }

        exchangeRates.put(currency.trim().toUpperCase(), rate);
    }

    public double processPayment(String currency, double amount) {
        if (currency == null || currency.isBlank()) {
            throw new IllegalArgumentException("Currency must not be null or blank");
        }

        if (amount <= 0) {
            throw new IllegalArgumentException("Amount must be greater than 0");
        }

        String normalizedCurrency = currency.trim().toUpperCase();

        Double rate = exchangeRates.get(normalizedCurrency);

        if (rate == null) {
            throw new IllegalArgumentException(
                    "Exchange rate not found for currency: " + normalizedCurrency
            );
        }

        return amount * rate;
    }

    public static void main(String[] args) {
        PaymentProcessor processor = new PaymentProcessor();

        processor.addOrUpdateExchangeRate("USD", 24500);
        processor.addOrUpdateExchangeRate("EUR", 26500);

        double result = processor.processPayment("USD", 10);

        System.out.println("Converted amount: " + result);
    }
}
```

### Giải thích lỗi

Lỗi xảy ra tại dòng:

```java
double rate = exchangeRates.get(currency);
```

Nguyên nhân là biến `exchangeRates` chỉ được khai báo nhưng chưa được khởi tạo, nên giá trị của nó là `null`. Khi chương trình gọi phương thức `.get()` trên một biến đang là `null`, Java ném ra `NullPointerException`.

Stack Trace cũng chỉ rõ:

```text
Cannot invoke "java.util.Map.get(Object)" because "this.exchangeRates" is null
```

Cách sửa an toàn là khởi tạo `exchangeRates` ngay trong class bằng `ConcurrentHashMap`. Việc này giúp tránh lỗi `null`, đồng thời an toàn hơn nếu nhiều luồng cùng đọc/ghi tỷ giá. Field vẫn được đặt là `private final`, không public ra ngoài, nên không phá vỡ tính bao đóng của OOP. Việc thêm hoặc cập nhật tỷ giá được thực hiện thông qua phương thức `addOrUpdateExchangeRate()`.
