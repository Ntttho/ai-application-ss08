# BÀI 2: Thực hành Gỡ lỗi từ Stack Trace
## Phân tích
Để giải quyết bài toán này, em sẽ áp dụng bộ khung 5 thành phần (Role, Context, Target, Constraint, Format) để thiết kế một Prompt tối ưu, giúp AI hiểu chính xác bối cảnh lỗi và yêu cầu sửa mã nguồn.

*   **Role (Vai trò):** Java Debugger chuyên nghiệp. (Giúp AI sử dụng thuật ngữ chính xác về JDBC, Exception Handling và Relational Database).
*   **Context (Bối cảnh):** Hệ thống SecureBank, hàm `saveTransaction` đang dùng JDBC thuần (PreparedStatement) để insert dữ liệu. Mã lỗi ném ra là `JdbcSQLIntegrityConstraintViolationException` từ H2 Database. Cung cấp kèm Mã nguồn và Stack Trace.
*   **Target (Mục tiêu):** Phân tích Stack trace, chỉ ra nguyên nhân gốc rễ (Root cause) và tái cấu trúc lại đoạn code gây lỗi.
*   **Constraint (Ràng buộc):** Bắt buộc phải thêm câu lệnh SQL kiểm tra sự tồn tại của `userId` trước khi Insert. Sử dụng ngoại lệ tùy chỉnh `UserNotFoundException` để bắt lỗi ở tầng ứng dụng (Application level) thay vì để DB ném lỗi.
*   **Format (Định dạng):** Trình bày rõ ràng 2 phần: Phân tích nguyên nhân và Mã nguồn Java (trong block code), kết hợp kèm theo phần "Minh chứng chạy thực tế" như đề bài yêu cầu.

## Kết quả: là prompt tối ưu

**[Nội dung Prompt gửi cho AI]**

> **Role:** Hãy đóng vai là một Java Debugger chuyên nghiệp chuyên xử lý các sự cố về Database và JDBC.
> 
> **Context:** Tôi đang phát triển hệ thống SecureBank. Khi thử nghiệm phương thức lưu giao dịch vào cơ sở dữ liệu quan hệ, hệ thống đột ngột sập và ném ra ngoại lệ `DataIntegrityViolationException`. 
> 
> Dưới đây là mã nguồn gây lỗi:
> ```java
> import java.sql.Connection;
> import java.sql.PreparedStatement;
> 
> public class TransactionRepository {
>     private Connection connection;
> 
>     public void saveTransaction(String transactionId, Long userId, double amount) throws Exception {
>         String sql = "INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)";
>         PreparedStatement ps = connection.prepareStatement(sql);
>         ps.setString(1, transactionId);
>         ps.setLong(2, userId);
>         ps.setDouble(3, amount);
>         ps.executeUpdate();
>     }
> }
> ```
> Và đây là Stack Trace thực tế hiển thị trên Console:
> ```text
> org.h2.jdbc.JdbcSQLIntegrityConstraintViolationException: Referential integrity constraint violation: "CONSTRAINT_FOREIGN_KEY_USER: PUBLIC.TRANSACTIONS FOREIGN KEY(USER_ID) REFERENCES PUBLIC.USERS(ID) (99)"; SQL statement:
>  INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?) [23506-214] at org.h2.message.DbException.getJdbcSQLException(DbException.java:502)
> at TransactionRepository.saveTransaction(TransactionRepository.java:13) at Main.main(Main.java:10)
> ```
> 
> **Target & Constraint:** Dựa vào dữ liệu trên, hãy giúp tôi:
> 1. Giải nghĩa thông báo lỗi từ Stack Trace và chỉ ra nguyên nhân gốc rễ (Root Cause).
> 2. Cấu trúc lại phương thức `saveTransaction`. Yêu cầu bắt buộc: Bổ sung logic kiểm tra xem `userId` có tồn tại trong bảng `Users` hay không (thông qua truy vấn `SELECT`) trước khi thực hiện lệnh `INSERT`. 
> 3. Nếu `userId` không tồn tại, hãy ném ra ngoại lệ tùy chỉnh `UserNotFoundException` thay vì để cơ sở dữ liệu ném lỗi sập hệ thống.
> 
> **Format:** 
> - Trình bày ngắn gọn, đi thẳng vào vấn đề.
> - Cung cấp toàn bộ class `TransactionRepository` (đã sửa đổi) và class `UserNotFoundException` (nếu cần định nghĩa) trong các block code rõ ràng.

---

**[Minh chứng chạy thực tế - Phản hồi giả định từ AI]**

**1. Phân tích nguyên nhân gốc rễ (Root Cause)**
Dựa vào Stack Trace `org.h2.jdbc.JdbcSQLIntegrityConstraintViolationException: Referential integrity constraint violation...`, nguyên nhân gốc rễ (Root Cause) là do **vi phạm ràng buộc khóa ngoại (Foreign Key Constraint)**. 
Trong cơ sở dữ liệu, bảng `TRANSACTIONS` có khóa ngoại `USER_ID` tham chiếu đến khóa chính `ID` của bảng `USERS`. Bạn đang cố gắng chèn một bản ghi giao dịch với một `userId` chưa từng tồn tại trong bảng `USERS`, dẫn đến việc H2 Database từ chối hành động `INSERT` và ném ra lỗi để bảo vệ tính toàn vẹn dữ liệu (Data Integrity).

**2. Mã nguồn Java đã sửa đổi an toàn**
Để khắc phục, chúng ta cần chủ động kiểm tra sự tồn tại của `userId` ở tầng ứng dụng. Dưới đây là mã nguồn đã được cập nhật:

```java
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;

// Định nghĩa ngoại lệ tùy chỉnh (Custom Exception)
class UserNotFoundException extends Exception {
    public UserNotFoundException(String message) {
        super(message);
    }
}

public class TransactionRepository {
    private Connection connection;

    public void saveTransaction(String transactionId, Long userId, double amount) throws Exception {
        // Bước 1: Kiểm tra xem userId có tồn tại trong CSDL không
        String checkUserSql = "SELECT 1 FROM users WHERE id = ?";
        try (PreparedStatement checkPs = connection.prepareStatement(checkUserSql)) {
            checkPs.setLong(1, userId);
            try (ResultSet rs = checkPs.executeQuery()) {
                if (!rs.next()) {
                    // Nếu không có kết quả trả về, user không tồn tại -> Ném ngoại lệ
                    throw new UserNotFoundException("Không thể lưu giao dịch: User với ID " + userId + " không tồn tại trong hệ thống.");
                }
            }
        }

        // Bước 2: Nếu user tồn tại, tiến hành lưu giao dịch
        String insertSql = "INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)";
        try (PreparedStatement insertPs = connection.prepareStatement(insertSql)) {
            insertPs.setString(1, transactionId);
            insertPs.setLong(2, userId);
            insertPs.setDouble(3, amount);
            insertPs.executeUpdate();
        }
    }
}