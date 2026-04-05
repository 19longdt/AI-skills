---
name: java-ddd-hexagonal
description: >
  Kiến trúc DDD (Domain-Driven Design) kết hợp Hexagonal Architecture cho hệ thống
  Java microservice (Java 11/21, Spring Boot 2.x/3.x, single module Maven, package separation).
  Dùng skill này mỗi khi tạo service mới, tạo bounded context, thiết kế domain model,
  tạo Entity/Value Object/Aggregate Root, viết Application Service, tạo Port/Adapter,
  thiết kế Domain Event, refactor từ Layered sang Hexagonal, hoặc review kiến trúc.
  Kích hoạt khi user nhắc đến: "DDD", "hexagonal", "ports and adapters", "bounded context",
  "aggregate", "domain model", "domain event", "use case", "application service",
  "tạo service mới", "kiến trúc", "refactor architecture", "domain layer",
  hoặc khi tạo project Java mới với cấu trúc package.
---

# DDD + Hexagonal Architecture Convention

Skill này định nghĩa kiến trúc chuẩn cho hệ thống enterprise microservice.
Áp dụng cho mọi service mới. Service cũ refactor dần theo hướng dẫn riêng.

> **Prerequisite:** Skill này phụ thuộc `java-clean-code` cho naming convention,
> exception handling, logging. Tham khảo skill đó cho các quy tắc nền tảng.

> **Nguyên tắc cốt lõi:** Domain là trung tâm. Mọi thứ khác (DB, API, MQ)
> phục vụ domain, không phải ngược lại. Domain KHÔNG phụ thuộc infrastructure.

---

## 1. Strategic DDD — Ranh giới hệ thống

### 1.1 Bounded Context

Mỗi microservice = 1 bounded context. Bounded context là ranh giới mà trong đó
domain model nhất quán và có ý nghĩa.

**Quy tắc xác định bounded context:**
- Cùng ubiquitous language (thuật ngữ domain)
- Cùng team sở hữu và phát triển
- Có thể deploy độc lập
- Thay đổi bên trong không ảnh hưởng bên ngoài

**Ví dụ:** "Customer" trong Order context (name, shippingAddress) khác
"Customer" trong Billing context (name, taxId, paymentMethod).
Đây là 2 bounded context khác nhau, mỗi cái có model Customer riêng.

### 1.2 Ubiquitous Language

Mỗi bounded context có bộ thuật ngữ riêng. Thuật ngữ này phải ĐỒNG NHẤT
trong code, database, API, documentation và giao tiếp giữa dev với business.

```java
// ĐÚNG — dùng ngôn ngữ domain
class Order { void fulfill() {} }
class Shipment { void dispatch() {} }

// SAI — dùng ngôn ngữ kỹ thuật
class OrderEntity { void processData() {} }
class ShippingManager { void handleItem() {} }
```

### 1.3 Context Mapping

> Đọc chi tiết tại `references/context-mapping.md`

Khi 2 bounded context giao tiếp, xác định quan hệ:
- **Published Language:** API contract (REST/gRPC/Event schema) rõ ràng
- **Anti-Corruption Layer (ACL):** Adapter chuyển đổi model bên ngoài → model domain
- **Shared Kernel:** Dùng hạn chế, chỉ cho common types (Money, Address)

---

## 2. Project Structure — Single Module, Package Separation

> Đọc chi tiết tại `references/package-structure.md`

Mỗi service là 1 Maven module duy nhất. Tách biệt kiến trúc bằng PACKAGE, không bằng module.
Dependency rule enforce bằng **ArchUnit test** + **code review**.

```
order-service/
├── pom.xml
└── src/main/java/com/company/order/
    ├── domain/          ← Business logic THUẦN. Không import Spring/JPA
    ├── application/     ← Orchestration. Use case, port, DTO
    ├── adapter/         ← Framework code. Spring, JPA, MQ, HTTP client
    └── config/          ← Bootstrap. @SpringBootApplication, bean wiring
```

### Dependency rule (BẮT BUỘC)

```
adapter ──→ application ──→ domain
   ↑                          ↑
config ───────────────────────┘
        KHÔNG dependency ngược
```

- `domain` package: KHÔNG import `org.springframework.*`, `jakarta.persistence.*`, `com.company.order.adapter.*`
- `application` package: KHÔNG import `com.company.order.adapter.*`
- `adapter` package: import được tất cả
- `config` package: import được tất cả

**Enforce bằng ArchUnit** — test tự động trong CI phát hiện vi phạm.
**Enforce bằng Code Review** — reviewer kiểm tra import statement.

### Package structure chi tiết

**domain package — KHÔNG framework dependency:**
```
com.company.order.domain/
├── model/           Order, OrderItem, OrderStatus (Entity, VO, Enum)
├── event/           OrderCreatedEvent, OrderCancelledEvent
├── exception/       OrderNotFoundException extends BusinessException
├── repository/      OrderRepository (interface — outbound port)
└── service/         PricingDomainService (pure business logic)
```

**application package:**
```
com.company.order.application/
├── port/
│   ├── in/          CreateOrderUseCase, CancelOrderUseCase (interface)
│   └── out/         PaymentPort, NotificationPort, InventoryPort (interface)
├── service/         OrderApplicationService implements CreateOrderUseCase
└── dto/             CreateOrderCommand, OrderResponse, OrderQuery
```

**adapter package — TẤT CẢ framework code ở đây:**
```
com.company.order.adapter/
├── in/
│   ├── web/         OrderController (REST adapter)
│   └── messaging/   OrderEventConsumer (MQ adapter)
└── out/
    ├── persistence/ JpaOrderRepository, OrderJpaEntity, OrderPersistenceMapper
    ├── messaging/   OrderEventPublisher (RabbitMQ/Kafka adapter)
    └── external/    PaymentGatewayAdapter, InventoryClient
```

**config package:**
```
com.company.order.config/
├── OrderServiceApplication.java    (@SpringBootApplication)
├── DomainServiceConfig.java        (@Bean cho domain service)
├── SecurityConfig.java
└── RabbitMQConfig.java
```

---

## 3. Tactical DDD — Thiết kế Domain Model

> Đọc chi tiết tại `references/tactical-ddd-patterns.md`

### 3.1 Entity

Object có identity duy nhất xuyên suốt lifecycle. Hai entity cùng attribute
nhưng khác ID thì là 2 entity khác nhau.

```java
// domain package — KHÔNG có @Entity JPA, KHÔNG có Lombok
public class Order {
    private final OrderId id;
    private CustomerId customerId;
    private List<OrderItem> items;
    private OrderStatus status;
    private Money totalAmount;

    // Constructor enforce invariant
    public Order(OrderId id, CustomerId customerId, List<OrderItem> items) {
        if (items == null || items.isEmpty()) {
            throw new IllegalArgumentException("Order must have at least one item");
        }
        this.id = id;
        this.customerId = customerId;
        this.items = new ArrayList<>(items);
        this.status = OrderStatus.PENDING;
        this.totalAmount = calculateTotal();
    }

    // BEHAVIOR — không chỉ getter/setter
    public void confirm() {
        if (this.status != OrderStatus.PENDING) {
            throw new OrderCannotBeConfirmedException(this.id, this.status);
        }
        this.status = OrderStatus.CONFIRMED;
    }

    public void addItem(OrderItem item) {
        this.items.add(item);
        this.totalAmount = calculateTotal();
    }

    private Money calculateTotal() {
        return items.stream()
            .map(OrderItem::getSubtotal)
            .reduce(Money.ZERO, Money::add);
    }

    // Getter có, nhưng setter chỉ qua behavior method
    public OrderId getId() { return id; }
    public OrderStatus getStatus() { return status; }
    public Money getTotalAmount() { return totalAmount; }
    public List<OrderItem> getItems() { return Collections.unmodifiableList(items); }
}
```

**Quy tắc Entity:**
- Có identity (ID) — dùng typed ID (OrderId) thay vì primitive Long
- Có behavior (method thay đổi state theo business rule)
- Enforce invariant trong constructor và method
- KHÔNG có public setter — state chỉ thay đổi qua behavior method
- KHÔNG annotate framework (`@Entity`, `@Column`, `@JsonProperty`)

### 3.2 Value Object

Object không có identity, định nghĩa bởi giá trị, immutable.

```java
public class Money {
    public static final Money ZERO = new Money(BigDecimal.ZERO, "VND");

    private final BigDecimal amount;
    private final String currency;

    public Money(BigDecimal amount, String currency) {
        if (amount == null || amount.compareTo(BigDecimal.ZERO) < 0) {
            throw new IllegalArgumentException("Amount must be non-negative");
        }
        this.amount = amount;
        this.currency = Objects.requireNonNull(currency);
    }

    public Money add(Money other) {
        assertSameCurrency(other);
        return new Money(this.amount.add(other.amount), this.currency);
    }

    // equals/hashCode dựa trên TẤT CẢ fields
    @Override
    public boolean equals(Object o) { /* compare amount + currency */ }

    @Override
    public int hashCode() { return Objects.hash(amount, currency); }
}
```

**Dùng Value Object cho:** Money, Address, DateRange, PhoneNumber, Email,
OrderId, CustomerId — bất cứ gì không cần identity riêng.

### 3.3 Aggregate Root

Aggregate = cluster of Entity + Value Object, đảm bảo consistency.
Aggregate Root = entry point duy nhất để thay đổi aggregate.

**Quy tắc Aggregate:**
- Một transaction = một aggregate. KHÔNG update nhiều aggregate trong cùng transaction
- Aggregate reference nhau qua ID, KHÔNG qua object reference
- Giữ aggregate nhỏ — chỉ gồm những gì cần consistency trong cùng transaction
- Bên ngoài chỉ giao tiếp với Root, không truy cập trực tiếp child entity

```java
// Order là Aggregate Root
// OrderItem là Entity bên trong aggregate
// Bên ngoài KHÔNG access OrderItem trực tiếp — chỉ qua Order

// ĐÚNG
order.addItem(item);
order.removeItem(itemId);

// SAI — truy cập trực tiếp vào internal entity
order.getItems().add(item);           // phá vỡ encapsulation
orderItemRepository.save(item);       // OrderItem không có repository riêng
```

### 3.4 Domain Event

Event biểu diễn điều đã xảy ra trong domain. Past tense. Immutable.

```java
public class OrderCreatedEvent {
    private final OrderId orderId;
    private final CustomerId customerId;
    private final Money totalAmount;
    private final Instant occurredAt;

    public OrderCreatedEvent(Order order) {
        this.orderId = order.getId();
        this.customerId = order.getCustomerId();
        this.totalAmount = order.getTotalAmount();
        this.occurredAt = Instant.now();
    }
    // Java 21: dùng Record cho event
}
```

**Luồng event:**
1. Domain tạo event (trong aggregate method)
2. Application service collect và publish event
3. Adapter gửi event ra message queue (RabbitMQ/Kafka)
4. Service khác consume event qua adapter

### 3.5 Domain Service

Business logic không thuộc về một entity nào. Pure logic, không biết infrastructure.

```java
// domain/service/PricingDomainService.java
public class PricingDomainService {

    public Money calculateOrderTotal(List<OrderItem> items, DiscountPolicy discount) {
        Money subtotal = items.stream()
            .map(OrderItem::getSubtotal)
            .reduce(Money.ZERO, Money::add);
        return discount.apply(subtotal);
    }
}
```

---

## 4. Hexagonal — Ports & Adapters

> Đọc chi tiết tại `references/port-adapter-examples.md`

### 4.1 Inbound Port (Use Case)

Interface định nghĩa use case mà bên ngoài gọi vào application.

```java
// application/port/in/CreateOrderUseCase.java
public interface CreateOrderUseCase {
    OrderResponse execute(CreateOrderCommand command);
}
```

### 4.2 Outbound Port

Interface định nghĩa capability cần từ infrastructure.

```java
// domain/repository/OrderRepository.java (port)
public interface OrderRepository {
    Order save(Order order);
    Optional<Order> findById(OrderId id);
}

// application/port/out/PaymentPort.java
public interface PaymentPort {
    PaymentResult processPayment(PaymentRequest request);
}
```

### 4.3 Adapter Implementation

```java
// adapter/out/persistence/JpaOrderRepositoryAdapter.java
@Repository
public class JpaOrderRepositoryAdapter implements OrderRepository {
    private final SpringDataOrderRepository springRepo;
    private final OrderPersistenceMapper mapper;

    @Override
    public Order save(Order order) {
        OrderJpaEntity entity = mapper.toJpaEntity(order);
        OrderJpaEntity saved = springRepo.save(entity);
        return mapper.toDomain(saved);
    }
}
```

---

## 5. Model Mapping Strategy

Hệ thống tách rõ 3 loại model:

| Model            | Ở đâu              | Mục đích                    | Annotation   |
|------------------|---------------------|-----------------------------|--------------|
| Domain Entity    | `domain.model`      | Business logic + behavior   | KHÔNG có     |
| JPA Entity       | `adapter.out.persistence` | Persistence mapping   | @Entity, @Column |
| DTO              | `application.dto`   | API request/response        | @JsonProperty (nếu cần) |

**Mapper** nằm ở `adapter.out.persistence` package, chuyển đổi giữa các model:
- `OrderPersistenceMapper`: Domain ↔ JPA Entity
- `OrderWebMapper` (hoặc trong Controller): Command/Request → Domain, Domain → Response

---

## 6. Application Service — Orchestration

Application Service implement Use Case, là nơi DUY NHẤT có `@Transactional`.

```java
@Service
@Transactional
public class OrderApplicationService implements CreateOrderUseCase {

    private final OrderRepository orderRepository;
    private final PaymentPort paymentPort;
    private final EventPublisherPort eventPublisher;

    @Override
    public OrderResponse execute(CreateOrderCommand cmd) {
        // 1. Tạo domain object
        Order order = Order.create(cmd.getCustomerId(), cmd.getItems());

        // 2. Gọi domain service nếu cần
        // pricingService.applyDiscount(order);

        // 3. Persist qua port
        Order saved = orderRepository.save(order);

        // 4. Publish domain event
        eventPublisher.publish(new OrderCreatedEvent(saved));

        // 5. Return DTO
        return OrderResponseMapper.toResponse(saved);
    }
}
```

**Quy tắc Application Service:**
- KHÔNG chứa business logic — ủy thác cho domain
- MỖI public method = 1 use case = 1 transaction
- Inject PORT (interface), không inject implementation
- Handle exception translation: domain exception → phù hợp cho caller

---

## 7. Decision Guide — Khi nào dùng full DDD

Không phải mọi service đều cần full DDD/Hexagonal.

| Tiêu chí                      | Full DDD/Hexagonal | Simple CRUD/Layered |
|--------------------------------|--------------------|---------------------|
| Business logic phức tạp        | ✅                 |                     |
| Nhiều business rule, validation | ✅                |                     |
| Domain thay đổi thường xuyên   | ✅                |                     |
| Nhiều integration (MQ, API)    | ✅                 |                     |
| CRUD đơn giản, ít logic       |                    | ✅                  |
| Config/Reference data service  |                    | ✅                  |
| Prototype/MVP cần nhanh        |                    | ✅                  |

---

## 8. Common Mistakes — Tránh

- **Anemic Domain Model:** Entity chỉ getter/setter, logic nằm hết ở Service → PHẢI có behavior trong Entity
- **Aggregate quá lớn:** Gộp quá nhiều entity vào 1 aggregate → transaction lock lớn, performance kém
- **Domain import framework:** `import jakarta.persistence.*` trong domain package → VI PHẠM dependency rule (ArchUnit sẽ fail)
- **Update nhiều aggregate trong 1 transaction:** Dùng domain event để eventual consistency
- **Repository cho child entity:** OrderItem KHÔNG có repository riêng → thao tác qua Order (root)
- **Application Service chứa business logic:** if/else nghiệp vụ trong app service → chuyển vào domain

---

## Quick Checklist — Khi tạo service mới

- [ ] Xác định bounded context và ubiquitous language
- [ ] Tạo single module Maven với package separation (domain/application/adapter/config)
- [ ] Domain package: KHÔNG import Spring, JPA, adapter package
- [ ] Thêm ArchUnit test enforce dependency rule
- [ ] Xác định Aggregate Root, Entity, Value Object
- [ ] Entity có behavior, không chỉ getter/setter
- [ ] Repository interface nằm trong domain (port)
- [ ] JPA Entity tách riêng ở adapter.out.persistence package + mapper
- [ ] Application Service chỉ orchestrate, không chứa business logic
- [ ] Adapter implement port interface
- [ ] Domain Event cho side effect cross-aggregate/cross-service
