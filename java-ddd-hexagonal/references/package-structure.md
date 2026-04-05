# Package Structure — Single Module Maven chi tiết

## 1. POM.xml

Một module duy nhất, chứa tất cả dependency.

```xml
<!-- order-service/pom.xml -->
<project>
    <groupId>com.company</groupId>
    <artifactId>order-service</artifactId>
    <version>1.0.0-SNAPSHOT</version>
    <packaging>jar</packaging>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <!-- Java 21 + Spring Boot 3.2 cho service mới -->
        <!-- Java 11 + Spring Boot 2.7 cho service cũ -->
        <version>3.2.x</version>
    </parent>

    <properties>
        <java.version>21</java.version>
    </properties>

    <dependencies>
        <!-- Spring Boot -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-validation</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-amqp</artifactId>
        </dependency>

        <!-- MSSQL -->
        <dependency>
            <groupId>com.microsoft.sqlserver</groupId>
            <artifactId>mssql-jdbc</artifactId>
        </dependency>

        <!-- Test -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>com.tngtech.archunit</groupId>
            <artifactId>archunit-junit5</artifactId>
            <version>1.3.0</version>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
```

---

## 2. Full Package Structure

```
order-service/
├── pom.xml
├── src/
│   ├── main/
│   │   ├── java/com/company/order/
│   │   │   │
│   │   │   ├── domain/                          ← PURE JAVA. Không Spring/JPA
│   │   │   │   ├── model/
│   │   │   │   │   ├── Order.java                  (Aggregate Root)
│   │   │   │   │   ├── OrderItem.java              (Entity trong aggregate)
│   │   │   │   │   ├── OrderStatus.java            (Enum)
│   │   │   │   │   ├── OrderId.java                (Value Object — typed ID)
│   │   │   │   │   ├── CustomerId.java             (Value Object — typed ID)
│   │   │   │   │   ├── Money.java                  (Value Object)
│   │   │   │   │   ├── Address.java                (Value Object)
│   │   │   │   │   └── Quantity.java               (Value Object)
│   │   │   │   ├── event/
│   │   │   │   │   ├── OrderCreatedEvent.java      (Domain Event)
│   │   │   │   │   ├── OrderConfirmedEvent.java
│   │   │   │   │   └── OrderCancelledEvent.java
│   │   │   │   ├── exception/
│   │   │   │   │   ├── OrderNotFoundException.java
│   │   │   │   │   └── OrderCannotBeCancelledException.java
│   │   │   │   ├── repository/
│   │   │   │   │   └── OrderRepository.java        (Port interface)
│   │   │   │   └── service/
│   │   │   │       └── PricingDomainService.java   (Pure business logic)
│   │   │   │
│   │   │   ├── application/                     ← Orchestration. Use case + DTO
│   │   │   │   ├── port/
│   │   │   │   │   ├── in/
│   │   │   │   │   │   ├── CreateOrderUseCase.java
│   │   │   │   │   │   ├── CancelOrderUseCase.java
│   │   │   │   │   │   └── GetOrderUseCase.java
│   │   │   │   │   └── out/
│   │   │   │   │       ├── PaymentPort.java
│   │   │   │   │       ├── InventoryPort.java
│   │   │   │   │       └── EventPublisherPort.java
│   │   │   │   ├── service/
│   │   │   │   │   ├── OrderApplicationService.java
│   │   │   │   │   └── OrderQueryService.java
│   │   │   │   └── dto/
│   │   │   │       ├── command/
│   │   │   │       │   ├── CreateOrderCommand.java
│   │   │   │       │   └── CancelOrderCommand.java
│   │   │   │       ├── query/
│   │   │   │       │   └── OrdersByCustomerQuery.java
│   │   │   │       └── response/
│   │   │   │           ├── OrderResponse.java
│   │   │   │           └── OrderDetailResponse.java
│   │   │   │
│   │   │   ├── adapter/                         ← TẤT CẢ framework code
│   │   │   │   ├── in/
│   │   │   │   │   ├── web/
│   │   │   │   │   │   ├── OrderController.java
│   │   │   │   │   │   ├── OrderRequest.java
│   │   │   │   │   │   └── OrderWebMapper.java
│   │   │   │   │   └── messaging/
│   │   │   │   │       ├── OrderEventConsumer.java
│   │   │   │   │       └── PaymentCompletedMessage.java
│   │   │   │   └── out/
│   │   │   │       ├── persistence/
│   │   │   │       │   ├── entity/
│   │   │   │       │   │   ├── OrderJpaEntity.java
│   │   │   │       │   │   └── OrderItemJpaEntity.java
│   │   │   │       │   ├── repository/
│   │   │   │       │   │   └── SpringDataOrderRepository.java
│   │   │   │       │   ├── mapper/
│   │   │   │       │   │   └── OrderPersistenceMapper.java
│   │   │   │       │   └── JpaOrderRepositoryAdapter.java
│   │   │   │       ├── messaging/
│   │   │   │       │   ├── RabbitOrderEventPublisher.java
│   │   │   │       │   └── OrderEventMessage.java
│   │   │   │       └── external/
│   │   │   │           ├── PaymentGatewayAdapter.java
│   │   │   │           ├── PaymentGatewayClient.java
│   │   │   │           └── PaymentGatewayResponse.java
│   │   │   │
│   │   │   └── config/                          ← Bootstrap + Configuration
│   │   │       ├── OrderServiceApplication.java
│   │   │       ├── DomainServiceConfig.java
│   │   │       ├── SecurityConfig.java
│   │   │       └── RabbitMQConfig.java
│   │   │
│   │   └── resources/
│   │       ├── application.yml
│   │       ├── application-dev.yml
│   │       ├── application-prod.yml
│   │       └── logback-spring.xml
│   │
│   └── test/java/com/company/order/
│       ├── domain/                              ← Unit test domain (KHÔNG Spring)
│       │   ├── model/
│       │   │   ├── OrderTest.java
│       │   │   └── MoneyTest.java
│       │   └── service/
│       │       └── PricingDomainServiceTest.java
│       ├── application/
│       │   └── service/
│       │       └── OrderApplicationServiceTest.java  (mock port)
│       ├── adapter/
│       │   ├── in/web/
│       │   │   └── OrderControllerTest.java    (@WebMvcTest)
│       │   └── out/persistence/
│       │       └── JpaOrderRepositoryAdapterTest.java (@DataJpaTest)
│       └── architecture/
│           └── ArchitectureTest.java            ← ArchUnit dependency rule test
```

---

## 3. Domain Package Rules

Domain package KHÔNG được import:

```java
// CẤM trong domain package
import org.springframework.*;           // Spring framework
import jakarta.persistence.*;           // JPA
import com.fasterxml.jackson.*;         // Jackson
import lombok.*;                        // Lombok
import com.company.order.adapter.*;     // Adapter package
import com.company.order.config.*;      // Config package
```

Domain package ĐƯỢC import:

```java
// ĐƯỢC trong domain package
import java.util.*;                     // Java SE
import java.time.*;                     // Java SE
import java.math.*;                     // Java SE
import com.company.order.domain.*;      // Chính nó
import com.company.shared.*;            // Shared kernel (nếu có)
```

**Tại sao Domain Service không dùng `@Service`?**

Domain service là pure Java class, không dùng Spring annotation.
Config package tạo bean thủ công:

```java
// config/DomainServiceConfig.java
@Configuration
public class DomainServiceConfig {

    @Bean
    public PricingDomainService pricingDomainService() {
        return new PricingDomainService();
    }

    // Domain service có dependency thì inject qua constructor
    @Bean
    public OrderCreationService orderCreationService(PricingDomainService pricing) {
        return new OrderCreationService(pricing);
    }
}
```

---

## 4. Application Package Rules

Application package KHÔNG được import:

```java
// CẤM trong application package
import com.company.order.adapter.*;     // Adapter package
import com.company.order.config.*;      // Config package
```

Application package ĐƯỢC import:

```java
import com.company.order.domain.*;      // Domain package
import com.company.order.application.*; // Chính nó
import org.springframework.stereotype.Service;      // OK — annotation nhẹ
import org.springframework.transaction.annotation.*; // OK — @Transactional
import jakarta.validation.*;            // OK — validation API
```

---

## 5. ArchUnit Test — Enforce Dependency Rule

```java
// test/architecture/ArchitectureTest.java
@AnalyzeClasses(packages = "com.company.order")
class ArchitectureTest {

    // === DOMAIN RULES ===

    @ArchTest
    static final ArchRule domain_should_not_depend_on_application =
        noClasses()
            .that().resideInAPackage("..domain..")
            .should().dependOnClassesThat()
            .resideInAPackage("..application..");

    @ArchTest
    static final ArchRule domain_should_not_depend_on_adapter =
        noClasses()
            .that().resideInAPackage("..domain..")
            .should().dependOnClassesThat()
            .resideInAPackage("..adapter..");

    @ArchTest
    static final ArchRule domain_should_not_depend_on_config =
        noClasses()
            .that().resideInAPackage("..domain..")
            .should().dependOnClassesThat()
            .resideInAPackage("..config..");

    @ArchTest
    static final ArchRule domain_should_not_use_spring_or_jpa =
        noClasses()
            .that().resideInAPackage("..domain..")
            .should().dependOnClassesThat()
            .resideInAnyPackage(
                "org.springframework..",
                "jakarta.persistence..",
                "javax.persistence..",
                "com.fasterxml.jackson..",
                "lombok.."
            );

    // === APPLICATION RULES ===

    @ArchTest
    static final ArchRule application_should_not_depend_on_adapter =
        noClasses()
            .that().resideInAPackage("..application..")
            .should().dependOnClassesThat()
            .resideInAPackage("..adapter..");

    @ArchTest
    static final ArchRule application_should_not_depend_on_config =
        noClasses()
            .that().resideInAPackage("..application..")
            .should().dependOnClassesThat()
            .resideInAPackage("..config..");

    // === NAMING RULES ===

    @ArchTest
    static final ArchRule controllers_should_be_in_adapter_web =
        classes()
            .that().haveSimpleNameEndingWith("Controller")
            .should().resideInAPackage("..adapter.in.web..");

    @ArchTest
    static final ArchRule jpa_entities_should_be_in_adapter_persistence =
        classes()
            .that().areAnnotatedWith(jakarta.persistence.Entity.class)
            .should().resideInAPackage("..adapter.out.persistence..");

    @ArchTest
    static final ArchRule domain_model_should_not_have_jpa_annotation =
        classes()
            .that().resideInAPackage("..domain.model..")
            .should().notBeAnnotatedWith(jakarta.persistence.Entity.class)
            .andShould().notBeAnnotatedWith(jakarta.persistence.Table.class);

    // === LAYER DEFINITION (tổng hợp) ===

    @ArchTest
    static final ArchRule layer_dependencies_are_respected =
        layeredArchitecture()
            .consideringAllDependencies()
            .layer("Domain").definedBy("..domain..")
            .layer("Application").definedBy("..application..")
            .layer("Adapter").definedBy("..adapter..")
            .layer("Config").definedBy("..config..")

            .whereLayer("Domain").mayOnlyBeAccessedByLayers(
                "Application", "Adapter", "Config")
            .whereLayer("Application").mayOnlyBeAccessedByLayers(
                "Adapter", "Config")
            .whereLayer("Adapter").mayOnlyBeAccessedByLayers("Config");
}
```

**Chạy trong CI/CD:** Test này chạy cùng `mvn test`. Nếu bất kỳ class nào
vi phạm dependency rule → build FAIL → reviewer dễ phát hiện.

---

## 6. Code Review Checklist — Dependency Rule

Khi review PR, kiểm tra import statement:

- [ ] File trong `domain/` có import `org.springframework.*` không? → **REJECT**
- [ ] File trong `domain/` có import `jakarta.persistence.*` không? → **REJECT**
- [ ] File trong `domain/` có import `adapter.*` không? → **REJECT**
- [ ] File trong `application/` có import `adapter.*` không? → **REJECT**
- [ ] Class có `@Entity` nằm trong `domain.model` không? → **REJECT** (phải ở `adapter.out.persistence`)
- [ ] Domain entity có `@Data`/`@Builder` (Lombok) không? → **REJECT**
- [ ] Controller có gọi thẳng repository không? → **REJECT** (phải qua use case)

---

## 7. Tại sao Single Module + Package Separation?

**So với Multi-module Maven:**

| Tiêu chí               | Single Module         | Multi-module            |
|-------------------------|-----------------------|-------------------------|
| Setup complexity        | Thấp                  | Cao                     |
| Build speed             | Nhanh                 | Chậm hơn                |
| IDE navigation          | Đơn giản              | Cần switch module       |
| Onboarding dev mới      | Dễ                    | Cần hiểu module system  |
| Dependency enforcement  | ArchUnit (test-time)  | Maven (compile-time)    |
| Refactoring             | Dễ (cùng project)     | Khó hơn (cross-module)  |
| Tách deploy riêng layer | Không                 | Có thể                  |

**Khi nào nên chuyển sang Multi-module:**
- Team > 10 dev cùng làm 1 service
- Domain module cần share giữa nhiều service
- Cần enforce dependency rule ở compile-time (không chỉ test-time)

Với team hiện tại và giai đoạn chuyển đổi, single module đủ hiệu quả
và giảm friction cho dev đang làm quen với DDD/Hexagonal.
