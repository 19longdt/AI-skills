# Naming Conventions — Bảng tra cứu nhanh

## 1. Package Naming

```
com.{company}.{bounded-context}.{layer}.{sublayer}
```

| Layer         | Package                                | Ví dụ                                       |
|---------------|----------------------------------------|----------------------------------------------|
| Domain model  | `domain.model`                         | `com.company.order.domain.model.Order`       |
| Domain event  | `domain.event`                         | `com.company.order.domain.event.OrderCreatedEvent` |
| Domain repo   | `domain.repository`                    | `com.company.order.domain.repository.OrderRepository` |
| Domain service| `domain.service`                       | `com.company.order.domain.service.OrderDomainService` |
| Domain exception | `domain.exception`                  | `com.company.order.domain.exception.OrderNotFoundException` |
| App port in   | `application.port.in`                  | `com.company.order.application.port.in.CreateOrderUseCase` |
| App port out  | `application.port.out`                 | `com.company.order.application.port.out.PaymentPort` |
| App service   | `application.service`                  | `com.company.order.application.service.OrderApplicationService` |
| App DTO       | `application.dto`                      | `com.company.order.application.dto.CreateOrderCommand` |
| Adapter web   | `adapter.in.web`                       | `com.company.order.adapter.in.web.OrderController` |
| Adapter MQ in | `adapter.in.messaging`                 | `com.company.order.adapter.in.messaging.OrderEventConsumer` |
| Adapter DB    | `adapter.out.persistence`              | `com.company.order.adapter.out.persistence.JpaOrderRepository` |
| Adapter MQ out| `adapter.out.messaging`                | `com.company.order.adapter.out.messaging.OrderEventPublisher` |
| Adapter ext   | `adapter.out.external`                 | `com.company.order.adapter.out.external.PaymentGatewayClient` |
| Config        | `config`                               | `com.company.order.config.SecurityConfig` |

---

## 2. Class Naming

| Loại                 | Convention                  | Ví dụ                                |
|----------------------|-----------------------------|--------------------------------------|
| Domain Entity        | Noun (domain term)          | `Order`, `Customer`, `Product`       |
| Value Object         | Noun (descriptive)          | `Money`, `Address`, `DateRange`      |
| Aggregate Root       | Noun (same as Entity)       | `Order` (root), `Customer` (root)    |
| Domain Event         | Past tense verb             | `OrderCreatedEvent`, `PaymentCompletedEvent` |
| Domain Service       | `{Domain}DomainService`     | `PricingDomainService`               |
| Application Service  | `{Domain}ApplicationService`| `OrderApplicationService`            |
| Use Case (Port In)   | Verb phrase + `UseCase`     | `CreateOrderUseCase`, `CancelOrderUseCase` |
| Port Out             | `{Capability}Port`          | `PaymentPort`, `NotificationPort`    |
| Controller           | `{Domain}Controller`        | `OrderController`                    |
| Repository (Port)    | `{Entity}Repository`        | `OrderRepository`                    |
| Repository (Adapter) | `Jpa{Entity}RepositoryAdapter` | `JpaOrderRepositoryAdapter`       |
| DTO Request          | `{Action}{Domain}Request`   | `CreateOrderRequest`                 |
| DTO Response         | `{Domain}Response`          | `OrderResponse`, `OrderDetailResponse` |
| Command              | `{Action}{Domain}Command`   | `CreateOrderCommand`                 |
| Query                | `{Domain}{Criteria}Query`   | `OrdersByCustomerQuery`              |
| Mapper               | `{Domain}Mapper`            | `OrderMapper`                        |
| Config               | `{Feature}Config`           | `SecurityConfig`, `RedisConfig`      |
| Exception            | `{Specific}Exception`       | `OrderNotFoundException`             |
| Enum                 | Noun (singular)             | `OrderStatus`, `PaymentMethod`       |
| Constant class       | `{Domain}Constants`         | `OrderConstants`                     |
| Utility class        | `{Domain}Utils`             | `DateUtils`, `MoneyUtils`            |

---

## 3. Method Naming

| Hành vi                 | Pattern                      | Ví dụ                                    |
|------------------------|-------------------------------|------------------------------------------|
| Tạo mới               | `create{Entity}`              | `createOrder()`                          |
| Tìm (trả Optional)    | `find{Entity}By{Criteria}`    | `findOrderById()`, `findByCustomerId()`  |
| Lấy (chắc chắn có)    | `get{Entity}{Detail}`         | `getOrderOrThrow()`, `getActiveOrders()` |
| Cập nhật               | `update{Entity}{Field}`       | `updateOrderStatus()`                    |
| Xóa                   | `delete{Entity}`              | `deleteOrder()`                          |
| Kiểm tra (boolean)    | `is/has/can/should`           | `isActive()`, `hasPermission()`          |
| Tính toán             | `calculate{What}`             | `calculateTotalPrice()`                  |
| Validate              | `validate{What}`              | `validateOrderItems()`                   |
| Chuyển đổi            | `to{Target}` / `from{Source}` | `toResponse()`, `fromEntity()`           |
| Publish event         | `publish{Event}`              | `publishOrderCreatedEvent()`             |
| Handle (consumer)     | `handle{Event}`               | `handlePaymentCompleted()`               |

---

## 4. Variable Naming

| Loại                | Convention              | Ví dụ                                       |
|---------------------|-------------------------|----------------------------------------------|
| Collection          | Plural noun             | `orders`, `activeCustomers`, `pendingItems`  |
| Map                 | `{value}By{key}`        | `ordersByCustomerId`, `configsByKey`         |
| Boolean             | `is/has/should/can`     | `isProcessed`, `hasDiscount`, `shouldRetry`  |
| Count/Size          | `{what}Count`           | `orderCount`, `retryCount`                   |
| Index               | Meaningful name         | `currentPage` (không dùng `i` ngoài loop)   |
| Temp/Local          | Descriptive             | `filteredOrders`, `calculatedTotal`          |
| Constant            | `SCREAMING_SNAKE`       | `MAX_RETRY_COUNT`, `DEFAULT_PAGE_SIZE`       |
| Loop variable       | `i,j` ok cho simple loop | Complex loop: `orderIndex`, `itemIndex`     |

---

## 5. Enum Naming

```java
// Enum name: PascalCase, singular noun
// Enum values: SCREAMING_SNAKE_CASE
public enum OrderStatus {
    PENDING,
    CONFIRMED,
    PROCESSING,
    SHIPPED,
    DELIVERED,
    CANCELLED,
    REFUNDED;

    // Method nếu cần behavior
    public boolean isTerminal() {
        return this == DELIVERED || this == CANCELLED || this == REFUNDED;
    }

    public boolean canTransitionTo(OrderStatus target) {
        return switch (this) {
            case PENDING -> target == CONFIRMED || target == CANCELLED;
            case CONFIRMED -> target == PROCESSING || target == CANCELLED;
            case PROCESSING -> target == SHIPPED || target == CANCELLED;
            case SHIPPED -> target == DELIVERED;
            case DELIVERED -> target == REFUNDED;
            case CANCELLED, REFUNDED -> false;
        };
    }
}
```

---

## 6. Từ vựng thống nhất (Pick One Word)

Chọn MỘT từ cho mỗi concept, dùng nhất quán trong toàn bộ codebase:

| Concept             | Từ chọn    | KHÔNG dùng                    |
|---------------------|------------|-------------------------------|
| Lấy 1 record       | `find`     | `get`, `fetch`, `retrieve`, `load` |
| Lấy chắc chắn có   | `get`      | `fetch`, `obtain`             |
| Tạo mới             | `create`   | `make`, `build`, `generate`, `add` |
| Cập nhật            | `update`   | `modify`, `change`, `edit`, `set` |
| Xóa                 | `delete`   | `remove`, `destroy`, `erase`  |
| Kiểm tra hợp lệ    | `validate` | `check`, `verify`             |
| Chuyển đổi          | `convert`  | `transform`, `translate`, `map` |
| Gửi (message/event) | `publish` | `send`, `emit`, `dispatch`, `fire` |
| Nhận (message/event) | `handle` | `receive`, `consume`, `process` |

> **Ngoại lệ:** `Mapper.toResponse()` và `Mapper.fromEntity()` vẫn dùng `to`/`from`
> vì đây là convention phổ biến cho mapper và rõ nghĩa hơn trong context này.
