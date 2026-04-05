# Concurrency Safety — Chi tiết

An toàn đa luồng là yếu tố sống còn trong Spring Boot vì mọi bean mặc định là singleton,
được chia sẻ giữa tất cả request threads.

---

## 1. Spring Bean Scope & Thread Safety

### 1.1 Singleton Bean (default) — Shared giữa mọi thread

```java
// MỌI @Service, @Component, @Repository, @Controller đều singleton by default
// → MỌI field đều shared giữa tất cả request threads

@Service
public class PricingService {
    // ✅ AN TOÀN — final, immutable, inject qua constructor
    private final ProductRepository productRepository;
    private final DiscountPolicy discountPolicy;

    // ❌ NGUY HIỂM — mutable shared state
    private BigDecimal lastCalculatedPrice;    // race condition
    private Map<Long, Product> productCache;   // không thread-safe
    private int requestCount;                  // race condition

    public PricingService(ProductRepository productRepository,
                          DiscountPolicy discountPolicy) {
        this.productRepository = productRepository;
        this.discountPolicy = discountPolicy;
    }
}
```

**Quy tắc vàng:** Singleton bean KHÔNG được có mutable instance field.
Ngoại trừ: thread-safe types (AtomicInteger, ConcurrentHashMap, etc.)

### 1.2 Checklist — Bean có an toàn không?

```
Field trong singleton bean:
├── final + immutable type (String, Long, VO) → ✅ AN TOÀN
├── final + injected bean (Spring-managed) → ✅ AN TOÀN
├── final + thread-safe type (Atomic*, Concurrent*) → ✅ AN TOÀN
├── final + mutable type (ArrayList, HashMap, Date) → ❌ NGUY HIỂM
├── non-final field → ❌ NGUY HIỂM (có thể reassign)
└── static mutable field → ❌ RẤT NGUY HIỂM (shared global)
```

---

## 2. Thread-Safe Data Structures

### 2.1 Lựa chọn collection theo use case

| Use case | KHÔNG thread-safe | Thread-safe thay thế |
|---|---|---|
| Key-value lookup | `HashMap` | `ConcurrentHashMap` |
| Ordered map | `TreeMap` | `ConcurrentSkipListMap` |
| List đọc nhiều, ghi ít | `ArrayList` | `CopyOnWriteArrayList` |
| Set đọc nhiều, ghi ít | `HashSet` | `CopyOnWriteArraySet` hoặc `ConcurrentHashMap.newKeySet()` |
| Queue producer-consumer | `LinkedList` | `ConcurrentLinkedQueue` hoặc `LinkedBlockingQueue` |
| Counter | `int` / `long` | `AtomicInteger` / `AtomicLong` / `LongAdder` |
| Object reference | Plain field | `AtomicReference<T>` |

### 2.2 ConcurrentHashMap — Sử dụng đúng cách

```java
// ✅ ĐÚNG — atomic operations
ConcurrentHashMap<String, AtomicInteger> counters = new ConcurrentHashMap<>();

// computeIfAbsent — atomic check-and-put
counters.computeIfAbsent("orders", k -> new AtomicInteger(0)).incrementAndGet();

// merge — atomic update
counters.merge("orders", new AtomicInteger(1),
    (existing, newVal) -> { existing.addAndGet(newVal.get()); return existing; });

// ❌ SAI — check-then-act KHÔNG atomic
if (!counters.containsKey("orders")) {        // Thread A check
    counters.put("orders", new AtomicInteger(1)); // Thread B có thể put trước
}
```

### 2.3 CopyOnWriteArrayList — Khi nào dùng

```java
// ✅ ĐÚNG — đọc nhiều, ghi rất ít (config, listener list)
// Mỗi lần write tạo copy MỚI → write rất tốn, read rất nhanh
private final List<EventListener> listeners = new CopyOnWriteArrayList<>();

// ❌ SAI — ghi nhiều → performance rất tệ vì copy mỗi lần write
private final List<Order> orderBuffer = new CopyOnWriteArrayList<>();  // KHÔNG dùng
```

### 2.4 LongAdder vs AtomicLong

```java
// AtomicLong — đơn giản, tốt cho low-medium contention
private final AtomicLong requestCount = new AtomicLong(0);
requestCount.incrementAndGet();

// LongAdder — tốt hơn cho HIGH contention (nhiều thread cùng increment)
// Chia value thành nhiều cell, giảm contention, sum khi đọc
private final LongAdder requestCount = new LongAdder();
requestCount.increment();
long total = requestCount.sum();  // đọc chậm hơn AtomicLong

// Quy tắc: Dùng LongAdder khi > 4 threads thường xuyên cùng update
```

---

## 3. Locking Strategies

### 3.1 synchronized vs ReentrantLock

```java
// synchronized — đơn giản, auto-release, non-interruptible
public synchronized void transferFunds(Account from, Account to, BigDecimal amount) {
    from.debit(amount);
    to.credit(amount);
}

// ReentrantLock — linh hoạt hơn
private final ReentrantLock lock = new ReentrantLock();

public void transferFunds(Account from, Account to, BigDecimal amount) {
    lock.lock();
    try {
        from.debit(amount);
        to.credit(amount);
    } finally {
        lock.unlock();  // BẮT BUỘC trong finally
    }
}
```

**Khi nào dùng ReentrantLock thay synchronized:**
- Cần `tryLock()` với timeout (tránh deadlock)
- Cần `lockInterruptibly()` (cancel được)
- Cần `ReadWriteLock` (đọc nhiều ghi ít)
- **[Java 21]** Cần tương thích Virtual Thread (synchronized gây pinning)

### 3.2 ReadWriteLock — Đọc nhiều ghi ít

```java
private final ReadWriteLock rwLock = new ReentrantReadWriteLock();
private Map<String, Config> configCache = new HashMap<>();

// Nhiều thread đọc đồng thời — KHÔNG block nhau
public Config getConfig(String key) {
    rwLock.readLock().lock();
    try {
        return configCache.get(key);
    } finally {
        rwLock.readLock().unlock();
    }
}

// Chỉ 1 thread write tại 1 thời điểm — block tất cả read
public void updateConfig(String key, Config config) {
    rwLock.writeLock().lock();
    try {
        configCache.put(key, config);
    } finally {
        rwLock.writeLock().unlock();
    }
}
```

### 3.3 tryLock — Tránh deadlock

```java
private final ReentrantLock lockA = new ReentrantLock();
private final ReentrantLock lockB = new ReentrantLock();

public boolean transferWithTimeout(Account a, Account b, BigDecimal amount) {
    boolean gotLockA = false;
    boolean gotLockB = false;
    try {
        gotLockA = lockA.tryLock(1, TimeUnit.SECONDS);
        gotLockB = lockB.tryLock(1, TimeUnit.SECONDS);

        if (gotLockA && gotLockB) {
            a.debit(amount);
            b.credit(amount);
            return true;
        }
        log.warn("Could not acquire both locks within timeout");
        return false;
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
        return false;
    } finally {
        if (gotLockB) lockB.unlock();
        if (gotLockA) lockA.unlock();
    }
}
```

---

## 4. ThreadLocal — Quản lý đúng cách

### 4.1 Use case hợp lệ

- **Request context:** traceId, userId, tenantId trong multi-tenant system
- **Date formatting:** `SimpleDateFormat` (Java 11 — dùng `DateTimeFormatter` nếu có thể)
- **Transaction context:** Spring tự quản lý (không cần tự làm)

### 4.2 Pattern chuẩn

```java
public class TenantContextHolder {
    private static final ThreadLocal<String> CURRENT_TENANT = new ThreadLocal<>();

    public static void setTenantId(String tenantId) {
        CURRENT_TENANT.set(tenantId);
    }

    public static String getTenantId() {
        return CURRENT_TENANT.get();
    }

    public static void clear() {
        CURRENT_TENANT.remove();
    }
}
```

### 4.3 Cleanup — BẮT BUỘC

```java
// Pattern 1: Filter (khuyến nghị cho web request)
@Component
@Order(Ordered.HIGHEST_PRECEDENCE)  // chạy đầu tiên
public class TenantFilter extends OncePerRequestFilter {

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                     HttpServletResponse response,
                                     FilterChain filterChain)
            throws ServletException, IOException {
        try {
            String tenantId = request.getHeader("X-Tenant-Id");
            TenantContextHolder.setTenantId(tenantId);
            filterChain.doFilter(request, response);
        } finally {
            TenantContextHolder.clear();  // LUÔN clear, kể cả khi exception
        }
    }
}
```

### 4.4 ThreadLocal + Async — Propagation thủ công

```
⚠️ CRITICAL: ThreadLocal KHÔNG tự propagate sang thread mới.
@Async method chạy trên thread khác → ThreadLocal value = null.
```

```java
// GIẢI PHÁP: Truyền explicit qua parameter (khuyến nghị)
@Async("ioTaskExecutor")
public CompletableFuture<Void> processAsync(Long orderId, String tenantId) {
    // tenantId được truyền explicit, không phụ thuộc ThreadLocal
    TenantContextHolder.setTenantId(tenantId);
    try {
        // ... process
        return CompletableFuture.completedFuture(null);
    } finally {
        TenantContextHolder.clear();
    }
}

// GIẢI PHÁP: TaskDecorator propagate context tự động
public class ContextPropagatingTaskDecorator implements TaskDecorator {

    @Override
    public Runnable decorate(Runnable runnable) {
        // Capture context từ caller thread
        String tenantId = TenantContextHolder.getTenantId();
        Map<String, String> mdcContext = MDC.getCopyOfContextMap();

        return () -> {
            try {
                // Restore context trong worker thread
                TenantContextHolder.setTenantId(tenantId);
                if (mdcContext != null) MDC.setContextMap(mdcContext);
                runnable.run();
            } finally {
                TenantContextHolder.clear();
                MDC.clear();
            }
        };
    }
}

// Đăng ký decorator cho executor
@Bean("ioTaskExecutor")
public ThreadPoolTaskExecutor ioTaskExecutor() {
    ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
    // ... config ...
    executor.setTaskDecorator(new ContextPropagatingTaskDecorator());
    executor.initialize();
    return executor;
}
```

---

## 5. Volatile & Happens-Before

### 5.1 Khi nào cần volatile

```java
// Trường hợp 1: Flag dừng thread
private volatile boolean running = true;

public void run() {
    while (running) {  // đọc từ main memory, không cache
        processNextItem();
    }
}

public void stop() {
    running = false;  // ghi vào main memory, visible cho thread khác
}

// Trường hợp 2: Double-checked locking (Singleton)
public class ExpensiveResource {
    private static volatile ExpensiveResource instance;  // PHẢI volatile

    public static ExpensiveResource getInstance() {
        if (instance == null) {                    // check 1 (không lock)
            synchronized (ExpensiveResource.class) {
                if (instance == null) {            // check 2 (trong lock)
                    instance = new ExpensiveResource();
                }
            }
        }
        return instance;
    }
}

// KHUYẾN NGHỊ: Dùng Holder pattern thay double-checked locking
public class ExpensiveResource {
    private static class Holder {
        static final ExpensiveResource INSTANCE = new ExpensiveResource();
    }

    public static ExpensiveResource getInstance() {
        return Holder.INSTANCE;  // lazy init by JVM, thread-safe guaranteed
    }
}
```

### 5.2 Volatile KHÔNG đủ cho compound operation

```java
// ❌ SAI — volatile không giúp cho check-then-act
private volatile int counter = 0;
counter++;  // KHÔNG atomic: read → increment → write

// ✅ ĐÚNG — dùng AtomicInteger
private final AtomicInteger counter = new AtomicInteger(0);
counter.incrementAndGet();  // atomic
```

---

## 6. Deadlock Prevention

### 6.1 Nguyên nhân deadlock

```
Thread A: lock(resourceX) → chờ lock(resourceY)
Thread B: lock(resourceY) → chờ lock(resourceX)
→ Cả hai chờ nhau mãi mãi = DEADLOCK
```

### 6.2 Strategies phòng tránh

```java
// Strategy 1: Lock ordering — luôn lock theo thứ tự cố định
public void transfer(Account from, Account to, BigDecimal amount) {
    // Sắp xếp theo ID để đảm bảo ordering nhất quán
    Account first = from.getId() < to.getId() ? from : to;
    Account second = from.getId() < to.getId() ? to : from;

    synchronized (first) {
        synchronized (second) {
            from.debit(amount);
            to.credit(amount);
        }
    }
}

// Strategy 2: tryLock với timeout (xem section 3.3)

// Strategy 3: Tránh nested lock — refactor để chỉ cần 1 lock
// Nếu cần lock A rồi lock B → cân nhắc gộp A và B thành 1 aggregate
```

### 6.3 Detect deadlock

```bash
# Thread dump khi nghi ngờ deadlock
jcmd <pid> Thread.print
# Hoặc
jstack <pid>

# JFR event
java -XX:StartFlightRecording=settings=profile -jar app.jar
# Xem jdk.JavaMonitorDeadlock event
```

---

## 7. Race Condition Patterns phổ biến trong Spring

### 7.1 Check-then-act

```java
// ❌ NGUY HIỂM — race condition
@Service
public class InventoryService {
    public void reserveStock(Long productId, int quantity) {
        int available = stockRepository.getAvailableStock(productId);
        if (available >= quantity) {
            // Thread khác có thể đã trừ stock giữa check và act
            stockRepository.deductStock(productId, quantity);
        }
    }
}

// ✅ AN TOÀN — atomic operation ở DB level
@Service
public class InventoryService {
    @Transactional
    public boolean reserveStock(Long productId, int quantity) {
        // UPDATE stock SET available = available - :qty
        // WHERE product_id = :id AND available >= :qty
        int updated = stockRepository.deductStockIfAvailable(productId, quantity);
        return updated > 0;
    }
}
```

### 7.2 Lazy initialization trong singleton

```java
// ❌ NGUY HIỂM — race condition khi 2 thread gọi cùng lúc
@Service
public class ReportService {
    private ReportTemplate template;

    public Report generate(ReportData data) {
        if (template == null) {
            template = loadTemplate();  // 2 thread có thể load cùng lúc
        }
        return template.render(data);
    }
}

// ✅ AN TOÀN — dùng @PostConstruct hoặc eager init
@Service
public class ReportService {
    private final ReportTemplate template;

    @PostConstruct
    void init() {
        this.template = loadTemplate();  // chạy 1 lần khi startup
    }
}

// Hoặc: dùng Supplier memoize
@Service
public class ReportService {
    private final Supplier<ReportTemplate> templateSupplier =
        Suppliers.memoize(this::loadTemplate);  // Guava, thread-safe lazy init

    public Report generate(ReportData data) {
        return templateSupplier.get().render(data);
    }
}
```

---

## 8. SAFETY Checklist — Concurrency

### Bean Design
- [ ] Singleton bean KHÔNG có mutable instance field (trừ thread-safe types)
- [ ] Mọi dependency inject qua constructor, field là `final`
- [ ] Không dùng `@Scope("prototype")` trừ khi thực sự cần stateful bean

### Data Structures
- [ ] Shared collection dùng `Concurrent*` hoặc `CopyOnWrite*`
- [ ] Shared counter dùng `AtomicInteger/Long` hoặc `LongAdder`
- [ ] `ConcurrentHashMap` dùng `computeIfAbsent` thay vì check-then-put

### Locking
- [ ] Lock luôn release trong `finally` block
- [ ] Không nested lock, hoặc có lock ordering nhất quán
- [ ] Dùng `tryLock(timeout)` khi có risk deadlock
- [ ] Prefer lock-free (Atomic*, immutable) trước khi dùng explicit lock

### ThreadLocal
- [ ] `ThreadLocal.remove()` trong `finally` hoặc filter `afterCompletion`
- [ ] Async propagation qua `TaskDecorator` hoặc explicit parameter
- [ ] Không dùng `InheritableThreadLocal` với thread pool

### General
- [ ] Không có check-then-act pattern trên shared state
- [ ] `SimpleDateFormat` không shared — dùng `DateTimeFormatter`
- [ ] Lazy init trong singleton dùng `@PostConstruct` hoặc Holder pattern
- [ ] `volatile` cho flag field đọc/ghi từ nhiều thread