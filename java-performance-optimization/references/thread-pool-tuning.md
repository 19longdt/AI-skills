# Thread Pool & Executor Tuning — Chi tiết

## 1. Tomcat Thread Pool

Tomcat xử lý mỗi HTTP request trên một thread. Thread pool này quyết định bao nhiêu
request có thể xử lý đồng thời.

### 1.1 Cấu hình

```yaml
server:
  tomcat:
    threads:
      max: 200          # max worker threads (default 200)
      min-spare: 10     # min idle threads (default 10)
    max-connections: 8192  # max TCP connections (default 8192)
    accept-count: 100      # queue khi max-connections đầy (default 100)
    connection-timeout: 20000  # ms (default 20s)
```

### 1.2 Sizing Guidelines

```
Mục tiêu: max threads ≈ concurrent request peak × (1 + buffer 20%)

Ví dụ: peak 150 concurrent requests → max = 180
```

**Dấu hiệu cần tăng max threads:**
- Response time tăng đột ngột khi load tăng
- Tomcat thread pool utilization > 80% (monitor qua actuator/micrometer)
- Request bị reject (HTTP 503)

**Dấu hiệu max threads quá cao:**
- Context switching overhead tăng (CPU sys% cao)
- Memory usage cao (mỗi thread ~1MB stack)
- Throughput không tăng dù thêm thread

### 1.3 Monitoring

```java
// Expose thread pool metrics qua Micrometer (Spring Boot Actuator)
// Tự động có khi dùng spring-boot-starter-actuator
// Metrics: tomcat.threads.current, tomcat.threads.busy, tomcat.threads.config.max
```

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

---

## 2. @Async Executor — Custom ThreadPoolTaskExecutor

### 2.1 Tại sao PHẢI custom executor

Spring Boot default cho `@Async` là `SimpleAsyncTaskExecutor`:
- **Không có thread pool** — tạo thread MỚI cho mỗi task
- **Không giới hạn** — có thể tạo hàng nghìn thread → OOM
- **Không có queue** — không có backpressure mechanism

→ **BẮT BUỘC** tạo custom `ThreadPoolTaskExecutor`.

### 2.2 Cấu hình chi tiết

```java
@Configuration
@EnableAsync
public class AsyncConfig implements AsyncConfigurer {

    /**
     * Executor cho I/O-bound task: gọi external API, đọc file, gửi email.
     * Pool lớn vì thread chủ yếu chờ I/O, không chiếm CPU.
     */
    @Bean("ioTaskExecutor")
    public ThreadPoolTaskExecutor ioTaskExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(10);       // thread luôn sẵn sàng
        executor.setMaxPoolSize(50);        // tối đa khi queue đầy
        executor.setQueueCapacity(100);     // queue chờ khi core pool đầy
        executor.setKeepAliveSeconds(60);   // thu hồi thread idle > 60s
        executor.setThreadNamePrefix("io-task-");
        executor.setRejectedExecutionHandler(new ThreadPoolExecutor.CallerRunsPolicy());
        executor.setWaitForTasksToCompleteOnShutdown(true);
        executor.setAwaitTerminationSeconds(30);
        executor.initialize();
        return executor;
    }

    /**
     * Executor cho CPU-bound task: tính toán, transform, encryption.
     * Pool nhỏ = CPU cores + 1 vì thêm thread không giúp gì.
     */
    @Bean("cpuTaskExecutor")
    public ThreadPoolTaskExecutor cpuTaskExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        int cpuCores = Runtime.getRuntime().availableProcessors();
        executor.setCorePoolSize(cpuCores + 1);
        executor.setMaxPoolSize(cpuCores + 1);   // không cần lớn hơn
        executor.setQueueCapacity(50);
        executor.setThreadNamePrefix("cpu-task-");
        executor.setRejectedExecutionHandler(new ThreadPoolExecutor.CallerRunsPolicy());
        executor.setWaitForTasksToCompleteOnShutdown(true);
        executor.setAwaitTerminationSeconds(30);
        executor.initialize();
        return executor;
    }

    /**
     * Default executor cho @Async không chỉ định tên.
     * Dùng ioTaskExecutor làm default vì đa số async task là I/O-bound.
     */
    @Override
    public Executor getAsyncExecutor() {
        return ioTaskExecutor();
    }

    /**
     * Handler cho exception trong @Async method trả void.
     * QUAN TRỌNG: Không cấu hình → exception bị nuốt im lặng.
     */
    @Override
    public AsyncUncaughtExceptionHandler getAsyncUncaughtExceptionHandler() {
        return (throwable, method, params) -> {
            log.error("Async method {} threw exception: {}",
                method.getName(), throwable.getMessage(), throwable);
        };
    }
}
```

### 2.3 ThreadPoolTaskExecutor — Hành vi queue và maxPoolSize

```
Luồng hoạt động khi submit task:
1. Nếu active threads < corePoolSize → tạo thread mới
2. Nếu active threads >= corePoolSize → đưa vào queue
3. Nếu queue đầy VÀ active threads < maxPoolSize → tạo thread mới
4. Nếu queue đầy VÀ active threads >= maxPoolSize → rejection policy
```

**Lưu ý quan trọng:** `maxPoolSize` chỉ có tác dụng khi queue đầy.
Nếu `queueCapacity = Integer.MAX_VALUE` (unbounded) thì `maxPoolSize` vô nghĩa.

### 2.4 Rejection Policies

| Policy | Hành vi | Khi nào dùng |
|---|---|---|
| `CallerRunsPolicy` | Caller thread chạy task | **Khuyến nghị** — tạo backpressure tự nhiên |
| `AbortPolicy` | Throw `RejectedExecutionException` | Khi cần fail-fast |
| `DiscardPolicy` | Bỏ task im lặng | **TRÁNH** — mất task không log |
| `DiscardOldestPolicy` | Bỏ task cũ nhất trong queue | Khi task mới quan trọng hơn cũ |

### 2.5 Graceful Shutdown

```java
executor.setWaitForTasksToCompleteOnShutdown(true);  // đợi task hoàn thành
executor.setAwaitTerminationSeconds(30);               // timeout 30s rồi force shutdown
```

Không cấu hình → shutdown application sẽ kill task đang chạy → data inconsistency.

---

## 3. @Scheduled Thread Pool

### 3.1 Vấn đề default

Spring Boot default `@Scheduled` chạy trên **1 thread duy nhất**.
Nếu task A chạy lâu → task B bị block, không chạy đúng schedule.

### 3.2 Cấu hình đúng

```java
@Configuration
@EnableScheduling
public class SchedulerConfig implements SchedulingConfigurer {

    @Override
    public void configureTasks(ScheduledTaskRegistrar taskRegistrar) {
        ThreadPoolTaskScheduler scheduler = new ThreadPoolTaskScheduler();
        scheduler.setPoolSize(5);  // đủ cho số scheduled task đồng thời
        scheduler.setThreadNamePrefix("scheduler-");
        scheduler.setErrorHandler(t ->
            log.error("Scheduled task error: {}", t.getMessage(), t));
        scheduler.setWaitForTasksToCompleteOnShutdown(true);
        scheduler.setAwaitTerminationSeconds(30);
        scheduler.initialize();
        taskRegistrar.setTaskScheduler(scheduler);
    }
}
```

### 3.3 Quy tắc @Scheduled

- Pool size >= số task CÓ THỂ chạy đồng thời (không phải tổng số task)
- LUÔN set `ErrorHandler` — default sẽ nuốt exception
- Task nên có timeout/guard để tránh block thread mãi mãi
- Log thời gian chạy mỗi task để detect task chậm dần

```java
@Scheduled(fixedDelay = 60000)  // chạy 60s SAU KHI task trước hoàn thành
public void cleanupExpiredSessions() {
    long start = System.currentTimeMillis();
    try {
        sessionService.cleanupExpired();
    } finally {
        log.info("Session cleanup completed in {}ms", System.currentTimeMillis() - start);
    }
}
```

---

## 4. ForkJoinPool.commonPool — Parallel Stream & CompletableFuture

### 4.1 Đặc điểm

- Shared giữa TOÀN BỘ application (parallel stream, CompletableFuture không chỉ định executor)
- Size default = `Runtime.getRuntime().availableProcessors() - 1`
- Work-stealing algorithm — thread idle lấy task từ thread bận

### 4.2 Vấn đề

```java
// NGUY HIỂM — parallel stream block common pool bằng I/O
orders.parallelStream()
    .map(order -> externalApi.getDetails(order.getId()))  // I/O blocking
    .collect(Collectors.toList());
// → Block common pool → ảnh hưởng tất cả CompletableFuture khác trong app
```

### 4.3 Giải pháp: Custom ForkJoinPool

```java
// Isolate parallel stream khỏi common pool
ForkJoinPool customPool = new ForkJoinPool(
    4,                                    // parallelism
    ForkJoinPool.defaultForkJoinWorkerThreadFactory,
    null,                                 // UncaughtExceptionHandler
    false                                 // asyncMode
);

try {
    List<Result> results = customPool.submit(() ->
        items.parallelStream()
            .map(this::cpuIntensiveTransform)
            .collect(Collectors.toList())
    ).get();
} catch (InterruptedException | ExecutionException e) {
    Thread.currentThread().interrupt();
    throw new SystemException("PARALLEL_PROCESSING_FAILED", "Failed", e);
} finally {
    customPool.shutdown();  // BẮT BUỘC shutdown
}
```

### 4.4 Khi nào dùng common pool

- **OK:** CPU-bound, nhanh, không block
- **KHÔNG OK:** I/O-bound, blocking call, long-running task
- **Quy tắc:** Nếu task > 1ms hoặc có I/O → dùng custom executor, KHÔNG dùng common pool

---

## 5. Thread Pool Monitoring — Metrics cần theo dõi

### 5.1 Key Metrics

| Metric | Ý nghĩa | Alert threshold |
|---|---|---|
| `pool.size` | Số thread hiện tại | — |
| `pool.active` | Số thread đang chạy task | > 80% pool size |
| `pool.queue.size` | Số task đang chờ | > 50% queue capacity |
| `pool.queue.remaining` | Còn chỗ trong queue | < 20% |
| `pool.completed` | Tổng task đã hoàn thành | — (tracking throughput) |
| `pool.rejected` | Số task bị reject | > 0 → cần tăng pool/queue |

### 5.2 Expose custom executor metrics

```java
@Bean("ioTaskExecutor")
public ThreadPoolTaskExecutor ioTaskExecutor(MeterRegistry meterRegistry) {
    ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
    // ... config như trên ...
    executor.initialize();

    // Register metrics
    ExecutorServiceMetrics.monitor(meterRegistry,
        executor.getThreadPoolExecutor(), "io-task-executor");

    return executor;
}
```

---

## 6. Decision Matrix — Chọn đúng executor

| Tình huống | Executor | Lý do |
|---|---|---|
| Gọi external API async | `ioTaskExecutor` | I/O-bound, cần pool lớn |
| Gửi email/notification async | `ioTaskExecutor` | I/O-bound |
| Tính toán nặng (encryption, transform) | `cpuTaskExecutor` | CPU-bound, pool nhỏ |
| Parallel stream CPU-bound | Custom `ForkJoinPool` hoặc `cpuTaskExecutor` | Isolate khỏi common pool |
| CompletableFuture gọi nhiều service | `ioTaskExecutor` | Fan-out I/O |
| Scheduled cleanup/report | `ThreadPoolTaskScheduler` | Cron/fixed-delay task |
| Fire-and-forget logging | `ioTaskExecutor` | Nhẹ, không cần kết quả |

---

## 7. SAFETY Checklist — Thread Pool

- [ ] Không dùng `SimpleAsyncTaskExecutor` (default @Async)
- [ ] Mỗi `@Async` method chỉ định executor name
- [ ] `queueCapacity` có giới hạn (không unbounded)
- [ ] `RejectedExecutionHandler` được cấu hình (khuyến nghị `CallerRunsPolicy`)
- [ ] `AsyncUncaughtExceptionHandler` được cấu hình (void @Async method)
- [ ] `WaitForTasksToCompleteOnShutdown(true)` cho graceful shutdown
- [ ] Không dùng `ForkJoinPool.commonPool()` cho I/O-bound task
- [ ] Custom `ForkJoinPool` được `shutdown()` trong finally
- [ ] `@Scheduled` pool size >= số task chạy đồng thời
- [ ] Thread pool metrics được monitor và alert