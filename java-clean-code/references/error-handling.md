# Error Handling Convention — Chi tiết

## 1. Exception Hierarchy

```java
/**
 * Base exception cho toàn bộ hệ thống.
 * Tất cả custom exception đều extend từ đây (unchecked).
 */
public abstract class BaseException extends RuntimeException {

    private final String errorCode;
    private final HttpStatus httpStatus;

    protected BaseException(String errorCode, String message, HttpStatus httpStatus) {
        super(message);
        this.errorCode = errorCode;
        this.httpStatus = httpStatus;
    }

    protected BaseException(String errorCode, String message, HttpStatus httpStatus, Throwable cause) {
        super(message, cause);
        this.errorCode = errorCode;
        this.httpStatus = httpStatus;
    }

    public String getErrorCode() { return errorCode; }
    public HttpStatus getHttpStatus() { return httpStatus; }
}
```

### BusinessException — Lỗi nghiệp vụ

Client có thể hiểu và xử lý (hiển thị message cho user, retry với data khác...).

```java
public class BusinessException extends BaseException {

    public BusinessException(String errorCode, String message) {
        super(errorCode, message, HttpStatus.BAD_REQUEST);
    }

    public BusinessException(String errorCode, String message, HttpStatus httpStatus) {
        super(errorCode, message, httpStatus);
    }
}

// Ví dụ domain-specific exception
public class OrderNotFoundException extends BusinessException {
    public OrderNotFoundException(Long orderId) {
        super("ORDER_NOT_FOUND", "Order not found: " + orderId, HttpStatus.NOT_FOUND);
    }
}

public class InsufficientBalanceException extends BusinessException {
    public InsufficientBalanceException(BigDecimal required, BigDecimal available) {
        super("INSUFFICIENT_BALANCE",
            String.format("Required: %s, Available: %s", required, available));
    }
}

public class DuplicateOrderException extends BusinessException {
    public DuplicateOrderException(String orderRef) {
        super("DUPLICATE_ORDER", "Order already exists: " + orderRef, HttpStatus.CONFLICT);
    }
}
```

### SystemException — Lỗi hệ thống

Client chỉ cần biết "có lỗi xảy ra, vui lòng thử lại". Chi tiết lỗi chỉ cho developer.

```java
public class SystemException extends BaseException {

    public SystemException(String errorCode, String message, Throwable cause) {
        super(errorCode, message, HttpStatus.INTERNAL_SERVER_ERROR, cause);
    }

    public SystemException(String errorCode, String message) {
        super(errorCode, message, HttpStatus.INTERNAL_SERVER_ERROR);
    }
}

// Ví dụ
public class ExternalServiceException extends SystemException {
    public ExternalServiceException(String serviceName, Throwable cause) {
        super("EXTERNAL_SERVICE_ERROR",
            "Failed to call external service: " + serviceName, cause);
    }
}

public class MessagePublishException extends SystemException {
    public MessagePublishException(String queue, Throwable cause) {
        super("MQ_PUBLISH_FAILED",
            "Failed to publish message to: " + queue, cause);
    }
}
```

---

## 2. Error Code Convention

Format: `{DOMAIN}_{ACTION}_{REASON}` hoặc `{DOMAIN}_{REASON}` nếu đủ rõ.

| Error Code                | HTTP | Mô tả                                    |
|---------------------------|------|-------------------------------------------|
| `ORDER_NOT_FOUND`         | 404  | Không tìm thấy đơn hàng                 |
| `ORDER_ALREADY_CANCELLED` | 409  | Đơn hàng đã bị huỷ, không thể thao tác  |
| `INSUFFICIENT_BALANCE`    | 400  | Số dư không đủ                           |
| `DUPLICATE_ORDER`         | 409  | Đơn hàng trùng lặp                      |
| `VALIDATION_FAILED`       | 400  | Input không hợp lệ                      |
| `DB_CONNECTION_FAILED`    | 500  | Mất kết nối database                     |
| `MQ_PUBLISH_FAILED`       | 500  | Không gửi được message                  |
| `EXTERNAL_SERVICE_ERROR`  | 502  | Service bên ngoài lỗi                   |
| `RATE_LIMIT_EXCEEDED`     | 429  | Vượt quá rate limit                     |

---

## 3. Global Exception Handler

```java
@RestControllerAdvice
@Slf4j
public class GlobalExceptionHandler {

    @ExceptionHandler(BusinessException.class)
    public ResponseEntity<ApiErrorResponse> handleBusinessException(
            BusinessException ex, HttpServletRequest request) {

        log.warn("Business error [{}]: {} | path={} | traceId={}",
            ex.getErrorCode(), ex.getMessage(),
            request.getRequestURI(), MDC.get("traceId"));

        return ResponseEntity.status(ex.getHttpStatus())
            .body(ApiErrorResponse.of(ex));
    }

    @ExceptionHandler(SystemException.class)
    public ResponseEntity<ApiErrorResponse> handleSystemException(
            SystemException ex, HttpServletRequest request) {

        log.error("System error [{}]: {} | path={} | traceId={}",
            ex.getErrorCode(), ex.getMessage(),
            request.getRequestURI(), MDC.get("traceId"), ex);

        // Không expose chi tiết system error cho client
        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
            .body(ApiErrorResponse.systemError());
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ApiErrorResponse> handleValidation(
            MethodArgumentNotValidException ex) {

        List<String> errors = ex.getBindingResult().getFieldErrors().stream()
            .map(f -> f.getField() + ": " + f.getDefaultMessage())
            .toList();

        log.warn("Validation error: {}", errors);

        return ResponseEntity.badRequest()
            .body(ApiErrorResponse.validationError(errors));
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<ApiErrorResponse> handleUnexpected(
            Exception ex, HttpServletRequest request) {

        log.error("Unexpected error | path={} | traceId={}",
            request.getRequestURI(), MDC.get("traceId"), ex);

        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
            .body(ApiErrorResponse.systemError());
    }
}
```

---

## 4. API Error Response Object

```java
public class ApiErrorResponse {
    private boolean success;
    private ErrorDetail error;
    private Instant timestamp;

    @Data
    public static class ErrorDetail {
        private String code;
        private String message;
        private String traceId;
        private List<String> details; // cho validation errors
    }

    public static ApiErrorResponse of(BusinessException ex) {
        ApiErrorResponse response = new ApiErrorResponse();
        response.success = false;
        response.timestamp = Instant.now();
        response.error = new ErrorDetail();
        response.error.code = ex.getErrorCode();
        response.error.message = ex.getMessage();
        response.error.traceId = MDC.get("traceId");
        return response;
    }

    public static ApiErrorResponse systemError() {
        ApiErrorResponse response = new ApiErrorResponse();
        response.success = false;
        response.timestamp = Instant.now();
        response.error = new ErrorDetail();
        response.error.code = "INTERNAL_ERROR";
        response.error.message = "Có lỗi xảy ra, vui lòng thử lại sau";
        response.error.traceId = MDC.get("traceId");
        return response;
    }

    public static ApiErrorResponse validationError(List<String> details) {
        ApiErrorResponse response = new ApiErrorResponse();
        response.success = false;
        response.timestamp = Instant.now();
        response.error = new ErrorDetail();
        response.error.code = "VALIDATION_FAILED";
        response.error.message = "Dữ liệu không hợp lệ";
        response.error.traceId = MDC.get("traceId");
        response.error.details = details;
        return response;
    }
}
```

---

## 5. Exception Handling Patterns

### Pattern: Service Layer Exception Translation

```java
@Service
@Slf4j
public class OrderApplicationService {

    public OrderResponse createOrder(CreateOrderCommand cmd) {
        try {
            Order order = orderDomainService.create(cmd);
            orderRepository.save(order);
            eventPublisher.publish(new OrderCreatedEvent(order));
            return OrderMapper.toResponse(order);

        } catch (BusinessException e) {
            throw e; // business exception propagate tự nhiên

        } catch (DataAccessException e) {
            throw new SystemException("DB_ERROR",
                "Failed to save order", e);

        } catch (AmqpException e) {
            // Order đã save thành công, chỉ event publish fail
            // Log error nhưng không rollback order
            log.error("Failed to publish OrderCreatedEvent for order {}",
                cmd.getOrderRef(), e);
            return OrderMapper.toResponse(order);
        }
    }
}
```

### Pattern: Optional thay vì Return Null

```java
// Repository trả về Optional
public interface OrderRepository {
    Optional<Order> findById(Long id);
    Optional<Order> findByOrderRef(String orderRef);
    List<Order> findByCustomerId(Long customerId); // List trống nếu không có, KHÔNG return null
}

// Service sử dụng
public Order getOrderOrThrow(Long id) {
    return orderRepository.findById(id)
        .orElseThrow(() -> new OrderNotFoundException(id));
}

public Optional<Order> findOrderByRef(String ref) {
    return orderRepository.findByOrderRef(ref);
    // Caller quyết định xử lý empty case
}
```

### Pattern: Validation ở Boundary

```java
// Controller layer — input validation bằng Bean Validation
@PostMapping("/orders")
public ResponseEntity<ApiResponse<OrderResponse>> createOrder(
        @Valid @RequestBody CreateOrderRequest request) {
    // Nếu request không valid → MethodArgumentNotValidException → GlobalExceptionHandler
    // Controller không cần try-catch
    OrderResponse response = orderService.createOrder(
        OrderMapper.toCommand(request));
    return ResponseEntity.ok(ApiResponse.success(response));
}

// Command object với validation
public class CreateOrderRequest {
    @NotNull(message = "Customer ID is required")
    private Long customerId;

    @NotEmpty(message = "Order must have at least one item")
    @Size(max = 100, message = "Maximum 100 items per order")
    private List<OrderItemRequest> items;

    @Size(max = 500, message = "Note maximum 500 characters")
    private String note;
}
```
