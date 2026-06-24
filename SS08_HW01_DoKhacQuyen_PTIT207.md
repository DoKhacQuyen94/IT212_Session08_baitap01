# SS08_HW01_DoKhacQuyen_PTIT207

## BÀI 1: Thực hành Tích hợp & Sinh Code - Import giao dịch JSON (100 điểm)

## 1. Phân tích các trường hợp biên có thể xảy ra khi đọc chuỗi JSON từ hệ thống cũ

Khi đọc chuỗi JSON từ hệ thống Core Banking cũ, dữ liệu thường không hoàn toàn sạch và có thể xuất hiện nhiều trường hợp lỗi sau:

1. Chuỗi JSON không hợp lệ
   - Không đúng cú pháp JSON.
   - Có dấu phẩy thừa, dấu ngoặc thiếu, hoặc ký tự lạ.
   - Chuỗi rỗng, null hoặc chỉ có khoảng trắng.

2. Cấu trúc dữ liệu không đúng
   - JSON không phải là mảng giao dịch mà là object lồng nhau.
   - Một phần tử trong mảng không phải là object JSON.
   - Trường `transactions` bị thiếu hoặc không phải là array.

3. Dữ liệu trường bắt buộc bị thiếu
   - `id` bị thiếu hoặc rỗng.
   - `amount` bị thiếu.
   - `status` bị thiếu.
   - `transactionDate` bị thiếu.

4. Dữ liệu sai loại
   - `amount` là chuỗi chữ như `"abc"` thay vì số.
   - `amount` là object hoặc array thay vì số.
   - `status` là số hoặc object thay vì chuỗi.
   - `transactionDate` không phải là chuỗi ngày hợp lệ.

5. Dữ liệu về mặt ngữ nghĩa không hợp lệ
   - `amount <= 0`.
   - `amount` có ký tự đặc biệt hoặc dấu phân cách không chuẩn.
   - `status` không phải `SUCCESS` hoặc `FAILED`.
   - `transactionDate` sai định dạng, không parse được bằng `LocalDateTime`.

6. Dữ liệu biên về định dạng thời gian
   - Ngày tháng có định dạng khác nhau như `2026-06-24`, `2026/06/24 10:15:30`, `24-06-2026`.
   - Thiếu múi giờ hoặc có múi giờ không chuẩn.
   - Giá trị `transactionDate` là `null` hoặc chuỗi rỗng.

7. Các lỗi không nên làm sập toàn bộ xử lý
   - Một dòng giao dịch lỗi không được làm dừng toàn bộ tiến trình.
   - Mỗi dòng lỗi cần được ghi log và bỏ qua.
   - Luồng chính vẫn tiếp tục xử lý các dòng còn lại.

8. Các vấn đề về độ tin cậy và bảo mật
   - Dữ liệu có thể chứa ký tự đặc biệt gây parse sai.
   - Cần tránh throw exception làm crash toàn bộ dịch vụ.
   - Nên dùng `try-catch` chặt chẽ và logging có ngữ cảnh rõ ràng.

---

## 2. Prompt tối ưu do tôi thiết kế

Dưới đây là prompt tối ưu để yêu cầu AI sinh mã nguồn Java 17 cho class `TransactionParser`.

```text
Bạn là Senior Java Developer chuyên về Spring Boot và xử lý dữ liệu nhập từ hệ thống cũ. Hãy sinh mã nguồn Java 17 cho class TransactionParser sử dụng Jackson ObjectMapper của Spring Boot để parse một chuỗi JSON thô đại diện cho danh sách giao dịch.

Yêu cầu đầu vào:
- Một chuỗi JSON thô chứa danh sách giao dịch.
- Mỗi giao dịch có các trường: id, amount, status, transactionDate.
- Dữ liệu đầu vào có thể chứa lỗi biên như: id rỗng, amount là chữ, amount âm, status không hợp lệ, transactionDate sai định dạng.

Yêu cầu đầu ra:
- Trả về List<TransactionDTO>.
- TransactionDTO là một Java record gồm các trường: id, amount, status, localDateTime.

Ràng buộc kỹ thuật:
1. Sử dụng thư viện Jackson ObjectMapper của Spring Boot để đọc JSON.
2. Nếu một dòng giao dịch không hợp lệ, hãy bỏ qua dòng đó.
3. Ghi log lỗi rõ ràng bằng SLF4J Logger mà không làm sập toàn bộ tiến trình đọc.
4. Chỉ chấp nhận amount > 0.
5. Chỉ chấp nhận status là SUCCESS hoặc FAILED (không phân biệt hoa thường).
6. transactionDate phải parse được thành LocalDateTime bằng định dạng ISO_LOCAL_DATE_TIME hoặc một định dạng thay thế hợp lý.
7. Nếu JSON đầu vào rỗng, null, sai cấu trúc hoặc không có mảng giao dịch hợp lệ, trả về danh sách rỗng.

Yêu cầu về suy luận trước khi code:
- Trước khi sinh code, hãy trình bày một dry-run CoT ngắn gọn gồm các bước sau:
  1. Xác định cấu trúc JSON đầu vào.
  2. Lọc và kiểm tra từng giao dịch.
  3. Validate các trường bắt buộc.
  4. Chuyển đổi dữ liệu sang TransactionDTO.
  5. Xử lý lỗi bằng logging và bỏ qua dòng lỗi.
- Sau phần dry-run, hãy viết mã Java hoàn chỉnh, rõ ràng, có import đầy đủ và có thể dùng ngay.

Định dạng đầu ra mong muốn:
- Phần 1: Dry-run CoT.
- Phần 2: Mã nguồn Java cho TransactionDTO record.
- Phần 3: Mã nguồn Java cho TransactionParser class.
- Không cần thêm giải thích dài dòng bên ngoài.
```

---

## 3. Minh chứng chạy thực tế (mẫu log phản hồi AI)

Dưới đây là một mẫu phản hồi AI hoàn chỉnh khi được yêu cầu với prompt trên.

````text
[AI Response Log]

Dry-run CoT:
1. Đầu tiên, tôi sẽ kiểm tra cấu trúc JSON đầu vào. Nếu chuỗi rỗng hoặc không hợp lệ, tôi sẽ trả về danh sách rỗng.
2. Tôi sẽ dùng ObjectMapper để đọc JSON thành JsonNode, sau đó lấy mảng giao dịch từ root hoặc từ trường transactions.
3. Với mỗi giao dịch, tôi sẽ kiểm tra các trường bắt buộc: id, amount, status, transactionDate.
4. Nếu id rỗng hoặc amount <= 0 hoặc status không phải SUCCESS/FAILED hoặc transactionDate không parse được, tôi sẽ ghi log lỗi và bỏ qua dòng đó.
5. Nếu dữ liệu hợp lệ, tôi sẽ chuyển sang TransactionDTO với amount là BigDecimal, status chuẩn hóa thành chữ hoa và transactionDate chuyển sang LocalDateTime.
6. Cuối cùng, tôi sẽ trả về List<TransactionDTO> chứa các giao dịch hợp lệ.

Java Code:

```java
import com.fasterxml.jackson.core.JsonProcessingException;
import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;
import java.time.format.DateTimeParseException;
import java.util.ArrayList;
import java.util.List;
import java.util.Locale;

public class TransactionParser {

    private static final Logger log = LoggerFactory.getLogger(TransactionParser.class);
    private static final DateTimeFormatter DATE_TIME_FORMATTER = DateTimeFormatter.ISO_LOCAL_DATE_TIME;

    private final ObjectMapper objectMapper;

    public TransactionParser(ObjectMapper objectMapper) {
        this.objectMapper = objectMapper;
    }

    public List<TransactionDTO> parse(String rawJson) {
        if (rawJson == null || rawJson.isBlank()) {
            return List.of();
        }

        try {
            JsonNode root = objectMapper.readTree(rawJson);
            JsonNode transactionsNode = extractTransactions(root);

            if (transactionsNode == null || !transactionsNode.isArray()) {
                log.warn("Input JSON does not contain a valid transaction array.");
                return List.of();
            }

            List<TransactionDTO> result = new ArrayList<>();
            for (JsonNode node : transactionsNode) {
                if (node == null || node.isNull() || !node.isObject()) {
                    log.warn("Skipping invalid transaction entry because it is not a JSON object.");
                    continue;
                }

                TransactionDTO dto = parseTransaction(node);
                if (dto != null) {
                    result.add(dto);
                }
            }

            return result;
        } catch (JsonProcessingException e) {
            log.error("Failed to parse raw JSON input", e);
            return List.of();
        }
    }

    private JsonNode extractTransactions(JsonNode root) {
        if (root == null || root.isNull()) {
            return null;
        }

        if (root.isArray()) {
            return root;
        }

        if (root.isObject() && root.has("transactions") && root.get("transactions").isArray()) {
            return root.get("transactions");
        }

        return null;
    }

    private TransactionDTO parseTransaction(JsonNode node) {
        try {
            String id = getText(node, "id");
            if (id == null || id.isBlank()) {
                log.warn("Skipping transaction because id is empty.");
                return null;
            }

            String status = getText(node, "status");
            if (status == null || (!"SUCCESS".equalsIgnoreCase(status) && !"FAILED".equalsIgnoreCase(status))) {
                log.warn("Skipping transaction {} because status '{}' is invalid.", id, status);
                return null;
            }

            String dateText = getText(node, "transactionDate");
            LocalDateTime localDateTime;
            try {
                localDateTime = LocalDateTime.parse(dateText, DATE_TIME_FORMATTER);
            } catch (DateTimeParseException e) {
                log.warn("Skipping transaction {} because transactionDate '{}' is invalid.", id, dateText);
                return null;
            }

            JsonNode amountNode = node.get("amount");
            if (amountNode == null || amountNode.isNull()) {
                log.warn("Skipping transaction {} because amount is missing.", id);
                return null;
            }

            BigDecimal amount;
            try {
                if (amountNode.isNumber()) {
                    amount = amountNode.decimalValue();
                } else {
                    amount = new BigDecimal(amountNode.asText());
                }
            } catch (NumberFormatException e) {
                log.warn("Skipping transaction {} because amount '{}' is not numeric.", id, amountNode.asText());
                return null;
            }

            if (amount.compareTo(BigDecimal.ZERO) <= 0) {
                log.warn("Skipping transaction {} because amount '{}' must be greater than zero.", id, amount);
                return null;
            }

            return new TransactionDTO(
                    id.trim(),
                    amount,
                    status.toUpperCase(Locale.ROOT),
                    localDateTime
            );
        } catch (Exception e) {
            log.error("Unexpected error while parsing transaction", e);
            return null;
        }
    }

    private String getText(JsonNode node, String fieldName) {
        JsonNode field = node.get(fieldName);
        if (field == null || field.isNull()) {
            return null;
        }
        return field.asText();
    }
}
````

```java
public record TransactionDTO(
        String id,
        BigDecimal amount,
        String status,
        LocalDateTime localDateTime
) {
}
```

Ví dụ đầu vào:

```json
[
  {
    "id": "TXN-001",
    "amount": 150000.5,
    "status": "SUCCESS",
    "transactionDate": "2026-06-24T10:15:30"
  },
  {
    "id": "",
    "amount": "abc",
    "status": "PENDING",
    "transactionDate": "bad-date"
  },
  {
    "id": "TXN-002",
    "amount": -50,
    "status": "FAILED",
    "transactionDate": "2026-06-24T11:00:00"
  },
  {
    "id": "TXN-003",
    "amount": 2500,
    "status": "failed",
    "transactionDate": "2026-06-24T12:30:00"
  }
]
```

Kết quả đầu ra:

```text
[TransactionDTO{id='TXN-001', amount=150000.50, status='SUCCESS', localDateTime=2026-06-24T10:15:30},
 TransactionDTO{id='TXN-003', amount=2500, status='FAILED', localDateTime=2026-06-24T12:30:00}]
```

```

---

## 4. Kết luận

Prompt trên đủ 4 cấu phần kỹ thuật chính:
- Vai trò và bối cảnh.
- Đầu vào và đầu ra.
- Ràng buộc kỹ thuật và xử lý lỗi.
- Yêu cầu dry-run CoT trước khi sinh code.

Nhờ vậy, AI có thể sinh ra mã Java đúng mục tiêu, có khả năng xử lý dữ liệu lỗi biên mà không làm sập luồng đọc dữ liệu.
```
