# Java 21 Optional Features — Chi tiết

> **File này chỉ áp dụng cho service chạy Java 21 + Spring Boot 3.2+.**
> Service Java 11 bỏ qua file này. Các pattern Java 11 tương đương được ghi chú.

---

## 1. Virtual Threads

### 1.1 Virtual Thread là gì?

```
Platform Thread (Java 11):
  - 1 Java thread = 1 OS thread
  - Stack ~1MB per thread → 1000 threads = 1GB RAM
  - Context switch tốn (OS-level)
  - Phải pool → sizing complexity

Virtual Thread (Java 21):
  - N virtual threads chạy trên M platform threads (M << N)
  - Stack nhẹ (~vài KB, grow on demand)
  - 1 triệu virtual threads OK
  - KHÔNG CẦN pool — tạo mới cho mỗi task
```

### 1.2 Bật Virtual Threads trong Spring Boot 3.2+

```yaml
# application.yml — 1 dòng thay đổi cả app
spring:
  threads:
    virtual:
      enabled: true

# Hiệu ứng:
# - Tomcat xử lý mỗi request trên virtual thread
# - @Async default executor dùng virtual thread
# - Spring MVC blocking code tự động benefit
```

### 1.3 Khi nào Virtual Thread vượt trội

```
✅ DÙNG Virtual Thread khi:
  - I/O-bound workload (REST call, DB query, file I/O)
  - Nhiều concurrent request cần xử lý
  - Muốn đơn giản hóa code (bỏ CompletableFuture, viết blocking đơn giản)

❌ KHÔNG benefit khi:
  - CPU-bound workload (tính toán nặng) — virtual thread không giúp
  - Đã dùng reactive (WebFlux) — đã non-blocking rồi
```

### 1.4 Tạo Virtual Thread executor thủ công

```java
// Khi cần custom executor với virtual thread
@Bean("virtualExecutor")
public ExecutorService virtualExecutor() {
    return Executors.newVirtualThreadPerTaskExecutor();
    // Mỗi task = 1 virtual thread mới
    // KHÔNG CẦN pool sizing — tạo mới rất rẻ
}

// Sử dụng
CompletableFuture<Order> future = CompletableFuture
    .supplyAsync(() -> orderService.findById(id), virtualExecutor);
```

### 1.5 SAFETY — Virtual Thread Pitfalls

#### Pitfall 1: Pinning — synchronized block carrier thread

```
⚠️ CRITICAL: Virtual thread chạy trên carrier thread (platform thread).
Khi virtual thread vào synchronized block → "pin" carrier thread.
Carrier thread bị block → giảm throughput (giống platform thread).
```

```java
// ❌ PINNING — synchronized block giữ carrier thread
public class LegacyService {
    private final Object lock = new Object();

    public void process() {
        synchronized (lock) {           // PIN carrier thread
            externalApi.call();         // I/O trong synchronized → rất tệ
        }
    }
}

// ✅ FIX — dùng ReentrantLock
public class LegacyService {
    private final ReentrantLock lock = new ReentrantLock();

    public void process() {
        lock.lock();                    // KHÔNG pin carrier thread
        try {
            externalApi.call();
        } finally {
            lock.unlock();
        }
    }
}
```

**Detect pinning:**
```bash
# JFR event
-Djdk.tracePinnedThreads=full     # log khi pin xảy ra (dev/test)
# Hoặc JFR: jdk.VirtualThreadPinned event
```

#### Pitfall 2: ThreadLocal + Virtual Thread = Memory Waste

```
⚠️ WARNING: Mỗi virtual thread có ThreadLocal riêng.
1 triệu virtual threads × ThreadLocal value = triệu bản copy → memory waste.
```

```java
// ❌ TRÁNH — ThreadLocal với virtual thread
private static final ThreadLocal<ExpensiveObject> CONTEXT = new ThreadLocal<>();
// 1M virtual threads = 1M ExpensiveObject instances

// ✅ DÙNG ScopedValue (Java 21 Preview, Java 23+ Final)
private static final ScopedValue<RequestContext> CONTEXT = ScopedValue.newInstance();

ScopedValue.where(CONTEXT, new RequestContext(request))
    .run(() -> {
        // CONTEXT.get() available trong scope này
        // Tự cleanup khi ra khỏi scope — không leak
        processRequest();
    });
```

#### Pitfall 3: Không nên pool Virtual Thread

```java
// ❌ SAI — pool virtual thread (vô nghĩa, chúng rất rẻ)
ExecutorService pool = Executors.newFixedThreadPool(10,
    Thread.ofVirtual().factory());  // KHÔNG LÀM THẾ NÀY

// ✅ ĐÚNG — mỗi task 1 virtual thread mới
ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor();
```

---

## 2. Structured Concurrency (Preview — Java 21)

### 2.1 Vấn đề với CompletableFuture

```java
// Java 11: CompletableFuture fan-out
public OrderDetail getOrderDetail(Long orderId) {
    CompletableFuture<Order> orderF = CompletableFuture
        .supplyAsync(() -> orderService.findById(orderId), executor);
    CompletableFuture<Customer> customerF = CompletableFuture
        .supplyAsync(() -> customerService.findByOrderId(orderId), executor);

    // Vấn đề 1: Nếu orderF fail → customerF vẫn chạy (wasted work)
    // Vấn đề 2: Nếu thread bị interrupt → subtask vẫn chạy (resource leak)
    // Vấn đề 3: Error handling phức tạp

    CompletableFuture.allOf(orderF, customerF).join();
    return new OrderDetail(orderF.join(), customerF.join());
}
```

### 2.2 Structured Concurrency giải quyết

```java
// Java 21 (Preview): Structured Concurrency
import java.util.concurrent.StructuredTaskScope;

public OrderDetail getOrderDetail(Long orderId) throws Exception {
    try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {
        // Fork subtasks
        StructuredTaskScope.Subtask<Order> orderTask =
            scope.fork(() -> orderService.findById(orderId));
        StructuredTaskScope.Subtask<Customer> customerTask =
            scope.fork(() -> customerService.findByOrderId(orderId));

        // Chờ tất cả hoàn thành
        scope.join();

        // Throw nếu bất kỳ subtask nào fail
        // VÀ tự cancel subtask còn lại → không wasted work
        scope.throwIfFailed();

        return new OrderDetail(orderTask.get(), customerTask.get());
    }
    // try-with-resources: scope close → tất cả subtask guaranteed done
    // Không resource leak
}
```

### 2.3 ShutdownOnSuccess — First success wins

```java
// Dùng khi cần kết quả đầu tiên thành công (fallback pattern)
public ProductPrice getPrice(Long productId) throws Exception {
    try (var scope = new StructuredTaskScope.ShutdownOnSuccess<ProductPrice>()) {
        scope.fork(() -> primaryService.getPrice(productId));
        scope.fork(() -> fallbackService.getPrice(productId));

        scope.join();
        return scope.result();  // kết quả đầu tiên thành công
        // Subtask còn lại tự cancel
    }
}
```

### 2.4 So sánh CompletableFuture vs Structured Concurrency

| Tiêu chí | CompletableFuture (Java 11) | Structured Concurrency (Java 21) |
|---|---|---|
| Cancel subtask khi 1 fail | Phải tự cancel | Tự động (ShutdownOnFailure) |
| Resource leak | Có thể (subtask orphan) | Không (scope guarantee) |
| Error propagation | Manual (exceptionally/handle) | Automatic (throwIfFailed) |
| Observability | Hard to trace parent-child | Clear scope hierarchy |
| Thread dump | Flat — khó thấy relationship | Structured — thấy parent/child |
| Maturity | Stable, production-ready | Preview (Java 21), evolving |

---

## 3. ScopedValue — Thay thế ThreadLocal

### 3.1 ThreadLocal Problems with Virtual Thread

```
ThreadLocal:
- Mutable — set/get bất kỳ lúc nào
- No lifetime control — phải manual remove()
- Inheritable = copy to child thread (expensive)
- With virtual threads: 1M threads × 1 ThreadLocal = 1M copies

ScopedValue:
- Immutable trong scope
- Automatic cleanup khi ra khỏi scope
- Structured — propagate tự nhiên qua StructuredTaskScope
- Lightweight — shared, không copy
```

### 3.2 Usage

```java
// Khai báo
private static final ScopedValue<RequestContext> REQUEST_CTX = ScopedValue.newInstance();

// Set và dùng
public void handleRequest(HttpServletRequest request) {
    RequestContext ctx = new RequestContext(request);

    ScopedValue.where(REQUEST_CTX, ctx).run(() -> {
        // Trong scope này: REQUEST_CTX.get() trả ctx
        processRequest();
        // Khi ra khỏi scope: tự cleanup, không leak
    });
}

// Đọc value
public void processRequest() {
    RequestContext ctx = REQUEST_CTX.get();  // available trong scope
    String tenantId = ctx.getTenantId();
}

// Với return value
public Result handleRequest(HttpServletRequest request) {
    return ScopedValue.where(REQUEST_CTX, new RequestContext(request))
        .call(() -> processAndReturn());  // .call() thay vì .run()
}
```

---

## 4. Migration Guide — Java 11 → Java 21

### 4.1 Thread Pool Migration

```java
// TRƯỚC (Java 11): Custom thread pool cho I/O task
@Bean("ioTaskExecutor")
public ThreadPoolTaskExecutor ioTaskExecutor() {
    ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
    executor.setCorePoolSize(10);
    executor.setMaxPoolSize(50);
    // ... complex sizing
    return executor;
}

// SAU (Java 21): Virtual thread — không cần sizing
@Bean("ioTaskExecutor")
public ExecutorService ioTaskExecutor() {
    return Executors.newVirtualThreadPerTaskExecutor();
}

// LƯU Ý: CPU-bound task VẪN dùng platform thread pool
// Virtual thread không giúp cho CPU-bound
```

### 4.2 Migration Checklist

```
Step 1: Upgrade to Java 21 + Spring Boot 3.2+
Step 2: Bật virtual threads: spring.threads.virtual.enabled=true
Step 3: Audit synchronized blocks:
  - grep -r "synchronized" src/
  - Replace với ReentrantLock nếu block chứa I/O
Step 4: Audit ThreadLocal usage:
  - grep -r "ThreadLocal" src/
  - Evaluate migrate sang ScopedValue (nếu mature enough)
  - Hoặc giữ ThreadLocal nhưng đảm bảo cleanup
Step 5: Test với -Djdk.tracePinnedThreads=full
  - Chạy test suite, check log cho pinning warnings
Step 6: I/O executor có thể chuyển sang virtual thread
  - CPU executor GIỮ platform thread pool
Step 7: Monitor và so sánh metrics trước/sau
```

### 4.3 Coexistence Pattern

```java
// Java 21: có thể dùng cả 2 loại thread
@Configuration
public class ExecutorConfig {

    // I/O-bound: virtual thread (không cần sizing)
    @Bean("ioExecutor")
    public ExecutorService ioExecutor() {
        return Executors.newVirtualThreadPerTaskExecutor();
    }

    // CPU-bound: vẫn platform thread pool (sizing = CPU cores)
    @Bean("cpuExecutor")
    public ThreadPoolTaskExecutor cpuExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        int cores = Runtime.getRuntime().availableProcessors();
        executor.setCorePoolSize(cores + 1);
        executor.setMaxPoolSize(cores + 1);
        executor.initialize();
        return executor;
    }
}
```

---

## 5. Record Patterns (Java 21)

### 5.1 DTO với Record

```java
// Java 11: DTO class + Lombok
@Data
@AllArgsConstructor
public class OrderResponse {
    private Long id;
    private String status;
    private BigDecimal totalAmount;
}

// Java 21: Record — immutable by default, concise
public record OrderResponse(Long id, String status, BigDecimal totalAmount) {}

// Record + Jackson: hoạt động out-of-the-box
// Record + validation: dùng annotation trên parameter
public record CreateOrderCommand(
    @NotNull Long customerId,
    @NotEmpty List<OrderItem> items,
    @Size(max = 500) String note
) {}
```

### 5.2 Pattern Matching (Java 21)

```java
// Java 11: instanceof + cast
if (event instanceof OrderCreatedEvent) {
    OrderCreatedEvent created = (OrderCreatedEvent) event;
    processCreated(created);
} else if (event instanceof OrderCancelledEvent) {
    OrderCancelledEvent cancelled = (OrderCancelledEvent) event;
    processCancelled(cancelled);
}

// Java 21: pattern matching
if (event instanceof OrderCreatedEvent created) {
    processCreated(created);
} else if (event instanceof OrderCancelledEvent cancelled) {
    processCancelled(cancelled);
}

// Java 21: switch pattern matching
switch (event) {
    case OrderCreatedEvent e -> processCreated(e);
    case OrderCancelledEvent e -> processCancelled(e);
    case OrderShippedEvent e -> processShipped(e);
    default -> log.warn("Unhandled event: {}", event.getClass());
}
```

---

## 6. SAFETY Checklist — Java 21

### Virtual Threads
- [ ] `synchronized` block không chứa I/O → hoặc migrate sang `ReentrantLock`
- [ ] `-Djdk.tracePinnedThreads=full` chạy trong test/staging
- [ ] Virtual thread KHÔNG được pool — dùng `newVirtualThreadPerTaskExecutor()`
- [ ] CPU-bound task VẪN dùng platform thread pool

### ThreadLocal / ScopedValue
- [ ] ThreadLocal vẫn cleanup đúng cách (filter/finally)
- [ ] Cân nhắc migrate sang ScopedValue khi API stable
- [ ] InheritableThreadLocal tránh dùng với virtual thread

### Migration
- [ ] Spring Boot >= 3.2 cho virtual thread support
- [ ] Audit `synchronized` blocks trước khi bật virtual threads
- [ ] Monitor metrics trước/sau migration (throughput, latency, thread count)
- [ ] CPU executor tách riêng, không dùng virtual thread