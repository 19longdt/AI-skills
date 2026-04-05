# API Layer Optimization — Chi tiết

---

## 1. Response Compression

### 1.1 Cấu hình Spring Boot

```yaml
server:
  compression:
    enabled: true
    min-response-size: 1024              # chỉ compress > 1KB (default 2048)
    mime-types:
      - application/json
      - application/xml
      - text/html
      - text/xml
      - text/plain
```

### 1.2 Khi nào bật compression

```
✅ BẬT: API trả JSON lớn (list, report, export)
✅ BẬT: Bandwidth là bottleneck (client mobile, cross-region)

❌ TẮT: Response nhỏ < 1KB (overhead compression > benefit)
❌ TẮT: CPU là bottleneck (compression tốn CPU)
❌ TẮT: Đã có reverse proxy compress (nginx, CloudFront) — tránh double compress
```

### 1.3 Compression bên ngoài (khuyến nghị production)

```nginx
# Nginx — compress tại reverse proxy, giảm load Spring Boot
gzip on;
gzip_types application/json application/xml text/plain;
gzip_min_length 1024;
gzip_comp_level 6;
gzip_vary on;
```

---

## 2. HTTP Client Connection Pooling

### 2.1 RestTemplate (Spring Boot 2.x)

```java
@Configuration
public class HttpClientConfig {

    @Bean
    public RestTemplate restTemplate() {
        // Connection pool
        PoolingHttpClientConnectionManager connManager =
            new PoolingHttpClientConnectionManager();
        connManager.setMaxTotal(200);                // tổng connection tất cả host
        connManager.setDefaultMaxPerRoute(50);       // connection per host
        connManager.setValidateAfterInactivity(5000); // validate idle connection

        // Timeouts
        RequestConfig requestConfig = RequestConfig.custom()
            .setConnectTimeout(3000)                 // connection establish timeout
            .setSocketTimeout(5000)                  // response read timeout
            .setConnectionRequestTimeout(1000)       // wait for connection from pool
            .build();

        // HTTP client
        CloseableHttpClient httpClient = HttpClients.custom()
            .setConnectionManager(connManager)
            .setDefaultRequestConfig(requestConfig)
            .setKeepAliveStrategy((response, context) -> 30_000) // keep-alive 30s
            .evictIdleConnections(60, TimeUnit.SECONDS)          // cleanup idle
            .build();

        HttpComponentsClientHttpRequestFactory factory =
            new HttpComponentsClientHttpRequestFactory(httpClient);

        return new RestTemplate(factory);
    }
}
```

### 2.2 WebClient (Spring Boot 2.x / 3.x — khuyến nghị cho service mới)

```java
@Configuration
public class WebClientConfig {

    @Bean
    public WebClient webClient() {
        // Connection pool
        ConnectionProvider provider = ConnectionProvider.builder("custom-pool")
            .maxConnections(200)                      // tổng connection
            .maxIdleTime(Duration.ofSeconds(60))      // idle timeout
            .maxLifeTime(Duration.ofMinutes(5))       // connection max lifetime
            .pendingAcquireTimeout(Duration.ofSeconds(3)) // wait for connection
            .evictInBackground(Duration.ofSeconds(30))    // background cleanup
            .build();

        // HTTP client
        HttpClient httpClient = HttpClient.create(provider)
            .option(ChannelOption.CONNECT_TIMEOUT_MILLIS, 3000)
            .responseTimeout(Duration.ofSeconds(5))
            .doOnConnected(conn -> conn
                .addHandlerLast(new ReadTimeoutHandler(5, TimeUnit.SECONDS))
                .addHandlerLast(new WriteTimeoutHandler(5, TimeUnit.SECONDS)));

        return WebClient.builder()
            .clientConnector(new ReactorClientHttpConnector(httpClient))
            .build();
    }
}
```

### 2.3 Sizing Guidelines

```
MaxTotal (tổng pool):
  = max concurrent outbound requests bạn muốn support
  Rule of thumb: 100-200 cho service trung bình

MaxPerRoute (per host):
  = max concurrent requests đến 1 host
  = throughput_target × avg_response_time
  Ví dụ: 100 req/s × 0.2s = 20 connections per host

Timeout:
  ConnectTimeout: 2-3s (establish TCP)
  ReadTimeout: 3-5s (chờ response, < upstream SLA)
  ConnectionRequestTimeout: 1-2s (chờ connection từ pool)
```

---

## 3. Pagination

### 3.1 Offset-Based (Spring Data default)

```java
// Controller
@GetMapping("/orders")
public Page<OrderResponse> getOrders(
        @RequestParam(defaultValue = "0") int page,
        @RequestParam(defaultValue = "20") int size) {
    // Giới hạn page size để tránh abuse
    int safeSize = Math.min(size, 100);  // max 100 items per page
    Pageable pageable = PageRequest.of(page, safeSize, Sort.by("createdAt").descending());
    return orderService.findAll(pageable).map(orderMapper::toResponse);
}
```

**Hạn chế offset:** Performance giảm khi page number lớn (`OFFSET 100000` vẫn scan 100K rows).

### 3.2 Cursor-Based (cho large dataset)

```java
// Controller
@GetMapping("/orders")
public CursorPage<OrderResponse> getOrders(
        @RequestParam(required = false) String cursor,
        @RequestParam(defaultValue = "20") int size) {
    int safeSize = Math.min(size, 100);
    return orderService.findAfterCursor(cursor, safeSize);
}

// Service
public CursorPage<OrderResponse> findAfterCursor(String cursor, int size) {
    Long lastId = cursor != null ? decodeCursor(cursor) : Long.MAX_VALUE;

    List<Order> orders = orderRepository
        .findByIdLessThanOrderByIdDesc(lastId, PageRequest.of(0, size + 1));

    boolean hasNext = orders.size() > size;
    List<Order> pageContent = hasNext ? orders.subList(0, size) : orders;

    String nextCursor = hasNext
        ? encodeCursor(pageContent.get(pageContent.size() - 1).getId())
        : null;

    return new CursorPage<>(
        pageContent.stream().map(orderMapper::toResponse).collect(Collectors.toList()),
        nextCursor,
        hasNext);
}

// Response
public class CursorPage<T> {
    private final List<T> items;
    private final String nextCursor;   // opaque cursor cho next page
    private final boolean hasNext;
}
```

### 3.3 Khi nào dùng loại nào

| Tiêu chí | Offset-based | Cursor-based |
|---|---|---|
| Jump to page N | ✅ Có thể | ❌ Chỉ next/prev |
| Large dataset (>100K) | ❌ Chậm | ✅ Consistent performance |
| Real-time feed | ❌ Skip/duplicate khi data thay đổi | ✅ Stable |
| Admin UI | ✅ Phù hợp | ❌ UX kém (không jump page) |
| Mobile infinite scroll | ❌ | ✅ Phù hợp |

---

## 4. DTO Projection — Tránh Over-fetching

### 4.1 Nhiều DTO cho cùng entity

```java
// List view — chỉ trả field cần thiết
public class OrderSummaryResponse {
    private Long id;
    private String orderCode;
    private String status;
    private BigDecimal totalAmount;
    private LocalDateTime createdAt;
    // KHÔNG có: items, customer detail, payment detail
}

// Detail view — trả đầy đủ
public class OrderDetailResponse {
    private Long id;
    private String orderCode;
    private String status;
    private BigDecimal totalAmount;
    private LocalDateTime createdAt;
    private CustomerInfo customer;
    private List<OrderItemResponse> items;
    private PaymentInfo payment;
    private ShippingInfo shipping;
}

// Controller
@GetMapping("/orders")
public Page<OrderSummaryResponse> listOrders(...) { ... }  // light DTO

@GetMapping("/orders/{id}")
public OrderDetailResponse getOrder(@PathVariable Long id) { ... }  // full DTO
```

### 4.2 @JsonView — Cùng DTO, khác view

```java
public class Views {
    public static class Summary {}
    public static class Detail extends Summary {}
}

public class OrderResponse {
    @JsonView(Views.Summary.class)
    private Long id;

    @JsonView(Views.Summary.class)
    private String status;

    @JsonView(Views.Summary.class)
    private BigDecimal totalAmount;

    @JsonView(Views.Detail.class)
    private List<OrderItemResponse> items;  // chỉ trong detail view

    @JsonView(Views.Detail.class)
    private CustomerInfo customer;           // chỉ trong detail view
}

@GetMapping("/orders")
@JsonView(Views.Summary.class)
public Page<OrderResponse> listOrders(...) { ... }

@GetMapping("/orders/{id}")
@JsonView(Views.Detail.class)
public OrderResponse getOrder(@PathVariable Long id) { ... }
```

---

## 5. HTTP Caching Headers

### 5.1 Cache-Control

```java
// Static/slow-changing data — cache 5 minutes
@GetMapping("/categories")
public ResponseEntity<List<Category>> getCategories() {
    return ResponseEntity.ok()
        .cacheControl(CacheControl.maxAge(Duration.ofMinutes(5)).cachePublic())
        .body(categoryService.findAll());
}

// User-specific data — cache private, must revalidate
@GetMapping("/profile")
public ResponseEntity<UserProfile> getProfile(Authentication auth) {
    return ResponseEntity.ok()
        .cacheControl(CacheControl.maxAge(Duration.ofMinutes(1))
            .cachePrivate()
            .mustRevalidate())
        .body(userService.getProfile(auth));
}

// Sensitive data — no cache
@GetMapping("/account/balance")
public ResponseEntity<Balance> getBalance(Authentication auth) {
    return ResponseEntity.ok()
        .cacheControl(CacheControl.noStore())
        .body(accountService.getBalance(auth));
}
```

### 5.2 ETag — Conditional Request

```java
@GetMapping("/products/{id}")
public ResponseEntity<ProductResponse> getProduct(@PathVariable Long id) {
    Product product = productService.findById(id);
    String etag = "\"" + product.getVersion() + "\"";  // version-based ETag

    return ResponseEntity.ok()
        .eTag(etag)
        .cacheControl(CacheControl.maxAge(Duration.ofMinutes(5)).mustRevalidate())
        .body(productMapper.toResponse(product));
}

// Spring tự handle If-None-Match header:
// Client gửi If-None-Match: "v3" → nếu ETag match → 304 Not Modified (no body)
```

### 5.3 ShallowEtagHeaderFilter — Automatic ETag

```java
// Tự tính ETag dựa trên response body hash
// Ưu: không cần code per-endpoint
// Nhược: vẫn phải render full response để tính hash → tiết kiệm bandwidth, không tiết kiệm CPU
@Bean
public FilterRegistrationBean<ShallowEtagHeaderFilter> shallowEtagFilter() {
    FilterRegistrationBean<ShallowEtagHeaderFilter> filter = new FilterRegistrationBean<>();
    filter.setFilter(new ShallowEtagHeaderFilter());
    filter.addUrlPatterns("/api/*");
    return filter;
}
```

---

## 6. Rate Limiting

### 6.1 Bucket4j (khuyến nghị)

```xml
<!-- pom.xml -->
<dependency>
    <groupId>com.bucket4j</groupId>
    <artifactId>bucket4j-core</artifactId>
    <version>8.7.0</version>
</dependency>
```

```java
@Component
public class RateLimitInterceptor implements HandlerInterceptor {

    // Per-user rate limit
    private final Map<String, Bucket> buckets = new ConcurrentHashMap<>();

    @Override
    public boolean preHandle(HttpServletRequest request,
                              HttpServletResponse response,
                              Object handler) {
        String userId = extractUserId(request);
        Bucket bucket = buckets.computeIfAbsent(userId, this::createBucket);

        if (bucket.tryConsume(1)) {
            return true;
        }

        response.setStatus(HttpStatus.TOO_MANY_REQUESTS.value());
        response.setHeader("Retry-After", "60");
        return false;
    }

    private Bucket createBucket(String userId) {
        return Bucket.builder()
            .addLimit(Bandwidth.classic(100, Refill.intervally(100, Duration.ofMinutes(1))))
            // 100 requests per minute
            .build();
    }
}
```

---

## 7. Async Response — Streaming

### 7.1 ResponseBodyEmitter — Long-running response

```java
// Trả response dần dần thay vì chờ hết mới trả
@GetMapping("/export/orders")
public ResponseBodyEmitter exportOrders() {
    ResponseBodyEmitter emitter = new ResponseBodyEmitter(60_000L); // 60s timeout

    CompletableFuture.runAsync(() -> {
        try {
            orderService.streamAllOrders(order -> {
                try {
                    emitter.send(orderMapper.toResponse(order));
                } catch (IOException e) {
                    emitter.completeWithError(e);
                }
            });
            emitter.complete();
        } catch (Exception e) {
            emitter.completeWithError(e);
        }
    }, ioExecutor);

    return emitter;
}
```

---

## 8. SAFETY Checklist — API Optimization

- [ ] Response compression bật (hoặc tại reverse proxy)
- [ ] HTTP client có connection pool với timeout hợp lý
- [ ] `ConnectionRequestTimeout` set (chờ connection từ pool)
- [ ] Page size có max limit (tránh client request size=999999)
- [ ] Large dataset dùng cursor-based pagination
- [ ] List endpoint trả summary DTO (không over-fetch)
- [ ] Sensitive endpoint: `Cache-Control: no-store`
- [ ] Rate limiting cho public API
- [ ] Timeout cho mọi outbound HTTP call