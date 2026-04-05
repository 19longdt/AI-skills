# Async & CompletableFuture Patterns — Chi tiết

## 1. @Async trong Spring — Cơ chế và quy tắc

### 1.1 Cơ chế hoạt động

Spring tạo proxy bọc ngoài bean. Khi gọi `@Async` method, proxy submit task lên executor
thay vì chạy trực tiếp trên caller thread.

```
Caller → Proxy → Executor.submit(task) → Worker Thread chạy task
                ↓
         Caller tiếp tục (không chờ)
```

### 1.2 Cấu hình bắt buộc

```java
@Configuration
@EnableAsync  // BẮT BUỘC — không có annotation này thì @Async vô tác dụng
public class AsyncConfig implements AsyncConfigurer {

    @Override
    public Executor getAsyncExecutor() {
        // Default executor khi @Async không chỉ định tên
        return ioTaskExecutor();
    }

    @Override
    public AsyncUncaughtExceptionHandler getAsyncUncaughtExceptionHandler() {
        return (throwable, method, params) -> {
            log.error("Uncaught async exception in method {}: {}",
                method.getName(), throwable.getMessage(), throwable);
            // Gửi alert nếu cần
        };
    }
}
```

### 1.3 Sử dụng đúng cách

```java
@Service
public class NotificationService {

    /**
     * Trả CompletableFuture — caller có thể chờ kết quả hoặc chain tiếp.
     */
    @Async("ioTaskExecutor")
    public CompletableFuture<NotificationResult> sendEmailAsync(EmailRequest request) {
        NotificationResult result = emailGateway.send(request);
        return CompletableFuture.completedFuture(result);
    }

    /**
     * Trả void — fire-and-forget.
     * Exception sẽ vào AsyncUncaughtExceptionHandler.
     */
    @Async("ioTaskExecutor")
    public void sendPushNotification(PushRequest request) {
        pushGateway.send(request);
    }
}
```

### 1.4 Pitfalls — Lỗi phổ biến với @Async

#### Pitfall 1: Gọi @Async nội bộ cùng class (KHÔNG hoạt động)

```java
@Service
public class OrderService {

    // SAI — self-invocation bypass proxy → chạy ĐỒNG BỘ
    public void createOrder(CreateOrderCommand cmd) {
        Order order = orderRepository.save(buildOrder(cmd));
        sendNotification(order);  // ← gọi nội bộ, KHÔNG async!
    }

    @Async("ioTaskExecutor")
    public void sendNotification(Order order) {
        notificationGateway.send(order);
    }
}

// ĐÚNG — tách ra class riêng
@Service
public class OrderService {
    private final AsyncNotificationService asyncNotificationService;  // inject

    public void createOrder(CreateOrderCommand cmd) {
        Order order = orderRepository.save(buildOrder(cmd));
        asyncNotificationService.sendNotification(order);  // gọi qua proxy → async
    }
}

@Service
public class AsyncNotificationService {
    @Async("ioTaskExecutor")
    public void sendNotification(Order order) {
        notificationGateway.send(order);
    }
}
```

#### Pitfall 2: @Async + @Transactional — Transaction boundary

```
⚠️ CRITICAL: Transaction KHÔNG propagate sang async thread.
@Transactional trên caller KHÔNG bao trùm @Async method.
```

```java
// NGUY HIỂM
@Transactional
public void processOrder(Order order) {
    orderRepository.save(order);            // transaction A (caller thread)
    asyncService.updateInventory(order);     // @Async → transaction B (worker thread)
    // Nếu exception xảy ra SAU dòng trên:
    // - transaction A rollback ← order không lưu
    // - transaction B có thể đã commit ← inventory đã trừ
    // → DATA INCONSISTENCY
}

// AN TOÀN — Pattern 1: TransactionalEventListener
@Transactional
public void processOrder(Order order) {
    orderRepository.save(order);
    applicationEventPublisher.publishEvent(new OrderCreatedEvent(order));
}

@Component
public class OrderEventHandler {

    @Async("ioTaskExecutor")
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    public void handleOrderCreated(OrderCreatedEvent event) {
        // Chỉ chạy SAU KHI transaction commit thành công
        inventoryService.deduct(event.getOrderId());
    }
}
```

```java
// AN TOÀN — Pattern 2: Tách rõ transaction boundary
@Service
public class OrderApplicationService {

    @Transactional
    public Order createOrder(CreateOrderCommand cmd) {
        return orderRepository.save(buildOrder(cmd));  // transaction hoàn thành
    }

    // KHÔNG @Transactional — orchestration method
    public OrderResponse createOrderAndNotify(CreateOrderCommand cmd) {
        Order order = createOrder(cmd);                // step 1: transaction commit
        asyncNotificationService.notify(order);         // step 2: async, không cần transaction
        return OrderResponseMapper.toResponse(order);
    }
}
```

#### Pitfall 3: Exception bị nuốt

```java
// Khi @Async method trả void → exception bị nuốt im lặng (default)
// PHẢI cấu hình AsyncUncaughtExceptionHandler (xem section 1.2)

// Khi @Async method trả CompletableFuture → exception nằm trong Future
@Async("ioTaskExecutor")
public CompletableFuture<Result> riskyOperation() {
    // Exception sẽ complete future exceptionally
    // Caller PHẢI handle: future.exceptionally() hoặc future.handle()
    return CompletableFuture.completedFuture(doRiskyStuff());
}
```

---

## 2. CompletableFuture Patterns

### 2.1 Tạo CompletableFuture

```java
// Từ async task — CHỈ ĐỊNH executor
CompletableFuture<Order> future = CompletableFuture
    .supplyAsync(() -> orderService.findById(id), ioExecutor);

// Từ giá trị có sẵn
CompletableFuture<Order> future = CompletableFuture.completedFuture(order);

// Từ exception
CompletableFuture<Order> future = CompletableFuture.failedFuture(
    new BusinessException("ORDER_NOT_FOUND", "Order not found: " + id));
```

### 2.2 Transform — thenApply, thenCompose

```java
// thenApply: transform result (sync, cùng thread hoặc caller thread)
CompletableFuture<OrderResponse> future = CompletableFuture
    .supplyAsync(() -> orderService.findById(id), ioExecutor)
    .thenApply(order -> OrderResponseMapper.toResponse(order));  // map Order → Response

// thenCompose: chain async operation (flatMap)
CompletableFuture<PaymentResult> future = CompletableFuture
    .supplyAsync(() -> orderService.findById(id), ioExecutor)
    .thenCompose(order ->
        CompletableFuture.supplyAsync(
            () -> paymentService.process(order), ioExecutor));  // async chain

// thenCombine: kết hợp 2 kết quả
CompletableFuture<OrderWithPayment> future = orderFuture.thenCombine(
    paymentFuture,
    (order, payment) -> new OrderWithPayment(order, payment));
```

**Lưu ý `thenApply` vs `thenApplyAsync`:**
- `thenApply` — chạy trên thread hoàn thành future trước đó (hoặc caller nếu đã done)
- `thenApplyAsync` — submit lên executor, đảm bảo chạy async
- Dùng `thenApplyAsync(fn, executor)` khi transform nặng hoặc cần kiểm soát thread

### 2.3 Fan-out — Gọi nhiều service song song

```java
/**
 * Pattern: Gọi N service song song, aggregate kết quả.
 * Tất cả phải thành công → dùng allOf.
 */
public OrderDetailResponse getOrderDetail(Long orderId) {
    // Fan-out — 3 call song song
    CompletableFuture<Order> orderF = CompletableFuture
        .supplyAsync(() -> orderService.findById(orderId), ioExecutor);
    CompletableFuture<Customer> customerF = CompletableFuture
        .supplyAsync(() -> customerService.findByOrderId(orderId), ioExecutor);
    CompletableFuture<List<Payment>> paymentsF = CompletableFuture
        .supplyAsync(() -> paymentService.findByOrderId(orderId), ioExecutor);

    // Chờ tất cả hoàn thành
    CompletableFuture.allOf(orderF, customerF, paymentsF).join();

    // Aggregate — join() ở đây không block vì allOf đã xong
    return new OrderDetailResponse(
        orderF.join(),
        customerF.join(),
        paymentsF.join()
    );
}

/**
 * Pattern: Gọi N service, lấy kết quả đầu tiên thành công.
 * Dùng anyOf khi có fallback service.
 */
public ProductPrice getPrice(Long productId) {
    CompletableFuture<ProductPrice> primaryF = CompletableFuture
        .supplyAsync(() -> primaryPriceService.getPrice(productId), ioExecutor);
    CompletableFuture<ProductPrice> fallbackF = CompletableFuture
        .supplyAsync(() -> fallbackPriceService.getPrice(productId), ioExecutor);

    return (ProductPrice) CompletableFuture.anyOf(primaryF, fallbackF).join();
}
```

### 2.4 Error Handling

```java
// exceptionally — handle exception, trả fallback value
CompletableFuture<List<Product>> future = CompletableFuture
    .supplyAsync(() -> productService.findRecommended(customerId), ioExecutor)
    .exceptionally(ex -> {
        log.warn("Failed to get recommendations: {}", ex.getMessage());
        return Collections.emptyList();  // fallback: danh sách rỗng
    });

// handle — xử lý cả success và failure
CompletableFuture<Result> future = CompletableFuture
    .supplyAsync(() -> riskyService.call(), ioExecutor)
    .handle((result, ex) -> {
        if (ex != null) {
            log.warn("Service call failed: {}", ex.getMessage());
            return Result.empty();
        }
        return result;
    });

// whenComplete — side effect (logging), không transform result
CompletableFuture<Order> future = CompletableFuture
    .supplyAsync(() -> orderService.findById(id), ioExecutor)
    .whenComplete((order, ex) -> {
        if (ex != null) {
            log.error("Failed to find order {}: {}", id, ex.getMessage());
        } else {
            log.info("Found order: {}", order.getId());
        }
    });
```

### 2.5 Timeout — Java 11

```java
// orTimeout — throw TimeoutException khi hết hạn
CompletableFuture<ExternalData> future = CompletableFuture
    .supplyAsync(() -> externalApi.fetchData(id), ioExecutor)
    .orTimeout(3, TimeUnit.SECONDS)
    .exceptionally(ex -> {
        if (ex.getCause() instanceof TimeoutException) {
            log.warn("External API timed out for id: {}", id);
            return ExternalData.empty();
        }
        throw new SystemException("EXTERNAL_API_ERROR", ex.getMessage(), ex);
    });

// completeOnTimeout — trả default value, không throw
CompletableFuture<ExternalData> future = CompletableFuture
    .supplyAsync(() -> externalApi.fetchData(id), ioExecutor)
    .completeOnTimeout(ExternalData.empty(), 3, TimeUnit.SECONDS);

// Timeout cho fan-out (allOf)
CompletableFuture<Void> allDone = CompletableFuture.allOf(f1, f2, f3);
try {
    allDone.get(5, TimeUnit.SECONDS);  // tổng timeout cho tất cả
} catch (TimeoutException e) {
    // Cancel các future chưa hoàn thành
    f1.cancel(true);
    f2.cancel(true);
    f3.cancel(true);
    log.warn("Fan-out timed out, using available results");
}
```

---

## 3. Common Async Patterns trong Spring Boot

### 3.1 Pattern: Async Event Processing

```java
// Publisher — trong @Transactional method
@Transactional
public Order createOrder(CreateOrderCommand cmd) {
    Order order = Order.create(cmd);
    Order saved = orderRepository.save(order);
    applicationEventPublisher.publishEvent(new OrderCreatedEvent(saved));
    return saved;
}

// Listener — async, chạy sau khi transaction commit
@Component
public class OrderEventListener {

    @Async("ioTaskExecutor")
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    public void onOrderCreated(OrderCreatedEvent event) {
        // Chạy trên worker thread, SAU transaction commit
        notificationService.sendOrderConfirmation(event.getOrderId());
        analyticsService.trackOrderCreated(event);
    }
}
```

### 3.2 Pattern: Parallel Enrichment

```java
/**
 * Enrich entity với data từ nhiều nguồn song song.
 * Hữu ích cho BFF (Backend for Frontend) aggregation.
 */
public EnrichedOrder enrichOrder(Order order) {
    CompletableFuture<CustomerInfo> customerF = CompletableFuture
        .supplyAsync(() -> customerClient.getInfo(order.getCustomerId()), ioExecutor)
        .completeOnTimeout(CustomerInfo.unknown(), 2, TimeUnit.SECONDS);

    CompletableFuture<ShippingStatus> shippingF = CompletableFuture
        .supplyAsync(() -> shippingClient.getStatus(order.getId()), ioExecutor)
        .completeOnTimeout(ShippingStatus.unknown(), 2, TimeUnit.SECONDS);

    CompletableFuture<List<PromotionInfo>> promotionsF = CompletableFuture
        .supplyAsync(() -> promotionClient.getApplied(order.getId()), ioExecutor)
        .completeOnTimeout(Collections.emptyList(), 2, TimeUnit.SECONDS);

    CompletableFuture.allOf(customerF, shippingF, promotionsF).join();

    return EnrichedOrder.builder()
        .order(order)
        .customer(customerF.join())
        .shipping(shippingF.join())
        .promotions(promotionsF.join())
        .build();
}
```

### 3.3 Pattern: Async with Retry

```java
/**
 * Retry async operation với backoff.
 * Dùng khi gọi external service không ổn định.
 */
public <T> CompletableFuture<T> retryAsync(Supplier<T> task,
                                            int maxRetries,
                                            Duration delay,
                                            Executor executor) {
    CompletableFuture<T> future = CompletableFuture.supplyAsync(task, executor);

    for (int i = 0; i < maxRetries; i++) {
        final int attempt = i + 1;
        future = future.exceptionallyCompose(ex -> {
            log.warn("Attempt {} failed: {}. Retrying in {}ms...",
                attempt, ex.getMessage(), delay.toMillis());
            try {
                Thread.sleep(delay.toMillis() * attempt);  // linear backoff
            } catch (InterruptedException ie) {
                Thread.currentThread().interrupt();
                return CompletableFuture.failedFuture(ie);
            }
            return CompletableFuture.supplyAsync(task, executor);
        });
    }

    return future;
}

// Sử dụng
CompletableFuture<PaymentResult> result = retryAsync(
    () -> paymentGateway.process(request),
    3,                          // max 3 retry
    Duration.ofMillis(500),     // 500ms delay
    ioExecutor
);
```

---

## 4. SAFETY Checklist — Async & CompletableFuture

### @Async
- [ ] `@EnableAsync` có trên `@Configuration` class
- [ ] Mỗi `@Async` method chỉ định executor name: `@Async("ioTaskExecutor")`
- [ ] Không gọi `@Async` nội bộ cùng class (self-invocation)
- [ ] `@Async` method return `CompletableFuture<T>` (trừ fire-and-forget void)
- [ ] `AsyncUncaughtExceptionHandler` được cấu hình cho void method
- [ ] `@Async` + `@Transactional` có boundary rõ ràng — transaction KHÔNG propagate

### CompletableFuture
- [ ] Luôn chỉ định executor: `supplyAsync(task, executor)` — KHÔNG dựa vào common pool
- [ ] Timeout được set cho mọi external call: `orTimeout()` hoặc `completeOnTimeout()`
- [ ] Exception được handle: `exceptionally()`, `handle()`, hoặc `whenComplete()`
- [ ] `InterruptedException` được handle đúng: `Thread.currentThread().interrupt()`
- [ ] Fan-out có tổng timeout: `allOf().get(timeout, unit)`
- [ ] Không gọi `.get()` blocking trên servlet thread mà không có timeout

### Transaction Safety
- [ ] Side effect (email, MQ) dùng `@TransactionalEventListener(AFTER_COMMIT)`
- [ ] Async task tạo transaction riêng nếu cần — không phụ thuộc caller transaction
- [ ] Idempotent design cho async task — có thể retry an toàn