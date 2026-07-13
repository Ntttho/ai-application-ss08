
# BÀI 3: Thực hành Refactor Clean Code - Refinement Process

## Phân tích
Đoạn mã `LedgerBalanceCalculator` ban đầu vi phạm hàng loạt nguyên tắc thiết kế phần mềm và Clean Code cơ bản:
1. **Arrow Anti-Pattern (Deep Nesting):** Mã nguồn lồng nhau đến 6 cấp lệnh `if`, gây khó khăn nghiêm trọng cho việc đọc hiểu, bảo trì và viết Unit Test (mức độ phức tạp Cyclomatic Complexity rất cao).
2. **Naming Convention (Tên biến tối nghĩa):** Tên phương thức `calc` không nói lên ý nghĩa cụ thể. Biến `list` quá chung chung (nên là `accounts`). Biến `a` hoàn toàn vô nghĩa (nên là `account`).
3. **Mã trùng lặp (DRY - Don't Repeat Yourself):** Khối lệnh kiểm tra số dư dương và cộng dồn `if (a.getBalance() > 0) { total += a.getBalance(); }` bị lặp lại ở cả nhánh `if (activeOnly)` và `else`.
4. **Nguy cơ NullPointerException (NPE):** Lệnh `a.getBranch().equals(branch)` và `a.getStatus().equals("ACTIVE")` rất dễ ném ra NPE nếu thuộc tính `branch` hoặc `status` của tài khoản đó bị null.
5. **Thiếu khả năng giám sát (Observability):** Hoàn toàn không có cơ chế logging để theo dõi luồng thực thi, đặc biệt quan trọng trong các hệ thống xử lý tài chính, ngân hàng.

## Kết quả: là prompt tối ưu

**[VÒNG 1: Robustness & Clean Code - Thiết lập bối cảnh và định hình cấu trúc]**
> **Role:** Bạn là một Senior Java Developer chuyên tối ưu hóa mã nguồn và cấu trúc lại các hệ thống tài chính (Refactoring).
> 
> **Context:** Tôi có một đoạn mã Java tính tổng số dư tài khoản chi nhánh ngân hàng tên là `LedgerBalanceCalculator`. Đoạn mã hiện tại đang lồng ghép quá nhiều lệnh if-else, đặt tên biến tối nghĩa và lặp code. 
> [Chèn đoạn mã Java gốc vào đây]
> 
> **Target:** Hãy refactor đoạn code này để đạt chuẩn Clean Code ban đầu.
> 
> **Constraint:**
> 1. Đổi tên phương thức và biến thành các danh từ/động từ rõ nghĩa (VD: `accounts` thay cho `list`).
> 2. Sử dụng kỹ thuật "Return Early" hoặc "Guard Clauses" để loại bỏ hoàn toàn cấu trúc lồng nhau (if-else sâu). 
> 3. Tối ưu lại logic để không bị lặp lại đoạn kiểm tra số dư và cộng dồn. Đảo ngược phép so sánh chuỗi (VD: `"ACTIVE".equals(status)`) để tránh NullPointerException.
> 4. Chỉ dùng cú pháp Java cơ bản (vòng lặp for), chưa áp dụng Stream API ở bước này.
> 
> **Format:** Cung cấp mã nguồn Java đã refactor trong block code.

---

**[VÒNG 2: Maintainability & OOP - Nâng cấp công nghệ]**
> **Target:** Tuyệt vời. Bây giờ hãy nâng cấp đoạn mã vừa sửa lên chuẩn Java hiện đại và tích hợp môi trường Framework.
> 
> **Constraint:**
> 1. Thay thế hoàn toàn vòng lặp `for` truyền thống bằng Java 17 Stream API.
> 2. Gộp các điều kiện logic vào các hàm `.filter()` riêng biệt để dễ đọc.
> 3. Giả định class này đang chạy trong hệ sinh thái Spring Boot, hãy bổ sung annotation `@Transactional(readOnly = true)` để tối ưu hóa hiệu suất đọc từ database.
> 
> **Format:** Chỉ xuất ra đoạn code Java hoàn chỉnh.

---

**[VÒNG 3: Logging & Context Tuning - Hoàn thiện chuẩn Doanh nghiệp]**
> **Target:** Bước cuối cùng, hãy bổ sung khả năng giám sát (Observability) cho class này để phục vụ việc vận hành trên production.
> 
> **Constraint:**
> 1. Sử dụng annotation `@Slf4j` của thư viện Lombok.
> 2. Trước khi tính toán, nếu danh sách rỗng hoặc null, hãy log một cảnh báo nhỏ.
> 3. Sau khi tính xong tổng số dư, hãy sử dụng `log.info` để in ra 3 thông tin: số lượng tài khoản đã duyệt (tổng size của list ban đầu), tên chi nhánh (`branch`), và tổng số tiền tính được.
> 
> **Format:** Cung cấp toàn bộ mã nguồn Java cuối cùng, sẵn sàng để deploy.

---

**[Minh chứng chạy thực tế - Phản hồi giả định từ AI ở lượt cuối cùng]**

Dưới đây là mã nguồn `LedgerBalanceCalculator` đã được tối ưu hoàn chỉnh qua 3 vòng, đạt chuẩn Clean Code, tận dụng sức mạnh của Java 17 Stream API và tích hợp sẵn sàng cho môi trường Spring Boot:

```java
import lombok.extern.slf4j.Slf4j;
import org.springframework.transaction.annotation.Transactional;
import java.util.List;
import java.util.Objects;

@Slf4j
public class LedgerBalanceCalculator {

    @Transactional(readOnly = true)
    public double calculateTotalBalance(List<Account> accounts, String branch, boolean activeOnly) {
        // Guard Clause: Kiểm tra dữ liệu đầu vào
        if (accounts == null || accounts.isEmpty()) {
            log.info("Danh sách tài khoản trống hoặc null đối với chi nhánh '{}'. Trả về 0.0", branch);
            return 0.0;
        }

        // Tối ưu thuật toán với Java 17 Stream API
        double totalBalance = accounts.stream()
                .filter(Objects::nonNull) // Loại bỏ các object Account bị null
                .filter(account -> branch.equals(account.getBranch())) // Tránh NPE bằng cách đưa hằng số/biến an toàn lên trước
                .filter(account -> !activeOnly || "ACTIVE".equals(account.getStatus())) // Gộp logic activeOnly
                .filter(account -> account.getBalance() > 0)
                .mapToDouble(Account::getBalance)
                .sum();

        // Logging kết quả nghiệp vụ
        log.info("Đã xử lý {} tài khoản cho chi nhánh '{}'. Tổng số dư hợp lệ: {}", 
                 accounts.size(), branch, totalBalance);

        return totalBalance;
    }
}