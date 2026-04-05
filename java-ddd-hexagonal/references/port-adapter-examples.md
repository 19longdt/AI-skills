# Port & Adapter — Ví dụ thực tế với Spring Boot

## 1. Inbound Port + Adapter (Controller)

### Use Case Interface (Port)

```java
// application/port/in/CreateOrderUseCase.java
public interface CreateOrderUseCase {
    OrderResponse execute(CreateOrderCommand command);
}

// application/dto/command/CreateOrderCommand.java
public class CreateOrderCommand {
    @NotNull private Long customerId;
    @NotEmpty private List<OrderItemCommand> items;
    @Size(max = 500) private String note;

    // constructor + getters
}

// application/dto/response/OrderResponse.java
// Java 21
public record OrderResponse(
    Long orderId,
    String status,
    BigDecimal totalAmount,
    String currency,
    LocalDateTime createdAt
) {}
```

### REST Controller (Adapter)

```java
// adapter/in/web/OrderController.java
@RestController
@RequestMapping("/api/v1/orders")
@Slf4j
public class OrderController {

    private final CreateOrderUseCase createOrderUseCase;
    private final CancelOrderUseCase cancelOrderUseCase;
    private final GetOrderUseCase getOrderUseCase;

    // Constructor injection — inject USE CASE (port), không inject service trực tiếp
    public OrderController(CreateOrderUseCase createOrderUseCase,
                           CancelOrderUseCase cancelOrderUseCase,
                           GetOrderUseCase getOrderUseCase) {
        this.createOrderUseCase = createOrderUseCase;
        this.cancelOrderUseCase = cancelOrderUseCase;
        this.getOrderUseCase = getOrderUseCase;
    }

    @PostMapping
    public ResponseEntity<ApiResponse<OrderResponse>> createOrder(
            @Valid @RequestBody CreateOrderRequest request) {

        log.info("Creating order for customer {}", request.getCustomerId());

        // Map request → command (adapter responsibility)
        CreateOrderCommand command = OrderWebMapper.toCommand(request);
        OrderResponse response = createOrderUseCase.execute(command);

        return ResponseEntity.status(HttpStatus.CREATED)
            .body(ApiResponse.success(response));
    }

    @GetMapping("/{orderId}")
    public ResponseEntity<ApiResponse<OrderDetailResponse>> getOrder(
            @PathVariable Long orderId) {
        OrderDetailResponse response = getOrderUseCase.execute(new OrderId(orderId));
        return ResponseEntity.ok(ApiResponse.success(response));
    }

    @PostMapping("/{orderId}/cancel")
    public ResponseEntity<ApiResponse<Void>> cancelOrder(
            @PathVariable Long orderId,
            @RequestBody CancelOrderRequest request) {
        cancelOrderUseCase.execute(new CancelOrderCommand(orderId, request.getReason()));
        return ResponseEntity.ok(ApiResponse.success(null));
    }
}
```

### Message Consumer (Adapter)

```java
// adapter/in/messaging/PaymentCompletedConsumer.java
@Component
@Slf4j
public class PaymentCompletedConsumer {

    private final ConfirmOrderUseCase confirmOrderUseCase;

    @RabbitListener(queues = "${rabbitmq.queue.payment-completed}")
    public void handlePaymentCompleted(PaymentCompletedMessage message) {
        String traceId = message.getTraceId();
        MDC.put("traceId", traceId);

        try {
            log.info("Payment completed for order {}", message.getOrderId());
            confirmOrderUseCase.execute(
                new ConfirmOrderCommand(message.getOrderId(), message.getPaymentId()));
        } catch (Exception e) {
            log.error("Failed to process payment completed for order {}",
                message.getOrderId(), e);
            throw e; // Let MQ handle retry/DLQ
        } finally {
            MDC.clear();
        }
    }
}
```

---

## 2. Outbound Port + Adapter (Persistence)

### Repository Port (Domain layer)

```java
// domain/repository/OrderRepository.java
public interface OrderRepository {
    Order save(Order order);
    Optional<Order> findById(OrderId id);
    List<Order> findByCustomerId(CustomerId customerId);
    boolean existsByCustomerIdAndStatus(CustomerId customerId, OrderStatus status);
}
```

### JPA Entity (Adapter layer — TÁCH RIÊNG khỏi Domain Entity)

```java
// adapter/out/persistence/entity/OrderJpaEntity.java
@Entity
@Table(name = "Orders")
public class OrderJpaEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "OrderId")
    private Long id;

    @Column(name = "CustomerId", nullable = false)
    private Long customerId;

    @Column(name = "Status", nullable = false, length = 20)
    @Enumerated(EnumType.STRING)
    private OrderStatus status;

    @Column(name = "TotalAmount", nullable = false, precision = 18, scale = 2)
    private BigDecimal totalAmount;

    @Column(name = "Currency", nullable = false, length = 3)
    private String currency;

    @Column(name = "CancelReason", length = 500)
    private String cancelReason;

    @Column(name = "CreatedAt", nullable = false)
    private LocalDateTime createdAt;

    @Column(name = "UpdatedAt")
    private LocalDateTime updatedAt;

    @OneToMany(mappedBy = "order", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<OrderItemJpaEntity> items = new ArrayList<>();

    @Version
    private Long version; // Optimistic locking

    // JPA cần no-arg constructor
    protected OrderJpaEntity() {}

    // getter + setter cho JPA
}
```

### Persistence Mapper (Adapter layer)

```java
// adapter/out/persistence/mapper/OrderPersistenceMapper.java
@Component
public class OrderPersistenceMapper {

    public OrderJpaEntity toJpaEntity(Order domain) {
        OrderJpaEntity entity = new OrderJpaEntity();
        if (domain.getId() != null) {
            entity.setId(domain.getId().getValue());
        }
        entity.setCustomerId(domain.getCustomerId().getValue());
        entity.setStatus(domain.getStatus());
        entity.setTotalAmount(domain.getTotalAmount().getAmount());
        entity.setCurrency(domain.getTotalAmount().getCurrency());
        entity.setCreatedAt(domain.getCreatedAt());

        List<OrderItemJpaEntity> itemEntities = domain.getItems().stream()
            .map(item -> toJpaEntity(item, entity))
            .toList();
        entity.setItems(itemEntities);

        return entity;
    }

    public Order toDomain(OrderJpaEntity entity) {
        List<OrderItem> items = entity.getItems().stream()
            .map(this::toDomain)
            .toList();

        return Order.reconstitute(  // factory method cho reconstruct từ DB
            new OrderId(entity.getId()),
            new CustomerId(entity.getCustomerId()),
            items,
            entity.getStatus(),
            new Money(entity.getTotalAmount(), entity.getCurrency()),
            entity.getCreatedAt()
        );
    }

    private OrderItemJpaEntity toJpaEntity(OrderItem domain, OrderJpaEntity parent) {
        OrderItemJpaEntity entity = new OrderItemJpaEntity();
        entity.setOrder(parent);
        entity.setProductId(domain.getProductId().getValue());
        entity.setProductName(domain.getProductName());
        entity.setQuantity(domain.getQuantity().getValue());
        entity.setUnitPrice(domain.getUnitPrice().getAmount());
        return entity;
    }

    private OrderItem toDomain(OrderItemJpaEntity entity) {
        return new OrderItem(
            new OrderItemId(entity.getId()),
            new ProductId(entity.getProductId()),
            entity.getProductName(),
            new Quantity(entity.getQuantity()),
            new Money(entity.getUnitPrice(), "VND")
        );
    }
}
```

### Repository Adapter Implementation

```java
// adapter/out/persistence/JpaOrderRepositoryAdapter.java
@Repository
public class JpaOrderRepositoryAdapter implements OrderRepository {

    private final SpringDataOrderRepository springRepo;
    private final OrderPersistenceMapper mapper;

    public JpaOrderRepositoryAdapter(SpringDataOrderRepository springRepo,
                                     OrderPersistenceMapper mapper) {
        this.springRepo = springRepo;
        this.mapper = mapper;
    }

    @Override
    public Order save(Order order) {
        OrderJpaEntity entity = mapper.toJpaEntity(order);
        OrderJpaEntity saved = springRepo.save(entity);
        return mapper.toDomain(saved);
    }

    @Override
    public Optional<Order> findById(OrderId id) {
        return springRepo.findById(id.getValue())
            .map(mapper::toDomain);
    }

    @Override
    public List<Order> findByCustomerId(CustomerId customerId) {
        return springRepo.findByCustomerId(customerId.getValue())
            .stream()
            .map(mapper::toDomain)
            .toList();
    }

    @Override
    public boolean existsByCustomerIdAndStatus(CustomerId customerId, OrderStatus status) {
        return springRepo.existsByCustomerIdAndStatus(customerId.getValue(), status);
    }
}

// Spring Data interface — KHÔNG expose ra ngoài adapter
// adapter/out/persistence/repository/SpringDataOrderRepository.java
interface SpringDataOrderRepository extends JpaRepository<OrderJpaEntity, Long> {
    List<OrderJpaEntity> findByCustomerId(Long customerId);
    boolean existsByCustomerIdAndStatus(Long customerId, OrderStatus status);
}
```

---

## 3. Outbound Port + Adapter (External Service)

### Payment Port

```java
// application/port/out/PaymentPort.java
public interface PaymentPort {
    PaymentResult processPayment(PaymentRequest request);
}

// domain/model/PaymentResult.java (Value Object hoặc sealed interface)
public sealed interface PaymentResult
    permits PaymentResult.Success, PaymentResult.Failure {
    record Success(String transactionId) implements PaymentResult {}
    record Failure(String errorCode, String reason) implements PaymentResult {}
}
```

### Payment Adapter (Anti-Corruption Layer)

```java
// adapter/out/external/PaymentGatewayAdapter.java
@Component
@Slf4j
public class PaymentGatewayAdapter implements PaymentPort {

    private final PaymentGatewayClient client;

    @Override
    @CircuitBreaker(name = "payment", fallbackMethod = "paymentFallback")
    public PaymentResult processPayment(PaymentRequest request) {
        log.debug("Calling payment gateway for order {}", request.orderId());

        // Gọi external API
        PaymentGatewayResponse response = client.charge(
            request.amount().getAmount(),
            request.amount().getCurrency(),
            request.orderId().getValue().toString()
        );

        // ACL: chuyển đổi external response → domain model
        if ("SUCCESS".equals(response.getStatus())) {
            return new PaymentResult.Success(response.getTransactionId());
        } else {
            return new PaymentResult.Failure(
                response.getErrorCode(),
                response.getErrorMessage()
            );
        }
    }

    private PaymentResult paymentFallback(PaymentRequest request, Throwable t) {
        log.error("Payment gateway unavailable for order {}", request.orderId(), t);
        throw new SystemException("PAYMENT_UNAVAILABLE",
            "Payment gateway is currently unavailable", t);
    }
}
```

---

## 4. Outbound Port + Adapter (Messaging)

### Event Publisher Port

```java
// application/port/out/EventPublisherPort.java
public interface EventPublisherPort {
    void publish(Object domainEvent);
    void publishAll(List<Object> domainEvents);
}
```

### RabbitMQ Adapter

```java
// adapter/out/messaging/RabbitEventPublisher.java
@Component
@Slf4j
public class RabbitEventPublisher implements EventPublisherPort {

    private final RabbitTemplate rabbitTemplate;
    private final ObjectMapper objectMapper;

    @Override
    public void publish(Object domainEvent) {
        String routingKey = resolveRoutingKey(domainEvent);
        String payload = serialize(domainEvent);

        MessageProperties props = new MessageProperties();
        props.setHeader("X-Trace-Id", MDC.get("traceId"));
        props.setHeader("X-Event-Type", domainEvent.getClass().getSimpleName());
        props.setContentType(MessageProperties.CONTENT_TYPE_JSON);

        Message message = new Message(payload.getBytes(), props);
        rabbitTemplate.send("order.exchange", routingKey, message);

        log.info("Published event {} with routing key {}",
            domainEvent.getClass().getSimpleName(), routingKey);
    }

    @Override
    public void publishAll(List<Object> domainEvents) {
        domainEvents.forEach(this::publish);
    }

    private String resolveRoutingKey(Object event) {
        // Convention: order.created, order.confirmed, order.cancelled
        String eventName = event.getClass().getSimpleName()
            .replace("Event", "")
            .replaceAll("([a-z])([A-Z])", "$1.$2")
            .toLowerCase();
        return eventName; // e.g., "order.created"
    }

    private String serialize(Object event) {
        try {
            return objectMapper.writeValueAsString(event);
        } catch (JsonProcessingException e) {
            throw new SystemException("EVENT_SERIALIZATION_FAILED",
                "Failed to serialize event: " + event.getClass().getSimpleName(), e);
        }
    }
}
```

---

## 5. Reconstitution — Khôi phục Domain Entity từ DB

Domain Entity có private constructor + factory method cho creation.
Cần thêm `reconstitute` method cho mapper restore từ persistence:

```java
public class Order {

    // Factory method cho tạo MỚI — có business validation + event
    public static Order create(CustomerId customerId, List<OrderItem> items) {
        OrderId id = OrderId.generate();
        Order order = new Order(id, customerId, items);
        order.registerEvent(new OrderCreatedEvent(order));
        return order;
    }

    // Reconstitute method cho khôi phục từ DB — KHÔNG validate, KHÔNG event
    public static Order reconstitute(OrderId id, CustomerId customerId,
            List<OrderItem> items, OrderStatus status,
            Money totalAmount, LocalDateTime createdAt) {
        Order order = new Order(id, customerId, items);
        order.status = status;
        order.totalAmount = totalAmount;
        order.createdAt = createdAt;
        // KHÔNG registerEvent — đây là restore, không phải action mới
        return order;
    }

    private Order(OrderId id, CustomerId customerId, List<OrderItem> items) {
        this.id = Objects.requireNonNull(id);
        this.customerId = Objects.requireNonNull(customerId);
        this.items = new ArrayList<>(items);
        this.status = OrderStatus.PENDING;
        this.totalAmount = calculateTotal();
        this.createdAt = LocalDateTime.now();
    }
}
```
