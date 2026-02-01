# Testcontainers — Local Development & Integration Testing

## Metadata
- **Джерело:** testcontainers.com, bsideup.github.io
- **Тема:** Testcontainers, Integration Testing, Local Development, Docker
- **Дата:** 2025
- **Рівень:** Middle/Senior

---

## Проблема: Тестування з реальними залежностями

```
Традиційний підхід:

Developer Machine
┌──────────────────────────────────────────────┐
│  App                                         │
│  ┌────────────┐                              │
│  │ Unit Tests │ → Mock DB, Mock Kafka        │  ❌ Not real behavior
│  └────────────┘                              │
│  ┌────────────┐                              │
│  │Integration │ → H2 in-memory               │  ❌ Different from prod
│  │   Tests    │                              │
│  └────────────┘                              │
└──────────────────────────────────────────────┘

Shared Test Environment
┌──────────────────────────────────────────────┐
│  PostgreSQL, Kafka, Redis...                 │  ❌ Shared state
│  (manually managed)                          │  ❌ Port conflicts
└──────────────────────────────────────────────┘
```

**Проблеми:**
- H2 ≠ PostgreSQL (різний SQL dialect)
- Shared environment → test data pollution
- Manual setup → "works on my machine"
- CI/CD потребує pre-provisioned infra

---

## Testcontainers — рішення

```
Testcontainers Approach:

Test Code
    │
    ▼
┌─────────────────────────────────────────┐
│  Testcontainers Library                 │
│  ┌─────────────┐ ┌─────────────┐       │
│  │ PostgreSQL  │ │    Kafka    │  ...  │
│  │  Container  │ │  Container  │       │
│  └─────────────┘ └─────────────┘       │
└────────────────────┬────────────────────┘
                     │
                     ▼
              Docker Engine
```

**Переваги:**
- Real services (PostgreSQL, Kafka, Redis...)
- Isolated per test/suite
- Automatic cleanup (Ryuk sidecar)
- Same environment: dev = CI = prod

---

## Базовий приклад (Spring Boot + JUnit 5)

### Dependencies

```xml
<dependency>
    <groupId>org.testcontainers</groupId>
    <artifactId>testcontainers</artifactId>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>org.testcontainers</groupId>
    <artifactId>postgresql</artifactId>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>org.testcontainers</groupId>
    <artifactId>junit-jupiter</artifactId>
    <scope>test</scope>
</dependency>
```

### Basic Test

```java
@SpringBootTest
@Testcontainers
class OrderRepositoryTest {
    
    @Container
    static PostgreSQLContainer<?> postgres = 
        new PostgreSQLContainer<>("postgres:16-alpine");
    
    @DynamicPropertySource
    static void configureProperties(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", postgres::getJdbcUrl);
        registry.add("spring.datasource.username", postgres::getUsername);
        registry.add("spring.datasource.password", postgres::getPassword);
    }
    
    @Autowired
    private OrderRepository orderRepository;
    
    @Test
    void shouldSaveOrder() {
        Order order = new Order("item-1", BigDecimal.TEN);
        Order saved = orderRepository.save(order);
        
        assertThat(saved.getId()).isNotNull();
    }
}
```

### Spring Boot 3.1+ (ServiceConnection)

```java
@SpringBootTest
@Testcontainers
class OrderRepositoryTest {
    
    @Container
    @ServiceConnection  // Auto-configures datasource
    static PostgreSQLContainer<?> postgres = 
        new PostgreSQLContainer<>("postgres:16-alpine");
    
    @Autowired
    private OrderRepository orderRepository;
    
    @Test
    void shouldSaveOrder() {
        // Test with real PostgreSQL
    }
}
```

---

## Multiple Containers

```java
@SpringBootTest
@Testcontainers
abstract class AbstractIntegrationTest {
    
    @Container
    @ServiceConnection
    static PostgreSQLContainer<?> postgres = 
        new PostgreSQLContainer<>("postgres:16-alpine");
    
    @Container
    static KafkaContainer kafka = 
        new KafkaContainer(DockerImageName.parse("confluentinc/cp-kafka:7.4.0"));
    
    @Container
    static GenericContainer<?> redis = 
        new GenericContainer<>("redis:7-alpine")
            .withExposedPorts(6379);
    
    @DynamicPropertySource
    static void configureProperties(DynamicPropertyRegistry registry) {
        registry.add("spring.kafka.bootstrap-servers", kafka::getBootstrapServers);
        registry.add("spring.data.redis.host", redis::getHost);
        registry.add("spring.data.redis.port", redis::getFirstMappedPort);
    }
}
```

---

## Local Development (не тільки тести)

### TestApplication для локальної розробки

```java
// src/test/java/com/example/TestApplication.java
public class TestApplication {
    
    public static void main(String[] args) {
        // Start containers before Spring Boot
        var postgres = new PostgreSQLContainer<>("postgres:16-alpine")
            .withReuse(true);  // Reuse between restarts
        var kafka = new KafkaContainer(
            DockerImageName.parse("confluentinc/cp-kafka:7.4.0"))
            .withReuse(true);
        
        Startables.deepStart(postgres, kafka).join();
        
        // Pass container config to Spring Boot
        SpringApplication.from(Application::main)
            .with(ContainersConfig.class)
            .run(args);
    }
    
    @TestConfiguration
    static class ContainersConfig {
        @Bean
        PostgreSQLContainer<?> postgres() {
            return new PostgreSQLContainer<>("postgres:16-alpine")
                .withReuse(true);
        }
    }
}
```

### Reusable Containers

```properties
# ~/.testcontainers.properties
testcontainers.reuse.enable=true
```

```java
@Container
static PostgreSQLContainer<?> postgres = 
    new PostgreSQLContainer<>("postgres:16-alpine")
        .withReuse(true);  // Container survives test restarts
```

**Результат:** Контейнер залишається після тестів, швидший restart.

---

## Testcontainers Desktop Features

### Fixed Ports для Debug

```
Problem: Random ports (5432 → 32770)
Solution: Testcontainers Desktop → Fixed port mapping

postgres.toml:
[postgres]
selector.image-names = ["postgres"]
ports = [
    {local-port = 5432, container-port = 5432}
]
```

### Freeze Containers

```
Testcontainers Desktop → Preferences → Freeze containers shutdown

✅ Containers залишаються після тестів
✅ Можна inspect data в DBeaver/pgAdmin
✅ Debug state before cleanup
```

### Testcontainers Cloud

```
Run containers in cloud (not local Docker):
- Save local CPU/RAM
- Consistent Linux x86 architecture
- 300 free minutes/month
```

---

## Wait Strategies

### Default Strategies

```java
// Wait for port
new PostgreSQLContainer<>("postgres:16")
    .waitingFor(Wait.forListeningPort());

// Wait for log message
new GenericContainer<>("my-app")
    .waitingFor(Wait.forLogMessage(".*Started.*", 1));

// Wait for HTTP endpoint
new GenericContainer<>("my-app")
    .waitingFor(Wait.forHttp("/health")
        .forStatusCode(200)
        .withStartupTimeout(Duration.ofSeconds(60)));

// Composite wait
new GenericContainer<>("my-app")
    .waitingFor(Wait.forListeningPort()
        .withStartupTimeout(Duration.ofSeconds(30)));
```

### Custom Wait Strategy

```java
new GenericContainer<>("my-db")
    .waitingFor(new AbstractWaitStrategy() {
        @Override
        protected void waitUntilReady() {
            Unreliables.retryUntilSuccess(30, TimeUnit.SECONDS, () -> {
                // Custom readiness check
                return checkDatabaseReady();
            });
        }
    });
```

---

## Популярні модулі

| Module | Container | Use Case |
|--------|-----------|----------|
| `postgresql` | PostgreSQLContainer | RDBMS |
| `mysql` | MySQLContainer | RDBMS |
| `mongodb` | MongoDBContainer | NoSQL |
| `kafka` | KafkaContainer | Messaging |
| `rabbitmq` | RabbitMQContainer | Messaging |
| `redis` | GenericContainer | Cache |
| `elasticsearch` | ElasticsearchContainer | Search |
| `localstack` | LocalStackContainer | AWS services |
| `minio` | MinIOContainer | S3-compatible |

### LocalStack для AWS

```java
@Container
static LocalStackContainer localstack = new LocalStackContainer(
    DockerImageName.parse("localstack/localstack:3.0"))
    .withServices(LocalStackContainer.Service.S3, 
                  LocalStackContainer.Service.SQS);

@DynamicPropertySource
static void configureAws(DynamicPropertyRegistry registry) {
    registry.add("aws.s3.endpoint", 
        () -> localstack.getEndpointOverride(LocalStackContainer.Service.S3));
    registry.add("aws.sqs.endpoint",
        () -> localstack.getEndpointOverride(LocalStackContainer.Service.SQS));
}
```

---

## Network для Multi-Container

```java
@Testcontainers
class MultiContainerTest {
    
    static Network network = Network.newNetwork();
    
    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:16")
        .withNetwork(network)
        .withNetworkAliases("postgres");  // DNS name
    
    @Container
    static GenericContainer<?> app = new GenericContainer<>("my-app")
        .withNetwork(network)
        .withEnv("DATABASE_URL", "jdbc:postgresql://postgres:5432/test")
        .dependsOn(postgres);
}
```

---

## CI/CD Integration

### GitHub Actions

```yaml
name: Tests

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Set up JDK
        uses: actions/setup-java@v4
        with:
          java-version: '21'
          distribution: 'temurin'
      
      - name: Run tests
        run: ./mvnw test
        # Docker is pre-installed on GitHub runners
```

### GitLab CI

```yaml
test:
  image: maven:3.9-eclipse-temurin-21
  services:
    - docker:dind
  variables:
    DOCKER_HOST: tcp://docker:2375
    TESTCONTAINERS_RYUK_DISABLED: "true"
  script:
    - mvn test
```

---

## Best Practices

### ✅ Рекомендації

| Практика | Опис |
|----------|------|
| **Use specific versions** | `postgres:16-alpine`, not `postgres:latest` |
| **Reusable containers** | For local dev, faster iteration |
| **Abstract base class** | Share container setup |
| **Wait strategies** | Explicit wait for readiness |
| **Cleanup** | Ryuk handles it, but verify |

### ❌ Антипатерни

| Антипатерн | Проблема |
|------------|----------|
| **Shared test DB** | Data pollution |
| **Fixed ports in tests** | Port conflicts in parallel |
| **No wait strategy** | Flaky tests |
| **Heavy images** | Slow CI |
| **Latest tags** | Unpredictable behavior |

---

## Debugging Tips

### Enable Debug Logs

```properties
# logback-test.xml or application-test.properties
logging.level.org.testcontainers=DEBUG
logging.level.com.github.dockerjava=WARN
```

### Container Logs

```java
@Container
static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:16")
    .withLogConsumer(new Slf4jLogConsumer(LoggerFactory.getLogger("postgres")));
```

### Inspect Running Container

```bash
# List Testcontainers
docker ps --filter "label=org.testcontainers=true"

# Exec into container
docker exec -it <container_id> psql -U test
```

---

## Interview Focus 🎯

### Часті питання

1. **Що таке Testcontainers?**
   - Бібліотека для запуску Docker containers в тестах
   - Real dependencies замість mocks

2. **Чому не H2/in-memory?**
   - Різний SQL dialect
   - Відсутні features (JSONB, full-text search)
   - "Works in test, fails in prod"

3. **Як Testcontainers працює?**
   - Запускає Docker контейнери
   - Dynamic port mapping
   - Automatic cleanup (Ryuk)

4. **Reusable containers?**
   - `.withReuse(true)`
   - Контейнер переживає тести
   - Faster local development

5. **CI/CD integration?**
   - Docker-in-Docker або Docker socket
   - GitHub Actions: Docker pre-installed
   - Same tests locally and in CI

---

## Agent Notes 🤖

### Критичні концепції

1. **Real dependencies** — не mocks, не in-memory
2. **Dynamic port mapping** — уникає конфліктів
3. **Automatic cleanup** — Ryuk sidecar container
4. **Reusable containers** — для local development
5. **@ServiceConnection** — Spring Boot 3.1+ auto-config

### Зв'язок з іншими темами

- **Contract Testing** — Kafka containers for messaging tests
- **CI/CD** — Same environment everywhere
- **Docker** — Underlying technology
- **Spring Boot** — @ServiceConnection, @DynamicPropertySource
- **Integration Testing** — Primary use case
