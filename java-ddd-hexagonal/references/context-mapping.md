# Context Mapping — Giao tiếp giữa Bounded Contexts

## 1. Context Map Overview

Khi hệ thống có nhiều bounded context (microservice), cần xác định rõ
quan hệ và cách giao tiếp giữa chúng.

```
┌──────────────┐     Published Language    ┌──────────────┐
│    Order      │ ──────── REST API ──────→ │   Payment    │
│   Context     │                           │   Context    │
│  (upstream)   │ ←── Event: PaymentDone ── │ (downstream) │
└──────┬───────┘                           └──────────────┘
       │
       │ Event: OrderCreated
       ▼
┌──────────────┐        ACL                ┌──────────────┐
│  Inventory   │ ←── Translate model ───── │  Supplier    │
│   Context    │                           │   Context    │
└──────────────┘                           └──────────────┘
```

## 2. Các loại quan hệ

### Published Language (API Contract)

Hai context giao tiếp qua API contract rõ ràng (REST, gRPC, Event Schema).
Không chia sẻ internal model.

```java
// Order context PUBLISH API contract
// OrderCreatedIntegrationEvent — khác với internal OrderCreatedEvent
public record OrderCreatedIntegrationEvent(
    Long orderId,
    Long customerId,
    BigDecimal totalAmount,
    String currency,
    List<OrderItemDto> items,
    Instant occurredAt
) {}

// Payment context CONSUME — có model riêng
public record IncomingOrderEvent(
    Long orderId,
    BigDecimal amount,
    String currency
) {}
// Chỉ lấy field cần thiết, KHÔNG dùng toàn bộ Order model
```

### Anti-Corruption Layer (ACL)

Khi tích hợp với external system hoặc bounded context có model khác biệt,
ACL chuyển đổi model bên ngoài → model domain.

```java
// adapter/out/external/SupplierAdapter.java — ACL
@Component
public class SupplierAdapter implements SupplierPort {

    private final SupplierApiClient apiClient;

    @Override
    public ProductInfo getProductInfo(ProductId productId) {
        // Gọi external API
        SupplierProductResponse external = apiClient.getProduct(
            productId.getValue().toString());

        // ACL: translate external model → domain model
        return new ProductInfo(
            productId,
            external.getItemName(),          // "itemName" → "productName"
            new Money(
                external.getUnitCost(),      // "unitCost" → "unitPrice"
                mapCurrency(external.getCurrCode()) // "currCode" → "VND"
            ),
            external.getQtyAvailable() > 0   // int → boolean "inStock"
        );
    }

    private String mapCurrency(String externalCode) {
        return switch (externalCode) {
            case "VN" -> "VND";
            case "US" -> "USD";
            default -> externalCode;
        };
    }
}
```

### Shared Kernel (dùng hạn chế)

Một số type dùng chung giữa nhiều context. Đặt trong shared library.

```
shared-kernel/
└── src/main/java/com/company/shared/
    ├── Money.java              ← Value Object dùng chung
    ├── Address.java
    ├── event/
    │   └── IntegrationEvent.java  ← Base class cho integration event
    └── exception/
        ├── BaseException.java
        ├── BusinessException.java
        └── SystemException.java
```

**Quy tắc Shared Kernel:**
- Chỉ chứa Value Object và base class thật sự dùng chung
- KHÔNG chứa Entity, Aggregate, Domain Service
- Thay đổi shared kernel cần đồng thuận của TẤT CẢ team dùng nó
- Giữ nhỏ nhất có thể — nếu nghi ngờ, đừng share

---

## 3. Communication Patterns

### Sync: REST/gRPC (Query data)

Dùng khi cần response ngay (query data từ context khác).

```java
// Order context cần lấy thông tin Customer từ Customer context
// application/port/out/CustomerPort.java
public interface CustomerPort {
    CustomerInfo getCustomerInfo(CustomerId customerId);
}

// adapter/out/external/CustomerServiceAdapter.java
@Component
public class CustomerServiceAdapter implements CustomerPort {
    private final RestTemplate restTemplate;

    @Override
    @CircuitBreaker(name = "customer-service")
    public CustomerInfo getCustomerInfo(CustomerId customerId) {
        CustomerResponse response = restTemplate.getForObject(
            "http://customer-service/api/v1/customers/{id}",
            CustomerResponse.class,
            customerId.getValue()
        );
        // ACL: translate
        return new CustomerInfo(
            customerId,
            response.getFullName(),
            new Address(response.getStreet(), ...)
        );
    }
}
```

### Async: Event-Driven (Side effect, notification)

Dùng khi không cần response ngay, hoặc để decouple.

```
Order Context                    Inventory Context
┌─────────────┐                 ┌─────────────────┐
│ Order        │   Event:       │ InventoryConsumer│
│ confirmed    │──→ order.      │ → reduceStock()  │
│              │   confirmed    │                  │
└─────────────┘   (RabbitMQ)   └─────────────────┘
                                
                                 Notification Context
                                ┌─────────────────┐
                                │ NotifConsumer    │
                                │ → sendEmail()    │
                                └─────────────────┘
```

### Quyết định Sync vs Async

| Tiêu chí                              | Sync (REST/gRPC) | Async (Event) |
|----------------------------------------|-------------------|---------------|
| Cần response ngay để tiếp tục flow     | ✅                |               |
| Side effect (email, log, analytics)    |                   | ✅            |
| Cross-service data update              |                   | ✅            |
| Có thể chấp nhận eventual consistency  |                   | ✅            |
| Query data từ context khác             | ✅                |               |
| Downstream service down vẫn OK         |                   | ✅            |

---

## 4. Integration Event Design

### Naming Convention

```
{BoundedContext}.{AggregateRoot}.{Action}
```

Ví dụ:
- `order.order.created`
- `order.order.confirmed`
- `payment.payment.completed`
- `inventory.stock.reduced`

### Event Schema (Message Contract)

```json
{
  "eventId": "evt-uuid-123",
  "eventType": "order.order.created",
  "occurredAt": "2025-03-24T10:30:00Z",
  "source": "order-service",
  "traceId": "trace-abc-456",
  "version": 1,
  "payload": {
    "orderId": 12345,
    "customerId": 67890,
    "totalAmount": 1500000,
    "currency": "VND",
    "items": [
      {
        "productId": 111,
        "productName": "Product A",
        "quantity": 2,
        "unitPrice": 750000
      }
    ]
  }
}
```

### Event Versioning

Khi schema event thay đổi, dùng version field:
- **Backward compatible** (thêm field optional): giữ version cũ
- **Breaking change** (đổi field, xóa field): tăng version, consumer hỗ trợ cả 2 version trong thời gian chuyển tiếp
