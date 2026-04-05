# Logging Convention — Chi tiết

## 1. Setup & Configuration

### Framework Stack
- **Facade:** SLF4J — code chỉ dùng SLF4J API
- **Implementation:** Logback (Spring Boot default)
- **Annotation:** `@Slf4j` (Lombok) — ưu tiên dùng thay vì `LoggerFactory.getLogger()`

```java
// Cách 1: Lombok (ưu tiên)
@Slf4j
@Service
public class OrderService {
    public void process() {
        log.info("Processing order");
    }
}

// Cách 2: Manual (khi không dùng Lombok)
public class OrderService {
    private static final Logger log = LoggerFactory.getLogger(OrderService.class);
}
```

### Logback Configuration (Production)

```xml
<!-- logback-spring.xml -->
<configuration>
    <springProfile name="prod,staging">
        <appender name="JSON" class="ch.qos.logback.core.ConsoleAppender">
            <encoder class="net.logstash.logback.encoder.LogstashEncoder">
                <includeMdcKeyName>traceId</includeMdcKeyName>
                <includeMdcKeyName>userId</includeMdcKeyName>
                <includeMdcKeyName>service</includeMdcKeyName>
            </encoder>
        </appender>
        <root level="INFO">
            <appender-ref ref="JSON" />
        </root>
    </springProfile>

    <springProfile name="dev,local">
        <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
            <encoder>
                <pattern>%d{HH:mm:ss.SSS} [%thread] [%X{traceId}] %-5level %logger{36} - %msg%n</pattern>
            </encoder>
        </appender>
        <root level="DEBUG">
            <appender-ref ref="CONSOLE" />
        </root>
    </springProfile>
</configuration>
```

---

## 2. Log Level Guidelines

### ERROR — System failure, cần alert
Dùng khi có failure mà hệ thống KHÔNG tự recovery được hoặc ảnh hưởng đến user.

```java
// Database connection lost
log.error("Failed to connect to database after {} retries", maxRetries, exception);

// External service failure không có fallback
log.error("Payment service unavailable for order {}", orderId, exception);

// Data corruption detected
log.error("Inconsistent order state: orderId={}, expected={}, actual={}",
    orderId, expectedStatus, actualStatus);
```

### WARN — Bất thường nhưng recoverable
Hệ thống tự xử lý được, nhưng cần theo dõi. Nếu WARN tăng đột biến → có thể thành ERROR.

```java
// Retry thành công
log.warn("External service call succeeded after {} retries | service={}", retryCount, serviceName);

// Fallback triggered
log.warn("Circuit breaker open for {}, using fallback | orderId={}", serviceName, orderId);

// Slow query detected
log.warn("Slow query detected: {}ms | query={}", elapsedMs, queryName);

// Cache miss khi expected hit
log.warn("Cache miss for frequently accessed data | key={}", cacheKey);
```

### INFO — Business flow tracking
Các event quan trọng trong business flow. Production nên chạy ở level này.

```java
// Business event milestones
log.info("Order created | orderId={} customerId={} itemCount={} total={}",
    order.getId(), order.getCustomerId(), order.getItemCount(), order.getTotal());

log.info("Payment completed | orderId={} paymentId={} amount={} method={}",
    orderId, paymentId, amount, paymentMethod);

log.info("Order shipped | orderId={} trackingNumber={}", orderId, trackingNumber);

// Service lifecycle
log.info("Application started | port={} profile={} version={}",
    port, activeProfile, appVersion);
```

### DEBUG — Troubleshooting detail
Chi tiết kỹ thuật để debug. Tắt ở production, bật khi cần troubleshoot.

```java
// Request/Response detail
log.debug("Calling payment API | request={}", request);
log.debug("Payment API response | status={} body={}", responseStatus, responseBody);

// Query detail
log.debug("Executing query | sql={} params={}", sqlQuery, params);

// Business logic detail
log.debug("Applying discount | originalPrice={} discountType={} discountValue={} finalPrice={}",
    originalPrice, discountType, discountValue, finalPrice);
```

---

## 3. Correlation ID (MDC) Setup

### Filter để inject traceId

```java
@Component
@Order(Ordered.HIGHEST_PRECEDENCE)
public class TraceIdFilter extends OncePerRequestFilter {

    private static final String TRACE_ID_HEADER = "X-Trace-Id";
    private static final String TRACE_ID_MDC = "traceId";

    @Override
    protected void doFilterInternal(HttpServletRequest request,
            HttpServletResponse response, FilterChain chain)
            throws ServletException, IOException {

        String traceId = request.getHeader(TRACE_ID_HEADER);
        if (traceId == null || traceId.isBlank()) {
            traceId = UUID.randomUUID().toString().replace("-", "").substring(0, 16);
        }

        MDC.put(TRACE_ID_MDC, traceId);
        response.setHeader(TRACE_ID_HEADER, traceId);

        try {
            chain.doFilter(request, response);
        } finally {
            MDC.clear(); // CRITICAL: luôn clear MDC để tránh leak sang request khác
        }
    }
}
```

### Propagate traceId qua Message Queue

```java
// Producer — gắn traceId vào message header
public void publishEvent(DomainEvent event) {
    String traceId = MDC.get("traceId");
    MessageProperties props = new MessageProperties();
    props.setHeader("X-Trace-Id", traceId);

    Message message = messageConverter.toMessage(event, props);
    rabbitTemplate.send(exchangeName, routingKey, message);
}

// Consumer — restore traceId từ message header
@RabbitListener(queues = "order.created")
public void handleOrderCreated(Message message) {
    String traceId = (String) message.getMessageProperties()
        .getHeaders().get("X-Trace-Id");
    MDC.put("traceId", traceId != null ? traceId : UUID.randomUUID().toString());

    try {
        // process message
    } finally {
        MDC.clear();
    }
}
```

### Propagate traceId qua HTTP (RestTemplate / WebClient)

```java
// RestTemplate Interceptor
@Component
public class TraceIdRestInterceptor implements ClientHttpRequestInterceptor {

    @Override
    public ClientHttpResponse intercept(HttpRequest request, byte[] body,
            ClientHttpRequestExecution execution) throws IOException {

        String traceId = MDC.get("traceId");
        if (traceId != null) {
            request.getHeaders().set("X-Trace-Id", traceId);
        }
        return execution.execute(request, body);
    }
}
```

---

## 4. Logging Anti-patterns

### Tuyệt đối tránh

```java
// 1. String concatenation — tốn resource kể cả khi level bị tắt
log.debug("Order: " + order.toString());           // BAD
log.debug("Order: {}", order);                      // GOOD

// 2. Log sensitive data
log.info("Login user={} password={}", user, pass);  // TUYỆT ĐỐI KHÔNG
log.info("Payment card={}", cardNumber);             // TUYỆT ĐỐI KHÔNG
log.info("Login user={}", user);                     // GOOD

// 3. Catch và log rồi throw lại (log duplicate)
try {
    process();
} catch (Exception e) {
    log.error("Error", e);  // BAD — sẽ bị log lần nữa ở GlobalExceptionHandler
    throw e;
}

// 4. Log trong tight loop
for (Order order : orders) {
    log.info("Processing order {}", order.getId());  // BAD nếu orders có 10k items
}
// GOOD: log tổng kết
log.info("Processing {} orders", orders.size());

// 5. Log không có context
log.error("Error occurred");                         // BAD — error gì? ở đâu?
log.error("Failed to process order {} for customer {}",
    orderId, customerId, exception);                  // GOOD
```

---

## 5. Log ở đâu trong Hexagonal Architecture

| Layer              | Log gì                                      | Level mặc định |
|--------------------|----------------------------------------------|-----------------|
| Adapter In (Controller) | Request received, response sent, validation error | INFO/WARN |
| Application Service     | Business flow milestone, exception translation    | INFO/ERROR |
| Domain Service          | Hạn chế log — domain nên pure logic              | DEBUG (ít)  |
| Adapter Out (Repository)| Query performance, connection issues              | DEBUG/ERROR |
| Adapter Out (External)  | Request/response to external service              | DEBUG/ERROR |
| Adapter Out (Messaging) | Message published/consumed, DLQ                   | INFO/ERROR  |

**Nguyên tắc:** Domain layer nên ít log nhất có thể vì nó chứa pure business logic.
Log chủ yếu ở boundary (adapter) và orchestration (application service).
