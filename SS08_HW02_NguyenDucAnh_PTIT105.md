# BÀI 2: Thực hành Gỡ lỗi từ Stack Trace

## 1. Nội dung Prompt gỡ lỗi được thiết kế

Dưới đây là prompt thiết kế để gửi cho AI nhằm phân tích Stack Trace và sửa lỗi an toàn:

```text
Đóng vai trò là Java Debugger chuyên nghiệp, hãy phân tích và gỡ lỗi (debug) cho đoạn mã sau.

**Bối cảnh:** Khi chạy thử nghiệm phương thức lưu giao dịch của SecureBank vào cơ sở dữ liệu quan hệ, hệ thống đột ngột bị sập và ném ra ngoại lệ `DataIntegrityViolationException`.

**Mã nguồn hiện tại gây lỗi:**
```java
import java.sql.Connection;
import java.sql.PreparedStatement;
 
public class TransactionRepository {
    private Connection connection;
 
    public void saveTransaction(String transactionId, Long userId, double amount) throws Exception {
        String sql = "INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)";
        PreparedStatement ps = connection.prepareStatement(sql);
        ps.setString(1, transactionId);
        ps.setLong(2, userId);
        ps.setDouble(3, amount);
        ps.executeUpdate();
    }
}
```

**Stack Trace từ Console:**
```text
org.h2.jdbc.JdbcSQLIntegrityConstraintViolationException: Referential integrity constraint violation: "CONSTRAINT_FOREIGN_KEY_USER: PUBLIC.TRANSACTIONS FOREIGN KEY(USER_ID) REFERENCES PUBLIC.USERS(ID) (99)"; SQL statement:
 INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?) [23506-214] at org.h2.message.DbException.getJdbcSQLException(DbException.java:502)
at TransactionRepository.saveTransaction(TransactionRepository.java:13) at Main.main(Main.java:10)
```

**Nhiệm vụ của bạn:**
1. **Giải nghĩa thông báo lỗi & Nguyên nhân gốc rễ (Root Cause):** Dựa vào Stack Trace, hãy giải thích chính xác ý nghĩa của lỗi và phân tích nguyên nhân sâu xa do logic code hiện tại.
2. **Sửa lỗi & Tối ưu mã nguồn:** 
   - Bổ sung logic kiểm tra xem `userId` có tồn tại trong bảng `Users` của CSDL hay không trước khi thực thi câu lệnh Insert.
   - Nếu `userId` không tồn tại, hãy ném ra ngoại lệ tùy chỉnh `UserNotFoundException` thay vì để cơ sở dữ liệu ném lỗi khóa ngoại làm sập hệ thống.
   - Cung cấp mã nguồn Java của class `TransactionRepository` đã được sửa đổi, tối ưu và đóng gói cẩn thận (sử dụng try-with-resources để quản lý kết nối nếu cần).
```

---

## 2. Minh chứng chạy thực tế (Kết quả AI phản hồi dựa trên Prompt)

Dưới đây là nội dung AI đóng vai Java Debugger trả lời:

### Giải nghĩa thông báo lỗi và Nguyên nhân gốc rễ (Root Cause)

Dựa vào Stack Trace do H2 Database ném ra: `Referential integrity constraint violation: "CONSTRAINT_FOREIGN_KEY_USER: PUBLIC.TRANSACTIONS FOREIGN KEY(USER_ID) REFERENCES PUBLIC.USERS(ID) (99)"`, ta có thể rút ra những đánh giá sau:

*   **Ý nghĩa của lỗi:** Đây là lỗi vi phạm ràng buộc toàn vẹn tham chiếu khóa ngoại (Foreign Key Constraint Violation). Nó xảy ra khi bạn cố gắng `INSERT` một giá trị vào cột `user_id` của bảng `TRANSACTIONS`, nhưng giá trị này **không tồn tại** ở cột `ID` của bảng `USERS` (bảng cha).
*   **Nguyên nhân gốc rễ (Root Cause):** Logic trong hàm `saveTransaction()` hiện tại có một lỗ hổng thiết kế nghiêm trọng: Nó thực thi việc thêm mới bản ghi một cách "mù quáng". Mã nguồn không hề thực hiện thao tác kiểm tra tính hợp lệ của nghiệp vụ: *"Người dùng thực hiện giao dịch này có thực sự tồn tại trong hệ thống hay không?"*. Việc phó mặc toàn bộ sự kiểm soát dữ liệu cho RDBMS khiến ứng dụng bị ném ra `JdbcSQLIntegrityConstraintViolationException` ở tầng Persistence, từ đó có thể lan rộng và làm chết (crash) Thread hiện tại hoặc toàn bộ ứng dụng nếu không có Global Exception Handler.

### Mã nguồn Java đã sửa đổi an toàn

Tôi đã tạo thêm ngoại lệ tùy chỉnh `UserNotFoundException` và cấu trúc lại `TransactionRepository` để thực hiện việc kiểm tra trước khi Insert. Đồng thời, tôi áp dụng `try-with-resources` để rò rỉ bộ nhớ (memory leak) của `PreparedStatement` và `ResultSet`.

```java
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;

// 1. Khai báo ngoại lệ tùy chỉnh cho nghiệp vụ
class UserNotFoundException extends Exception {
    public UserNotFoundException(String message) {
        super(message);
    }
}

public class TransactionRepository {
    private Connection connection;

    // Inject connection thông qua constructor
    public TransactionRepository(Connection connection) {
        this.connection = connection;
    }

    public void saveTransaction(String transactionId, Long userId, double amount) throws Exception {
        // BƯỚC 1: Kiểm tra trước xem userId có tồn tại trong bảng Users hay không
        if (!checkUserExists(userId)) {
            // Ném ra ngoại lệ nghiệp vụ thay vì để CSDL ném lỗi khóa ngoại
            throw new UserNotFoundException("Giao dịch thất bại: Không tìm thấy người dùng với ID = " + userId);
        }

        // BƯỚC 2: Nếu người dùng hợp lệ, tiến hành thực thi câu lệnh Insert
        String sql = "INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)";
        
        // Sử dụng try-with-resources để tự động đóng PreparedStatement
        try (PreparedStatement ps = connection.prepareStatement(sql)) {
            ps.setString(1, transactionId);
            ps.setLong(2, userId);
            ps.setDouble(3, amount);
            ps.executeUpdate();
        } catch (SQLException e) {
            // Xử lý hoặc wrap lại các lỗi cơ sở dữ liệu khác nếu có
            throw new Exception("Lỗi khi lưu giao dịch vào cơ sở dữ liệu", e);
        }
    }

    /**
     * Hàm phụ trợ kiểm tra sự tồn tại của người dùng.
     * Sử dụng SELECT 1 để tối ưu hiệu suất truy vấn thay vì SELECT *
     */
    private boolean checkUserExists(Long userId) throws SQLException {
        String checkSql = "SELECT 1 FROM users WHERE id = ?";
        try (PreparedStatement ps = connection.prepareStatement(checkSql)) {
            ps.setLong(1, userId);
            try (ResultSet rs = ps.executeQuery()) {
                // Nếu rs.next() trả về true, nghĩa là có ít nhất 1 bản ghi khớp với userId
                return rs.next();
            }
        }
    }
}
```
