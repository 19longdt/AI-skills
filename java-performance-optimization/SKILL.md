---
name: java-performance-optimization
description: >
  Tối ưu hiệu năng ứng dụng Java Spring Boot — bao gồm runtime performance, thread pool tuning,
  concurrency/parallelism, caching, memory/GC, API optimization, serialization (không bao gồm DB).
  Default Java 11 + Spring Boot 2.x, optional Java 21 + Spring Boot 3.x.
  Dùng skill này mỗi khi cần tối ưu performance, xử lý đa luồng, song song, caching,
  tuning thread pool, memory leak, GC, tối ưu API response, serialization.
  Kích hoạt khi user nhắc đến: "performance", "tối ưu", "optimize", "slow", "chậm",
  "thread", "thread pool", "async", "parallel", "concurrent", "đa luồng", "song song",
  "đồng thời", "cache", "caching", "memory", "heap", "GC", "garbage collection",
  "tuning", "latency", "throughput", "bottleneck", "profiling",
  hoặc khi tạo/sửa code liên quan: @Async, CompletableFuture, ExecutorService,
  @Cacheable, ThreadPoolTaskExecutor, parallel stream, ConcurrentHashMap.
---

# Java Performance Optimization

Skill này định nghĩa chiến lược và pattern tối ưu hiệu năng cho ứng dụng Java Spring Boot,
bao gồm concurrency/parallelism với trọng tâm an toàn luồng (thread safety).

> **Phạm vi:** Tầng application — KHÔNG bao gồm tối ưu database (query, index, connection pool DB).

> **Dual-stack:** Default Java 11 + Spring Boot 2.x. Tính năng Java 21 được đánh dấu
> `[Java 21 Optional]` và nằm tách riêng tại `references/java21-optional.md`.

> **Prerequisite:** Skill này phụ thuộc `java-clean-code` cho convention nền tảng
> và `java-ddd-hexagonal` cho kiến trúc tầng application.

> **Nguyên tắc cốt lõi:** Đo lường trước khi tối ưu. Không optimize dựa trên phỏng đoán.
> Profile → Identify bottleneck → Fix → Verify. Premature optimization is the root of all evil.

---

## 1. Thread Pool & Executor — Nền tảng concurrency

> Đọc chi tiết tại `references/thread-pool-tuning.md`

Mọi xử lý bất đồng bộ và song song trong Spring Boot đều xoay quanh thread pool.
Cấu hình sai thread pool là nguyên nhân phổ biến nhất gây performance issue.

### 1.1 Các thread pool trong Spring Boot

| Thread Pool | Mục đích | Default | Config |
|---|---|---|---|
| Tomcat thread pool | Xử lý HTTP request | 200 threads | `server.tomcat.threads.*` |
| @Async executor | Task bất đồng bộ | SimpleAsyncTaskExecutor (không pool!) | Custom `TaskExecutor` bean |
| @Scheduled pool | Scheduled task | 1 thread | `SchedulingConfigurer` |
| ForkJoinPool.commonPool | Parallel stream, CompletableFuture default | CPU cores | JVM arg |

### 1.2 Sizing Formula

```
CPU-bound task:  pool size = N_cpu + 1
I/O-bound task:  pool size = N_cpu × (1 + Wait_time / Compute_time)
```

Ví dụ: 4 CPU cores, task gọi external API mất 200ms, compute 20ms:
→ pool size = 4 × (1 + 200/20) = 44 threads

### 1.3 Quy tắc bắt buộc

- **KHÔNG dùng default** `SimpleAsyncTaskExecutor` cho `@Async` — nó tạo thread mới cho mỗi task, không pool
- **TÁCH pool** cho blocking I/O và CPU-bound task — tránh thread starvation
- **Đặt queue capacity** hợp lý — unbounded queue ẩn giấu backpressure, gây OOM
- **Cấu hình rejection policy** — biết xử lý khi pool đầy (`CallerRunsPolicy` thường là lựa chọn tốt)

```java
@Configuration
@EnableAsync
public class AsyncConfig {

    @Bean("ioTaskExecutor")
    public TaskExecutor ioTaskExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(10);
        executor.setMaxPoolSize(50);
        executor.setQueueCapacity(100);
        executor.setThreadNamePrefix("io-task-");
        executor.setRejectedExecutionHandler(new ThreadPoolExecutor.CallerRunsPolicy());
        executor.initialize();
        return executor;
    }

    @Bean("cpuTaskExecutor")
    public TaskExecutor cpuTaskExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        int cpuCores = Runtime.getRuntime().availableProcessors();
        executor.setCorePoolSize(cpuCores + 1);
        executor.setMaxPoolSize(cpuCores + 1);
        executor.setQueueCapacity(50);
        executor.setThreadNamePrefix("cpu-task-");
        executor.setRejectedExecutionHandler(new ThreadPoolExecutor.CallerRunsPolicy());
        executor.initialize();
        return executor;
    }
}
```

---

## 2. Async & CompletableFuture Patterns

> Đọc chi tiết tại `references/async-patterns.md`

### 2.1 @Async trong Spring

```java
@Async("ioTaskExecutor")  // CHỈ ĐỊNH executor — bắt buộc
public CompletableFuture<PaymentResult> processPaymentAsync(PaymentRequest request) {
    PaymentResult result = paymentGateway.process(request);
    return CompletableFuture.completedFuture(result);
}
```

**Quy tắc @Async:**
- Luôn chỉ định executor name — không dựa vào default
- Return `CompletableFuture<T>` để caller có thể handle kết quả
- Chỉ hoạt động khi gọi từ NGOÀI class (Spring proxy mechanism)
- Cấu hình `AsyncUncaughtExceptionHandler` để không mất exception

### 2.2 CompletableFuture — Fan-out pattern

```java
public OrderDetail getOrderDetail(Long orderId) {
    CompletableFuture<Order> orderFuture = CompletableFuture
        .supplyAsync(() -> orderService.findById(orderId), ioExecutor);
    CompletableFuture<Customer> customerFuture = CompletableFuture
        .supplyAsync(() -> customerService.findByOrderId(orderId), ioExecutor);
    CompletableFuture<List<Payment>> paymentsFuture = CompletableFuture
        .supplyAsync(() -> paymentService.findByOrderId(orderId), ioExecutor);

    CompletableFuture.allOf(orderFuture, customerFuture, paymentsFuture).join();

    return new OrderDetail(orderFuture.join(), customerFuture.join(), paymentsFuture.join());
}
```

### 2.3 Timeout handling (Java 11)

```java
CompletableFuture<Result> future = CompletableFuture
    .supplyAsync(() -> externalService.call(), ioExecutor)
    .orTimeout(3, TimeUnit.SECONDS)                          // throw TimeoutException
    .exceptionally(ex -> fallbackResult());                   // hoặc fallback

// Hoặc: trả default value khi timeout
CompletableFuture<Result> future = CompletableFuture
    .supplyAsync(() -> externalService.call(), ioExecutor)
    .completeOnTimeout(defaultResult, 3, TimeUnit.SECONDS);   // trả default, không throw
```

### 2.4 SAFETY — @Async + @Transactional

```
⚠️ CRITICAL: @Transactional KHÔNG propagate sang @Async thread.
Mỗi async thread có transaction riêng (hoặc không có transaction).
```

```java
// NGUY HIỂM — transaction của caller KHÔNG bao trùm async task
@Transactional
public void processOrder(Order order) {
    orderRepository.save(order);
    asyncService.sendNotification(order);  // @Async — chạy ngoài transaction
    // Nếu sendNotification fail → order đã commit, notification mất
}

// AN TOÀN — dùng event sau khi transaction commit
@Transactional
public void processOrder(Order order) {
    orderRepository.save(order);
    eventPublisher.publish(new OrderCreatedEvent(order));
    // Event listener (@TransactionalEventListener) chạy SAU commit
}
```

---

## 3. Concurrency Safety — An toàn đa luồng

> Đọc chi tiết tại `references/concurrency-safety.md`

### 3.1 Singleton Bean = Shared State nguy hiểm

```java
// NGUY HIỂM — mutable field trong singleton bean
@Service
public class OrderService {
    private int counter = 0;                    // BUG: race condition
    private List<Order> cache = new ArrayList<>(); // BUG: không thread-safe
    private SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd"); // BUG: không thread-safe

    public void process(Order order) {
        counter++;              // race condition
        cache.add(order);       // ConcurrentModificationException
        sdf.format(new Date()); // unpredictable result
    }
}

// AN TOÀN
@Service
public class OrderService {
    private final AtomicInteger counter = new AtomicInteger(0);
    private final List<Order> cache = new CopyOnWriteArrayList<>();
    private static final DateTimeFormatter FORMATTER = DateTimeFormatter.ofPattern("yyyy-MM-dd");

    public void process(Order order) {
        counter.incrementAndGet();
        cache.add(order);
        FORMATTER.format(LocalDate.now());
    }
}
```

### 3.2 Immutability First

Cách tốt nhất để tránh concurrency bug là **không có shared mutable state**.

- Dùng `final` field cho mọi field không cần thay đổi
- Dùng `Collections.unmodifiableList()` khi expose collection
- Dùng `java.time.*` thay cho `java.util.Date` (immutable & thread-safe)
- DTO/Value Object nên immutable — constructor set all fields, không có setter

### 3.3 ThreadLocal — Dùng cẩn thận

```java
// ĐÚNG CÁCH — luôn cleanup trong finally
public class RequestContextHolder {
    private static final ThreadLocal<RequestContext> CONTEXT = new ThreadLocal<>();

    public static void set(RequestContext ctx) { CONTEXT.set(ctx); }
    public static RequestContext get() { return CONTEXT.get(); }
    public static void clear() { CONTEXT.remove(); }  // BẮT BUỘC gọi
}

// Trong Filter/Interceptor — PHẢI clear tránh memory leak trong thread pool
@Override
public void afterCompletion(HttpServletRequest request, ...) {
    RequestContextHolder.clear();
}
```

```
⚠️ SAFETY: ThreadLocal + Thread Pool = Memory Leak nếu không clear.
Thread pool tái sử dụng thread → ThreadLocal value tồn tại sang request sau.
LUÔN clear ThreadLocal trong finally block hoặc afterCompletion.
```

### 3.4 Anti-patterns checklist

| Anti-pattern | Hậu quả | Fix |
|---|---|---|
| Mutable field trong @Service | Race condition | `final` + immutable hoặc `Atomic*` |
| `SimpleDateFormat` shared | Format sai, exception | `DateTimeFormatter` (thread-safe) |
| `HashMap` shared giữa threads | Infinite loop, data corruption | `ConcurrentHashMap` |
| `ArrayList` shared giữa threads | `ConcurrentModificationException` | `CopyOnWriteArrayList` hoặc sync |
| ThreadLocal không clear | Memory leak | `remove()` trong finally |
| Double-checked locking thiếu `volatile` | Object chưa khởi tạo xong | Thêm `volatile` hoặc dùng `Holder` pattern |
| Nested synchronized (lock ordering sai) | Deadlock | Lock ordering nhất quán hoặc `tryLock` |
| `@Async` gọi nội bộ cùng class | Chạy đồng bộ (proxy bị bypass) | Tách ra class riêng |

---

## 4. Parallel Processing — Xử lý song song

> Đọc chi tiết tại `references/parallel-processing.md`

### 4.1 Parallel Stream — Decision Tree

```
Dùng parallel stream KHI:
  ✅ CPU-bound computation (tính toán, transform)
  ✅ Dataset lớn (> 10,000 elements)
  ✅ Stateless operation (không mutate shared state)
  ✅ Splitable data source (ArrayList, array — KHÔNG LinkedList)

KHÔNG dùng parallel stream KHI:
  ❌ I/O-bound (gọi API, đọc file, query DB)
  ❌ Dataset nhỏ (overhead > benefit)
  ❌ Cần ordering chặt chẽ
  ❌ Trong servlet thread (chiếm ForkJoinPool.commonPool)
  ❌ Có side effect (mutate shared collection)
```

### 4.2 SAFETY — Parallel Stream

```java
// NGUY HIỂM — mutate shared state trong parallel stream
List<String> results = new ArrayList<>();
orders.parallelStream().forEach(order -> {
    results.add(order.getCode());  // BUG: ConcurrentModificationException
});

// AN TOÀN — dùng Collector
List<String> results = orders.parallelStream()
    .map(Order::getCode)
    .collect(Collectors.toList());
```

### 4.3 Batch/Chunk Processing

```java
public <T, R> List<R> processInParallel(List<T> items, int chunkSize,
                                         Function<T, R> processor,
                                         Executor executor) {
    List<CompletableFuture<List<R>>> futures = Lists.partition(items, chunkSize)
        .stream()
        .map(chunk -> CompletableFuture.supplyAsync(
            () -> chunk.stream().map(processor).collect(Collectors.toList()),
            executor))
        .collect(Collectors.toList());

    return futures.stream()
        .map(CompletableFuture::join)
        .flatMap(Collection::stream)
        .collect(Collectors.toList());
}
```

---

## 5. Memory & GC Tuning

> Đọc chi tiết tại `references/memory-gc-tuning.md`

### 5.1 Heap Sizing cho Container

```bash
java -XX:+UseContainerSupport \
     -XX:MaxRAMPercentage=75.0 \
     -XX:InitialRAMPercentage=50.0 \
     -jar app.jar
```

Dùng `MaxRAMPercentage` thay vì `-Xmx` cố định khi chạy trong container.
Để lại 25% RAM cho metaspace, thread stack, native memory.

### 5.2 G1GC Tuning (Java 11 default)

```bash
-XX:+UseG1GC
-XX:MaxGCPauseMillis=200
-XX:G1HeapRegionSize=4m
-XX:+ParallelRefProcEnabled
```

### 5.3 Memory Leak Patterns phổ biến

| Pattern | Nguyên nhân | Fix |
|---|---|---|
| Static collection tăng mãi | `static Map` thêm không xóa | Dùng cache có eviction (Caffeine) |
| ThreadLocal không clear | Thread pool tái sử dụng thread | `remove()` trong finally |
| Listener không unregister | Event listener tích lũy | `@PreDestroy` cleanup |
| Large object in session | HTTP session giữ object lớn | Chỉ lưu ID, lazy load |

### 5.4 Profiling Workflow

```
1. Enable JFR:  java -XX:StartFlightRecording=duration=60s,filename=app.jfr -jar app.jar
2. Heap dump:   jcmd <pid> GC.heap_dump /tmp/heap.hprof
3. Analyze:     Eclipse MAT hoặc VisualVM
4. GC log:      -Xlog:gc*:file=gc.log:time,uptime,level,tags
```

---

## 6. Caching Strategy

> Đọc chi tiết tại `references/caching-strategy.md`

### 6.1 Decision Tree

```
Data thay đổi ít, đọc nhiều?
├── Có → Single instance?
│   ├── Có → Local cache (Caffeine)
│   └── Không → Distributed cache (Redis)
└── Không → KHÔNG cache
```

### 6.2 Caffeine — Local Cache

```java
@Configuration
@EnableCaching
public class CacheConfig {

    @Bean
    public CacheManager cacheManager() {
        CaffeineCacheManager manager = new CaffeineCacheManager();
        manager.setCaffeine(Caffeine.newBuilder()
            .maximumSize(10_000)
            .expireAfterWrite(Duration.ofMinutes(10))
            .recordStats());
        return manager;
    }
}
```

### 6.3 SAFETY — Cache Pitfalls

| Pitfall | Hậu quả | Giải pháp |
|---|---|---|
| Cache stampede | Nhiều thread cùng load khi expire | `refreshAfterWrite()` |
| Cache penetration | Null value bypass cache | Cache null với TTL ngắn |
| OOM từ unbounded cache | Heap bị chiếm | Luôn set `maximumSize` |
| Cache + @Transactional | Evict trước commit → inconsistent | Dùng `TransactionSynchronization` |

---

## 7. API Layer Optimization

> Đọc chi tiết tại `references/api-optimization.md`

### 7.1 Response Compression

```yaml
server:
  compression:
    enabled: true
    min-response-size: 1024
    mime-types: application/json,text/html,text/xml
```

### 7.2 HTTP Client Connection Pooling

```java
@Bean
public RestTemplate restTemplate() {
    PoolingHttpClientConnectionManager connManager = new PoolingHttpClientConnectionManager();
    connManager.setMaxTotal(100);
    connManager.setDefaultMaxPerRoute(20);

    CloseableHttpClient httpClient = HttpClients.custom()
        .setConnectionManager(connManager)
        .build();

    return new RestTemplateBuilder()
        .requestFactory(() -> new HttpComponentsClientHttpRequestFactory(httpClient))
        .setConnectTimeout(Duration.ofSeconds(3))
        .setReadTimeout(Duration.ofSeconds(5))
        .build();
}
```

### 7.3 Key Rules

- Luôn phân trang cho list API — **KHÔNG** trả toàn bộ dataset
- Chỉ trả field cần thiết trong DTO — tránh over-fetching
- Dùng HTTP caching headers (ETag, Cache-Control) cho read-heavy API

---

## 8. Serialization Tuning

> Đọc chi tiết tại `references/serialization-tuning.md`

### 8.1 Jackson ObjectMapper Optimization

```java
@Bean
public ObjectMapper objectMapper() {
    return new ObjectMapper()
        .disable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS)
        .disable(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES)
        .setSerializationInclusion(JsonInclude.Include.NON_NULL)
        .registerModule(new JavaTimeModule())
        .registerModule(new AfterburnerModule());  // bytecode thay reflection
}
```

### 8.2 Payload Reduction

- `@JsonInclude(NON_NULL)` — bỏ null field khỏi response
- `@JsonView` — trả subset fields theo use case
- `@JsonIgnore` — ẩn field không cần expose

---

## 9. Java 21 Optional Features

> Đọc chi tiết tại `references/java21-optional.md`

Khi service chạy Java 21 + Spring Boot 3.2+:

| Feature | Thay thế cho (Java 11) | Lợi ích |
|---|---|---|
| Virtual Threads | Platform thread pool cho I/O | Triệu concurrent task, không cần pool sizing |
| `ScopedValue` | ThreadLocal | An toàn hơn, tự cleanup |
| Structured Concurrency | CompletableFuture fan-out | Tự cancel subtask khi 1 task fail |

```
⚠️ SAFETY (Java 21): Virtual Thread + synchronized = Pinning.
Thay synchronized bằng ReentrantLock. ThreadLocal → ScopedValue.
```

---

## Quick Reference — Checklist

### Trước khi optimize
- [ ] Có metrics/profiling chứng minh bottleneck?
- [ ] Đã xác định bottleneck ở tầng nào? (CPU, Memory, I/O, Network)

### Thread & Concurrency
- [ ] `@Async` có chỉ định executor name?
- [ ] Thread pool size phù hợp workload type?
- [ ] Không có mutable field trong singleton bean?
- [ ] ThreadLocal có cleanup trong finally/afterCompletion?
- [ ] `@Transactional` + `@Async` có boundary rõ ràng?
- [ ] Parallel stream chỉ dùng cho CPU-bound, stateless, large dataset?

### Caching
- [ ] Cache có `maximumSize` hoặc TTL?
- [ ] Có xử lý cache stampede?
- [ ] Cache eviction đồng bộ với data update?

### API & Serialization
- [ ] Response compression bật?
- [ ] HTTP client có connection pool?
- [ ] List API có pagination?
- [ ] Jackson exclude null fields?

### Memory
- [ ] Container dùng `MaxRAMPercentage`?
- [ ] Không có static collection tăng vô hạn?
- [ ] JFR/GC log bật cho production?