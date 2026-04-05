# Refactoring Pathway — Từ Layered sang Hexagonal

> Hướng dẫn từng bước refactor service cũ (Layered Architecture) sang DDD/Hexagonal.
> Áp dụng Boy Scout Rule: mỗi sprint cải thiện một chút, KHÔNG big-bang refactor.

## Trước khi bắt đầu

### Đánh giá: Service này có cần full DDD?

Nếu service chỉ là CRUD đơn giản, đừng over-engineer. Chỉ refactor nếu:
- Business logic phức tạp, nhiều if/else nghiệp vụ
- Domain thay đổi thường xuyên theo yêu cầu business
- Nhiều integration với service khác
- Code hiện tại khó test, khó maintain

### Trạng thái hiện tại (Layered)

```
// Cấu trúc Layered điển hình
com.company.order/
├── controller/      OrderController.java
├── service/         OrderService.java       ← chứa TẤT CẢ logic
├── repository/      OrderRepository.java    ← Spring Data JPA
├── entity/          Order.java              ← @Entity JPA + getter/setter
├── dto/             OrderRequest.java, OrderResponse.java
└── config/          ...
```

Vấn đề:
- `Order.java` là anemic model (chỉ data, không behavior)
- `OrderService.java` phình to, chứa cả business logic + orchestration + external call
- Không thể test business logic mà không mock DB, MQ, API

---

## Bước 1: Extract Domain Model (Sprint 1-2)

**Mục tiêu:** Tách behavior ra khỏi Service, đưa vào Entity.

### 1.1 Thêm behavior vào Entity

```java
// TRƯỚC — Anemic
@Entity
public class Order {
    @Id private Long id;
    private String status;
    private BigDecimal total;
    // getter + setter
}

// Service chứa tất cả logic
public class OrderService {
    public void confirmOrder(Long orderId) {
        Order order = repo.findById(orderId).orElseThrow(...);
        if (!"PENDING".equals(order.getStatus())) {
            throw new BusinessException("Cannot confirm");
        }
        order.setStatus("CONFIRMED");
        order.setConfirmedAt(LocalDateTime.now());
        repo.save(order);
        rabbitTemplate.send(...); // publish event
    }
}
```

```java
// SAU — Rich domain (vẫn giữ @Entity tạm thời)
@Entity
public class Order {
    @Id private Long id;
    @Enumerated(EnumType.STRING) private OrderStatus status;
    private BigDecimal total;

    // Thêm BEHAVIOR
    public void confirm() {
        if (this.status != OrderStatus.PENDING) {
            throw new OrderCannotBeConfirmedException(this.id, this.status);
        }
        this.status = OrderStatus.CONFIRMED;
        this.confirmedAt = LocalDateTime.now();
    }

    public void cancel(String reason) {
        if (this.status.isTerminal()) {
            throw new OrderCannotBeCancelledException(this.id);
        }
        this.status = OrderStatus.CANCELLED;
        this.cancelReason = reason;
    }
}

// Service đơn giản hơn — delegate cho Entity
public class OrderService {
    public void confirmOrder(Long orderId) {
        Order order = repo.findById(orderId).orElseThrow(...);
        order.confirm();  // business logic nằm trong Entity
        repo.save(order);
        rabbitTemplate.send(...);
    }
}
```

**Effort:** Thấp — chỉ move logic từ service vào entity.
**Risk:** Thấp — behavior giống, chỉ đổi chỗ.
**Test:** Viết unit test cho domain behavior (không cần mock DB).

---

## Bước 2: Extract Value Object (Sprint 2-3)

**Mục tiêu:** Thay primitive obsession bằng Value Object.

```java
// TRƯỚC
@Entity
public class Order {
    private BigDecimal totalAmount;
    private String currency;           // primitive
    private String shippingStreet;     // address fields rải rác
    private String shippingCity;
    private String shippingZip;
}

// SAU — dùng Value Object
@Entity
public class Order {
    @Embedded
    private Money totalAmount;         // Value Object

    @Embedded
    @AttributeOverrides({
        @AttributeOverride(name = "street", column = @Column(name = "shipping_street")),
        @AttributeOverride(name = "city", column = @Column(name = "shipping_city"))
    })
    private Address shippingAddress;   // Value Object
}

// Money có thể dùng @Embeddable tạm thời
@Embeddable
public class Money {
    private BigDecimal amount;
    private String currency;

    public Money add(Money other) { /* ... */ }
    // equals, hashCode
}
```

**Effort:** Trung bình.
**Risk:** Thấp nếu dùng `@Embeddable` — không đổi schema DB.

---

## Bước 3: Extract Port Interface (Sprint 3-4)

**Mục tiêu:** Tạo interface cho external dependency, chuẩn bị decouple.

```java
// TRƯỚC — Service gọi trực tiếp RabbitTemplate
public class OrderService {
    private final RabbitTemplate rabbitTemplate;

    public void confirmOrder(Long orderId) {
        Order order = repo.findById(orderId).orElseThrow(...);
        order.confirm();
        repo.save(order);
        rabbitTemplate.convertAndSend("order.confirmed", order); // trực tiếp
    }
}

// SAU — Dùng Port interface
public interface EventPublisherPort {
    void publish(Object event);
}

public class OrderService {
    private final OrderRepository orderRepo;        // vẫn Spring Data tạm
    private final EventPublisherPort eventPublisher; // port

    public void confirmOrder(Long orderId) {
        Order order = orderRepo.findById(orderId).orElseThrow(...);
        order.confirm();
        orderRepo.save(order);
        eventPublisher.publish(new OrderConfirmedEvent(order));
    }
}

// Adapter implement port
@Component
public class RabbitEventPublisher implements EventPublisherPort {
    private final RabbitTemplate rabbitTemplate;

    @Override
    public void publish(Object event) {
        rabbitTemplate.convertAndSend("order.exchange", resolveKey(event), event);
    }
}
```

**Effort:** Trung bình — tạo interface + adapter class.
**Risk:** Thấp — refactor internal, API không đổi.

---

## Bước 4: Tách Package theo Hexagonal (Sprint 4-5)

**Mục tiêu:** Tổ chức lại package theo chuẩn Hexagonal. Tách JPA Entity khỏi Domain Entity.

```
// TRƯỚC (flat)
com.company.order/
├── controller/
├── service/
├── repository/
├── entity/
└── dto/

// SAU (hexagonal packages)
com.company.order/
├── domain/
│   ├── model/       Order.java (pure domain, KHÔNG @Entity)
│   ├── event/       OrderCreatedEvent.java
│   ├── exception/   OrderNotFoundException.java
│   └── repository/  OrderRepository.java (interface)
├── application/
│   ├── port/
│   │   ├── in/      CreateOrderUseCase.java
│   │   └── out/     PaymentPort.java, EventPublisherPort.java
│   ├── service/     OrderApplicationService.java
│   └── dto/         CreateOrderCommand.java, OrderResponse.java
├── adapter/
│   ├── in/web/      OrderController.java
│   ├── in/messaging/ OrderEventConsumer.java
│   └── out/
│       ├── persistence/ JpaOrderRepoAdapter.java, OrderJpaEntity.java, OrderPersistenceMapper.java
│       ├── messaging/   RabbitEventPublisher.java
│       └── external/    PaymentGatewayAdapter.java
└── config/
```

**Tách JPA Entity khỏi Domain Entity (cùng bước này):**
```java
// TRƯỚC (domain): Order.java có @Entity
@Entity
public class Order {
    @Id private Long id;
    @Enumerated private OrderStatus status;
    public void confirm() { ... }
}

// SAU:
// domain/model/Order.java — pure domain, KHÔNG annotation
public class Order {
    private OrderId id;
    private OrderStatus status;
    public void confirm() { ... }
    public static Order reconstitute(...) { ... }
}

// adapter/out/persistence/entity/OrderJpaEntity.java — JPA only
@Entity @Table(name = "Orders")
public class OrderJpaEntity {
    @Id private Long id;
    @Enumerated private OrderStatus status;
    // getter + setter only, NO behavior
}

// adapter/out/persistence/mapper/OrderPersistenceMapper.java
// Domain ↔ JPA Entity conversion
```

**Effort:** Trung bình-cao — move file, tạo JPA entity riêng + mapper.
**Risk:** Trung bình — nhiều file thay đổi, cần cẩn thận.
**Tip:** Dùng IDE refactor (Move Class) để tự động update import.

---

## Bước 5: Thêm ArchUnit Test (Sprint 5-6)

**Mục tiêu:** Tự động hóa kiểm tra dependency rule trong CI/CD.

Thêm ArchUnit dependency vào pom.xml, tạo `ArchitectureTest.java`
(xem chi tiết tại `references/package-structure.md` mục 5).

Từ đây, mọi vi phạm dependency rule sẽ khiến build FAIL tự động.
Code review chỉ cần kiểm tra bổ sung, không phải gánh toàn bộ.

**Effort:** Thấp — chỉ thêm 1 test class.
**Risk:** Thấp — không thay đổi production code.

---

## Tổng kết lộ trình

| Bước | Sprint | Effort     | Risk | Kết quả                                  |
|------|--------|------------|------|-------------------------------------------|
| 1    | 1-2    | Thấp       | Thấp | Entity có behavior                        |
| 2    | 2-3    | Trung bình | Thấp | Value Object thay primitive               |
| 3    | 3-4    | Trung bình | Thấp | Port interface decouple infra             |
| 4    | 4-5    | TB-Cao     | TB   | Package chuẩn + tách JPA/Domain Entity    |
| 5    | 5-6    | Thấp       | Thấp | ArchUnit enforce dependency rule tự động  |

**Sau Bước 5:** Hệ thống đã có full Hexagonal Architecture trong single module,
với dependency rule được enforce tự động. Đây là trạng thái đích.
