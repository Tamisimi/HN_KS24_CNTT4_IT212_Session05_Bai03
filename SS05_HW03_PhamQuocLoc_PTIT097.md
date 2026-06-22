# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Quy trình Cải tiến đầu ra - Robustness & Maintainability)

## Phân tích các lỗ hổng của mã nguồn ban đầu

### Mã nguồn ban đầu

```java
public class AccountService {

    private AccountRepository accountRepository;

    public void transfer(Long fromAccountId, Long toAccountId, double amount) {

        Account from = accountRepository.findById(fromAccountId).orElse(null);

        Account to = accountRepository.findById(toAccountId).orElse(null);

        from.setBalance(from.getBalance() - amount);

        to.setBalance(to.getBalance() + amount);

        accountRepository.save(from);

        accountRepository.save(to);

    }
}
```

---

## 1. Thiếu Validation dữ liệu đầu vào

Đoạn code không kiểm tra:

* `fromAccountId` có null hay không.
* `toAccountId` có null hay không.
* `amount` có hợp lệ hay không.
* `amount` có âm hoặc bằng 0 hay không.

Ví dụ:

```java
transfer(1L, 2L, -1000);
```

Hệ thống vẫn thực hiện giao dịch.

Điều này có thể làm sai lệch dữ liệu tài chính.

---

## 2. Nguy cơ NullPointerException

Đoạn code:

```java
Account from =
    accountRepository.findById(fromAccountId)
                     .orElse(null);
```

Nếu tài khoản không tồn tại:

```java
from == null
```

thì dòng:

```java
from.setBalance(...)
```

sẽ gây:

```java
NullPointerException
```

---

## 3. Không kiểm tra số dư

Ví dụ:

```text
Tài khoản A: 1.000.000 VNĐ
```

Thực hiện:

```java
transfer(A, B, 5000000);
```

Kết quả:

```text
Số dư A = -4.000.000 VNĐ
```

Điều này vi phạm nghiệp vụ ngân hàng.

---

## 4. Không có Transaction

Hiện tại:

```java
accountRepository.save(from);
accountRepository.save(to);
```

là hai thao tác độc lập.

Nếu:

```java
save(from)
```

thành công nhưng:

```java
save(to)
```

thất bại

thì hệ thống bị mất tiền do dữ liệu không nhất quán.

---

## 5. Không xử lý Exception

Không có:

```java
try-catch
```

hoặc Custom Exception.

Người dùng sẽ nhận lỗi hệ thống khó hiểu.

---

## 6. Không có Logging

Không ghi nhận:

* Ai chuyển tiền.
* Chuyển bao nhiêu.
* Thành công hay thất bại.
* Thời điểm giao dịch.

Điều này gây khó khăn khi điều tra sự cố.

---

## Kết luận

Đoạn code có thể chạy được nhưng chưa đáp ứng yêu cầu Production do thiếu:

* Validation.
* Transaction.
* Exception Handling.
* Logging.
* Khả năng bảo trì.

---

# Vòng 1 – Prompt cải tiến Robustness

```text
Hãy đóng vai trò Senior Java Backend Developer.

Phân tích và cải tiến đoạn code AccountService sau.

Yêu cầu:

1. Kiểm tra tài khoản nguồn và tài khoản đích có tồn tại hay không.
2. Kiểm tra amount > 0.
3. Kiểm tra số dư tài khoản nguồn có đủ hay không.
4. Không sử dụng NullPointerException.
5. Tạo các Custom Exception:

- AccountNotFoundException
- InvalidAmountException
- InsufficientBalanceException

6. Ném Exception phù hợp trong từng trường hợp.

Trả về mã nguồn Java hoàn chỉnh.
```

---

# Vòng 2 – Prompt cải tiến Maintainability & Clean Code

```text
Tiếp tục cải tiến phiên bản trước.

Yêu cầu:

1. Sử dụng Spring Boot.
2. Thêm @Transactional cho phương thức transfer().
3. Đảm bảo tính ACID, đặc biệt là Atomicity.
4. Sử dụng Lombok.
5. Sử dụng @Slf4j để ghi log.
6. Ghi log:

- Bắt đầu giao dịch.
- Giao dịch thành công.
- Giao dịch thất bại.

7. Áp dụng Clean Code và đặt tên rõ ràng.

Trả về mã nguồn Java hoàn chỉnh.
```

---

# Vòng 3 – Prompt cải tiến Context-Specific Tuning

```text
Tiếp tục cải tiến phiên bản trước.

Yêu cầu:

1. Phương thức transfer() không trả về void.
2. Trả về đối tượng TransactionResult gồm:

- success
- message
- amount
- fromAccountId
- toAccountId

3. Viết JUnit 5 test case cho trường hợp:

- Chuyển tiền thất bại do không đủ số dư.

4. Sử dụng Mockito để mock AccountRepository.

Trả về:

- Mã nguồn Java hoàn chỉnh.
- JUnit Test hoàn chỉnh.
```

---

# Mã nguồn Java đã tối ưu

```java
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
@RequiredArgsConstructor
@Slf4j
public class AccountService {

    private final AccountRepository accountRepository;

    @Transactional
    public TransactionResult transfer(
            Long fromAccountId,
            Long toAccountId,
            double amount) {

        log.info("Transfer started: {} -> {} Amount={}",
                fromAccountId,
                toAccountId,
                amount);

        if (amount <= 0) {
            throw new InvalidAmountException(
                    "Amount must be greater than zero");
        }

        Account from =
                accountRepository.findById(fromAccountId)
                        .orElseThrow(() ->
                                new AccountNotFoundException(
                                        "Source account not found"));

        Account to =
                accountRepository.findById(toAccountId)
                        .orElseThrow(() ->
                                new AccountNotFoundException(
                                        "Destination account not found"));

        if (from.getBalance() < amount) {
            throw new InsufficientBalanceException(
                    "Insufficient balance");
        }

        from.setBalance(from.getBalance() - amount);
        to.setBalance(to.getBalance() + amount);

        accountRepository.save(from);
        accountRepository.save(to);

        log.info("Transfer completed successfully");

        return new TransactionResult(
                true,
                "Transfer successful",
                amount,
                fromAccountId,
                toAccountId);
    }
}
```

---

# DTO TransactionResult

```java
public class TransactionResult {

    private boolean success;
    private String message;
    private double amount;
    private Long fromAccountId;
    private Long toAccountId;

    public TransactionResult(
            boolean success,
            String message,
            double amount,
            Long fromAccountId,
            Long toAccountId) {

        this.success = success;
        this.message = message;
        this.amount = amount;
        this.fromAccountId = fromAccountId;
        this.toAccountId = toAccountId;
    }

    public boolean isSuccess() {
        return success;
    }

    public String getMessage() {
        return message;
    }
}
```

---

# Custom Exception

```java
public class AccountNotFoundException
        extends RuntimeException {

    public AccountNotFoundException(String message) {
        super(message);
    }
}
```

```java
public class InvalidAmountException
        extends RuntimeException {

    public InvalidAmountException(String message) {
        super(message);
    }
}
```

```java
public class InsufficientBalanceException
        extends RuntimeException {

    public InsufficientBalanceException(String message) {
        super(message);
    }
}
```

---

# JUnit Test (Mockito)

```java
import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.mockito.Mockito.when;

import java.util.Optional;

import org.junit.jupiter.api.Test;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;
import org.junit.jupiter.api.extension.ExtendWith;

@ExtendWith(MockitoExtension.class)
class AccountServiceTest {

    @Mock
    private AccountRepository accountRepository;

    @InjectMocks
    private AccountService accountService;

    @Test
    void transfer_shouldThrowException_whenBalanceNotEnough() {

        Account from = new Account();
        from.setBalance(1000);

        Account to = new Account();
        to.setBalance(500);

        when(accountRepository.findById(1L))
                .thenReturn(Optional.of(from));

        when(accountRepository.findById(2L))
                .thenReturn(Optional.of(to));

        assertThrows(
                InsufficientBalanceException.class,
                () -> accountService.transfer(
                        1L,
                        2L,
                        5000)
        );
    }
}
```

---

# Kết luận

Quá trình cải tiến theo 3 vòng Prompt giúp nâng cấp mã nguồn từ mức "chạy được" lên mức phù hợp cho môi trường Production:

### Vòng 1 – Robustness

* Kiểm tra dữ liệu đầu vào.
* Bổ sung Custom Exception.
* Ngăn lỗi NullPointerException.

### Vòng 2 – Maintainability

* Áp dụng `@Transactional`.
* Đảm bảo tính ACID.
* Tích hợp Logging chuyên nghiệp với `@Slf4j`.

### Vòng 3 – Context-specific Tuning

* Trả về `TransactionResult`.
* Bổ sung kiểm thử tự động bằng JUnit và Mockito.
* Tăng khả năng bảo trì và kiểm chứng chất lượng phần mềm.

Nhờ đó hệ thống an toàn, dễ mở rộng và phù hợp với các dự án ngân hàng hoặc tài chính thực tế.
