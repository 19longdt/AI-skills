---
name: java-clean-code
description: >
  Java Clean Code convention và tiêu chuẩn chất lượng code cho hệ thống enterprise microservice
  (Java 11/21, Spring Boot 2.x/3.x, MSSQL Server). Dùng skill này mỗi khi viết code Java mới,
  review code, refactor, tạo class/method/service, xử lý exception, viết logging, đặt tên biến,
  thiết kế API response, hoặc bất kỳ tác vụ nào liên quan đến chất lượng code Java.
  Kích hoạt khi user nhắc đến: "clean code", "convention", "chuẩn code", "naming", "refactor",
  "exception handling", "logging", "code review", "Java class", "Spring Boot service",
  hoặc khi tạo bất kỳ file .java nào.
---

# Java Clean Code Convention

Skill này định nghĩa tiêu chuẩn code cho hệ thống enterprise microservice.
Mọi code Java mới phải tuân theo các convention dưới đây.

> **Dual-stack:** Hệ thống gồm service cũ (Java 11 + Spring Boot 2.x) và service mới
> (Java 21 + Spring Boot 3.x). Skill áp dụng cho cả hai, có ghi chú khi khác biệt.

> **Triết lý cốt lõi (Robert C. Martin):** Code sạch là code mà bất kỳ dev nào trong team
> đều có thể đọc hiểu, maintain và mở rộng. Viết code cho người đọc, không chỉ cho compiler.

---

## 1. Meaningful Names — Đặt tên có ý nghĩa

Tên là công cụ giao tiếp quan trọng nhất trong code. Tên tốt giúp hiểu code mà không cần comment.

### 1.1 Quy tắc chung

| Phần tử         | Convention           | Ví dụ                                      |
|------------------|----------------------|--------------------------------------------|
| Package          | `lowercase.dot`      | `com.company.order.domain.model`           |
| Class/Interface  | `PascalCase` (danh từ) | `OrderService`, `PaymentGateway`          |
| Method           | `camelCase` (động từ)  | `calculateTotalPrice()`, `findById()`     |
| Variable         | `camelCase`          | `orderTotal`, `activeCustomers`            |
| Constant         | `SCREAMING_SNAKE`    | `MAX_RETRY_COUNT`, `DEFAULT_PAGE_SIZE`     |
| Boolean          | prefix `is/has/should/can` | `isActive`, `hasPermission`          |
| Enum             | `PascalCase`, value `SCREAMING_SNAKE` | `OrderStatus.PENDING`     |

### 1.2 Intention-Revealing Names

Tên phải tiết lộ ý định. Nếu cần comment để giải thích tên, tên đó chưa đủ tốt.

```java
// BAD
int d; // elapsed time in days
List<int[]> list1;
Map<String, Object> map;

// GOOD
int elapsedTimeInDays;
List<Order> pendingOrders;
Map<String, PaymentConfig> paymentConfigsByProvider;
```

### 1.3 Use Problem Domain Names (Ubiquitous Language)

Dùng ngôn ngữ của domain, không phải ngôn ngữ kỹ thuật. Điều này đặc biệt quan trọng
vì hệ thống đang áp dụng DDD.

```java
// BAD — ngôn ngữ kỹ thuật
class DataProcessor { void handleItem(Map<String, Object> data) {} }

// GOOD — ngôn ngữ domain
class OrderFulfillmentService { void fulfillOrder(Order order) {} }
```

### 1.4 Pick One Word per Concept

Chọn MỘT từ cho mỗi concept và dùng nhất quán trong toàn bộ codebase:

- Lấy dữ liệu: chọn `find` (cho query trả về Optional/List) hoặc `get` (cho trường hợp chắc chắn tồn tại)
- Controller layer: dùng `Controller`, không lẫn `Handler`
- Tạo mới: dùng `create`, không lẫn `make`, `build`, `generate`
- Cập nhật: dùng `update`, không lẫn `modify`, `change`, `edit`

### 1.5 Avoid Disinformation

- Không dùng `Manager`, `Processor`, `Data`, `Info` — chúng quá mơ hồ
- Không dùng viết tắt trừ khi phổ biến: `ctx` → `context`, `msg` → `message`
  (ngoại trừ: `dto`, `id`, `url`, `api` được chấp nhận)
- Không đánh số: `order1`, `order2` → dùng tên mô tả vai trò

---

## 2. Functions — Thiết kế hàm

### 2.1 Small & Do One Thing

Mỗi method làm đúng một việc. Nếu có thể extract một đoạn code thành method
con với tên có ý nghĩa, method gốc đang làm nhiều hơn một việc.

**Guideline:**
- Tối đa 20-30 dòng logic (không tính blank line, bracket, annotation)
- Nếu method có nhiều section (validate → process → save) thì extract thành private method
- Method nên đọc được như một câu chuyện ngắn từ trên xuống dưới

### 2.2 One Level of Abstraction per Function

Trong một method, mọi dòng code phải ở cùng mức trừu tượng.
Không trộn business logic với chi tiết kỹ thuật.

```java
// BAD — trộn mức trừu tượng
public void processOrder(Order order) {
    if (order.getItems().isEmpty()) throw new ValidationException("Items empty");
    order.setStatus("PROCESSING");
    order.setUpdatedAt(LocalDateTime.now());
    jdbcTemplate.update("UPDATE orders SET status=? WHERE id=?",
        order.getStatus(), order.getId());
    rabbitTemplate.convertAndSend("order.exchange", "order.processing", order);
}

// GOOD — cùng mức trừu tượng
public void processOrder(Order order) {
    validateOrderHasItems(order);
    order.markAsProcessing();
    orderRepository.save(order);
    eventPublisher.publish(new OrderProcessingEvent(order));
}
```

### 2.3 Function Arguments

- Lý tưởng: 0-2 tham số (niladic, monadic, dyadic)
- Chấp nhận: 3 tham số nếu có lý do chính đáng
- Quá 3: dùng Parameter Object hoặc Command/Query object

```java
// BAD — quá nhiều tham số
public Order createOrder(Long customerId, List<Item> items, String address,
    String phone, String couponCode, String note) { ... }

// GOOD — dùng Command object
public Order createOrder(CreateOrderCommand command) { ... }
```

### 2.4 Command-Query Separation (CQS)

Method nên hoặc thay đổi state (command) HOẶC trả về kết quả (query), không làm cả hai.

```java
// BAD — vừa set vừa return
public boolean setOrderStatus(Long orderId, OrderStatus status) { ... }

// GOOD — tách rõ
public void updateOrderStatus(Long orderId, OrderStatus status) { ... }  // command
public OrderStatus getOrderStatus(Long orderId) { ... }                  // query
```

### 2.5 Don't Repeat Yourself (DRY)

Khi thấy logic lặp lại ≥ 2 nơi, extract thành shared method hoặc utility.
Nhưng cẩn thận: DRY áp dụng cho **knowledge duplication**, không phải **code trùng lặp tình cờ**.
Hai đoạn code giống nhau nhưng phục vụ hai domain khác nhau thì KHÔNG nên gộp.

---

## 3. Comments — Chú thích

Code tốt tự giải thích. Comment bù đắp cho sự thất bại trong việc diễn đạt bằng code.

### 3.1 Good Comments (nên viết)

```java
// Javadoc cho public API
/**
 * Tính tổng giá trị đơn hàng bao gồm thuế và giảm giá.
 * Áp dụng giảm giá trước khi tính thuế theo quy định.
 *
 * @param order đơn hàng cần tính
 * @return tổng giá trị sau thuế và giảm giá
 * @throws BusinessException nếu đơn hàng không có sản phẩm
 */
public BigDecimal calculateOrderTotal(Order order) { ... }

// Giải thích WHY (lý do), không phải WHAT (cái gì)
// Circuit breaker timeout 3s vì payment gateway SLA cam kết response trong 2s
@CircuitBreaker(name = "paymentService", fallbackMethod = "paymentFallback")
public PaymentResult processPayment(PaymentRequest request) { ... }

// TODO với ticket number
// TODO: JIRA-1234 - Chuyển sang Java 21 Record khi migrate service này

// Warning of consequences
// WARNING: Method này dùng pessimistic lock, không gọi trong batch processing
```

### 3.2 Bad Comments (tuyệt đối tránh)

- **Redundant comment:** `// get order by id` trước method `getOrderById()`
- **Commented-out code:** Dùng git history, xóa code thay vì comment out
- **Journal comment:** `// 2024-01-15: Thêm field phone` — đã có git log
- **Noise comment:** `// Default constructor`, `// Getters and setters`
- **Misleading comment:** Comment nói một đằng, code làm một nẻo

---

## 4. Formatting — Định dạng

### 4.1 File & Class Organization

**Class size:** Giữ mỗi class dưới 200-300 dòng. Nếu vượt, cân nhắc tách theo SRP.

**Thứ tự trong class:**
1. Static constants
2. Instance fields
3. Constructor(s)
4. Public methods
5. Private methods (đặt gần caller — method con ngay dưới method cha)

**Thứ tự trong file:**
1. Package declaration
2. Import statements (nhóm: java → javax → third-party → project, không wildcard import)
3. Class declaration

### 4.2 Horizontal & Vertical Rules

- **Dòng:** Tối đa 120 ký tự
- **Indentation:** 4 spaces (không dùng tab)
- **Blank line:** Giữa methods, giữa các nhóm logic trong method
- **Không blank line:** Giữa field declarations liên quan nhau

### 4.3 Team Consistency

Dùng **shared formatter config** (IntelliJ hoặc Eclipse) để toàn team format giống nhau.
CI/CD nên có checkstyle/formatter check để reject code không đúng format.

---

## 5. Error Handling — Xử lý lỗi

> Đọc chi tiết tại `references/error-handling.md`

### 5.1 Exception Hierarchy

Hệ thống dùng 2 loại exception chính, cả hai đều extend `RuntimeException` (unchecked):

```
BaseException (RuntimeException)
├── BusinessException    — lỗi nghiệp vụ, client có thể hiểu và xử lý
│   ├── errorCode        — mã lỗi unique: "ORDER_NOT_FOUND", "INSUFFICIENT_BALANCE"
│   ├── message          — mô tả human-readable
│   └── httpStatus       — HTTP status tương ứng (400, 404, 409...)
│
└── SystemException      — lỗi hệ thống, client chỉ cần biết "có lỗi"
    ├── errorCode        — mã lỗi: "DB_CONNECTION_FAILED", "MQ_PUBLISH_FAILED"
    ├── message          — mô tả cho developer (không expose cho client)
    ├── httpStatus       — luôn 500
    └── cause            — root exception gốc
```

### 5.2 Quy tắc xử lý exception

- **Throw sớm, catch muộn:** Validate ở boundary (controller/consumer), xử lý tập trung ở `@RestControllerAdvice`
- **Không catch chung `Exception`:** Bắt specific exception, xử lý phù hợp
- **Không nuốt exception:** Nếu catch mà không throw lại, phải log rõ lý do
- **Không return null thay cho exception:** Dùng `Optional` cho query có thể không có kết quả
- **Không dùng exception cho flow control:** Exception là cho tình huống ngoại lệ thực sự

```java
// BAD
try {
    return orderRepository.findById(id);
} catch (Exception e) {
    return null;  // nuốt exception + return null
}

// GOOD
public Order getOrderOrThrow(Long id) {
    return orderRepository.findById(id)
        .orElseThrow(() -> new BusinessException(
            "ORDER_NOT_FOUND",
            "Order not found: " + id,
            HttpStatus.NOT_FOUND));
}
```

### 5.3 API Error Response Format

Mọi service trả về cùng error format:

```json
{
  "success": false,
  "error": {
    "code": "ORDER_NOT_FOUND",
    "message": "Đơn hàng không tồn tại",
    "traceId": "abc-123-def-456"
  },
  "timestamp": "2025-03-24T10:30:00Z"
}
```

---

## 6. Logging — Ghi log

> Đọc chi tiết tại `references/logging-convention.md`

### 6.1 Framework & Setup

- Facade: **SLF4J** — dùng `@Slf4j` (Lombok) hoặc `LoggerFactory.getLogger()`
- Implementation: **Logback** (Spring Boot default)
- Format production: **JSON structured logging** (cho ELK/monitoring)

### 6.2 Log Level Convention

| Level   | Khi nào dùng                                     | Ví dụ                                    |
|---------|--------------------------------------------------|------------------------------------------|
| `ERROR` | System failure, cần alert/action                 | DB down, external service 5xx liên tục   |
| `WARN`  | Bất thường nhưng recoverable                     | Retry thành công, fallback triggered     |
| `INFO`  | Business flow tracking                           | Order created, Payment completed         |
| `DEBUG` | Chi tiết troubleshooting                         | Query params, response body              |
| `TRACE` | Fine-grained, chỉ bật khi trace specific issue   | Method entry/exit trong specific class   |

### 6.3 Quy tắc bắt buộc

```java
// LUÔN dùng placeholder, KHÔNG string concatenation
log.info("Order {} created for customer {}", orderId, customerId);       // GOOD
log.info("Order " + orderId + " created for customer " + customerId);    // BAD

// LUÔN log exception với full stack trace
log.error("Failed to process payment for order {}", orderId, exception); // GOOD
log.error("Failed to process payment: " + exception.getMessage());       // BAD

// KHÔNG log sensitive data
log.info("User login: {}", username);          // GOOD
log.info("User login: {} pass: {}", user, pw); // TUYỆT ĐỐI KHÔNG
```

### 6.4 Correlation ID (MDC)

Mọi request phải có `traceId` trong MDC để trace xuyên suốt microservice chain.
Implement qua Filter/Interceptor, propagate qua HTTP header và message header.

---

## 7. Class Design — Thiết kế class

### 7.1 Single Responsibility Principle (SRP)

Mỗi class có một và chỉ một lý do để thay đổi. Nếu khó đặt tên ngắn gọn cho class,
có thể nó đang gánh quá nhiều responsibility.

> Đọc chi tiết SOLID tại `references/solid-principles.md`

### 7.2 Encapsulation

- Field luôn `private` (hoặc `protected` nếu cần inheritance)
- Expose behavior qua method, không expose internal state
- Immutable khi có thể: dùng `final` field, không có setter nếu không cần

### 7.3 Cohesion

Một class nên có ít instance variable, và phần lớn method nên sử dụng phần lớn
các variable đó. Nếu một nhóm method chỉ dùng một nhóm variable, đó là tín hiệu
nên tách thành class riêng.

---

## 8. Objects vs Data Structures

Phân biệt rõ ràng — liên quan trực tiếp đến kiến trúc DDD/Hexagonal:

| Loại              | Có behavior? | Có encapsulation? | Dùng ở đâu               |
|-------------------|-------------|-------------------|---------------------------|
| Domain Entity     | Có          | Có                | Domain layer              |
| Value Object      | Có          | Có                | Domain layer              |
| DTO               | Không       | Không             | Adapter layer (in/out)    |
| Command/Query     | Không       | Không             | Application layer input   |
| Response          | Không       | Không             | Adapter layer output      |

```java
// Domain Entity — có behavior, encapsulation
public class Order {
    private OrderStatus status;
    private List<OrderItem> items;

    public void addItem(Product product, int quantity) {
        // business logic: validate, calculate
        items.add(new OrderItem(product, quantity));
    }

    public BigDecimal calculateTotal() {
        return items.stream()
            .map(OrderItem::getSubtotal)
            .reduce(BigDecimal.ZERO, BigDecimal::add);
    }
}

// DTO — chỉ data, không behavior
public class OrderResponse {
    private Long id;
    private String status;
    private BigDecimal total;
    // getters only
}

// Java 21 service mới: dùng Record cho DTO
public record OrderResponse(Long id, String status, BigDecimal total) {}
```

---

## 9. Java 21 Modern Features (Service mới)

> Đọc chi tiết tại `references/java21-modern.md`

Khi viết code cho service mới (Java 21 + Spring Boot 3.x), ưu tiên dùng:

- **Record** cho DTO, Command, Query, Event (thay cho class + Lombok)
- **Sealed interface/class** cho domain model có tập giá trị xác định
- **Pattern Matching** (`instanceof` và `switch`) thay cho explicit cast
- **Text Block** cho multi-line string (SQL, JSON template)
- **Virtual Threads** (khi cấu hình Spring Boot 3.2+) cho I/O-bound task

Service cũ (Java 11) tiếp tục dùng Lombok (`@Data`, `@Builder`, `@Value`) cho DTO.

---

## 10. Boy Scout Rule — Quy tắc Hướng đạo sinh

> Luôn rời khỏi code sạch hơn lúc bạn đến.

Mỗi lần đụng vào một file, cải thiện một chút:
- Rename một biến cho rõ nghĩa hơn
- Extract một method dài
- Xóa một comment thừa
- Thêm `final` cho field không thay đổi
- Thay null return bằng Optional

Tích lũy dần, codebase sẽ sạch dần mà không cần big-bang refactor.

---

## Quick Reference — Checklist khi viết/review code

Trước khi commit, kiểm tra:

- [ ] Tên class/method/variable có tiết lộ ý định không?
- [ ] Method có làm đúng một việc, dưới 30 dòng không?
- [ ] Các dòng code trong method có cùng mức trừu tượng không?
- [ ] Method có quá 3 tham số không? → dùng Parameter Object
- [ ] Exception có dùng đúng BusinessException/SystemException không?
- [ ] Logging có dùng placeholder, có đủ context, không log sensitive data?
- [ ] Có commented-out code nào không? → Xóa
- [ ] Có magic number/string nào không? → Extract constant
- [ ] Code có áp dụng Boy Scout Rule (cải thiện gì đó) không?
