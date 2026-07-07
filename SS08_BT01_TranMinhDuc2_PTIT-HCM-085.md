# BÀI 1: Thực hành Tích hợp & Sinh Code - Import giao dịch JSON

## 1. Phân tích các trường hợp biên
Khi đọc chuỗi JSON từ hệ thống cũ, các trường hợp biên có thể xảy ra:
- **`id`**: Rỗng, `null`, hoặc trùng lặp ID.
- **`amount`**: Chuỗi không phải số (vd: "abc"), rỗng, bằng 0 hoặc số âm.
- **`status`**: Chứa giá trị không hợp lệ (vd: "PENDING", `null`, ký tự đặc biệt, chữ thường "success").
- **`transactionDate`**: Sai định dạng ngày tháng (không theo chuẩn ISO-8601), ngày tháng trong tương lai xa, hoặc `null`.
- **Cấu trúc JSON**: Dữ liệu không đúng chuẩn JSON (thiếu dấu phẩy, ngoặc), hoặc danh sách rỗng `[]`.

## 2. Nội dung Prompt
```text
Đóng vai trò là Senior Java Developer. Hãy viết một class `TransactionParser` bằng Java 17 để phân tích một chuỗi JSON thô (Raw JSON string) từ hệ thống Core Banking cũ và chuyển đổi thành danh sách đối tượng `TransactionDTO`.

**Đầu vào:** Chuỗi JSON chứa danh sách giao dịch. Mỗi giao dịch có các trường: `id` (String), `amount` (double), `status` (String), `transactionDate` (String). Có cài cắm các dữ liệu lỗi biên (vd: thiếu id, amount là chuỗi "abc", status không hợp lệ).
**Đầu ra:** List<TransactionDTO> (TransactionDTO là Java record gồm: id, amount, status, localDateTime).
**Ràng buộc kỹ thuật:**
- Sử dụng thư viện Jackson `ObjectMapper` của Spring Boot để parse JSON.
- Phải kiểm duyệt dữ liệu biên: số tiền `amount` phải > 0, `status` chỉ nhận "SUCCESS" hoặc "FAILED".
- Nếu dữ liệu không hợp lệ, phải bỏ qua dòng đó, ghi log lỗi bằng `@Slf4j` mà không làm sập toàn bộ tiến trình đọc.
**Yêu cầu Dry-run CoT:** Trình bày luồng suy luận từng bước (Chain of Thought) và phác thảo thuật toán trước khi xuất code Java 17.
```

## 3. Minh chứng chạy thực tế (AI Output)
```text
Dưới đây là luồng suy luận từng bước (CoT) và giải pháp mã nguồn Java 17 cho bài toán parse JSON của bạn.

### 1. Phác thảo thuật toán & Suy luận từng bước (Chain of Thought)

**Bước 1: Khởi tạo và Cấu hình Jackson ObjectMapper**
- Cần một `ObjectMapper` để parse chuỗi JSON thành danh sách các node hoặc class tạm.
- Cấu hình `ObjectMapper` để bỏ qua các trường không xác định (`FAIL_ON_UNKNOWN_PROPERTIES = false`) và đăng ký `JavaTimeModule` để xử lý thời gian.

**Bước 2: Định nghĩa Model**
- Tạo một `TransactionDTO` dưới dạng Java 17 `record` cho output.
- Record: `public record TransactionDTO(String id, double amount, String status, LocalDateTime localDateTime) {}`

**Bước 3: Xử lý chuỗi JSON đầu vào**
- Đầu vào có thể chứa các lỗi định dạng, kiểu dữ liệu không khớp (ví dụ `amount` là chuỗi "abc"). Do đó, không nên parse thẳng thành mảng các Object cố định dễ gây `MismatchedInputException`. 
- Giải pháp: Parse JSON thành danh sách `JsonNode` để trích xuất dữ liệu một cách an toàn.

**Bước 4: Kiểm duyệt dữ liệu (Validation)**
Duyệt qua từng `JsonNode` (đại diện cho một giao dịch) và kiểm tra:
1. `id`: Không null và không rỗng.
2. `amount`: Phải parse được sang `double` và `> 0`.
3. `status`: Chỉ chấp nhận "SUCCESS" hoặc "FAILED".
4. `transactionDate`: Parse sang `LocalDateTime`.
Nếu bất kỳ kiểm tra nào thất bại hoặc sinh lỗi (như parse exception), ta bắt `Exception` tại vòng lặp của dòng đó, ghi log lỗi bằng `@Slf4j` và bỏ qua bằng lệnh `continue`, giúp hệ thống không bị sập.

**Bước 5: Trả về kết quả**
Thêm các giao dịch hợp lệ vào danh sách và trả về `List<TransactionDTO>`.

---

### 2. Mã nguồn Java 17

```java
import com.fasterxml.jackson.core.JsonProcessingException;
import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import lombok.extern.slf4j.Slf4j;

import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;
import java.time.format.DateTimeParseException;
import java.util.ArrayList;
import java.util.List;

@Slf4j
public class TransactionParser {

    private final ObjectMapper objectMapper;
    private static final DateTimeFormatter DATE_FORMATTER = DateTimeFormatter.ISO_LOCAL_DATE_TIME;

    public TransactionParser(ObjectMapper objectMapper) {
        this.objectMapper = objectMapper;
    }

    public List<TransactionDTO> parseTransactions(String rawJson) {
        List<TransactionDTO> validTransactions = new ArrayList<>();

        if (rawJson == null || rawJson.isBlank()) {
            log.warn("Raw JSON string is null or empty.");
            return validTransactions;
        }

        try {
            // Đọc JSON thành dạng mảng các Node để parse an toàn từng dòng
            JsonNode rootArray = objectMapper.readTree(rawJson);

            if (!rootArray.isArray()) {
                log.error("Expected JSON array but found: {}", rootArray.getNodeType());
                return validTransactions;
            }

            for (JsonNode node : rootArray) {
                try {
                    // Extract và Validate ID
                    JsonNode idNode = node.get("id");
                    if (idNode == null || idNode.isNull() || idNode.asText().isBlank()) {
                        log.warn("Bỏ qua giao dịch thiếu ID: {}", node);
                        continue;
                    }
                    String id = idNode.asText();

                    // Extract và Validate Amount
                    JsonNode amountNode = node.get("amount");
                    if (amountNode == null || !amountNode.isNumber()) {
                        log.warn("Bỏ qua giao dịch [{}] vì amount không hợp lệ (không phải số).", id);
                        continue;
                    }
                    double amount = amountNode.asDouble();
                    if (amount <= 0) {
                        log.warn("Bỏ qua giao dịch [{}] vì amount <= 0 (amount = {}).", id, amount);
                        continue;
                    }

                    // Extract và Validate Status
                    JsonNode statusNode = node.get("status");
                    if (statusNode == null || statusNode.isNull()) {
                        log.warn("Bỏ qua giao dịch [{}] vì thiếu status.", id);
                        continue;
                    }
                    String status = statusNode.asText();
                    if (!"SUCCESS".equals(status) && !"FAILED".equals(status)) {
                        log.warn("Bỏ qua giao dịch [{}] vì status không hợp lệ (status = '{}').", id, status);
                        continue;
                    }

                    // Extract và Validate transactionDate
                    JsonNode dateNode = node.get("transactionDate");
                    if (dateNode == null || dateNode.isNull()) {
                        log.warn("Bỏ qua giao dịch [{}] vì thiếu transactionDate.", id);
                        continue;
                    }
                    LocalDateTime localDateTime;
                    try {
                        localDateTime = LocalDateTime.parse(dateNode.asText(), DATE_FORMATTER);
                    } catch (DateTimeParseException e) {
                        log.warn("Bỏ qua giao dịch [{}] vì sai định dạng ngày tháng (date = '{}').", id, dateNode.asText());
                        continue;
                    }

                    // Thêm vào danh sách hợp lệ
                    validTransactions.add(new TransactionDTO(id, amount, status, localDateTime));

                } catch (Exception ex) {
                    // Đảm bảo bắt mọi lỗi bất ngờ ở từng giao dịch để không sập tiến trình
                    log.error("Lỗi không xác định khi parse giao dịch node: {}", node, ex);
                }
            }

        } catch (JsonProcessingException e) {
            log.error("Lỗi nghiêm trọng: Chuỗi JSON không đúng định dạng.", e);
        }

        return validTransactions;
    }
}

// TransactionDTO.java
record TransactionDTO(String id, double amount, String status, LocalDateTime localDateTime) {
}
```
```
