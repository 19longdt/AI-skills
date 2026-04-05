# Serialization Tuning — Chi tiết

---

## 1. Jackson ObjectMapper Configuration

### 1.1 Global Configuration

```java
@Configuration
public class JacksonConfig {

    @Bean
    public ObjectMapper objectMapper() {
        ObjectMapper mapper = new ObjectMapper();

        // === Deserialization ===
        // Không fail khi JSON có field mà class không có
        mapper.disable(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES);
        // Không fail khi JSON array có 1 element map sang non-array field
        mapper.enable(DeserializationFeature.ACCEPT_SINGLE_VALUE_AS_ARRAY);

        // === Serialization ===
        // Date/Time dạng ISO-8601 string, KHÔNG timestamp number
        mapper.disable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS);
        // Không fail khi object rỗng
        mapper.disable(SerializationFeature.FAIL_ON_EMPTY_BEANS);

        // === Null handling ===
        // Bỏ null field khỏi JSON output → giảm payload size
        mapper.setSerializationInclusion(JsonInclude.Include.NON_NULL);

        // === Modules ===
        mapper.registerModule(new JavaTimeModule());       // java.time support
        mapper.registerModule(new Jdk8Module());           // Optional support
        mapper.registerModule(new AfterburnerModule());    // performance boost

        return mapper;
    }
}
```

### 1.2 Spring Boot application.yml (alternative)

```yaml
spring:
  jackson:
    serialization:
      write-dates-as-timestamps: false
      fail-on-empty-beans: false
    deserialization:
      fail-on-unknown-properties: false
    default-property-inclusion: non_null
    date-format: yyyy-MM-dd'T'HH:mm:ss.SSSZ
```

---

## 2. AfterburnerModule — Performance Boost

### 2.1 Tại sao dùng Afterburner

Jackson mặc định dùng **Java Reflection** để đọc/ghi field → chậm.
AfterburnerModule generate **bytecode** thay cho reflection → nhanh hơn 20-30%.

```xml
<!-- pom.xml -->
<dependency>
    <groupId>com.fasterxml.jackson.module</groupId>
    <artifactId>jackson-module-afterburner</artifactId>
</dependency>
```

```java
mapper.registerModule(new AfterburnerModule());
```

### 2.2 Blackbird Module (Java 11+ alternative)

```xml
<!-- Dùng MethodHandle thay vì bytecode generation — tương thích tốt hơn với module system -->
<dependency>
    <groupId>com.fasterxml.jackson.module</groupId>
    <artifactId>jackson-module-blackbird</artifactId>
</dependency>
```

```java
mapper.registerModule(new BlackbirdModule());
```

**Khuyến nghị:** Dùng **Blackbird** cho Java 11+ (module-system friendly).
Dùng **Afterburner** nếu cần backward compat Java 8.

---

## 3. Payload Size Reduction

### 3.1 @JsonInclude — Bỏ null và empty

```java
// Global (ObjectMapper level)
mapper.setSerializationInclusion(JsonInclude.Include.NON_NULL);

// Per class
@JsonInclude(JsonInclude.Include.NON_EMPTY)  // bỏ null, empty string, empty collection
public class OrderResponse {
    private Long id;
    private String status;
    private List<OrderItemResponse> items;  // không xuất hiện nếu empty list
    private String note;                     // không xuất hiện nếu null hoặc ""
}
```

**So sánh payload:**

```json
// Không có @JsonInclude — 245 bytes
{"id":1,"status":"PENDING","items":[],"note":null,"discount":null,"couponCode":null}

// @JsonInclude(NON_NULL) — 130 bytes
{"id":1,"status":"PENDING","items":[]}

// @JsonInclude(NON_EMPTY) — 105 bytes
{"id":1,"status":"PENDING"}
```

### 3.2 @JsonView — Trả subset fields theo use case

```java
public class Views {
    public static class List {}           // list endpoint: ít field
    public static class Detail extends List {}  // detail endpoint: đầy đủ
}

public class ProductResponse {
    @JsonView(Views.List.class)
    private Long id;

    @JsonView(Views.List.class)
    private String name;

    @JsonView(Views.List.class)
    private BigDecimal price;

    @JsonView(Views.Detail.class)
    private String description;          // chỉ trong detail

    @JsonView(Views.Detail.class)
    private List<String> specifications; // chỉ trong detail

    @JsonView(Views.Detail.class)
    private List<ReviewResponse> reviews; // chỉ trong detail
}

// Controller
@GetMapping("/products")
@JsonView(Views.List.class)              // chỉ trả id, name, price
public Page<ProductResponse> listProducts(...) { ... }

@GetMapping("/products/{id}")
@JsonView(Views.Detail.class)            // trả tất cả field
public ProductResponse getProduct(...) { ... }
```

### 3.3 @JsonIgnore & @JsonProperty — Field-level control

```java
public class UserResponse {
    private Long id;
    private String username;

    @JsonIgnore                           // KHÔNG BAO GIỜ xuất hiện trong JSON
    private String passwordHash;

    @JsonProperty(access = JsonProperty.Access.WRITE_ONLY)  // chỉ deserialize
    private String password;              // nhận từ request, không trả trong response

    @JsonProperty(access = JsonProperty.Access.READ_ONLY)   // chỉ serialize
    private LocalDateTime createdAt;      // trả trong response, ignore trong request
}
```

---

## 4. Custom Serializer/Deserializer

### 4.1 Khi nào cần custom serializer

- Default serialization không đúng format cần thiết
- Performance critical — tránh reflection cho hot path
- Complex type mapping (Money, GeoPoint, etc.)

### 4.2 Custom Serializer

```java
// Money → {"amount": 100000, "currency": "VND"}
public class MoneySerializer extends JsonSerializer<Money> {

    @Override
    public void serialize(Money money, JsonGenerator gen,
                          SerializerProvider provider) throws IOException {
        gen.writeStartObject();
        gen.writeNumberField("amount", money.getAmount());
        gen.writeStringField("currency", money.getCurrency());
        gen.writeEndObject();
    }
}

// Đăng ký
@JsonSerialize(using = MoneySerializer.class)
public class Money { ... }

// Hoặc global via module
SimpleModule module = new SimpleModule();
module.addSerializer(Money.class, new MoneySerializer());
mapper.registerModule(module);
```

### 4.3 Custom Deserializer

```java
public class MoneyDeserializer extends JsonDeserializer<Money> {

    @Override
    public Money deserialize(JsonParser parser, DeserializationContext context)
            throws IOException {
        JsonNode node = parser.getCodec().readTree(parser);
        BigDecimal amount = node.get("amount").decimalValue();
        String currency = node.get("currency").asText();
        return new Money(amount, currency);
    }
}

@JsonDeserialize(using = MoneyDeserializer.class)
public class Money { ... }
```

---

## 5. Date/Time Serialization

### 5.1 Chuẩn hóa format

```java
// Global: ISO-8601
mapper.disable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS);
mapper.registerModule(new JavaTimeModule());

// Output: "2025-03-24T10:30:00.000+07:00"
```

### 5.2 Custom format per field

```java
public class OrderResponse {
    @JsonFormat(pattern = "yyyy-MM-dd'T'HH:mm:ss")
    private LocalDateTime createdAt;

    @JsonFormat(pattern = "yyyy-MM-dd")
    private LocalDate deliveryDate;
}
```

---

## 6. Enum Serialization

```java
// Default: serialize enum name → "PENDING"
// Custom: serialize display value

public enum OrderStatus {
    PENDING("Chờ xử lý"),
    CONFIRMED("Đã xác nhận"),
    SHIPPED("Đang giao");

    private final String displayName;

    @JsonValue              // serialize → "Chờ xử lý"
    public String getDisplayName() { return displayName; }

    @JsonCreator            // deserialize ← "Chờ xử lý"
    public static OrderStatus fromDisplayName(String name) {
        return Arrays.stream(values())
            .filter(s -> s.displayName.equals(name))
            .findFirst()
            .orElseThrow(() -> new IllegalArgumentException("Unknown status: " + name));
    }
}

// Hoặc: serialize cả name và display
public class OrderResponse {
    private OrderStatus status;          // "PENDING"
    private String statusDisplay;        // "Chờ xử lý" — computed field
}
```

---

## 7. Performance Tips

### 7.1 Reuse ObjectMapper

```java
// ❌ Tạo ObjectMapper mỗi lần → rất tốn
public String toJson(Object obj) {
    ObjectMapper mapper = new ObjectMapper();  // KHÔNG LÀM THẾ NÀY
    return mapper.writeValueAsString(obj);
}

// ✅ Singleton ObjectMapper — thread-safe sau khi configure xong
@Component
public class JsonHelper {
    private final ObjectMapper mapper;

    public JsonHelper(ObjectMapper mapper) {
        this.mapper = mapper;  // inject Spring-managed bean
    }

    public String toJson(Object obj) {
        return mapper.writeValueAsString(obj);
    }
}
```

### 7.2 ObjectReader / ObjectWriter — Cached per-type

```java
// Tốt hơn ObjectMapper.readValue() cho hot path
// ObjectReader cache type resolution
private static final ObjectReader ORDER_READER =
    new ObjectMapper().readerFor(Order.class);

private static final ObjectWriter ORDER_WRITER =
    new ObjectMapper().writerFor(Order.class);

// Sử dụng
Order order = ORDER_READER.readValue(json);
String json = ORDER_WRITER.writeValueAsString(order);
```

### 7.3 Streaming API cho large payload

```java
// Khi serialize/deserialize large collection — tránh load toàn bộ vào memory
public void writeLargeList(OutputStream output, Iterator<Order> orders)
        throws IOException {
    JsonGenerator generator = mapper.getFactory().createGenerator(output);
    generator.writeStartArray();
    while (orders.hasNext()) {
        mapper.writeValue(generator, orders.next());
    }
    generator.writeEndArray();
    generator.close();
}
```

---

## 8. Internal Service Communication

### 8.1 Protobuf / Avro — Cho gRPC hoặc Kafka

```
Khi nào dùng binary format thay JSON:
✅ Internal service-to-service (không cần human-readable)
✅ High throughput messaging (Kafka)
✅ Payload size matter (bandwidth constraint)
✅ Schema evolution cần (Avro schema registry)

Khi nào giữ JSON:
✅ External API (client dễ debug)
✅ Low throughput (binary format overhead > benefit)
✅ Team chưa familiar với protobuf/avro
```

---

## 9. SAFETY Checklist — Serialization

- [ ] ObjectMapper là singleton, reuse (không tạo mới mỗi lần)
- [ ] `FAIL_ON_UNKNOWN_PROPERTIES` disabled (tránh break khi API evolve)
- [ ] `WRITE_DATES_AS_TIMESTAMPS` disabled (dùng ISO-8601)
- [ ] `@JsonInclude(NON_NULL)` bật global (giảm payload)
- [ ] Sensitive field có `@JsonIgnore` (passwordHash, token, etc.)
- [ ] AfterburnerModule hoặc BlackbirdModule registered
- [ ] Large response dùng streaming hoặc pagination
- [ ] Date format nhất quán across all endpoints