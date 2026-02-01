# Configurations — Externalized Configuration Pattern

## Metadata
- **Джерело:** proselyte.net/configurations-in-modern-systems
- **Тема:** 12-Factor App, Spring Cloud Config, Quarkus, Environment Variables
- **Дата:** September 2025
- **Рівень:** Middle/Senior

---

## Проблема: Конфігурація в коді

```
Проблеми hardcoded config:

┌─────────────────────────────────────┐
│           Application               │
│  ┌───────────────────────────────┐  │
│  │ DB_URL = "prod.db.com:5432"   │  │  ❌ Різний артефакт для кожного env
│  │ API_KEY = "sk-12345..."       │  │  ❌ Секрети в коді/репозиторії
│  │ CACHE_HOST = "redis:6379"     │  │  ❌ Перекомпіляція при зміні
│  └───────────────────────────────┘  │
└─────────────────────────────────────┘
```

**Типові проблеми:**
- Множинні середовища (dev, test, staging, prod)
- Зовнішні залежності (DB, API, Message Brokers)
- Ізоляція секретів (паролі, токени)
- Синхронізація конфігурації між сервісами

---

## 12-Factor App — Принцип #3: Config

> **"Store config in the environment"**

```
12-Factor Config Principle:

┌────────────┐     ┌────────────┐     ┌────────────┐
│    DEV     │     │   STAGING  │     │    PROD    │
└─────┬──────┘     └─────┬──────┘     └─────┬──────┘
      │                  │                  │
      ▼                  ▼                  ▼
┌─────────────────────────────────────────────────┐
│              SAME APPLICATION JAR               │
│         (без зміни коду/артефакту)              │
└─────────────────────────────────────────────────┘
      ▲                  ▲                  ▲
      │                  │                  │
┌─────┴──────┐     ┌─────┴──────┐     ┌─────┴──────┐
│ ENV: dev   │     │ENV: staging│     │ ENV: prod  │
│ DB=dev.db  │     │DB=stage.db │     │DB=prod.db  │
└────────────┘     └────────────┘     └────────────┘
```

**Ключова ідея:** Build once, deploy anywhere

---

## Externalized Configuration Pattern

### Способи зберігання конфігурації

| Спосіб | Опис | Use Case |
|--------|------|----------|
| **Environment Variables** | OS-level змінні | Docker, K8s, Cloud |
| **Config Files** | .properties, .yml, .json | Локальна розробка |
| **Config Server** | Централізований сервіс | Microservices |
| **Secrets Manager** | Vault, AWS Secrets | Credentials |
| **Database** | Config table | Dynamic settings |

---

## Spring Boot Configuration

### Порядок пріоритетів (від найвищого)

```
1. Command-line arguments (--server.port=8081)
2. SPRING_APPLICATION_JSON (JSON in env var)
3. Java System Properties (-Dserver.port=8081)
4. OS Environment Variables (SERVER_PORT=8081)
5. External application-{profile}.properties
6. Internal application-{profile}.properties
7. External application.properties
8. Internal application.properties
9. @PropertySource annotations
10. Default properties
```

### @Value Injection

```java
@Component
public class PaymentService {
    
    @Value("${payment.gateway.url}")
    private String gatewayUrl;
    
    @Value("${payment.timeout:30}")  // default = 30
    private int timeout;
    
    @Value("${payment.api-key}")
    private String apiKey;
}
```

### @ConfigurationProperties (Type-safe)

```java
@Configuration
@ConfigurationProperties(prefix = "payment")
@Validated
public class PaymentConfig {
    
    @NotBlank
    private String gatewayUrl;
    
    @Min(1) @Max(300)
    private int timeout = 30;
    
    @NotBlank
    private String apiKey;
    
    // getters, setters
}
```

**application.yml:**
```yaml
payment:
  gateway-url: ${PAYMENT_GATEWAY_URL:https://api.stripe.com}
  timeout: ${PAYMENT_TIMEOUT:30}
  api-key: ${PAYMENT_API_KEY}
```

---

## Spring Profiles

```yaml
# application.yml (default)
spring:
  profiles:
    active: ${SPRING_PROFILES_ACTIVE:dev}

---
# application-dev.yml
spring:
  config:
    activate:
      on-profile: dev
  datasource:
    url: jdbc:postgresql://localhost:5432/devdb
    
---
# application-prod.yml  
spring:
  config:
    activate:
      on-profile: prod
  datasource:
    url: jdbc:postgresql://prod-db:5432/proddb
```

**Активація профілю:**
```bash
# Environment variable
export SPRING_PROFILES_ACTIVE=prod

# Command line
java -jar app.jar --spring.profiles.active=prod

# Docker
docker run -e SPRING_PROFILES_ACTIVE=prod myapp
```

---

## Spring Cloud Config Server

```
┌─────────────┐    fetch     ┌─────────────┐
│  Service A  │ ───────────→ │   Config    │
└─────────────┘              │   Server    │
┌─────────────┐    fetch     │             │
│  Service B  │ ───────────→ │  (Git/DB/   │
└─────────────┘              │   Vault)    │
┌─────────────┐    fetch     │             │
│  Service C  │ ───────────→ └──────┬──────┘
└─────────────┘                     │
                                    ▼
                              ┌───────────┐
                              │ Git Repo  │
                              │ configs/  │
                              └───────────┘
```

### Server Setup

```yaml
# Config Server application.yml
spring:
  cloud:
    config:
      server:
        git:
          uri: https://github.com/company/config-repo
          default-label: main
          search-paths: '{application}'
```

### Client Setup

```yaml
# Client bootstrap.yml
spring:
  application:
    name: order-service
  cloud:
    config:
      uri: http://config-server:8888
      fail-fast: true
```

### Dynamic Refresh

```java
@RestController
@RefreshScope  // Beans will be refreshed
public class OrderController {
    
    @Value("${order.max-items}")
    private int maxItems;  // Updated on /actuator/refresh
}
```

```bash
# Trigger refresh
curl -X POST http://localhost:8080/actuator/refresh
```

---

## Quarkus Configuration (MicroProfile Config)

### Порядок пріоритетів

```
1. System Properties (-D...)
2. Environment Variables
3. .env file (development)
4. config/application.properties (external)
5. application.properties (classpath)
6. META-INF/microprofile-config.properties
```

### @ConfigProperty

```java
@ApplicationScoped
public class ArticlesService {
    
    @ConfigProperty(name = "articles.api-url")
    String apiUrl;
    
    @ConfigProperty(name = "articles.timeout", defaultValue = "30")
    int timeout;
    
    @ConfigProperty(name = "articles.enabled")
    Optional<Boolean> enabled;
}
```

**application.properties:**
```properties
articles.api-url=${ARTICLES_API_URL:http://localhost:8082/articles}
articles.timeout=${ARTICLES_TIMEOUT:30}
```

---

## Kubernetes ConfigMap & Secret

### ConfigMap

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  DATABASE_HOST: "postgres.default.svc"
  DATABASE_PORT: "5432"
  LOG_LEVEL: "INFO"
```

### Secret

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-secrets
type: Opaque
data:
  DATABASE_PASSWORD: cGFzc3dvcmQxMjM=  # base64
  API_KEY: c2stMTIzNDU2Nzg5MA==
```

### Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-service
spec:
  template:
    spec:
      containers:
      - name: app
        image: order-service:latest
        envFrom:
        - configMapRef:
            name: app-config
        - secretRef:
            name: app-secrets
        env:
        - name: SPRING_PROFILES_ACTIVE
          value: "prod"
```

---

## Docker Compose Example

```yaml
version: "3.9"

services:
  app:
    image: myapp:latest
    env_file:
      - .env
    environment:
      SPRING_PROFILES_ACTIVE: prod
      SPRING_DATASOURCE_URL: jdbc:postgresql://postgres:5432/${DB_NAME}
      SPRING_DATASOURCE_USERNAME: ${DB_USER}
      SPRING_DATASOURCE_PASSWORD: ${DB_PASSWORD}
      SPRING_CONFIG_ADDITIONAL_LOCATION: "optional:file:/config/"
    volumes:
      - ./external-config:/config:ro

  postgres:
    image: postgres:16
    environment:
      POSTGRES_DB: ${DB_NAME}
      POSTGRES_USER: ${DB_USER}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
```

**.env:**
```bash
DB_NAME=appdb
DB_USER=app
DB_PASSWORD=secret123
LOG_LEVEL=INFO
```

---

## HashiCorp Vault Integration

### Spring Cloud Vault

```yaml
spring:
  cloud:
    vault:
      uri: https://vault.example.com
      authentication: TOKEN
      token: ${VAULT_TOKEN}
      kv:
        enabled: true
        backend: secret
        default-context: order-service
```

**Vault secrets path:** `secret/order-service`
```json
{
  "database.password": "prod-password",
  "api.key": "sk-prod-key"
}
```

---

## Validation Best Practices

### Fail-Fast on Missing Config

```java
@ConfigurationProperties(prefix = "payment")
@Validated
public class PaymentConfig {
    
    @NotNull(message = "Gateway URL is required")
    private String gatewayUrl;
    
    @NotBlank(message = "API key cannot be blank")
    private String apiKey;
}
```

### Startup Validation

```java
@Component
public class ConfigValidator implements ApplicationRunner {
    
    @Value("${database.url}")
    private String dbUrl;
    
    @Override
    public void run(ApplicationArguments args) {
        if (dbUrl.contains("localhost") && 
            isProduction()) {
            throw new IllegalStateException(
                "Production cannot use localhost DB!"
            );
        }
    }
}
```

---

## 12-Factor App — Всі принципи

| # | Принцип | Опис |
|---|---------|------|
| 1 | **Codebase** | One codebase, many deploys |
| 2 | **Dependencies** | Explicitly declare dependencies |
| 3 | **Config** | Store config in environment |
| 4 | **Backing Services** | Treat as attached resources |
| 5 | **Build, Release, Run** | Strictly separate stages |
| 6 | **Processes** | Stateless processes |
| 7 | **Port Binding** | Export services via port |
| 8 | **Concurrency** | Scale via process model |
| 9 | **Disposability** | Fast startup, graceful shutdown |
| 10 | **Dev/Prod Parity** | Keep environments similar |
| 11 | **Logs** | Treat as event streams |
| 12 | **Admin Processes** | Run as one-off processes |

---

## Best Practices

### ✅ Рекомендації

| Практика | Опис |
|----------|------|
| **Environment Variables** | Стандарт для cloud-native |
| **Fail-fast** | Crash on missing required config |
| **Defaults for dev** | Safe defaults for development |
| **No secrets in code** | Use Vault, K8s Secrets |
| **Validate on startup** | Catch misconfigurations early |
| **Profile separation** | Different configs per env |

### ❌ Антипатерни

| Антипатерн | Проблема |
|------------|----------|
| **Hardcoded values** | Different builds per env |
| **Secrets in Git** | Security vulnerability |
| **Multiple config files in JAR** | Violates 12-factor |
| **No validation** | Silent failures |
| **Prod defaults** | Dev connects to prod |

---

## Interview Focus 🎯

### Часті питання

1. **Що таке 12-Factor App?**
   - Методологія для cloud-native apps
   - 12 принципів: codebase, config, backing services...

2. **Як Spring Boot читає конфігурацію?**
   - Ієрархія джерел (env > file > defaults)
   - @Value, @ConfigurationProperties
   - Profiles для різних середовищ

3. **Externalized Configuration Pattern?**
   - Config поза кодом
   - Environment variables, Config Server
   - Same artifact for all environments

4. **Spring Cloud Config vs Kubernetes ConfigMap?**
   - Config Server: centralized, dynamic refresh
   - ConfigMap: K8s native, restart required

5. **Як захистити секрети?**
   - Never in Git
   - Vault, K8s Secrets, AWS Secrets Manager
   - Encrypt at rest

---

## Agent Notes 🤖

### Критичні концепції

1. **"Build once, deploy anywhere"** — один артефакт
2. **Environment variables** — де-факто стандарт
3. **Profiles** — різна конфігурація для середовищ
4. **Fail-fast** — краще впасти, ніж працювати неправильно
5. **Secrets separation** — окреме зберігання credentials

### Зв'язок з іншими темами

- **Microservices** — кожен сервіс має свій config
- **Service Discovery** — динамічне знаходження адрес
- **Docker/K8s** — env vars, ConfigMap, Secret
- **CI/CD** — різні config per environment
- **Security** — Vault, encrypted secrets
