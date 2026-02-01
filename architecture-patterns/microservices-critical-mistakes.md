# 15 критичних помилок при роботі з мікросервісами

## Metadata
- **Джерело:** proselyte.net/15-critical-microservices-mistakes
- **Тема:** Microservices Architecture, System Design, Best Practices
- **Дата:** August 2025
- **Рівень:** Middle/Senior

---

## Огляд помилок

| # | Помилка | Ключова проблема |
|---|---------|------------------|
| 1 | Нечіткі границі сервісів | Тісна зв'язність |
| 2 | Занадто дрібні мікросервіси | Network overhead |
| 3 | Міні-моноліт | Втрата переваг мікросервісів |
| 4 | Спільна база даних | Data coupling |
| 5 | Відсутність API Gateway | Складність для клієнтів |
| 6 | Надмірне використання синхронних викликів | Каскадні збої |
| 7 | Ігнорування відмовостійкості | Хрупка система |
| 8 | Неправильна обробка розподілених транзакцій | Data inconsistency |
| 9 | Відсутність моніторингу та трейсингу | Blind debugging |
| 10 | Нехтування безпекою | Security breaches |
| 11 | Відсутність CI/CD | Slow releases |
| 12 | Відсутність версіонування API | Breaking changes |
| 13 | Передчасне ускладнення | Over-engineering |
| 14 | Невідповідна командна структура | Conway's Law violation |
| 15 | Хаотичний технологічний стек | Operational nightmare |

---

## Помилка 1: Нечіткі границі сервісів

### Проблема
Сервіси не відповідають бізнес-доменам, мають пересічну логіку.

### Наслідки
- **Технічні:** Зміни в одному сервісі ламають інші. Каскадні збої.
- **Організаційні:** Конфлікти команд за "володіння" функціональністю.

### Рішення
```
✅ Використовуйте Domain-Driven Design (DDD)
✅ Визначте Bounded Contexts
✅ Event Storming для виявлення доменів
✅ Один сервіс = одна бізнес-здатність
```

**Правило:** Якщо для одної user story потрібні зміни в 2+ сервісах — перегляньте границі.

---

## Помилка 2: Занадто дрібні мікросервіси

### Проблема
"Nano-сервіси" — кожен CRUD метод в окремому сервісі.

### Наслідки
- Лавина мережевих викликів
- Зростання latency (5 сервісів × 50ms = 250ms+)
- DevOps overhead (сотні деплойментів)
- Складний distributed tracing

### Рішення
```
✅ Сервіс має приносити бізнес-цінність
✅ Починайте з крупніших сервісів, дробіть пізніше
✅ Single Responsibility на рівні домену, не методу
```

**Ознака проблеми:** Синхронний деплой 5+ сервісів для однієї фічі.

---

## Помилка 3: Міні-моноліт

### Проблема
Один сервіс розрісся до розмірів монолітаю

### Наслідки
- Single point of failure
- Складність паралельної розробки
- Повільні сборки та деплої
- Неефективне масштабування

### Рішення
```
✅ Strangler Fig Pattern — поступове виділення
✅ Перегляд Bounded Contexts всередині
✅ Виділення незалежних модулів
```

**Ознака проблеми:** Десятки REST ендпоінтів, різнопланові операції в одному сервісі.

---

## Помилка 4: Спільна база даних

### Проблема
Декілька мікросервісів використовують одну БД/схему.

```
❌ WRONG:
┌─────────────┐    ┌─────────────┐
│ OrderService│    │PaymentService│
└──────┬──────┘    └──────┬──────┘
       │                  │
       └────────┬─────────┘
                ▼
         ┌──────────┐
         │ Shared DB│
         └──────────┘
```

### Наслідки
- Жорстка зв'язність через дані
- Зміна схеми ламає всі сервіси
- Одна БД = один bottleneck
- Немає ізоляції відмов

### Рішення
```
✅ CORRECT:
┌─────────────┐         ┌─────────────┐
│ OrderService│         │PaymentService│
└──────┬──────┘         └──────┬──────┘
       │                       │
       ▼                       ▼
┌──────────┐            ┌──────────┐
│ Orders DB│            │Payments DB│
└──────────┘            └──────────┘
```

**Принцип:** Один сервіс = один data store. Синхронізація через API або events.

---

## Помилка 5: Відсутність API Gateway

### Проблема
Клієнти безпосередньо викликають кожен мікросервіс.

### Наслідки
- Клієнт знає внутрішню топологію
- Дублювання auth/rate-limiting в кожному сервісі
- Chatty client — багато дрібних запитів
- Складне версіонування

### Рішення

```java
// Spring Cloud Gateway
@Bean
public RouteLocator gatewayRoutes(RouteLocatorBuilder builder) {
    return builder.routes()
        .route("orders", r -> r.path("/api/orders/**")
            .uri("lb://ORDER-SERVICE"))
        .route("payments", r -> r.path("/api/payments/**")
            .uri("lb://PAYMENT-SERVICE"))
        .build();
}
```

**Що дає Gateway:**
- Єдина точка входу
- Централізована аутентифікація
- Rate limiting, caching
- Агрегація запитів
- Версіонування API

---

## Помилка 6: Надмірне використання синхронних викликів

### Проблема
```
❌ Синхронна цепочка:
Client → OrderService → PaymentService → InventoryService
         [wait]          [wait]           [wait]
```

### Наслідки
- Каскадні збої — один повільний сервіс гальмує все
- Temporal coupling — всі мають бути online
- Latency = сума всіх затримок

### Рішення: Event-Driven Architecture

```
✅ Асинхронна комунікація:
OrderService → [Kafka] → PaymentService
                       → InventoryService
```

```java
// Producer
kafkaTemplate.send("orders-topic", 
    new OrderCreatedEvent(order.getId()));

// Consumer
@KafkaListener(topics = "orders-topic")
public void handleOrderCreated(OrderCreatedEvent event) {
    // Обробка без блокування відправника
}
```

**Коли синхронність OK:** Читання даних (GET), де потрібна негайна відповідь.

---

## Помилка 7: Ігнорування відмовостійкості

### Проблема
Немає timeouts, retries, circuit breakers, fallbacks.

### Наслідки
- Один збій "ронить" всю систему
- Накопичення черг запитів
- Resource exhaustion (threads, connections)

### Рішення: Resilience4j

```java
@CircuitBreaker(name = "paymentService", fallbackMethod = "fallback")
@Retry(name = "paymentService")
@TimeLimiter(name = "paymentService")
public CompletableFuture<PaymentResult> processPayment(Order order) {
    return paymentClient.charge(order);
}

public CompletableFuture<PaymentResult> fallback(Order order, Exception e) {
    return CompletableFuture.completedFuture(PaymentResult.pending());
}
```

```yaml
# application.yml
resilience4j:
  circuitbreaker:
    instances:
      paymentService:
        failureRateThreshold: 50
        waitDurationInOpenState: 30s
        slidingWindowSize: 10
  retry:
    instances:
      paymentService:
        maxAttempts: 3
        waitDuration: 500ms
  timelimiter:
    instances:
      paymentService:
        timeoutDuration: 2s
```

**Ключові патерни:**
| Патерн | Призначення |
|--------|-------------|
| **Timeout** | Обмеження часу очікування |
| **Retry** | Повтор при тимчасових збоях |
| **Circuit Breaker** | "Вимикач" при постійних збоях |
| **Bulkhead** | Ізоляція ресурсів (пули потоків) |
| **Fallback** | Резервна логіка |

---

## Помилка 8: Неправильна обробка розподілених транзакцій

### Проблема
Спроба використати 2PC (Two-Phase Commit) або ігнорування консистентності.

### Рішення: Saga Pattern

```
Choreography (події):
OrderService → "OrderCreated" → PaymentService → "PaymentCompleted"
                              → InventoryService → "InventoryReserved"

Orchestration (координатор):
SagaOrchestrator:
  1. CreateOrder → OrderService
  2. ChargePayment → PaymentService  
  3. ReserveInventory → InventoryService
  
  При помилці: компенсуючі транзакції
```

**Принцип:** Eventual Consistency замість ACID.

---

## Помилка 9: Відсутність моніторингу та трейсингу

### Проблема
"Щось зламалось" — і ніхто не знає де.

### Рішення: Observability Stack

```
┌─────────────────────────────────────────┐
│              Observability              │
├─────────────┬─────────────┬─────────────┤
│   Metrics   │   Logging   │   Tracing   │
│ (Prometheus)│   (ELK)     │  (Jaeger)   │
└─────────────┴─────────────┴─────────────┘
```

**Distributed Tracing:**
```java
// Spring Cloud Sleuth + Zipkin
// Автоматично додає trace-id до всіх запитів

@GetMapping("/orders/{id}")
public Order getOrder(@PathVariable Long id) {
    log.info("Fetching order {}", id); // trace-id у логах
    return orderService.findById(id);
}
```

**Correlation ID** — ключ для відстеження запиту через всі сервіси.

---

## Помилка 10: Нехтування безпекою

### Проблема
"Внутрішня мережа безпечна" — ні, це не так.

### Рішення: Zero Trust

```
✅ mTLS між сервісами (Service Mesh: Istio, Linkerd)
✅ JWT токени з короткий TTL
✅ Централізована аутентифікація (Keycloak, Auth0)
✅ RBAC на рівні сервісів
✅ Secrets management (Vault, K8s Secrets)
```

---

## Помилка 11: Відсутність CI/CD

### Проблема
Ручні деплої, "works on my machine".

### Рішення
```yaml
# GitHub Actions приклад
on: [push]
jobs:
  build-and-deploy:
    steps:
      - uses: actions/checkout@v3
      - name: Build
        run: ./gradlew build
      - name: Test
        run: ./gradlew test
      - name: Build Docker
        run: docker build -t myservice:${{ github.sha }} .
      - name: Deploy to K8s
        run: kubectl set image deployment/myservice ...
```

**Принцип:** Кожен сервіс має незалежний pipeline.

---

## Помилка 12: Відсутність версіонування API

### Проблема
Breaking changes ламають всіх клієнтів.

### Рішення
```
/api/v1/orders  ← стара версія
/api/v2/orders  ← нова версія
```

**Deprecation policy:** попереджати за 6+ місяців.

---

## Помилка 13: Передчасне ускладнення

### Проблема
"Нам потрібні мікросервіси для MVP" — ні.

### Рішення
```
Modular Monolith → Microservices (коли є потреба)

Критерії для мікросервісів:
✅ Різні вимоги до масштабування
✅ Різні команди
✅ Різні технології
✅ Незалежні релізи
```

---

## Помилка 14: Невідповідна командна структура

### Проблема
Conway's Law: "Системи відображають комунікаційну структуру організації".

### Рішення
```
✅ Один сервіс = одна команда (ownership)
✅ Cross-functional teams
✅ "You build it, you run it"
```

---

## Помилка 15: Хаотичний технологічний стек

### Проблема
Кожен сервіс на своїй мові/фреймворку.

### Рішення
```
✅ Стандартизовані "golden paths"
✅ 2-3 основні мови/стеки
✅ Shared libraries для cross-cutting concerns
✅ Platform team для спільної інфраструктури
```

---

## Interview Focus 🎯

### Топ-питання на співбесідах

1. **Як визначити границі мікросервісів?**
   - DDD, Bounded Contexts, Event Storming

2. **Чому спільна БД — антипатерн?**
   - Data coupling, single point of failure

3. **Як забезпечити відмовостійкість?**
   - Circuit Breaker, Retry, Timeout, Bulkhead

4. **Синхронні vs асинхронні виклики?**
   - Sync: простіше, але каскадні збої
   - Async: resilient, eventual consistency

5. **Що таке Saga pattern?**
   - Розподілені транзакції через компенсації

6. **Навіщо API Gateway?**
   - Єдина точка входу, auth, rate limiting

---

## Agent Notes 🤖

### Критичні моменти

1. **Границі = DDD Bounded Contexts** — найважливіше рішення
2. **Database per service** — без компромісів
3. **Async > Sync** де можливо
4. **Resilience patterns** — обов'язкові (Circuit Breaker!)
5. **Observability** — logging, metrics, tracing
6. **Start simple** — monolith → microservices

### Зв'язок з іншими темами

- **Kafka** — асинхронна комунікація
- **Spring Cloud** — Gateway, Config, Sleuth
- **Kubernetes** — оркестрація
- **Saga Pattern** — розподілені транзакції
- **API Versioning** — backward compatibility
