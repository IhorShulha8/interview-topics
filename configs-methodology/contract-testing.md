# Contract Testing — Контрактне тестування інтеграцій

## Metadata
- **Джерело:** proselyte.net/service-integration-contract-test
- **Тема:** Contract Testing, Pact, Spring Cloud Contract, Microservices Testing
- **Дата:** July 2025
- **Рівень:** Middle/Senior

---

## Проблема: Інтеграційне тестування мікросервісів

```
Traditional E2E Testing:
┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐
│Service A│ → │Service B│ → │Service C│ → │Service D│
└─────────┘    └─────────┘    └─────────┘    └─────────┘
     ↓              ↓              ↓              ↓
   [DB A]        [DB B]        [DB C]        [DB D]

Проблеми:
❌ Повільні (секунди/хвилини на тест)
❌ Flaky (нестабільні)
❌ Складні в підтримці
❌ Важко знайти причину збою
❌ Потрібні всі сервіси правильних версій
```

---

## Що таке Contract Testing?

**Contract Testing** — перевірка взаємодії між сервісами через **контракт**, без піднімання всієї системи.

```
Consumer-Driven Contract Testing:

┌──────────────┐                    ┌──────────────┐
│   Consumer   │  ←── Contract ──→  │   Provider   │
│ (OrderSvc)   │                    │ (PaymentSvc) │
└──────────────┘                    └──────────────┘
       │                                   │
       ▼                                   ▼
┌──────────────┐                    ┌──────────────┐
│ Mock Provider│                    │ Verify Tests │
│ (WireMock)   │                    │ (Real API)   │
└──────────────┘                    └──────────────┘
```

**Принцип:**
1. Consumer визначає очікування (контракт)
2. Consumer тестує свій код з mock provider
3. Контракт передається Provider
4. Provider запускає verification тести
5. При порушенні — build fails

---

## Порівняння типів тестів

| Тип | Scope | Швидкість | Надійність | Знаходить |
|-----|-------|-----------|------------|-----------|
| **Unit** | Клас/метод | Дуже швидко | Стабільні | Логічні помилки |
| **Contract** | API взаємодія | Швидко | Стабільні | Несумісність API |
| **Integration** | Кілька сервісів | Повільно | Flaky | Інтеграційні баги |
| **E2E** | Вся система | Дуже повільно | Дуже flaky | Бізнес-сценарії |

**Contract тести заповнюють gap** між unit та integration тестами.

---

## Spring Cloud Contract

### Залежності (Provider)

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-contract-verifier</artifactId>
    <scope>test</scope>
</dependency>

<plugin>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-contract-maven-plugin</artifactId>
    <extensions>true</extensions>
    <configuration>
        <baseClassForTests>
            com.example.payment.ContractTestBase
        </baseClassForTests>
    </configuration>
</plugin>
```

### REST Contract (Groovy DSL)

```groovy
// contracts/PaymentContract.groovy
Contract.make {
    description "Should process payment and return 201"
    
    request {
        method 'POST'
        url '/payments'
        body([
            orderId: 12345,
            amount: 100.00
        ])
        headers {
            contentType(applicationJson())
        }
    }
    
    response {
        status 201
        body([
            paymentId: $(regex('[a-f0-9-]{36}')),
            orderId: 12345,
            status: "CONFIRMED"
        ])
        headers {
            contentType(applicationJson())
        }
    }
}
```

### Provider Base Class

```java
@SpringBootTest(webEnvironment = WebEnvironment.MOCK)
@AutoConfigureMockMvc
public abstract class ContractTestBase {
    
    @Autowired
    private WebApplicationContext context;
    
    @BeforeEach
    void setup() {
        RestAssuredMockMvc.webAppContextSetup(context);
    }
}
```

### Consumer Test (Stub Runner)

```java
@SpringBootTest
@AutoConfigureStubRunner(
    ids = "com.example:payment-service:+:stubs:8090",
    stubsMode = StubRunnerProperties.StubsMode.LOCAL
)
class OrderServiceTest {
    
    @Autowired
    private PaymentClient paymentClient;
    
    @Test
    void shouldCallPaymentService() {
        // WireMock stub автоматично піднятий на порту 8090
        PaymentResponse response = paymentClient.processPayment(
            new PaymentRequest(12345L, BigDecimal.valueOf(100.00))
        );
        
        assertThat(response.getStatus()).isEqualTo("CONFIRMED");
        assertThat(response.getPaymentId()).isNotNull();
    }
}
```

---

## Kafka Contract (Messaging)

### Contract для події

```groovy
Contract.make {
    description "Publishes PaymentConfirmed event"
    label 'paymentConfirmedEvent'
    
    input {
        triggeredBy('confirmPayment()')
    }
    
    outputMessage {
        sentTo('payments-topic')
        headers {
            header('contentType': 'application/json')
        }
        body([
            orderId: $(regex('[a-f0-9-]{36}')),
            paymentId: $(regex('[a-f0-9-]{36}')),
            status: "CONFIRMED"
        ])
    }
}
```

### Provider Test Base (Messaging)

```java
@SpringBootTest
@AutoConfigureMessageVerifier
public abstract class MessagingContractBase {
    
    @Autowired
    private PaymentService paymentService;
    
    // Метод викликається з контракту через triggeredBy
    public void confirmPayment() {
        paymentService.confirmPayment(
            UUID.randomUUID(), 
            UUID.randomUUID()
        );
    }
}
```

### Consumer Test (Kafka + Testcontainers)

```java
@SpringBootTest
@Testcontainers
@AutoConfigureStubRunner(
    ids = "com.example:payment-service:+:stubs",
    stubsMode = StubRunnerProperties.StubsMode.LOCAL
)
class OrderEventHandlerTest {
    
    @Container
    static KafkaContainer kafka = new KafkaContainer(
        DockerImageName.parse("confluentinc/cp-kafka:7.4.0")
    );
    
    @Autowired
    private StubTrigger stubTrigger;
    
    @Autowired
    private OrderRepository orderRepository;
    
    @DynamicPropertySource
    static void kafkaProperties(DynamicPropertyRegistry registry) {
        registry.add("spring.kafka.bootstrap-servers", kafka::getBootstrapServers);
    }
    
    @Test
    void shouldProcessPaymentConfirmedEvent() {
        // Arrange: create order
        Order order = orderRepository.save(new Order(Status.PENDING));
        
        // Act: trigger contract event
        stubTrigger.trigger("paymentConfirmedEvent");
        
        // Assert: order status updated
        await().atMost(5, SECONDS).untilAsserted(() -> {
            Order updated = orderRepository.findById(order.getId()).get();
            assertThat(updated.getStatus()).isEqualTo(Status.PAID);
        });
    }
}
```

---

## Pact Framework

### Consumer Test (Pact JVM)

```java
@ExtendWith(PactConsumerTestExt.class)
@PactTestFor(providerName = "PaymentService", port = "8080")
class PaymentClientPactTest {
    
    @Pact(consumer = "OrderService")
    public RequestResponsePact createPact(PactDslWithProvider builder) {
        return builder
            .given("payment exists")
            .uponReceiving("a request for payment")
                .path("/payments")
                .method("POST")
                .body(new PactDslJsonBody()
                    .integerType("orderId", 12345)
                    .decimalType("amount", 100.00))
            .willRespondWith()
                .status(201)
                .body(new PactDslJsonBody()
                    .uuid("paymentId")
                    .integerType("orderId", 12345)
                    .stringType("status", "CONFIRMED"))
            .toPact();
    }
    
    @Test
    @PactTestFor(pactMethod = "createPact")
    void testPaymentClient(MockServer mockServer) {
        PaymentClient client = new PaymentClient(mockServer.getUrl());
        
        PaymentResponse response = client.processPayment(
            new PaymentRequest(12345L, BigDecimal.valueOf(100.00))
        );
        
        assertThat(response.getStatus()).isEqualTo("CONFIRMED");
    }
}
```

### Provider Verification

```java
@Provider("PaymentService")
@PactBroker(url = "https://pact-broker.example.com")
@SpringBootTest(webEnvironment = WebEnvironment.RANDOM_PORT)
class PaymentServicePactVerificationTest {
    
    @LocalServerPort
    private int port;
    
    @BeforeEach
    void setup(PactVerificationContext context) {
        context.setTarget(new HttpTestTarget("localhost", port));
    }
    
    @TestTemplate
    @ExtendWith(PactVerificationInvocationContextProvider.class)
    void verifyPact(PactVerificationContext context) {
        context.verifyInteraction();
    }
    
    @State("payment exists")
    void setupPaymentExists() {
        // Setup test data
    }
}
```

---

## Pact Broker

```
┌─────────────┐     publish      ┌─────────────┐
│  Consumer   │ ───────────────→ │ Pact Broker │
│  (CI/CD)    │                  │             │
└─────────────┘                  └──────┬──────┘
                                        │
                                  verify│
                                        ▼
                                 ┌─────────────┐
                                 │  Provider   │
                                 │  (CI/CD)    │
                                 └─────────────┘
```

### CLI Commands

```bash
# Publish contract
pact-broker publish ./pacts \
  --consumer-app-version $GIT_COMMIT \
  --broker-base-url https://broker.example.com \
  --tag main

# Can I Deploy?
pact-broker can-i-deploy \
  --pacticipant OrderService \
  --version $GIT_COMMIT \
  --to production
```

---

## CI/CD Integration

```yaml
# GitHub Actions
name: Contract Tests

on: [push, pull_request]

jobs:
  consumer-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Run Consumer Contract Tests
        run: ./mvnw test -Dtest=*PactTest
        
      - name: Publish Pacts
        run: |
          pact-broker publish ./target/pacts \
            --consumer-app-version ${{ github.sha }} \
            --broker-base-url ${{ secrets.PACT_BROKER_URL }}
            
  provider-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Verify Provider
        run: ./mvnw test -Dtest=*VerificationTest
        
      - name: Can I Deploy?
        run: |
          pact-broker can-i-deploy \
            --pacticipant PaymentService \
            --version ${{ github.sha }} \
            --to production
```

---

## Best Practices

### ✅ Рекомендації

| Практика | Опис |
|----------|------|
| **Consumer-driven** | Consumer визначає контракт |
| **Minimal contracts** | Тільки необхідні поля |
| **Use matchers** | regex, type замість exact values |
| **Version contracts** | Семантичне версіонування |
| **CI/CD integration** | Автоматична верифікація |
| **Pact Broker** | Централізоване сховище |

### ❌ Антипатерни

| Антипатерн | Проблема |
|------------|----------|
| **Over-specified** | Brittle тести |
| **Testing implementation** | Контракт = interface, не implementation |
| **Skipping provider verify** | Фальшива впевненість |
| **Manual contract sharing** | Рассинхрон версій |

---

## Що тестувати в Contract Tests?

### ✅ Тестувати

```
• HTTP method, URL, status codes
• Request/Response structure
• Required fields
• Data types
• Error responses
```

### ❌ НЕ тестувати

```
• Business logic
• Database state
• Performance
• Security (окремо)
• Full E2E scenarios
```

---

## Порівняння: Spring Cloud Contract vs Pact

| Аспект | Spring Cloud Contract | Pact |
|--------|----------------------|------|
| **Ecosystem** | Spring | Language-agnostic |
| **DSL** | Groovy/YAML/Java | JSON/Code |
| **Contract storage** | Maven/Git | Pact Broker |
| **Messaging** | Kafka, RabbitMQ | HTTP primarily |
| **Learning curve** | Середня | Низька |
| **Maturity** | Стабільний | Дуже зрілий |

---

## Interview Focus 🎯

### Часті питання

1. **Що таке Contract Testing?**
   - Перевірка API взаємодії через контракт
   - Consumer визначає очікування
   - Provider верифікує

2. **Consumer-Driven vs Provider-Driven?**
   - CDC: Consumer пише контракт
   - Provider-Driven: Provider публікує spec (OpenAPI)

3. **Contract vs Integration tests?**
   - Contract: ізольовано, швидко, стабільно
   - Integration: разом, повільно, flaky

4. **Як працює Pact?**
   - Consumer створює контракт → Pact Broker
   - Provider завантажує → verification tests

5. **Can-I-Deploy?**
   - Перевірка сумісності перед деплоєм
   - Pact Broker порівнює версії

---

## Agent Notes 🤖

### Критичні концепції

1. **Contract = API agreement** між consumer і provider
2. **Consumer-driven** — consumer визначає потреби
3. **Isolation** — тестування без реальних залежностей
4. **Stub/Mock** — емуляція provider на стороні consumer
5. **Verification** — перевірка provider проти контракту

### Зв'язок з іншими темами

- **Microservices** — основний use case
- **API Gateway** — routing, aggregation
- **CI/CD** — automated verification
- **Testcontainers** — Kafka для messaging contracts
- **OpenAPI** — alternative for provider contracts
- **WireMock** — stub server для HTTP
