# Tactical DDD Patterns — Chi tiết

## 1. Typed ID — Value Object cho Identity

Thay vì dùng primitive `Long id`, dùng typed ID để tránh nhầm lẫn giữa các entity.

```java
// Không bao giờ nhầm OrderId với CustomerId dù cả hai đều là Long bên dưới
public class OrderId {
    private final Long value;

    public OrderId(Long value) {
        if (value == null || value <= 0) {
            throw new IllegalArgumentException("OrderId must be positive");
        }
        this.value = value;
    }

    public Long getValue() { return value; }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (o == null || getClass() != o.getClass()) return false;
        return value.equals(((OrderId) o).value);
    }

    @Override
    public int hashCode() { return value.hashCode(); }

    @Override
    public String toString() { return "OrderId(" + value + ")"; }
}

// Java 21 — dùng Record cho gọn
public record OrderId(Long value) {
    public OrderId {
        if (value == null || value <= 0)
            throw new IllegalArgumentException("OrderId must be positive");
    }
}
```

**Lợi ích:** Compiler ngăn chặn `findOrder(customerId)` — type mismatch.

---

## 2. Entity chi tiết

### Nguyên tắc thiết kế Entity

**A. Constructor enforce invariant:**
```java
public class OrderItem {
    private final OrderItemId id;
    private final ProductId productId;
    private final String productName;
    private Quantity quantity;
    private Money unitPrice;

    public OrderItem(OrderItemId id, ProductId productId,
                     String productName, Quantity quantity, Money unitPrice) {
        this.id = Objects.requireNonNull(id, "id required");
        this.productId = Objects.requireNonNull(productId, "productId required");
        this.productName = Objects.requireNonNull(productName, "productName required");
        this.quantity = Objects.requireNonNull(quantity, "quantity required");
        this.unitPrice = Objects.requireNonNull(unitPrice, "unitPrice required");
    }

    public Money getSubtotal() {
        return unitPrice.multiply(quantity.getValue());
    }

    public void changeQuantity(Quantity newQuantity) {
        if (newQuantity.getValue() <= 0) {
            throw new IllegalArgumentException("Quantity must be positive");
        }
        this.quantity = newQuantity;
    }
}
```

**B. Rich Domain Model — Entity CÓ behavior:**
```java
public class Order {
    // ... fields ...

    // Business method — KHÔNG phải setter
    public void confirm() {
        assertStatus(OrderStatus.PENDING, "confirm");
        this.status = OrderStatus.CONFIRMED;
        this.confirmedAt = Instant.now();
        registerEvent(new OrderConfirmedEvent(this));
    }

    public void cancel(String reason) {
        if (this.status.isTerminal()) {
            throw new OrderCannotBeCancelledException(this.id,
                "Order already in terminal state: " + this.status);
        }
        this.status = OrderStatus.CANCELLED;
        this.cancelReason = reason;
        this.cancelledAt = Instant.now();
        registerEvent(new OrderCancelledEvent(this, reason));
    }

    public void ship(String trackingNumber) {
        assertStatus(OrderStatus.CONFIRMED, "ship");
        this.status = OrderStatus.SHIPPED;
        this.trackingNumber = trackingNumber;
        this.shippedAt = Instant.now();
        registerEvent(new OrderShippedEvent(this));
    }

    // Validation method — protect invariant
    private void assertStatus(OrderStatus expected, String action) {
        if (this.status != expected) {
            throw new IllegalStateException(
                String.format("Cannot %s order %s: expected %s, current %s",
                    action, id, expected, status));
        }
    }

    // Domain event collection
    private final List<Object> domainEvents = new ArrayList<>();

    protected void registerEvent(Object event) {
        domainEvents.add(event);
    }

    public List<Object> getDomainEvents() {
        return Collections.unmodifiableList(domainEvents);
    }

    public void clearDomainEvents() {
        domainEvents.clear();
    }
}
```

### Anti-pattern: Anemic Domain Model

```java
// BAD — Anemic: Entity chỉ có data, logic nằm ở Service
public class Order {
    private Long id;
    private String status;
    private BigDecimal total;
    // getter + setter only — KHÔNG có behavior
}

public class OrderService {
    public void confirmOrder(Order order) {
        if (!"PENDING".equals(order.getStatus())) {
            throw new BusinessException("Cannot confirm");
        }
        order.setStatus("CONFIRMED");   // setter thay đổi trực tiếp
        order.setConfirmedAt(Instant.now());
        // Logic nên nằm trong Order.confirm()
    }
}
```

---

## 3. Value Object chi tiết

### Danh sách Value Object thường gặp

| Value Object | Fields               | Behavior                |
|-------------|----------------------|-------------------------|
| `Money`     | amount, currency     | add, subtract, multiply |
| `Address`   | street, city, zip    | format, validate        |
| `Email`     | value                | validate format         |
| `Phone`     | countryCode, number  | format, validate        |
| `DateRange` | from, to             | contains, overlap       |
| `Quantity`  | value                | add, subtract, validate |

### Ví dụ Address

```java
public class Address {
    private final String street;
    private final String ward;
    private final String district;
    private final String city;
    private final String zipCode;

    public Address(String street, String ward, String district,
                   String city, String zipCode) {
        this.street = Objects.requireNonNull(street);
        this.ward = ward; // nullable
        this.district = Objects.requireNonNull(district);
        this.city = Objects.requireNonNull(city);
        this.zipCode = zipCode; // nullable
    }

    public String formatFull() {
        return Stream.of(street, ward, district, city)
            .filter(Objects::nonNull)
            .collect(Collectors.joining(", "));
    }

    // equals + hashCode dựa trên TẤT CẢ fields
    // KHÔNG có setter — immutable
}
```

---

## 4. Aggregate Design Rules

### Rule 1: Một transaction = Một aggregate

```java
// ĐÚNG — một transaction update một aggregate
@Transactional
public OrderResponse confirmOrder(OrderId orderId) {
    Order order = orderRepository.findById(orderId)
        .orElseThrow(() -> new OrderNotFoundException(orderId));
    order.confirm();
    orderRepository.save(order);
    // Publish event → Inventory service giảm stock (eventual consistency)
    eventPublisher.publish(order.getDomainEvents());
    return mapper.toResponse(order);
}

// SAI — update 2 aggregate trong cùng transaction
@Transactional
public void confirmOrder(OrderId orderId) {
    Order order = orderRepository.findById(orderId).orElseThrow(...);
    order.confirm();
    orderRepository.save(order);

    // SAI: update aggregate khác trong cùng transaction
    Inventory inventory = inventoryRepository.findByProductId(order.getProductId());
    inventory.reduceStock(order.getQuantity());
    inventoryRepository.save(inventory);
}
```

### Rule 2: Reference nhau qua ID

```java
// ĐÚNG — reference qua ID
public class Order {
    private CustomerId customerId;    // chỉ giữ ID
    // KHÔNG: private Customer customer;  ← object reference
}

// Khi cần thông tin Customer, dùng application service:
public class OrderApplicationService {
    public OrderDetailResponse getOrderDetail(OrderId orderId) {
        Order order = orderRepository.findById(orderId).orElseThrow(...);
        CustomerInfo customer = customerPort.getCustomerInfo(order.getCustomerId());
        return OrderDetailMapper.toResponse(order, customer);
    }
}
```

### Rule 3: Giữ Aggregate nhỏ

```java
// SAI — aggregate quá lớn, chứa quá nhiều entity
public class Order {
    private List<OrderItem> items;           // OK
    private Payment payment;                  // SAI — Payment nên là aggregate riêng
    private Shipment shipment;                // SAI — Shipment nên là aggregate riêng
    private List<Review> reviews;             // SAI — Review nên là aggregate riêng
}

// ĐÚNG — mỗi aggregate nhỏ, tập trung
public class Order {
    private List<OrderItem> items;            // OrderItem thuộc aggregate Order
}

public class Payment {                        // Aggregate riêng
    private PaymentId id;
    private OrderId orderId;                  // reference qua ID
}

public class Shipment {                       // Aggregate riêng
    private ShipmentId id;
    private OrderId orderId;                  // reference qua ID
}
```

---

## 5. Domain Event chi tiết

### Naming convention

- Past tense: `OrderCreatedEvent`, `PaymentCompletedEvent`
- Chứa đủ thông tin để consumer xử lý mà không cần query lại
- Immutable — tất cả fields final

### Phân loại event

| Loại              | Scope                | Ví dụ                    | Transport          |
|-------------------|----------------------|--------------------------|---------------------|
| Domain Event      | Trong bounded context | OrderConfirmedEvent      | In-memory (Spring)  |
| Integration Event | Cross bounded context | OrderCreatedIntegrationEvent | RabbitMQ/Kafka |

### Event flow trong hệ thống

```
[Order Aggregate]
    │ order.confirm() → registerEvent(OrderConfirmedEvent)
    ▼
[Application Service]
    │ orderRepository.save(order)
    │ publish domain events
    ▼
[Event Publisher Adapter]
    │ Chuyển Domain Event → Integration Event message
    │ Publish lên RabbitMQ/Kafka
    ▼
[Other Services consume]
    │ Inventory Service: giảm stock
    │ Notification Service: gửi email
    │ Analytics Service: tracking
```

### Outbox Pattern (khuyên dùng cho production)

Để đảm bảo atomicity giữa DB save và event publish:

```java
// Application Service
@Transactional
public void confirmOrder(OrderId orderId) {
    Order order = orderRepository.findById(orderId).orElseThrow(...);
    order.confirm();
    orderRepository.save(order);

    // Lưu event vào outbox table (cùng transaction với order)
    outboxRepository.save(new OutboxEvent(
        order.getDomainEvents(),
        "order.confirmed"
    ));
    // KHÔNG publish trực tiếp lên MQ trong transaction
}

// Separate scheduler đọc outbox và publish lên MQ
// Đảm bảo at-least-once delivery
```

---

## 6. Factory Pattern cho Aggregate Creation

Khi logic tạo aggregate phức tạp, dùng Factory:

```java
// Static factory method trên Aggregate Root
public class Order {
    public static Order create(CustomerId customerId, List<CreateItemCommand> items) {
        OrderId id = OrderId.generate();
        List<OrderItem> orderItems = items.stream()
            .map(cmd -> new OrderItem(
                OrderItemId.generate(),
                cmd.productId(),
                cmd.productName(),
                new Quantity(cmd.quantity()),
                new Money(cmd.unitPrice(), "VND")
            ))
            .toList();

        Order order = new Order(id, customerId, orderItems);
        order.registerEvent(new OrderCreatedEvent(order));
        return order;
    }

    // Private constructor — chỉ create qua factory method
    private Order(OrderId id, CustomerId customerId, List<OrderItem> items) {
        // validate + assign
    }
}
```

Nếu creation cần external data (gọi API giá, check inventory), dùng Domain Service:

```java
public class OrderCreationService {
    private final PricingPolicy pricingPolicy;

    public Order createOrder(CustomerId customerId, List<CreateItemCommand> items) {
        List<OrderItem> pricedItems = items.stream()
            .map(cmd -> {
                Money price = pricingPolicy.getPrice(cmd.productId(), cmd.quantity());
                return new OrderItem(..., price);
            })
            .toList();
        return Order.create(customerId, pricedItems);
    }
}
```
