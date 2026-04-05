# Java 21 Modern Features — Cho service mới

> Áp dụng cho service mới chạy Java 21 + Spring Boot 3.x.
> Service cũ (Java 11 + Spring Boot 2.x) tiếp tục dùng pattern truyền thống + Lombok.

---

## 1. Record — Thay thế DTO class

Record tạo immutable data class tự động có constructor, getters, equals, hashCode, toString.
Dùng cho: DTO, Command, Query, Event, API Response.

```java
// Java 11 (Lombok)
@Data
@Builder
@AllArgsConstructor
public class OrderResponse {
    private Long id;
    private String status;
    private BigDecimal total;
    private LocalDateTime createdAt;
}

// Java 21 (Record) — ngắn gọn, immutable by design
public record OrderResponse(
    Long id,
    String status,
    BigDecimal total,
    LocalDateTime createdAt
) {}

// Record với validation
public record CreateOrderCommand(
    @NotNull Long customerId,
    @NotEmpty List<OrderItemCommand> items,
    @Size(max = 500) String note
) {
    // Compact constructor cho custom validation
    public CreateOrderCommand {
        if (items != null && items.size() > 100) {
            throw new IllegalArgumentException("Maximum 100 items per order");
        }
    }
}

// Record cho Domain Event
public record OrderCreatedEvent(
    Long orderId,
    Long customerId,
    BigDecimal totalAmount,
    Instant occurredAt
) {
    public OrderCreatedEvent(Order order) {
        this(order.getId(), order.getCustomerId(),
             order.calculateTotal(), Instant.now());
    }
}
```

### Khi nào KHÔNG dùng Record

- **Domain Entity:** Entity có mutable state và behavior → dùng class
- **JPA Entity:** JPA cần no-arg constructor và mutable fields → dùng class
- **Khi cần inheritance:** Record không support extends (chỉ implement interface)

---

## 2. Sealed Class/Interface — Domain Model xác định

Sealed giới hạn tập class được phép extend/implement, giúp compiler kiểm tra
exhaustiveness trong pattern matching.

```java
// Payment result chỉ có 3 trạng thái, không bao giờ có thêm
public sealed interface PaymentResult
    permits PaymentResult.Success, PaymentResult.Failure, PaymentResult.Pending {

    record Success(String transactionId, BigDecimal amount) implements PaymentResult {}
    record Failure(String errorCode, String reason) implements PaymentResult {}
    record Pending(String transactionId, String checkUrl) implements PaymentResult {}
}

// Sử dụng với pattern matching — compiler đảm bảo xử lý hết mọi case
public ApiResponse handlePaymentResult(PaymentResult result) {
    return switch (result) {
        case PaymentResult.Success s ->
            ApiResponse.success("Payment completed: " + s.transactionId());
        case PaymentResult.Failure f ->
            ApiResponse.error(f.errorCode(), f.reason());
        case PaymentResult.Pending p ->
            ApiResponse.pending("Check status at: " + p.checkUrl());
        // Không cần default — compiler biết đã xử lý hết
    };
}
```

### Use case phù hợp

- **Domain model có tập giá trị đóng:** trạng thái result, loại notification, loại discount
- **Command/Event hierarchy:** khi muốn đảm bảo consumer xử lý hết mọi loại event
- **Alternative to enum khi mỗi variant có data khác nhau**

---

## 3. Pattern Matching — Thay thế instanceof + cast

### Pattern Matching for instanceof

```java
// Java 11
if (exception instanceof BusinessException) {
    BusinessException be = (BusinessException) exception;
    log.warn("Business error: {}", be.getErrorCode());
} else if (exception instanceof SystemException) {
    SystemException se = (SystemException) exception;
    log.error("System error: {}", se.getErrorCode(), se);
}

// Java 21
if (exception instanceof BusinessException be) {
    log.warn("Business error: {}", be.getErrorCode());
} else if (exception instanceof SystemException se) {
    log.error("System error: {}", se.getErrorCode(), se);
}
```

### Pattern Matching for switch

```java
// Xử lý notification dựa trên type
public void sendNotification(Notification notification) {
    switch (notification) {
        case EmailNotification email ->
            emailService.send(email.to(), email.subject(), email.body());
        case SmsNotification sms ->
            smsService.send(sms.phone(), sms.message());
        case PushNotification push ->
            pushService.send(push.deviceToken(), push.title(), push.body());
    }
}

// Guard pattern
public String formatOrderStatus(Order order) {
    return switch (order.getStatus()) {
        case PENDING when order.isOverdue() -> "Quá hạn xử lý";
        case PENDING -> "Đang chờ xử lý";
        case PROCESSING -> "Đang xử lý";
        case COMPLETED -> "Hoàn thành";
        case CANCELLED -> "Đã huỷ";
    };
}
```

---

## 4. Text Block — Multi-line String

```java
// Java 11
String sql = "SELECT o.id, o.status, o.total " +
    "FROM orders o " +
    "JOIN customers c ON o.customer_id = c.id " +
    "WHERE o.status = :status " +
    "AND o.created_at > :since " +
    "ORDER BY o.created_at DESC";

// Java 21
String sql = """
    SELECT o.id, o.status, o.total
    FROM orders o
    JOIN customers c ON o.customer_id = c.id
    WHERE o.status = :status
      AND o.created_at > :since
    ORDER BY o.created_at DESC
    """;

// JSON template
String errorJson = """
    {
        "success": false,
        "error": {
            "code": "%s",
            "message": "%s"
        }
    }
    """.formatted(errorCode, message);
```

---

## 5. Virtual Threads — Cho I/O-bound Operations

Spring Boot 3.2+ hỗ trợ Virtual Threads. Phù hợp cho hệ thống microservice
với nhiều I/O-bound calls (DB, HTTP, MQ).

```yaml
# application.yml — bật Virtual Threads
spring:
  threads:
    virtual:
      enabled: true
```

### Khi nào dùng Virtual Threads

- **Phù hợp:** HTTP request handling, DB query, external API call, message consuming
- **Không phù hợp:** CPU-intensive task (image processing, crypto) — vẫn dùng platform thread pool
- **Lưu ý:** Tránh `synchronized` block dài, dùng `ReentrantLock` thay thế

---

## 6. Improved Optional & Stream

```java
// Java 21 cải thiện
// .orElseThrow() không cần lambda nếu dùng custom exception
Order order = orderRepository.findById(id)
    .orElseThrow(() -> new OrderNotFoundException(id));

// Stream.toList() (từ Java 16, ưu tiên hơn Collectors.toList())
List<OrderResponse> responses = orders.stream()
    .map(OrderMapper::toResponse)
    .toList(); // immutable list

// mapMulti thay flatMap cho performance
List<OrderItem> allItems = orders.stream()
    .<OrderItem>mapMulti((order, consumer) -> {
        order.getItems().forEach(consumer);
    })
    .toList();
```

---

## 7. Migration Checklist: Java 11 → Java 21

Khi migrate một service từ Java 11 lên 21, áp dụng dần:

- [ ] Chuyển DTO class (có Lombok) sang Record
- [ ] Thay `instanceof` + cast bằng Pattern Matching
- [ ] Thay string concatenation nhiều dòng bằng Text Block
- [ ] Thay `Collectors.toList()` bằng `.toList()`
- [ ] Xem xét Sealed class/interface cho domain model có tập giá trị đóng
- [ ] Bật Virtual Threads nếu service I/O-heavy
- [ ] Cập nhật dependency: Jakarta EE (javax → jakarta namespace)
- [ ] Review và cập nhật deprecated API

**Lưu ý:** Không cần migrate tất cả cùng lúc. Áp dụng Boy Scout Rule —
mỗi lần đụng vào file, cải thiện dần.
