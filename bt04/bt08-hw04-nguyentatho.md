# BÀI 4: Thực hành Viết Unit Test
## Phân tích
Để đảm bảo phân hệ kiểm soát giao dịch của SecureBank hoạt động ổn định trên môi trường UAT, việc viết Unit Test cần tập trung mạnh vào các trường hợp dữ liệu biên (Edge Cases) - nơi dễ phát sinh lỗi nhất. 

**Phác thảo các kịch bản kiểm thử (Test Cases):**
1. **Đối với `TransactionParser`:**
   - *Positive Case:* Chuỗi JSON hợp lệ, đầy đủ trường -> Phải parse thành công ra object.
   - *Negative Case 1 (Empty JSON):* Chuỗi JSON rỗng hoặc chỉ có `{}` -> Phải ném ngoại lệ hoặc trả về giá trị mặc định an toàn.
   - *Negative Case 2 (Malformed JSON):* Chuỗi JSON sai cú pháp (thiếu ngoặc, sai kiểu dữ liệu) -> Phải bắt được lỗi ParseException.
   - *Negative Case 3 (Business Logic):* JSON hợp lệ nhưng chứa số tiền âm (`amount < 0`) -> Phải ném ngoại lệ nghiệp vụ (VD: `InvalidTransactionAmountException`).

2. **Đối với `LedgerBalanceCalculator`:**
   - *Boundary Case 1:* Danh sách `Account` truyền vào là `null` -> Trả về 0.0 (không văng NullPointerException).
   - *Boundary Case 2:* Danh sách `Account` rỗng (`new ArrayList<>()`) -> Trả về 0.0.
   - *Data Anomaly Case:* Danh sách chứa tài khoản bị `null` (phần tử null), hoặc tài khoản có số dư âm -> Bỏ qua phần tử null và bỏ qua số dư âm, chỉ cộng số dư dương.
   - *Business Rule Case (Active Only):* 
     - Khi `activeOnly = true`: Chỉ cộng tổng tiền các tài khoản có trạng thái "ACTIVE".
     - Khi `activeOnly = false`: Cộng tổng tiền tất cả tài khoản hợp lệ (bỏ qua trạng thái).

## Kết quả: là prompt tối ưu

**[Nội dung Prompt gửi cho AI]**

> **Role:** Hãy đóng vai trò là một Senior QA Engineer và Java SDET (Software Development Engineer in Test) chuyên nghiệp trong lĩnh vực tài chính ngân hàng.
> 
> **Context:** Dự án SecureBank đang chuẩn bị đưa phân hệ kiểm soát giao dịch lên môi trường UAT. Tôi cần viết Unit Test toàn diện cho 2 class là `TransactionParser` (chịu trách nhiệm parse JSON giao dịch) và `LedgerBalanceCalculator` (chịu trách nhiệm tính toán tổng số dư chi nhánh).
> 
> **Target:** Viết bộ test script hoàn chỉnh cho 2 class trên để cover toàn bộ các kịch bản nghiệp vụ và luồng dữ liệu biên.
> 
> **Constraint:**
> 1. Bắt buộc sử dụng framework **JUnit 5** và **Mockito**.
> 2. Sử dụng các annotation chuẩn như `@ExtendWith(MockitoExtension.class)`, `@Mock`, `@InjectMocks`, `@Test`.
> 3. Kịch bản cho `TransactionParser`: Phải cover các case JSON rỗng, JSON lỗi định dạng, JSON có số tiền âm và JSON hợp lệ. (Giả định class này có method `parse(String json)`).
> 4. Kịch bản cho `LedgerBalanceCalculator`: Phải cover list null, list rỗng, list có phần tử null/số dư âm, và test kỹ cờ `activeOnly` (true/false).
> 5. Code phải viết theo chuẩn Clean Code, đặt tên test case theo chuẩn BDD (vd: `shouldReturnZero_whenListIsNull`) hoặc `MethodName_StateUnderTest_ExpectedBehavior`. Thêm chú thích chi tiết bằng tiếng Việt để giải thích logic.
> 
> **Format:** Xuất mã nguồn Java của 2 test class (`TransactionParserTest` và `LedgerBalanceCalculatorTest`) trong các block code rõ ràng.

---

**[Minh chứng chạy thực tế - Phản hồi giả định từ AI]**

Chào bạn, dưới đây là bộ Unit Test hoàn chỉnh sử dụng JUnit 5 và Mockito cho 2 class của hệ thống SecureBank. Tôi đã áp dụng các best practice về kiểm thử và bao phủ toàn bộ các edge cases như bạn yêu cầu.

### 1. Test Class cho TransactionParser

```java
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.junit.jupiter.MockitoExtension;
import static org.junit.jupiter.api.Assertions.*;

@ExtendWith(MockitoExtension.class)
public class TransactionParserTest {

    // InjectMocks tạo một instance thật của TransactionParser 
    // và inject các mock object vào (nếu class này có dependencies)
    @InjectMocks
    private TransactionParser transactionParser;

    @Test
    void parse_ValidJson_ShouldReturnTransactionObject() {
        // Arrange: Chuẩn bị dữ liệu JSON đúng chuẩn
        String validJson = "{\"id\":\"TXN001\", \"userId\":123, \"amount\":500.0}";

        // Act: Thực thi method
        Transaction result = transactionParser.parse(validJson);

        // Assert: Kiểm tra kết quả
        assertNotNull(result, "Transaction object không được null");
        assertEquals("TXN001", result.getId());
        assertEquals(500.0, result.getAmount());
    }

    @Test
    void parse_EmptyJson_ShouldThrowException() {
        // Arrange
        String emptyJson = "";

        // Act & Assert: Xác minh ngoại lệ ném ra khi JSON rỗng
        IllegalArgumentException exception = assertThrows(IllegalArgumentException.class, () -> {
            transactionParser.parse(emptyJson);
        });
        assertTrue(exception.getMessage().contains("JSON không được rỗng"));
    }

    @Test
    void parse_MalformedJson_ShouldThrowParseException() {
        // Arrange: JSON thiếu dấu ngoặc kép
        String malformedJson = "{id:TXN001, amount:500.0}";

        // Act & Assert: Phải ném lỗi định dạng
        assertThrows(JsonParseException.class, () -> {
            transactionParser.parse(malformedJson);
        });
    }

    @Test
    void parse_NegativeAmount_ShouldThrowBusinessException() {
        // Arrange: JSON hợp lệ nhưng số tiền âm
        String jsonWithNegativeAmount = "{\"id\":\"TXN002\", \"userId\":124, \"amount\":-100.0}";

        // Act & Assert: Phải chặn các giao dịch âm ở cấp độ parse
        InvalidTransactionAmountException exception = assertThrows(InvalidTransactionAmountException.class, () -> {
            transactionParser.parse(jsonWithNegativeAmount);
        });
        assertEquals("Số tiền giao dịch không hợp lệ: -100.0", exception.getMessage());
    }
}