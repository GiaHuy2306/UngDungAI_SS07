# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt - Clean Code

## 1. Phân tích lỗi vi phạm Clean Code

Đoạn mã `ReportGenerator` ban đầu có các lỗi chính:

* Tên hàm và biến khó hiểu: `gen`, `f`, `out`, `r`, `l`, `t`, `p`.
* Vi phạm **SRP** vì một hàm vừa đọc file, parse dữ liệu, tính tổng tiền, ghi file và in log.
* Hardcode điều kiện `"COMPLETED"` và `100`.
* Không kiểm tra `null`, chuỗi rỗng hoặc dòng dữ liệu sai định dạng.
* Dễ lỗi `ArrayIndexOutOfBoundsException` nếu dòng CSV thiếu cột.
* Dễ lỗi `NumberFormatException` nếu amount không phải số.
* Tự đóng file thủ công, không dùng `try-with-resources`.
* Dùng `System.out.println()` thay vì logging chuẩn.
* Dùng `double` cho tiền tệ, không an toàn bằng `BigDecimal`.

---

## 2. Chuỗi Prompt Cải tiến gồm 3 vòng

### Vòng 1: Robustness

```text
Bạn hãy refactor đoạn code ReportGenerator để tăng độ an toàn.

Yêu cầu:
- Kiểm tra inputPath và outputPath không được null hoặc rỗng.
- Dùng try-with-resources để đọc và ghi file.
- Xử lý IOException an toàn.
- Khi đọc từng dòng CSV, nếu dòng null, rỗng, thiếu cột hoặc amount không parse được thì bỏ qua dòng lỗi.
- Không để chương trình sập vì NumberFormatException hoặc ArrayIndexOutOfBoundsException.
- Giữ nguyên chức năng: chỉ lấy đơn hàng COMPLETED và amount > 100.
```

### Vòng 2: Clean Code & SRP

```text
Tiếp tục cải tiến code ở vòng 1 theo nguyên tắc Clean Code và SRP.

Yêu cầu:
- Tách trách nhiệm thành các phần riêng:
  + Đọc file CSV.
  + Parse dòng CSV thành OrderRecord.
  + Lọc và tính toán báo cáo.
  + Ghi file báo cáo.
- Đổi tên biến rõ nghĩa theo camelCase.
- Dùng BigDecimal để tính tiền.
- Tránh if-else lồng sâu.
- Tạo class hoặc record phù hợp như OrderRecord và ReportResult.
```

### Vòng 3: Logging & Context Tuning

```text
Tiếp tục tối ưu code ở vòng 2 theo chuẩn doanh nghiệp.

Yêu cầu:
- Tích hợp Lombok @Slf4j để logging.
- Thay System.out.println bằng log.info, log.warn, log.error.
- Không hardcode status COMPLETED và ngưỡng amount 100 trong logic.
- Truyền completedStatus và minimumAmount qua constructor hoặc tham số.
- Mã nguồn cuối cùng phải rõ ràng, dễ bảo trì, có thể dùng trong Java 17.
- Trả về mã Java hoàn chỉnh.
```

---

## 3. Mã nguồn Java hoàn chỉnh sau tối ưu

```java
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;

import java.io.BufferedReader;
import java.io.BufferedWriter;
import java.io.IOException;
import java.math.BigDecimal;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.ArrayList;
import java.util.List;
import java.util.Optional;

@Slf4j
@RequiredArgsConstructor
public class ReportGenerator {

    private final String targetStatus;
    private final BigDecimal minimumAmount;

    public void generateReport(String inputPath, String outputPath) {
        validatePath(inputPath, "inputPath");
        validatePath(outputPath, "outputPath");

        log.info("Start generating report. inputPath={}, outputPath={}", inputPath, outputPath);

        try {
            List<String> lines = readLines(Path.of(inputPath));
            List<OrderRecord> orders = parseOrders(lines);
            ReportResult reportResult = calculateReport(orders);
            writeReport(Path.of(outputPath), reportResult);

            log.info("Report generated successfully. total={}, orderCount={}",
                    reportResult.totalAmount(), reportResult.orderIds().size());

        } catch (IOException e) {
            log.error("Failed to generate report. inputPath={}, outputPath={}",
                    inputPath, outputPath, e);
            throw new ReportGenerationException("Failed to generate report", e);
        }
    }

    private void validatePath(String path, String fieldName) {
        if (path == null || path.isBlank()) {
            throw new IllegalArgumentException(fieldName + " must not be null or blank");
        }
    }

    private List<String> readLines(Path inputFile) throws IOException {
        List<String> lines = new ArrayList<>();

        try (BufferedReader reader = Files.newBufferedReader(inputFile)) {
            String line;

            while ((line = reader.readLine()) != null) {
                if (!line.isBlank()) {
                    lines.add(line);
                }
            }
        }

        log.info("Read {} lines from file {}", lines.size(), inputFile);
        return lines;
    }

    private List<OrderRecord> parseOrders(List<String> lines) {
        List<OrderRecord> orders = new ArrayList<>();

        for (String line : lines) {
            parseOrder(line).ifPresent(orders::add);
        }

        log.info("Parsed {} valid order records", orders.size());
        return orders;
    }

    private Optional<OrderRecord> parseOrder(String line) {
        String[] parts = line.split(",");

        if (parts.length < 3) {
            log.warn("Skip invalid CSV line because it has fewer than 3 columns: {}", line);
            return Optional.empty();
        }

        String orderId = parts[0].trim();
        String amountText = parts[1].trim();
        String status = parts[2].trim();

        if (orderId.isBlank() || status.isBlank()) {
            log.warn("Skip invalid CSV line because orderId or status is blank: {}", line);
            return Optional.empty();
        }

        try {
            BigDecimal amount = new BigDecimal(amountText);

            return Optional.of(new OrderRecord(orderId, amount, status));

        } catch (NumberFormatException e) {
            log.warn("Skip invalid CSV line because amount is invalid: {}", line);
            return Optional.empty();
        }
    }

    private ReportResult calculateReport(List<OrderRecord> orders) {
        BigDecimal totalAmount = BigDecimal.ZERO;
        List<String> orderIds = new ArrayList<>();

        for (OrderRecord order : orders) {
            if (isQualifiedOrder(order)) {
                totalAmount = totalAmount.add(order.amount());
                orderIds.add(order.orderId());
            }
        }

        return new ReportResult(totalAmount, orderIds);
    }

    private boolean isQualifiedOrder(OrderRecord order) {
        return targetStatus.equalsIgnoreCase(order.status())
                && order.amount().compareTo(minimumAmount) > 0;
    }

    private void writeReport(Path outputFile, ReportResult reportResult) throws IOException {
        try (BufferedWriter writer = Files.newBufferedWriter(outputFile)) {
            writer.write("Total: " + reportResult.totalAmount());
            writer.newLine();

            for (String orderId : reportResult.orderIds()) {
                writer.write("Order ID: " + orderId);
                writer.newLine();
            }
        }

        log.info("Report written to file {}", outputFile);
    }

    public record OrderRecord(
            String orderId,
            BigDecimal amount,
            String status
    ) {
    }

    public record ReportResult(
            BigDecimal totalAmount,
            List<String> orderIds
    ) {
    }

    public static class ReportGenerationException extends RuntimeException {
        public ReportGenerationException(String message, Throwable cause) {
            super(message, cause);
        }
    }
}
```

## 4. Kết luận

Sau 3 vòng refinement, mã nguồn đã an toàn và dễ bảo trì hơn: có kiểm tra input, xử lý dòng lỗi, dùng `BigDecimal`, tách trách nhiệm theo SRP, bỏ hardcode khỏi logic và thay `System.out.println()` bằng `@Slf4j`.
