# SOLID Principles — Áp dụng thực tế trong hệ thống

> Các nguyên tắc SOLID được Robert C. Martin đề xuất. Tài liệu này tập trung vào
> cách áp dụng trong context hệ thống microservice Java (DDD/Hexagonal Architecture),
> kèm ví dụ cụ thể từ domain thực tế.

---

## S — Single Responsibility Principle (SRP)

> Mỗi class có một và chỉ một lý do để thay đổi.

### Tại sao quan trọng

Trong hệ thống microservice lớn, nếu một class gánh nhiều responsibility, mỗi lần
thay đổi một phần sẽ có nguy cơ ảnh hưởng phần còn lại. Với team nhiều dev
cùng làm việc trên codebase, SRP giảm conflict và giảm rủi ro regression.

### Áp dụng theo layer

**Controller:** Chỉ routing + input validation + gọi service + trả response.
Không chứa business logic, không gọi repository trực tiếp.

```java
// BAD — controller chứa business logic
@PostMapping("/orders")
public ResponseEntity<?> createOrder(@RequestBody CreateOrderRequest req) {
    // validate business rules ở đây
    if (req.getItems().stream().anyMatch(i -> i.getQuantity() > stock)) {
        throw new BusinessException("OUT_OF_STOCK", "...");
    }
    // tính toán giá ở đây
    BigDecimal total = req.getItems().stream()
        .map(i -> i.getPrice().multiply(BigDecimal.valueOf(i.getQuantity())))
        .reduce(BigDecimal.ZERO, BigDecimal::add);
    // lưu DB ở đây
    Order order = orderRepository.save(new Order(...));
    // gửi event ở đây
    rabbitTemplate.convertAndSend("order.created", order);
    return ResponseEntity.ok(order);
}

// GOOD — controller chỉ routing
@PostMapping("/orders")
public ResponseEntity<ApiResponse<OrderResponse>> createOrder(
        @Valid @RequestBody CreateOrderRequest request) {
    OrderResponse response = orderApplicationService.createOrder(
        OrderMapper.toCommand(request));
    return ResponseEntity.ok(ApiResponse.success(response));
}
```

**Application Service:** Orchestration — gọi domain service, repository, event publisher.
Mỗi method thường tương ứng với một use case.

**Domain Service:** Pure business logic. Không biết về persistence, messaging, HTTP.

**Repository Implementation:** Chỉ data access. Không chứa business logic.

### Tín hiệu vi phạm SRP

- Class name chứa "And": `OrderAndPaymentService`
- Class có >300 dòng
- Class inject >5 dependency
- Khó đặt tên ngắn gọn cho class
- Khi đổi một feature, phải sửa nhiều method không liên quan trong cùng class

---

## O — Open-Closed Principle (OCP)

> Mở cho mở rộng, đóng cho sửa đổi.
> Thêm behavior mới bằng cách thêm code, không phải sửa code cũ.

### Tại sao quan trọng

Hệ thống có yêu cầu feature liên tục từ business. OCP cho phép thêm tính năng
mới mà không phải sửa code đang chạy ổn định, giảm rủi ro regression.

### Áp dụng: Strategy Pattern thay if-else

```java
// BAD — mỗi khi thêm discount type phải sửa method này
public BigDecimal calculateDiscount(Order order) {
    if (order.getDiscountType().equals("PERCENTAGE")) {
        return order.getTotal().multiply(order.getDiscountValue().divide(BigDecimal.valueOf(100)));
    } else if (order.getDiscountType().equals("FIXED_AMOUNT")) {
        return order.getDiscountValue();
    } else if (order.getDiscountType().equals("BUY_X_GET_Y")) {
        // complex logic...
    }
    // thêm else if mỗi khi có loại mới...
    return BigDecimal.ZERO;
}

// GOOD — thêm loại mới = thêm class mới
public interface DiscountStrategy {
    BigDecimal calculate(Order order);
    boolean supports(DiscountType type);
}

@Component
public class PercentageDiscount implements DiscountStrategy {
    public boolean supports(DiscountType type) { return type == DiscountType.PERCENTAGE; }
    public BigDecimal calculate(Order order) { /* ... */ }
}

@Component
public class FixedAmountDiscount implements DiscountStrategy {
    public boolean supports(DiscountType type) { return type == DiscountType.FIXED_AMOUNT; }
    public BigDecimal calculate(Order order) { /* ... */ }
}

// Orchestrator
@Service
public class DiscountCalculator {
    private final List<DiscountStrategy> strategies;

    public DiscountCalculator(List<DiscountStrategy> strategies) {
        this.strategies = strategies;
    }

    public BigDecimal calculate(Order order) {
        return strategies.stream()
            .filter(s -> s.supports(order.getDiscountType()))
            .findFirst()
            .map(s -> s.calculate(order))
            .orElse(BigDecimal.ZERO);
    }
}
// Thêm BuyXGetYDiscount → chỉ cần tạo class mới implement DiscountStrategy
```

### Áp dụng trong Hexagonal: Port & Adapter

Port (interface) là "Open for extension". Adapter (implementation) có thể thay đổi
hoặc thêm mới mà không sửa domain/application logic:

```java
// Port — ổn định, không thay đổi
public interface PaymentPort {
    PaymentResult processPayment(PaymentRequest request);
}

// Adapter 1 — hiện tại
@Component
public class VnPayAdapter implements PaymentPort { /* ... */ }

// Adapter 2 — thêm mới, không sửa code cũ
@Component
public class MomoAdapter implements PaymentPort { /* ... */ }
```

---

## L — Liskov Substitution Principle (LSP)

> Object của subclass phải thay thế được object của parent class mà không làm hỏng
> behavior của chương trình.

### Tại sao quan trọng

Trong hệ thống có inheritance (exception hierarchy, domain model), vi phạm LSP
gây ra bug khó tìm vì code tưởng đang xử lý parent type nhưng thực tế behavior
khác hoàn toàn.

### Ví dụ vi phạm và cách sửa

```java
// BAD — vi phạm LSP
public class Rectangle {
    protected int width;
    protected int height;
    public void setWidth(int w)  { this.width = w; }
    public void setHeight(int h) { this.height = h; }
    public int getArea() { return width * height; }
}

public class Square extends Rectangle {
    @Override
    public void setWidth(int w)  { this.width = w; this.height = w; } // surprise!
    @Override
    public void setHeight(int h) { this.width = h; this.height = h; } // surprise!
}

// Code client expect: setWidth(5), setHeight(3) → area = 15
// Nhưng Square: setWidth(5), setHeight(3) → area = 9 → vi phạm LSP

// GOOD — dùng composition hoặc separate hierarchy
public interface Shape {
    int getArea();
}

public class Rectangle implements Shape {
    private final int width, height;
    public Rectangle(int width, int height) { this.width = width; this.height = height; }
    public int getArea() { return width * height; }
}

public class Square implements Shape {
    private final int side;
    public Square(int side) { this.side = side; }
    public int getArea() { return side * side; }
}
```

### Áp dụng trong Exception Hierarchy

```java
// Exception hierarchy tuân thủ LSP:
// - Mọi chỗ catch BusinessException đều handle đúng cho mọi subclass
// - OrderNotFoundException, InsufficientBalanceException đều có errorCode, message, httpStatus
// - Không có subclass nào override behavior theo cách unexpected

// GOOD
catch (BusinessException e) {
    // Hoạt động đúng cho MỌI subclass của BusinessException
    return ResponseEntity.status(e.getHttpStatus())
        .body(ApiErrorResponse.of(e));
}
```

---

## I — Interface Segregation Principle (ISP)

> Client không nên bị buộc phụ thuộc vào interface mà họ không dùng.

### Tại sao quan trọng

Trong Hexagonal Architecture, Port interface quá lớn khiến Adapter phải implement
method không cần thiết, và Application Service phụ thuộc vào capability không dùng.

### Áp dụng: Tách Port interface nhỏ gọn

```java
// BAD — interface quá lớn
public interface OrderRepository {
    Order save(Order order);
    Optional<Order> findById(Long id);
    List<Order> findByCustomerId(Long customerId);
    List<Order> findByStatus(OrderStatus status);
    void delete(Long id);
    long count();
    List<Order> findOverdueOrders();
    void updateStatusBatch(List<Long> ids, OrderStatus status);
    List<OrderStatistics> getMonthlyStatistics(int year);
}

// GOOD — tách theo use case
public interface OrderCommandRepository {
    Order save(Order order);
    void delete(Long id);
    void updateStatusBatch(List<Long> ids, OrderStatus status);
}

public interface OrderQueryRepository {
    Optional<Order> findById(Long id);
    List<Order> findByCustomerId(Long customerId);
    List<Order> findByStatus(OrderStatus status);
}

public interface OrderReportRepository {
    List<Order> findOverdueOrders();
    List<OrderStatistics> getMonthlyStatistics(int year);
    long count();
}
```

### Áp dụng: Notification Port

```java
// BAD — một interface cho tất cả notification
public interface NotificationPort {
    void sendEmail(String to, String subject, String body);
    void sendSms(String phone, String message);
    void sendPush(String deviceToken, String message);
    void sendSlack(String channel, String message);
}
// → Adapter cho email phải implement sendSms, sendPush, sendSlack với empty body

// GOOD — tách theo channel
public interface EmailPort {
    void send(String to, String subject, String body);
}

public interface SmsPort {
    void send(String phone, String message);
}

// Application service chỉ inject port nó cần
@Service
public class OrderNotificationService {
    private final EmailPort emailPort; // chỉ cần email
    // ...
}
```

---

## D — Dependency Inversion Principle (DIP)

> Module cấp cao không phụ thuộc module cấp thấp. Cả hai phụ thuộc abstraction.
> Abstraction không phụ thuộc detail. Detail phụ thuộc abstraction.

### Tại sao quan trọng

DIP là XƯƠNG SỐNG của Hexagonal Architecture. Domain layer (high-level) define
interface (port), Infrastructure layer (low-level) implement interface (adapter).
Khi đổi database, message queue, hoặc external service, domain logic không thay đổi.

### Áp dụng trong Hexagonal

```
Domain (high-level)          Infrastructure (low-level)
┌─────────────────┐          ┌──────────────────────┐
│ OrderService     │          │ JpaOrderRepository    │
│   uses ──────────┼──────>   │   implements           │
│                  │          │                        │
│ OrderRepository  │ <────────┤ (Port interface nằm   │
│ (Port interface) │          │  trong domain layer)   │
└─────────────────┘          └──────────────────────┘
```

```java
// Port — define trong domain layer
// domain/repository/OrderRepository.java
public interface OrderRepository {
    Order save(Order order);
    Optional<Order> findById(Long id);
}

// Adapter — implement trong infrastructure layer
// adapter/out/persistence/JpaOrderRepositoryAdapter.java
@Repository
public class JpaOrderRepositoryAdapter implements OrderRepository {

    private final JpaOrderEntityRepository jpaRepo;
    private final OrderPersistenceMapper mapper;

    @Override
    public Order save(Order order) {
        OrderEntity entity = mapper.toEntity(order);
        OrderEntity saved = jpaRepo.save(entity);
        return mapper.toDomain(saved);
    }

    @Override
    public Optional<Order> findById(Long id) {
        return jpaRepo.findById(id)
            .map(mapper::toDomain);
    }
}

// Domain Service — chỉ biết Port, không biết JPA/JDBC/MSSQL
@Service
public class OrderDomainService {

    private final OrderRepository orderRepository; // Port interface

    public Order createOrder(CreateOrderCommand cmd) {
        Order order = Order.create(cmd);
        return orderRepository.save(order);
        // Không cần biết data lưu ở MSSQL, MongoDB, hay in-memory
    }
}
```

### Lợi ích thực tế cho hệ thống

1. **Testability:** Unit test domain logic với mock repository, không cần DB thật
2. **Flexibility:** Đổi từ MSSQL sang PostgreSQL → chỉ sửa adapter, domain không đổi
3. **Migration:** Chuyển từ RabbitMQ sang Kafka → chỉ sửa messaging adapter
4. **Parallel development:** Team domain và team infrastructure làm song song, giao tiếp qua Port interface

---

## Tổng kết: SOLID trong Hexagonal Architecture

```
┌─────────────────────────────────────────────────────┐
│ Adapter In (Controller, Consumer)                    │
│   ISP: Controller chỉ dùng use case cần thiết       │
├─────────────────────────────────────────────────────┤
│ Application Service                                  │
│   SRP: Mỗi service = một bounded context             │
│   OCP: Thêm use case = thêm method/class mới         │
├─────────────────────────────────────────────────────┤
│ Domain (Entity, Value Object, Domain Service)        │
│   SRP: Entity chỉ chứa behavior của mình            │
│   LSP: Subclass thay thế được parent                 │
│   DIP: Domain define Port, không phụ thuộc infra     │
├─────────────────────────────────────────────────────┤
│ Adapter Out (Repository, External Client, Messaging) │
│   DIP: Implement Port interface                      │
│   ISP: Mỗi adapter implement Port phù hợp           │
│   OCP: Thêm adapter mới không sửa domain            │
└─────────────────────────────────────────────────────┘
```

Mỗi nguyên tắc SOLID không đứng riêng lẻ mà hỗ trợ lẫn nhau.
Hexagonal Architecture chính là kiến trúc "SOLID by design".
