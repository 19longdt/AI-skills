# Memory & GC Tuning — Chi tiết

---

## 1. JVM Memory Model

### 1.1 Memory Areas

```
┌─────────────────────────────────────────────┐
│                 JVM Process                  │
│                                             │
│  ┌─────────────────────────────────┐        │
│  │          Heap (managed by GC)    │        │
│  │  ┌───────────┬────────────────┐ │        │
│  │  │ Young Gen │   Old Gen      │ │        │
│  │  │ Eden+S0+S1│                │ │        │
│  │  └───────────┴────────────────┘ │        │
│  └─────────────────────────────────┘        │
│                                             │
│  ┌──────────────┐ ┌──────────────────┐      │
│  │  Metaspace   │ │ Thread Stacks    │      │
│  │ (class meta) │ │ (N × ~1MB)       │      │
│  └──────────────┘ └──────────────────┘      │
│                                             │
│  ┌──────────────┐ ┌──────────────────┐      │
│  │ Code Cache   │ │ Direct Memory    │      │
│  │ (JIT compiled)│ │ (NIO buffers)   │      │
│  └──────────────┘ └──────────────────┘      │
└─────────────────────────────────────────────┘
```

### 1.2 Memory Sizing

| Area | Flag | Guideline |
|---|---|---|
| Heap | `-Xms`, `-Xmx` hoặc `MaxRAMPercentage` | 60-75% container memory |
| Metaspace | `-XX:MaxMetaspaceSize` | 256MB (default unlimited — nguy hiểm) |
| Thread stack | `-Xss` | 512KB-1MB per thread (default 1MB) |
| Direct memory | `-XX:MaxDirectMemorySize` | = Xmx nếu dùng NIO nhiều |

---

## 2. Heap Sizing

### 2.1 Container-Aware Configuration (Khuyến nghị)

```bash
# Java 11+ tự detect container memory limit
java -XX:+UseContainerSupport \
     -XX:MaxRAMPercentage=75.0 \
     -XX:InitialRAMPercentage=50.0 \
     -XX:MinRAMPercentage=50.0 \
     -jar app.jar

# Giải thích:
# MaxRAMPercentage=75% → container 2GB → heap max ~1.5GB
# Còn 25% = 512MB cho: metaspace, thread stack, native memory, OS
```

**Tại sao KHÔNG dùng `-Xmx` cố định trong container:**
- Container memory có thể thay đổi khi scale
- Hardcoded `-Xmx` không adapt theo container limit
- Risk: `-Xmx` > container memory → OOM Kill bởi OS

### 2.2 Khi nào dùng `-Xmx` cố định

```bash
# Bare metal / VM — biết chính xác memory available
java -Xms2g -Xmx2g -jar app.jar

# Xms = Xmx: tránh heap resize overhead (khuyến nghị cho production)
```

### 2.3 Sizing Guideline

```
Container Memory | Heap (75%) | Non-heap reserve
512MB            | 384MB      | 128MB — chỉ cho service rất nhẹ
1GB              | 768MB      | 256MB — service nhỏ, ít dependency
2GB              | 1.5GB      | 512MB — service trung bình
4GB              | 3GB        | 1GB   — service lớn, nhiều thread
8GB              | 6GB        | 2GB   — service heavy processing
```

---

## 3. Garbage Collection

### 3.1 G1GC (Default Java 11) — Khuyến nghị cho đa số service

```bash
-XX:+UseG1GC                          # default Java 11+
-XX:MaxGCPauseMillis=200              # target pause (ms), default 200
-XX:G1HeapRegionSize=4m               # region size, auto-tuned nếu không set
-XX:+ParallelRefProcEnabled           # parallel reference processing
-XX:InitiatingHeapOccupancyPercent=45 # trigger concurrent cycle (default 45%)
```

**Khi nào tune G1GC:**
- GC pause > SLA requirement → giảm `MaxGCPauseMillis`
- Frequent Full GC → tăng heap hoặc giảm allocation rate
- Mixed GC không kịp clean old gen → giảm `InitiatingHeapOccupancyPercent`

### 3.2 ZGC [Java 21 Optional] — Ultra-low latency

```bash
# Java 21: ZGC generational (production-ready)
-XX:+UseZGC
-XX:+ZGenerational                    # Java 21: generational ZGC

# GC pause < 1ms ở mọi heap size
# Trade-off: dùng nhiều CPU hơn, throughput thấp hơn G1GC ~5-10%
```

**Khi nào chọn ZGC:** Latency-sensitive service (p99 < 10ms), heap > 4GB.

### 3.3 GC Logging

```bash
# Java 11+ unified logging
-Xlog:gc*:file=/var/log/gc.log:time,uptime,level,tags:filecount=5,filesize=20m

# Giải thích format:
# gc*         — log tất cả GC events
# file=...    — output ra file
# time,uptime — timestamp format
# filecount=5 — rotate 5 files
# filesize=20m — mỗi file 20MB
```

**Key GC metrics cần monitor:**
| Metric | Healthy range | Action nếu ngoài range |
|---|---|---|
| GC pause time | < 200ms (G1) | Tune MaxGCPauseMillis hoặc giảm allocation |
| GC frequency | < 1/s young GC | Tăng young gen hoặc giảm allocation |
| Full GC | 0 trong operation bình thường | Tăng heap, check memory leak |
| Heap after GC | < 70% max heap | Nếu > 70% → tăng heap hoặc check leak |

---

## 4. Memory Leak Detection & Prevention

### 4.1 Patterns phổ biến

#### Pattern 1: Static Collection tăng không giới hạn

```java
// ❌ MEMORY LEAK
public class AuditLogger {
    private static final List<AuditEntry> auditLog = new ArrayList<>();  // tăng mãi!

    public static void log(AuditEntry entry) {
        auditLog.add(entry);  // KHÔNG BAO GIỜ xóa
    }
}

// ✅ FIX: Dùng bounded cache hoặc external storage
public class AuditLogger {
    // Caffeine cache có eviction
    private static final Cache<Long, AuditEntry> recentAudit = Caffeine.newBuilder()
        .maximumSize(10_000)
        .expireAfterWrite(Duration.ofHours(1))
        .build();

    // Hoặc: ghi ra DB/file, không giữ in-memory
}
```

#### Pattern 2: ThreadLocal không cleanup

```java
// Xem chi tiết tại concurrency-safety.md section 4
```

#### Pattern 3: Event Listener tích lũy

```java
// ❌ MEMORY LEAK — register mỗi request, không unregister
@RestController
public class WebSocketController {

    @Autowired
    private EventBus eventBus;

    @GetMapping("/subscribe")
    public void subscribe() {
        eventBus.register(new OrderEventHandler());  // mỗi request tạo mới, không unregister
    }
}

// ✅ FIX: Lifecycle management
@Component
public class OrderEventHandler {
    @Autowired private EventBus eventBus;

    @PostConstruct
    public void init() { eventBus.register(this); }

    @PreDestroy
    public void cleanup() { eventBus.unregister(this); }
}
```

#### Pattern 4: Unclosed Resources

```java
// ❌ MEMORY LEAK — stream không close
public List<Order> findLargeOrders() {
    Stream<Order> stream = orderRepository.streamAll();  // JPA stream
    return stream.filter(o -> o.getAmount().compareTo(threshold) > 0)
        .collect(Collectors.toList());
    // stream không close → DB cursor + memory leak
}

// ✅ FIX: try-with-resources
public List<Order> findLargeOrders() {
    try (Stream<Order> stream = orderRepository.streamAll()) {
        return stream.filter(o -> o.getAmount().compareTo(threshold) > 0)
            .collect(Collectors.toList());
    }
}
```

#### Pattern 5: Large Object trong HTTP Session

```java
// ❌ MEMORY LEAK — session giữ large object
@GetMapping("/report")
public String generateReport(HttpSession session) {
    ReportData data = reportService.generateFullReport();  // 50MB object
    session.setAttribute("lastReport", data);               // giữ đến session timeout
    return "report";
}

// ✅ FIX: chỉ lưu ID, lazy load khi cần
@GetMapping("/report")
public String generateReport(HttpSession session) {
    String reportId = reportService.generateAndStore();     // lưu ra storage
    session.setAttribute("lastReportId", reportId);         // chỉ lưu ID (vài bytes)
    return "report";
}
```

### 4.2 Detection Workflow

```
Step 1: Monitor heap usage trend
  → Heap after GC tăng dần theo thời gian = memory leak

Step 2: Capture heap dump
  jcmd <pid> GC.heap_dump /tmp/heap.hprof
  # Hoặc tự động khi OOM:
  -XX:+HeapDumpOnOutOfMemoryError
  -XX:HeapDumpPath=/tmp/heapdump.hprof

Step 3: Analyze với Eclipse MAT
  → Leak Suspects Report → tìm dominator tree
  → Xem object nào giữ nhiều memory nhất

Step 4: Fix root cause

Step 5: Verify — heap after GC stable sau fix
```

---

## 5. Object Allocation Optimization

### 5.1 Giảm allocation trong hot path

```java
// ❌ Tạo object mỗi lần gọi (hot path)
public String formatPrice(BigDecimal price) {
    NumberFormat formatter = NumberFormat.getCurrencyInstance();  // tạo mới mỗi lần
    return formatter.format(price);
}

// ✅ Reuse (thread-safe formatter)
private static final DecimalFormat PRICE_FORMAT =
    (DecimalFormat) NumberFormat.getCurrencyInstance();
// Lưu ý: DecimalFormat KHÔNG thread-safe → dùng ThreadLocal nếu cần
// Hoặc tốt hơn: dùng String.format hoặc library thread-safe
```

### 5.2 Tránh autoboxing trong hot path

```java
// ❌ Autoboxing tạo object mỗi lần
public long sumAmounts(List<Transaction> transactions) {
    Long sum = 0L;  // Long (boxed)
    for (Transaction t : transactions) {
        sum += t.getAmount();  // unbox + add + box mỗi iteration
    }
    return sum;
}

// ✅ Dùng primitive
public long sumAmounts(List<Transaction> transactions) {
    long sum = 0L;  // primitive
    for (Transaction t : transactions) {
        sum += t.getAmount();
    }
    return sum;
}

// Hoặc: stream với mapToLong
public long sumAmounts(List<Transaction> transactions) {
    return transactions.stream()
        .mapToLong(Transaction::getAmount)  // LongStream, primitive
        .sum();
}
```

### 5.3 StringBuilder cho string concatenation trong loop

```java
// ❌ String concatenation trong loop
public String buildReport(List<ReportRow> rows) {
    String result = "";
    for (ReportRow row : rows) {
        result += row.toString() + "\n";  // tạo String mới mỗi iteration
    }
    return result;
}

// ✅ StringBuilder
public String buildReport(List<ReportRow> rows) {
    StringBuilder sb = new StringBuilder(rows.size() * 100);  // estimate capacity
    for (ReportRow row : rows) {
        sb.append(row.toString()).append('\n');
    }
    return sb.toString();
}
```

---

## 6. Profiling Tools

### 6.1 Java Flight Recorder (JFR) — Production-safe

```bash
# Start recording khi launch
java -XX:StartFlightRecording=duration=60s,filename=app.jfr -jar app.jar

# Start recording on running JVM
jcmd <pid> JFR.start duration=60s filename=app.jfr

# Continuous recording (production)
java -XX:StartFlightRecording=disk=true,maxage=24h,maxsize=1g,dumponexit=true,filename=app.jfr -jar app.jar

# Dump current recording
jcmd <pid> JFR.dump filename=snapshot.jfr
```

**JFR Events hữu ích:**
| Event | Phát hiện |
|---|---|
| `jdk.ObjectAllocationSample` | Hot allocation sites |
| `jdk.GCHeapSummary` | Heap usage after GC |
| `jdk.GCPhasePause` | GC pause duration |
| `jdk.CPULoad` | CPU usage |
| `jdk.ThreadPark` | Thread contention |
| `jdk.JavaMonitorWait` | Lock contention |
| `jdk.FileRead` / `jdk.FileWrite` | I/O bottleneck |
| `jdk.SocketRead` / `jdk.SocketWrite` | Network I/O |

### 6.2 jcmd — Diagnostic commands

```bash
# List running Java processes
jcmd -l

# Thread dump
jcmd <pid> Thread.print

# Heap dump
jcmd <pid> GC.heap_dump /tmp/heap.hprof

# Class histogram (top memory consumers)
jcmd <pid> GC.class_histogram | head -30

# VM flags
jcmd <pid> VM.flags

# Force GC (diagnostic only, KHÔNG dùng production thường xuyên)
jcmd <pid> GC.run
```

### 6.3 Micrometer + Actuator — Runtime metrics

```yaml
# application.yml
management:
  endpoints:
    web:
      exposure:
        include: health,metrics,prometheus
  metrics:
    tags:
      application: ${spring.application.name}
```

**Key metrics cần monitor:**
```
jvm.memory.used{area="heap"}          — current heap usage
jvm.memory.max{area="heap"}           — max heap
jvm.gc.pause{cause="*"}              — GC pause time
jvm.gc.memory.promoted                — bytes promoted to old gen
jvm.threads.live                      — current thread count
jvm.threads.peak                      — peak thread count
jvm.buffer.memory.used{id="direct"}   — direct buffer usage
```

---

## 7. SAFETY Checklist — Memory & GC

### Sizing
- [ ] Container dùng `MaxRAMPercentage` (không `-Xmx` cố định)
- [ ] `MaxMetaspaceSize` set (default unlimited → nguy hiểm)
- [ ] `Xms = Xmx` cho production (tránh resize overhead)
- [ ] Reserve 25% container memory cho non-heap

### Leak Prevention
- [ ] Không có static collection tăng vô hạn
- [ ] ThreadLocal cleanup trong finally
- [ ] Event listener có unregister (`@PreDestroy`)
- [ ] Stream/Connection/Resource đóng trong try-with-resources
- [ ] HTTP session không giữ large object

### Monitoring
- [ ] `HeapDumpOnOutOfMemoryError` bật
- [ ] GC log bật với rotation
- [ ] JFR continuous recording cho production
- [ ] Micrometer JVM metrics expose cho monitoring
- [ ] Alert khi heap after GC > 70% hoặc Full GC xảy ra