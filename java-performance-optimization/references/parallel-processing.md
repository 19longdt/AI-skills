# Parallel Processing — Chi tiết

Xử lý song song giúp tận dụng multi-core CPU nhưng đi kèm rủi ro nếu dùng sai.
Tài liệu này bao gồm parallel stream, batch processing, và fan-out pattern.

---

## 1. Parallel Stream

### 1.1 Decision Tree — Dùng hay không?

```
Task có phải CPU-bound? (tính toán, transform, không I/O)
├── Không → ❌ KHÔNG dùng parallel stream. Dùng CompletableFuture + ioExecutor
└── Có → Dataset >= 10,000 elements?
    ├── Không → ❌ KHÔNG dùng (overhead > benefit)
    └── Có → Data source splitable? (ArrayList, array)
        ├── Không (LinkedList, Stream.iterate) → ❌ KHÔNG dùng (split tốn O(n))
        └── Có → Operation stateless? (không mutate shared state)
            ├── Không → ❌ KHÔNG dùng (race condition)
            └── Có → ✅ Dùng parallel stream
```

### 1.2 Good Use Cases

```java
// ✅ CPU-bound transform trên large dataset
List<ReportRow> rows = rawData.parallelStream()       // 50,000 records
    .map(this::calculateComplexMetrics)                // CPU-intensive
    .filter(row -> row.getValue() > threshold)
    .collect(Collectors.toList());

// ✅ Aggregation trên large dataset
BigDecimal total = transactions.parallelStream()       // 100,000 records
    .map(Transaction::getAmount)
    .reduce(BigDecimal.ZERO, BigDecimal::add);

// ✅ Stateless transformation
List<CompressedImage> compressed = images.parallelStream()  // 5,000 images
    .map(img -> imageProcessor.compress(img, quality))       // CPU-intensive
    .collect(Collectors.toList());
```

### 1.3 Bad Use Cases — TRÁNH

```java
// ❌ I/O-bound — block ForkJoinPool.commonPool
List<Response> responses = urls.parallelStream()
    .map(url -> httpClient.get(url))            // BLOCKING I/O
    .collect(Collectors.toList());
// → Dùng CompletableFuture + ioExecutor thay thế

// ❌ Small dataset — overhead > benefit
List<String> names = users.parallelStream()     // 50 users
    .map(User::getName)
    .collect(Collectors.toList());
// → Dùng sequential stream

// ❌ Mutate shared state — race condition
List<String> results = new ArrayList<>();       // KHÔNG thread-safe!
orders.parallelStream().forEach(order -> {
    results.add(order.getCode());               // BUG!
});

// ❌ Ordered operation cần thứ tự
List<LogEntry> sorted = logs.parallelStream()
    .sorted(Comparator.comparing(LogEntry::getTimestamp))  // sort song song không hiệu quả
    .collect(Collectors.toList());

// ❌ LinkedList source — split tốn O(n)
LinkedList<Item> items = new LinkedList<>(...);
items.parallelStream()...;                      // poor parallelism
// → Convert sang ArrayList trước nếu cần parallel
```

### 1.4 SAFETY — Parallel Stream

```java
// ⚠️ Rule 1: KHÔNG mutate shared state
// SAI
Map<String, List<Order>> grouped = new HashMap<>();
orders.parallelStream().forEach(order -> {
    grouped.computeIfAbsent(order.getStatus(), k -> new ArrayList<>())
        .add(order);  // BUG: HashMap + ArrayList không thread-safe
});

// ĐÚNG — dùng Collector
Map<String, List<Order>> grouped = orders.parallelStream()
    .collect(Collectors.groupingBy(Order::getStatus));

// ⚠️ Rule 2: KHÔNG dùng forEach cho side effect phức tạp
// SAI
orders.parallelStream().forEach(order -> {
    orderRepository.save(order);    // side effect + có thể blocking I/O
    counter++;                      // race condition
});

// ĐÚNG — collect rồi batch save
List<Order> processed = orders.parallelStream()
    .map(this::processOrder)        // pure transform
    .collect(Collectors.toList());
orderRepository.saveAll(processed); // batch save, sequential

// ⚠️ Rule 3: Cẩn thận với reduce identity
// SAI — identity bị share giữa threads
BigDecimal total = orders.parallelStream()
    .map(Order::getAmount)
    .reduce(someExistingAmount, BigDecimal::add);  // sai nếu someExistingAmount != identity

// ĐÚNG
BigDecimal total = orders.parallelStream()
    .map(Order::getAmount)
    .reduce(BigDecimal.ZERO, BigDecimal::add);     // ZERO là true identity
```

### 1.5 Custom ForkJoinPool — Isolate từ common pool

```java
/**
 * Dùng custom ForkJoinPool khi:
 * 1. Parallel stream chạy trong servlet context (tránh ảnh hưởng common pool)
 * 2. Cần kiểm soát parallelism riêng
 * 3. Task có thể chạy lâu
 */
public class ParallelProcessingHelper {

    /**
     * Chạy parallel stream trên custom ForkJoinPool.
     * QUAN TRỌNG: Pool được tạo và shutdown mỗi lần gọi.
     * Nếu gọi thường xuyên, cân nhắc tạo pool dùng chung (managed bean).
     */
    public static <T> List<T> parallelProcess(List<T> items,
                                               Function<T, T> processor,
                                               int parallelism) {
        ForkJoinPool pool = new ForkJoinPool(parallelism);
        try {
            return pool.submit(() ->
                items.parallelStream()
                    .map(processor)
                    .collect(Collectors.toList())
            ).get();
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            throw new SystemException("PARALLEL_INTERRUPTED", "Parallel processing interrupted", e);
        } catch (ExecutionException e) {
            throw new SystemException("PARALLEL_FAILED", "Parallel processing failed", e.getCause());
        } finally {
            pool.shutdown();
        }
    }
}

// Managed pool (dùng chung, lifecycle managed by Spring)
@Configuration
public class ParallelConfig {

    @Bean(destroyMethod = "shutdown")
    public ForkJoinPool cpuParallelPool() {
        int parallelism = Runtime.getRuntime().availableProcessors();
        return new ForkJoinPool(parallelism);
    }
}

@Service
public class ReportService {
    private final ForkJoinPool cpuParallelPool;

    public List<ReportRow> generateReport(List<RawData> data) {
        try {
            return cpuParallelPool.submit(() ->
                data.parallelStream()
                    .map(this::calculateMetrics)
                    .collect(Collectors.toList())
            ).get(30, TimeUnit.SECONDS);  // timeout!
        } catch (TimeoutException e) {
            throw new SystemException("REPORT_TIMEOUT", "Report generation timed out", e);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            throw new SystemException("REPORT_INTERRUPTED", "Report generation interrupted", e);
        } catch (ExecutionException e) {
            throw new SystemException("REPORT_FAILED", "Report generation failed", e.getCause());
        }
    }
}
```

---

## 2. Batch/Chunk Processing

### 2.1 Chia list thành chunks

```java
/**
 * Partition list thành chunks có size bằng nhau.
 * Dùng Guava Lists.partition hoặc tự implement.
 */
public static <T> List<List<T>> partition(List<T> list, int chunkSize) {
    List<List<T>> partitions = new ArrayList<>();
    for (int i = 0; i < list.size(); i += chunkSize) {
        partitions.add(list.subList(i, Math.min(i + chunkSize, list.size())));
    }
    return partitions;
}
```

### 2.2 Pattern: Parallel Chunk Processing

```java
/**
 * Xử lý list lớn song song theo chunks.
 * Mỗi chunk chạy trên 1 thread, các item trong chunk xử lý tuần tự.
 *
 * Use case: Import 100K records, mỗi chunk 1000 records.
 */
public <T, R> List<R> processChunksInParallel(List<T> items,
                                               int chunkSize,
                                               Function<List<T>, List<R>> chunkProcessor,
                                               Executor executor) {
    List<List<T>> chunks = partition(items, chunkSize);

    List<CompletableFuture<List<R>>> futures = chunks.stream()
        .map(chunk -> CompletableFuture.supplyAsync(
            () -> chunkProcessor.apply(chunk), executor))
        .collect(Collectors.toList());

    return futures.stream()
        .map(CompletableFuture::join)
        .flatMap(Collection::stream)
        .collect(Collectors.toList());
}

// Sử dụng
List<ImportResult> results = processChunksInParallel(
    records,
    1000,                       // 1000 records per chunk
    chunk -> chunk.stream()
        .map(this::importRecord)
        .collect(Collectors.toList()),
    ioExecutor                  // I/O-bound → dùng ioExecutor
);
```

### 2.3 Pattern: Parallel Chunk với Progress Tracking

```java
public <T> void processWithProgress(List<T> items,
                                     int chunkSize,
                                     Consumer<T> processor,
                                     Executor executor) {
    List<List<T>> chunks = partition(items, chunkSize);
    AtomicInteger completedChunks = new AtomicInteger(0);
    int totalChunks = chunks.size();

    List<CompletableFuture<Void>> futures = chunks.stream()
        .map(chunk -> CompletableFuture.runAsync(() -> {
            chunk.forEach(processor);
            int done = completedChunks.incrementAndGet();
            log.info("Progress: {}/{} chunks completed ({}%)",
                done, totalChunks, done * 100 / totalChunks);
        }, executor))
        .collect(Collectors.toList());

    CompletableFuture.allOf(futures.toArray(new CompletableFuture[0])).join();
    log.info("All {} chunks completed", totalChunks);
}
```

### 2.4 Pattern: Parallel Chunk với Error Collection

```java
/**
 * Xử lý song song, collect errors thay vì fail-fast.
 * Hữu ích cho batch import: vẫn xử lý các record hợp lệ,
 * report lỗi cho các record lỗi.
 */
public <T> BatchResult<T> processWithErrorCollection(List<T> items,
                                                      int chunkSize,
                                                      Function<T, T> processor,
                                                      Executor executor) {
    List<T> successes = new CopyOnWriteArrayList<>();
    List<BatchError<T>> errors = new CopyOnWriteArrayList<>();

    List<List<T>> chunks = partition(items, chunkSize);
    List<CompletableFuture<Void>> futures = chunks.stream()
        .map(chunk -> CompletableFuture.runAsync(() -> {
            for (T item : chunk) {
                try {
                    successes.add(processor.apply(item));
                } catch (Exception e) {
                    errors.add(new BatchError<>(item, e.getMessage()));
                }
            }
        }, executor))
        .collect(Collectors.toList());

    CompletableFuture.allOf(futures.toArray(new CompletableFuture[0])).join();

    log.info("Batch complete: {} success, {} errors", successes.size(), errors.size());
    return new BatchResult<>(successes, errors);
}
```

---

## 3. Fan-out/Fan-in Pattern với CompletableFuture

### 3.1 Fan-out cố định (biết trước số call)

```java
// Xem chi tiết tại async-patterns.md section 2.3
```

### 3.2 Fan-out động (N calls, N không cố định)

```java
/**
 * Gọi N service song song, N được xác định runtime.
 * Ví dụ: enrichment từ N data source khác nhau.
 */
public List<EnrichmentResult> enrichFromMultipleSources(Long entityId,
                                                         List<EnrichmentSource> sources) {
    List<CompletableFuture<EnrichmentResult>> futures = sources.stream()
        .map(source -> CompletableFuture
            .supplyAsync(() -> source.enrich(entityId), ioExecutor)
            .completeOnTimeout(EnrichmentResult.empty(source.getName()),
                2, TimeUnit.SECONDS)
            .exceptionally(ex -> {
                log.warn("Enrichment from {} failed: {}", source.getName(), ex.getMessage());
                return EnrichmentResult.empty(source.getName());
            }))
        .collect(Collectors.toList());

    CompletableFuture.allOf(futures.toArray(new CompletableFuture[0])).join();

    return futures.stream()
        .map(CompletableFuture::join)
        .collect(Collectors.toList());
}
```

### 3.3 Fan-out với Early Return (first success)

```java
/**
 * Gọi N source song song, trả về kết quả đầu tiên thành công.
 * Hữu ích cho fallback pattern: primary → secondary → tertiary.
 */
public <T> T firstSuccessful(List<Supplier<T>> tasks, Executor executor) {
    List<CompletableFuture<T>> futures = tasks.stream()
        .map(task -> CompletableFuture.supplyAsync(task, executor))
        .collect(Collectors.toList());

    CompletableFuture<Object> anySuccess = CompletableFuture.anyOf(
        futures.toArray(new CompletableFuture[0]));

    try {
        @SuppressWarnings("unchecked")
        T result = (T) anySuccess.get(5, TimeUnit.SECONDS);
        // Cancel remaining futures
        futures.forEach(f -> f.cancel(true));
        return result;
    } catch (TimeoutException | ExecutionException | InterruptedException e) {
        if (e instanceof InterruptedException) Thread.currentThread().interrupt();
        throw new SystemException("ALL_SOURCES_FAILED", "All sources failed or timed out", e);
    }
}
```

---

## 4. Sizing Guidelines

### 4.1 Parallelism Level

| Workload | Parallelism | Lý do |
|---|---|---|
| CPU-bound (tính toán) | `N_cpu + 1` | Thêm thread không giúp, context switch tốn |
| I/O-bound (API call) | `N_cpu × (1 + W/C)` | Thread chờ I/O, cần nhiều thread |
| Mixed | Tách 2 pool riêng | Tránh CPU-bound bị starve bởi I/O-bound |

### 4.2 Chunk Size

```
Chunk size phụ thuộc:
- Memory: mỗi chunk load vào memory → chunk quá lớn = OOM
- Latency: chunk nhỏ = nhiều overhead scheduling
- Transaction: mỗi chunk 1 transaction → chunk quá lớn = long transaction

Guideline:
- In-memory transform: 1,000 - 10,000 items/chunk
- DB batch insert: 500 - 2,000 items/chunk (phụ thuộc row size)
- External API call: 10 - 50 items/chunk (phụ thuộc rate limit)
```

---

## 5. SAFETY Checklist — Parallel Processing

### Parallel Stream
- [ ] Chỉ dùng cho CPU-bound, stateless, large dataset (> 10K)
- [ ] Data source splitable (ArrayList, array — không LinkedList)
- [ ] KHÔNG mutate shared state — dùng Collector
- [ ] KHÔNG dùng trong servlet thread mà không có custom ForkJoinPool
- [ ] Custom ForkJoinPool có `shutdown()` trong finally hoặc managed by Spring

### Batch Processing
- [ ] Chunk size phù hợp (memory, transaction, rate limit)
- [ ] Error handling: fail-fast hay collect-errors?
- [ ] Progress tracking cho long-running batch
- [ ] Timeout cho toàn bộ batch operation
- [ ] Idempotent processor (safe to retry individual chunks)

### Fan-out
- [ ] Mỗi call có timeout riêng (`completeOnTimeout`)
- [ ] Tổng fan-out có timeout (`allOf().get(timeout)`)
- [ ] Fallback value cho non-critical call
- [ ] Cancel remaining futures khi early-return