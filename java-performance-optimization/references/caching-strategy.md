# Caching Strategy — Chi tiết

---

## 1. Decision Framework

### 1.1 Khi nào nên cache?

```
Tiêu chí để cache:
✅ Read >> Write (đọc nhiều hơn ghi đáng kể, ít nhất 10:1)
✅ Data thay đổi chậm (config, product catalog, user profile)
✅ Tính toán/query tốn thời gian (> 50ms)
✅ Tolerance cho stale data (delay vài giây/phút chấp nhận được)

KHÔNG cache khi:
❌ Data thay đổi liên tục (real-time stock price, live counter)
❌ Mỗi request data khác nhau (personalized content, unique query)
❌ Stale data gây hậu quả nghiêm trọng (balance, inventory count)
❌ Source data đã nhanh (< 5ms query)
```

### 1.2 Chọn loại cache

```
Single instance / không cần share giữa pods?
├── Có → Local Cache (Caffeine)
│   Pro: Cực nhanh (ns), không network overhead
│   Con: Mỗi instance cache riêng, inconsistent giữa pods
│
└── Không → Distributed Cache (Redis)
    Pro: Shared giữa instances, consistent
    Con: Network latency (~1ms), serialize/deserialize overhead
```

### 1.3 Cache Pattern Selection

| Pattern | Mô tả | Khi nào dùng |
|---|---|---|
| **Cache-Aside** | App đọc cache → miss → đọc DB → put cache | Default choice, đơn giản nhất |
| **Read-Through** | Cache tự load từ DB khi miss | Khi muốn cache quản lý loading |
| **Write-Through** | Ghi cache + DB đồng thời | Khi cần consistency cache-DB |
| **Write-Behind** | Ghi cache trước, async ghi DB | High write throughput, chấp nhận risk mất data |

**Khuyến nghị:** Dùng **Cache-Aside** (Spring `@Cacheable` default) cho đa số use case.

---

## 2. Local Cache — Caffeine

### 2.1 Tại sao Caffeine

- Performance tốt nhất trong các local cache Java (benchmark: caffinebenchmarks.org)
- Near-optimal eviction policy (Window TinyLfu)
- Async refresh — tránh cache stampede
- Rich statistics — integration với Micrometer

### 2.2 Cấu hình cơ bản

```java
@Configuration
@EnableCaching
public class CacheConfig {

    @Bean
    public CacheManager cacheManager() {
        CaffeineCacheManager manager = new CaffeineCacheManager();
        manager.setCaffeine(Caffeine.newBuilder()
            .maximumSize(10_000)                    // max entries
            .expireAfterWrite(Duration.ofMinutes(10)) // TTL
            .recordStats());                         // enable metrics
        return manager;
    }
}
```

### 2.3 Cấu hình per-cache (khuyến nghị cho production)

```java
@Configuration
@EnableCaching
public class CacheConfig {

    @Bean
    public CacheManager cacheManager() {
        SimpleCacheManager manager = new SimpleCacheManager();
        manager.setCaches(List.of(
            buildCache("products", 10_000, Duration.ofMinutes(30)),
            buildCache("categories", 500, Duration.ofHours(2)),
            buildCache("userProfiles", 50_000, Duration.ofMinutes(5)),
            buildCache("configurations", 1_000, Duration.ofHours(24))
        ));
        return manager;
    }

    private CaffeineCache buildCache(String name, long maxSize, Duration ttl) {
        return new CaffeineCache(name, Caffeine.newBuilder()
            .maximumSize(maxSize)
            .expireAfterWrite(ttl)
            .recordStats()
            .build());
    }
}
```

### 2.4 Refresh-Ahead — Tránh Cache Stampede

```java
/**
 * refreshAfterWrite: Khi entry "cũ" (> refresh time), thread đầu tiên
 * trigger async reload, các thread khác vẫn nhận giá trị cũ.
 * → Tránh cache stampede (nhiều thread cùng load khi expire).
 *
 * Khác với expireAfterWrite:
 * - expire: entry bị xóa → thread phải chờ load → spike latency
 * - refresh: entry vẫn trả giá trị cũ → load async → smooth latency
 */
@Bean
public CacheManager cacheManager() {
    SimpleCacheManager manager = new SimpleCacheManager();
    manager.setCaches(List.of(
        new CaffeineCache("products", Caffeine.newBuilder()
            .maximumSize(10_000)
            .refreshAfterWrite(Duration.ofMinutes(5))    // async refresh sau 5m
            .expireAfterWrite(Duration.ofMinutes(30))     // hard expire sau 30m
            .build(key -> productRepository.findById((Long) key).orElse(null)))
    ));
    return manager;
}
```

---

## 3. Spring Cache Abstraction

### 3.1 Annotations

```java
@Service
public class ProductService {

    /**
     * @Cacheable: Nếu có trong cache → trả cache. Nếu không → gọi method, lưu cache.
     */
    @Cacheable(value = "products", key = "#productId")
    public Product findById(Long productId) {
        return productRepository.findById(productId)
            .orElseThrow(() -> new ProductNotFoundException(productId));
    }

    /**
     * @Cacheable với condition: chỉ cache khi điều kiện thỏa.
     */
    @Cacheable(value = "products", key = "#productId",
               condition = "#productId > 0",           // chỉ cache nếu id > 0
               unless = "#result.status == 'DRAFT'")   // không cache nếu DRAFT
    public Product findByIdConditional(Long productId) {
        return productRepository.findById(productId).orElseThrow();
    }

    /**
     * @CachePut: Luôn gọi method, cập nhật cache với kết quả mới.
     * Dùng cho update operation.
     */
    @CachePut(value = "products", key = "#product.id")
    public Product updateProduct(Product product) {
        return productRepository.save(product);
    }

    /**
     * @CacheEvict: Xóa entry khỏi cache.
     */
    @CacheEvict(value = "products", key = "#productId")
    public void deleteProduct(Long productId) {
        productRepository.deleteById(productId);
    }

    /**
     * @CacheEvict allEntries: Xóa toàn bộ cache.
     * Dùng khi bulk update hoặc không biết key nào bị ảnh hưởng.
     */
    @CacheEvict(value = "products", allEntries = true)
    public void bulkUpdate(List<Product> products) {
        productRepository.saveAll(products);
    }
}
```

### 3.2 Custom Key Generation

```java
// Default key: method parameters
// Nếu key phức tạp → custom KeyGenerator

@Cacheable(value = "searchResults", keyGenerator = "searchKeyGenerator")
public Page<Product> search(SearchCriteria criteria, Pageable pageable) {
    return productRepository.search(criteria, pageable);
}

@Bean
public KeyGenerator searchKeyGenerator() {
    return (target, method, params) -> {
        SearchCriteria criteria = (SearchCriteria) params[0];
        Pageable pageable = (Pageable) params[1];
        return criteria.getKeyword() + ":" + criteria.getCategory()
            + ":" + pageable.getPageNumber() + ":" + pageable.getPageSize();
    };
}
```

### 3.3 Multiple Cache Managers

```java
// Khi cần cả local cache và Redis cache
@Configuration
@EnableCaching
public class CacheConfig {

    @Bean
    @Primary
    public CacheManager localCacheManager() {
        // Caffeine cho hot data, low-latency
        return new CaffeineCacheManager(...);
    }

    @Bean("redisCacheManager")
    public CacheManager redisCacheManager(RedisConnectionFactory factory) {
        // Redis cho shared data giữa instances
        return RedisCacheManager.builder(factory)
            .cacheDefaults(RedisCacheConfiguration.defaultCacheConfig()
                .entryTtl(Duration.ofMinutes(30)))
            .build();
    }
}

// Sử dụng: chỉ định cache manager
@Cacheable(value = "products", cacheManager = "localCacheManager")
public Product findById(Long id) { ... }

@Cacheable(value = "sessions", cacheManager = "redisCacheManager")
public Session findSession(String sessionId) { ... }
```

---

## 4. Distributed Cache — Redis

### 4.1 Cấu hình cơ bản

```yaml
# application.yml
spring:
  redis:
    host: redis-host
    port: 6379
    timeout: 2000ms
    lettuce:
      pool:
        max-active: 20
        max-idle: 10
        min-idle: 5
```

```java
@Configuration
public class RedisCacheConfig {

    @Bean
    public RedisCacheManager redisCacheManager(RedisConnectionFactory factory) {
        RedisCacheConfiguration defaultConfig = RedisCacheConfiguration.defaultCacheConfig()
            .entryTtl(Duration.ofMinutes(30))
            .serializeKeysWith(RedisSerializationContext.SerializationPair
                .fromSerializer(new StringRedisSerializer()))
            .serializeValuesWith(RedisSerializationContext.SerializationPair
                .fromSerializer(new GenericJackson2JsonRedisSerializer()))
            .disableCachingNullValues();  // không cache null

        Map<String, RedisCacheConfiguration> perCacheConfig = Map.of(
            "products", defaultConfig.entryTtl(Duration.ofHours(1)),
            "sessions", defaultConfig.entryTtl(Duration.ofMinutes(15)),
            "shortLived", defaultConfig.entryTtl(Duration.ofMinutes(1))
        );

        return RedisCacheManager.builder(factory)
            .cacheDefaults(defaultConfig)
            .withInitialCacheConfigurations(perCacheConfig)
            .build();
    }
}
```

### 4.2 Khi nào upgrade từ Local → Redis

```
Cần Redis khi:
✅ Multiple instances (pods) cần share cache
✅ Cache survive restart (persistence)
✅ Cache size > available heap (off-heap storage)
✅ Cần pub/sub cho cache invalidation

Giữ Local khi:
✅ Single instance hoặc mỗi instance cache riêng OK
✅ Latency requirement < 1ms (Redis ~1-2ms network)
✅ Data size nhỏ, fit in heap
```

---

## 5. Cache Invalidation Strategies

### 5.1 TTL-Based (Time-To-Live)

```java
// Đơn giản nhất — data tự expire sau thời gian
Caffeine.newBuilder().expireAfterWrite(Duration.ofMinutes(10))
```

**Khi nào dùng:** Data thay đổi ít, tolerance stale vài phút.

### 5.2 Event-Based Invalidation

```java
// Khi data thay đổi → evict cache ngay lập tức
@Service
public class ProductService {

    @CacheEvict(value = "products", key = "#product.id")
    @Transactional
    public Product updateProduct(Product product) {
        return productRepository.save(product);
    }
}

// Cross-service invalidation qua event
@Component
public class ProductCacheInvalidator {

    @Autowired
    private CacheManager cacheManager;

    // Khi nhận event từ service khác (Kafka/RabbitMQ)
    @EventListener
    public void onProductUpdated(ProductUpdatedEvent event) {
        Cache cache = cacheManager.getCache("products");
        if (cache != null) {
            cache.evict(event.getProductId());
        }
    }
}
```

### 5.3 Cache Warming — Preload on Startup

```java
@Component
public class CacheWarmer {

    @Autowired private ProductService productService;
    @Autowired private CategoryService categoryService;

    @EventListener(ApplicationReadyEvent.class)
    public void warmCaches() {
        log.info("Warming caches...");

        // Load top products vào cache
        productService.findTopProducts(1000);

        // Load tất cả categories (small dataset)
        categoryService.findAll();

        log.info("Cache warming completed");
    }
}
```

---

## 6. SAFETY — Cache Pitfalls & Solutions

### 6.1 Cache Stampede (Thundering Herd)

```
Vấn đề: Popular key expire → 100 threads cùng query DB → DB overload

Giải pháp:
1. refreshAfterWrite (Caffeine) — async refresh trước khi expire
2. Lock-based loading — chỉ 1 thread load, còn lại chờ
3. Probabilistic early expiration — random expire trước TTL
```

```java
// Giải pháp 1: Caffeine refreshAfterWrite (khuyến nghị)
Caffeine.newBuilder()
    .refreshAfterWrite(Duration.ofMinutes(5))    // soft refresh
    .expireAfterWrite(Duration.ofMinutes(30))     // hard expire
    .build(key -> loadFromDB(key));

// Giải pháp 2: Synchronized loading (Spring Cache default cho Caffeine)
// Caffeine đã handle: chỉ 1 thread load, thread khác chờ kết quả
```

### 6.2 Cache Penetration

```
Vấn đề: Query key không tồn tại → luôn miss cache → luôn query DB
Ví dụ: attacker query random non-existent IDs

Giải pháp: Cache null/empty value với TTL ngắn
```

```java
@Cacheable(value = "products", key = "#productId", unless = "false")
// unless = "false" → luôn cache, kể cả null
// Hoặc: return Optional.empty() và cache Optional
public Optional<Product> findById(Long productId) {
    return productRepository.findById(productId);
}

// Hoặc: Caffeine cho phép cache null value
Cache<Long, Product> cache = Caffeine.newBuilder()
    .maximumSize(10_000)
    .expireAfterWrite(Duration.ofMinutes(10))
    .build();
// cache.put(id, null) — hợp lệ
```

### 6.3 Cache + @Transactional Inconsistency

```
Vấn đề:
1. @CacheEvict chạy TRƯỚC method body
2. Method body update DB
3. Nếu DB update fail → cache đã evict nhưng data chưa thay đổi
4. Next read → load data cũ vào cache → OK
NHƯNG nếu order ngược:
1. DB update thành công
2. Cache evict fail (rare nhưng possible)
→ Stale data trong cache
```

```java
// GIẢI PHÁP: Evict SAU transaction commit
@Service
public class ProductService {

    @Transactional
    public Product updateProduct(Product product) {
        Product saved = productRepository.save(product);

        // Evict sau khi transaction commit
        TransactionSynchronizationManager.registerSynchronization(
            new TransactionSynchronization() {
                @Override
                public void afterCommit() {
                    cacheManager.getCache("products").evict(product.getId());
                }
            });

        return saved;
    }
}

// HOẶC: dùng @TransactionalEventListener
@Transactional
public Product updateProduct(Product product) {
    Product saved = productRepository.save(product);
    eventPublisher.publishEvent(new ProductUpdatedEvent(saved.getId()));
    return saved;
}

@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
public void onProductUpdated(ProductUpdatedEvent event) {
    cacheManager.getCache("products").evict(event.getProductId());
}
```

### 6.4 OOM từ Unbounded Cache

```java
// ❌ NGUY HIỂM — không set max size
Cache<String, Object> cache = Caffeine.newBuilder()
    .expireAfterWrite(Duration.ofHours(1))
    .build();
// Nếu có triệu key unique → triệu entries → OOM

// ✅ AN TOÀN — luôn set maximumSize
Cache<String, Object> cache = Caffeine.newBuilder()
    .maximumSize(10_000)                          // BẮT BUỘC
    .expireAfterWrite(Duration.ofHours(1))
    .build();
```

---

## 7. Cache Monitoring

```java
// Caffeine stats + Micrometer
@Bean
public CacheMetricsRegistrar cacheMetricsRegistrar(CacheManager cacheManager,
                                                     MeterRegistry meterRegistry) {
    // Spring Boot Actuator tự register cache metrics nếu recordStats() bật
    return new CacheMetricsRegistrar(meterRegistry);
}
```

**Key cache metrics:**
| Metric | Ý nghĩa | Healthy range |
|---|---|---|
| `cache.gets{result=hit}` | Cache hit count | — |
| `cache.gets{result=miss}` | Cache miss count | — |
| Hit ratio | hit / (hit + miss) | > 80% cho hot data |
| `cache.size` | Current entries | < maximumSize |
| `cache.evictions` | Eviction count | Stable, not spiking |

---

## 8. SAFETY Checklist — Caching

- [ ] Mọi cache có `maximumSize` (Caffeine) hoặc `maxmemory` (Redis)
- [ ] TTL phù hợp nghiệp vụ — không quá dài (stale), không quá ngắn (miss nhiều)
- [ ] Hot key dùng `refreshAfterWrite` tránh stampede
- [ ] Null/empty value được cache với TTL ngắn (tránh penetration)
- [ ] Cache eviction đồng bộ với transaction (evict after commit)
- [ ] Cache metrics bật và monitor (hit ratio, size, evictions)
- [ ] Cache warming cho critical data khi startup
- [ ] Serialization test cho Redis cache (object phải serializable)