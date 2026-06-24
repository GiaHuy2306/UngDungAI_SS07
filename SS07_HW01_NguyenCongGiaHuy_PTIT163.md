# BÀI 1: Phân tích & Lựa chọn Prompt viết hàm Java XML

## 1. Đáp án lựa chọn

**Chọn phương án B.**

Phương án B là tối ưu nhất vì mô tả rõ vai trò, đầu vào, đầu ra, logic xử lý, ràng buộc kỹ thuật, ngoại lệ cần xử lý và yêu cầu AI thực hiện dry-run trước khi sinh mã nguồn.

---

## 2. Vì sao phương án B tối ưu?

Phương án B có đủ 4 cấu phần kỹ thuật quan trọng:

### Input

Prompt mô tả rõ đầu vào là:

```text
Một chuỗi XML đại diện cho danh sách giao dịch.
Mỗi nút giao dịch gồm: <id>, <amount>, <status>.
```

Điều này giúp AI hiểu chính xác dữ liệu cần đọc và cấu trúc XML cần phân tích.

### Processing

Prompt yêu cầu rõ quy trình xử lý:

```text
Sử dụng thư viện XML tích hợp sẵn của Java như DOM hoặc SAX Parser.
Kiểm tra amount > 0.
Kiểm tra id không null hoặc rỗng.
Nếu XML lỗi định dạng thì phải bắt lỗi parsing.
Nếu dữ liệu không hợp lệ thì ném InvalidTransactionException.
```

Nhờ đó, AI ít có khả năng bỏ sót kiểm tra dữ liệu biên hoặc lỗi cú pháp XML.

### Output

Prompt xác định rõ đầu ra:

```text
Trả về List<TransactionDTO>.
TransactionDTO là Java record gồm String id, double amount, String status.
```

Output rõ ràng giúp code được sinh ra đúng kiểu dữ liệu mong muốn.

### Language

Prompt chỉ định rõ:

```text
Java 17
Java record
Thư viện XML tích hợp sẵn của Java
```

Điều này giúp AI không dùng nhầm thư viện ngoài hoặc cú pháp không phù hợp.

### Kỹ thuật Dry-run CoT

Phương án B yêu cầu AI:

1. Viết pseudocode.
2. Dry-run với XML lỗi thiếu thẻ đóng `</id>`.
3. Sau đó mới sinh code.

Điều này giúp kiểm tra trước logic xử lý lỗi XML parsing, đặc biệt với dữ liệu lỗi định dạng. Đây là điểm mạnh nhất của phương án B.

---

## 3. Lý do loại trừ các phương án còn lại

### Phương án A

```text
"Viết hộ tôi một hàm Java đọc chuỗi XML giao dịch và trả về danh sách TransactionDTO. Hãy bắt các lỗi dữ liệu."
```

Nhược điểm:

* Quá chung chung.
* Không nêu rõ version Java.
* Không mô tả cấu trúc XML.
* Không chỉ rõ trường nào cần kiểm tra.
* Không nói rõ `amount > 0`, `id không rỗng`.
* Không yêu cầu xử lý lỗi XML parsing.
* Không có dry-run để kiểm chứng logic.

Do đó, AI có thể sinh code thiếu kiểm tra biên hoặc xử lý lỗi không đầy đủ.

### Phương án C

```text
"Hãy viết một class Java sử dụng Java Stream API song song và Spring XML Reader để đọc chuỗi XML giao dịch với hiệu năng cực cao, bỏ qua các dòng lỗi và lưu thẳng vào database."
```

Nhược điểm:

* Sai trọng tâm bài toán vì yêu cầu lưu thẳng vào database trong khi đề chỉ yêu cầu map sang `TransactionDTO`.
* “Bỏ qua các dòng lỗi” trái với yêu cầu đề bài là phải ném `InvalidTransactionException`.
* Dùng Spring XML Reader không cần thiết, làm tăng phụ thuộc framework.
* Dùng parallel Stream với XML parsing có thể gây phức tạp và khó kiểm soát lỗi.
* Tập trung quá mức vào hiệu năng nhưng bỏ qua tính đúng đắn và kiểm duyệt dữ liệu.

Do đó, phương án C có nguy cơ làm sai logic nghiệp vụ.

---

## 4. Mã nguồn Java hoàn chỉnh dựa trên phương án B

```java
import org.w3c.dom.Document;
import org.w3c.dom.Element;
import org.w3c.dom.Node;
import org.w3c.dom.NodeList;
import org.xml.sax.InputSource;
import org.xml.sax.SAXException;

import javax.xml.parsers.DocumentBuilder;
import javax.xml.parsers.DocumentBuilderFactory;
import javax.xml.parsers.ParserConfigurationException;
import java.io.StringReader;
import java.util.ArrayList;
import java.util.List;

public class TransactionXmlParser {

    public List<TransactionDTO> parseTransactions(String xml) {
        if (xml == null || xml.isBlank()) {
            throw new InvalidTransactionException("XML input must not be null or blank");
        }

        try {
            DocumentBuilderFactory factory = DocumentBuilderFactory.newInstance();

            // Chống XXE attack khi parse XML
            factory.setFeature("http://apache.org/xml/features/disallow-doctype-decl", true);
            factory.setFeature("http://xml.org/sax/features/external-general-entities", false);
            factory.setFeature("http://xml.org/sax/features/external-parameter-entities", false);
            factory.setExpandEntityReferences(false);

            DocumentBuilder builder = factory.newDocumentBuilder();
            Document document = builder.parse(new InputSource(new StringReader(xml)));
            document.getDocumentElement().normalize();

            NodeList transactionNodes = document.getElementsByTagName("transaction");
            List<TransactionDTO> transactions = new ArrayList<>();

            for (int i = 0; i < transactionNodes.getLength(); i++) {
                Node node = transactionNodes.item(i);

                if (node.getNodeType() == Node.ELEMENT_NODE) {
                    Element transactionElement = (Element) node;

                    String id = getRequiredText(transactionElement, "id");
                    String amountText = getRequiredText(transactionElement, "amount");
                    String status = getRequiredText(transactionElement, "status");

                    validateId(id);

                    double amount = parseAmount(amountText);
                    validateAmount(amount);

                    transactions.add(new TransactionDTO(id, amount, status));
                }
            }

            return transactions;

        } catch (ParserConfigurationException | SAXException e) {
            throw new InvalidTransactionException("Invalid XML format", e);
        } catch (Exception e) {
            if (e instanceof InvalidTransactionException) {
                throw e;
            }
            throw new InvalidTransactionException("Failed to parse transaction XML", e);
        }
    }

    private String getRequiredText(Element parent, String tagName) {
        NodeList nodes = parent.getElementsByTagName(tagName);

        if (nodes.getLength() == 0 || nodes.item(0) == null) {
            throw new InvalidTransactionException("Missing required tag: " + tagName);
        }

        String text = nodes.item(0).getTextContent();

        if (text == null || text.isBlank()) {
            throw new InvalidTransactionException("Tag must not be blank: " + tagName);
        }

        return text.trim();
    }

    private void validateId(String id) {
        if (id == null || id.isBlank()) {
            throw new InvalidTransactionException("Transaction id must not be blank");
        }
    }

    private double parseAmount(String amountText) {
        try {
            return Double.parseDouble(amountText);
        } catch (NumberFormatException e) {
            throw new InvalidTransactionException("Amount must be a valid number: " + amountText, e);
        }
    }

    private void validateAmount(double amount) {
        if (amount <= 0) {
            throw new InvalidTransactionException("Amount must be greater than 0");
        }
    }

    public record TransactionDTO(
            String id,
            double amount,
            String status
    ) {
    }

    public static class InvalidTransactionException extends RuntimeException {
        public InvalidTransactionException(String message) {
            super(message);
        }

        public InvalidTransactionException(String message, Throwable cause) {
            super(message, cause);
        }
    }

    public static void main(String[] args) {
        String xml = """
                <transactions>
                    <transaction>
                        <id>TXN001</id>
                        <amount>150000</amount>
                        <status>SUCCESS</status>
                    </transaction>
                    <transaction>
                        <id>TXN002</id>
                        <amount>200000</amount>
                        <status>PENDING</status>
                    </transaction>
                </transactions>
                """;

        TransactionXmlParser parser = new TransactionXmlParser();
        List<TransactionDTO> result = parser.parseTransactions(xml);

        result.forEach(System.out::println);
    }
}
```

---

## 5. Kết luận

Phương án B là prompt tốt nhất vì có đầy đủ thông tin kỹ thuật, ràng buộc xử lý lỗi, yêu cầu dry-run và định dạng đầu ra rõ ràng. Phương án A quá mơ hồ, còn phương án C sai trọng tâm và có nguy cơ làm sai yêu cầu nghiệp vụ.
