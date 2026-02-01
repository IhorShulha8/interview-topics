# Architecture Decision — Monolith vs Microservices

## Metadata
- **Джерело:** proselyte.net/bad-architecture
- **Тема:** Monolith, Microservices, Modular Monolith, Architecture Decision
- **Дата:** May 2025
- **Рівень:** Middle/Senior/Architect

---

## Проблема: Хайп vs Реальність

```
Типова помилка:

"Microservices = Modern = Good"
"Monolith = Legacy = Bad"

        ❌ WRONG THINKING ❌

Реальність:
┌─────────────────────────────────────────────────┐
│  Architecture should match business needs,      │
│  not follow trends                              │
└─────────────────────────────────────────────────┘
```

**Найчастіша помилка в консалтингу:** неправильно обраний архітектурний підхід.

---

## Коли Microservices — Over-engineering

### Реальні сценарії для Microservices

| Метрика | Microservices виправдані |
|---------|--------------------------|
| **RPS** | 10,000+ requests/second |
| **Data** | Терабайти даних |
| **Teams** | 10+ незалежних команд |
| **Scale** | Різні частини масштабуються по-різному |

> **Все, що менше — зазвичай надлишкова архітектурна складність.**

### Проблеми Microservices

```
Microservices Overhead:

┌─────────┐     ┌─────────┐     ┌─────────┐
│Service A│ ──→ │Service B│ ──→ │Service C│
└────┬────┘     └────┬────┘     └────┬────┘
     │               │               │
  CI/CD           CI/CD           CI/CD
  Monitoring      Monitoring      Monitoring
  Security        Security        Security
  Logging         Logging         Logging
  Config          Config          Config
```

**Реальні проблеми:**

| Проблема | Опис |
|----------|------|
| **Infra complexity** | Десятки сервісів = десятки CI/CD pipelines |
| **Latency** | Межсервісні виклики (network hops) |
| **Distributed tracing** | Складно відстежити request flow |
| **Costs** | Кожен сервіс = окремий deployment |
| **Testing** | Integration тести складні |
| **Data consistency** | Distributed transactions |

---

## Modular Monolith — Best of Both Worlds

### Архітектура

```
Modular Monolith:

┌─────────────────────────────────────────────────┐
│                 Single Deployment               │
│  ┌───────────┐ ┌───────────┐ ┌───────────┐     │
│  │   Auth    │ │  Payment  │ │  Orders   │     │
│  │  Module   │ │  Module   │ │  Module   │     │
│  └─────┬─────┘ └─────┬─────┘ └─────┬─────┘     │
│        │             │             │           │
│        └─────────────┼─────────────┘           │
│                      │                         │
│              Shared Infrastructure             │
│         (DB, Cache, Logging, Security)         │
└─────────────────────────────────────────────────┘
```

### Переваги

| Перевага | Опис |
|----------|------|
| **Single deployment** | Один артефакт, простий CI/CD |
| **No network latency** | In-process calls |
| **Shared infra** | Одна БД, один cache, один logging |
| **Simpler security** | Єдина конфігурація auth/authz |
| **Easy debugging** | Всі логи в одному місці |
| **Lower costs** | Менше інфраструктури |

---

## Spring Modulith

### Структура проекту

```
src/main/java/com/example/
├── auth/                    # Auth Module
│   ├── api/
│   ├── internal/
│   └── package-info.java
├── payment/                 # Payment Module
│   ├── api/
│   ├── internal/
│   └── package-info.java
├── orders/                  # Orders Module
│   ├── api/
│   ├── internal/
│   └── package-info.java
└── Application.java
```

### Module Definition

```java
// orders/package-info.java
@org.springframework.modulith.ApplicationModule(
    allowedDependencies = {"payment::api", "auth::api"}
)
package com.example.orders;
```

### Module API

```java
// orders/api/OrderService.java
@Service
public class OrderService {
    
    private final PaymentApi paymentApi;  // Only API, not internal
    
    public Order createOrder(CreateOrderRequest request) {
        // Direct method call, no HTTP
        paymentApi.reservePayment(request.getAmount());
        return orderRepository.save(new Order(request));
    }
}
```

### Internal Events (замість Message Queue)

```java
// payment/internal/PaymentProcessor.java
@Service
public class PaymentProcessor {
    
    private final ApplicationEventPublisher events;
    
    public void processPayment(Payment payment) {
        // Process payment...
        
        // Publish internal event (not Kafka/RabbitMQ)
        events.publishEvent(new PaymentCompletedEvent(
            payment.getOrderId(), 
            payment.getAmount()
        ));
    }
}

// orders/internal/PaymentEventListener.java
@Component
public class PaymentEventListener {
    
    @EventListener
    public void onPaymentCompleted(PaymentCompletedEvent event) {
        // Handle event in the same process
        orderService.markAsPaid(event.getOrderId());
    }
}
```

---

## Порівняння архітектур

| Аспект | Monolith | Modular Monolith | Microservices |
|--------|----------|------------------|---------------|
| **Deployment** | Single | Single | Multiple |
| **Complexity** | Low | Medium | High |
| **Scalability** | Vertical | Vertical + Partial | Horizontal |
| **Team independence** | Low | Medium | High |
| **Development speed** | Fast | Fast | Slow initially |
| **Infra costs** | Low | Low | High |
| **Network latency** | None | None | Yes |
| **Data consistency** | ACID | ACID | Eventual |
| **Debugging** | Easy | Easy | Hard |

---

## Decision Matrix

### Коли обирати що?

```
                    Team Size
              Small ◄────────► Large
         ┌─────────────────────────────┐
    Low  │  Monolith    │   Modular   │
         │              │   Monolith  │
Scale    │──────────────┼─────────────│
         │   Modular    │ Microservices│
    High │   Monolith   │             │
         └─────────────────────────────┘
```

### Checklist для Microservices

✅ **Обирайте Microservices якщо:**
- [ ] 10,000+ RPS на окремі частини системи
- [ ] 10+ команд працюють паралельно
- [ ] Різні частини масштабуються по-різному
- [ ] Різні технології для різних частин
- [ ] Незалежний deployment критичний
- [ ] Є DevOps/Platform team

❌ **НЕ обирайте Microservices якщо:**
- [ ] Startup / MVP фаза
- [ ] < 5 розробників
- [ ] Немає DevOps експертизи
- [ ] Бюджет обмежений
- [ ] Час до ринку критичний

---

## Migration: Microservices → Modular Monolith

### Поетапний підхід

```
Step 1: Identify boundaries
┌─────────┐ ┌─────────┐ ┌─────────┐
│Service A│ │Service B│ │Service C│
└────┬────┘ └────┬────┘ └────┬────┘
     │           │           │
     └───────────┼───────────┘
                 ▼
Step 2: Merge into modules
┌─────────────────────────────────┐
│  ┌─────────┐ ┌─────────┐       │
│  │Module A │ │Module B │ ...   │
│  └─────────┘ └─────────┘       │
└─────────────────────────────────┘

Step 3: Replace external with internal
- RabbitMQ/Kafka → ApplicationEvent
- REST calls → Direct method calls
- Distributed tracing → Local logging
```

### Конкретні кроки

| Крок | Microservices | Modular Monolith |
|------|--------------|------------------|
| **Communication** | REST/gRPC | Direct method calls |
| **Events** | Kafka/RabbitMQ | Spring Events |
| **Config** | Per-service config | Single application.yml |
| **Security** | Per-service auth | Single SecurityConfig |
| **Database** | Per-service DB | Shared DB with schemas |

---

## Amazon Prime Video Case Study

```
Before (Microservices):
┌─────────┐    ┌─────────┐    ┌─────────┐
│ Lambda  │───►│  Step   │───►│ Lambda  │
│ Function│    │Functions│    │ Function│
└─────────┘    └─────────┘    └─────────┘
       ↓            ↓              ↓
   $$$$$$$      $$$$$$$        $$$$$$$

After (Monolith):
┌─────────────────────────────────────┐
│         Single ECS Task             │
│   All components in one process     │
└─────────────────────────────────────┘
                  ↓
               $$$  (90% cost reduction)
```

**Результат:** 90% зниження cloud costs

---

## Best Practices

### ✅ Рекомендації

| Практика | Опис |
|----------|------|
| **Start simple** | Monolith first, split later |
| **Clear boundaries** | Modules = potential microservices |
| **API contracts** | Modules communicate via interfaces |
| **Vertical slices** | Feature-based modules |
| **Database per module** | Schemas, not separate DBs |

### ❌ Антипатерни

| Антипатерн | Проблема |
|------------|----------|
| **Microservices by default** | Over-engineering |
| **Distributed monolith** | Worst of both worlds |
| **Shared DB without boundaries** | Tight coupling |
| **No module contracts** | Spaghetti code |
| **Following hype** | Ignoring actual needs |

---

## Interview Focus 🎯

### Часті питання

1. **Коли Microservices, коли Monolith?**
   - Microservices: high scale, many teams, different tech
   - Monolith: small team, MVP, limited budget

2. **Що таке Modular Monolith?**
   - Single deployment
   - Logically separated modules
   - Clear boundaries, potential for future split

3. **Distributed Monolith — що це?**
   - Microservices з tight coupling
   - Network calls + shared database
   - Worst of both worlds

4. **Як мігрувати з Microservices?**
   - Identify boundaries
   - Merge related services
   - Replace network with local calls

5. **Amazon Prime Video case?**
   - Serverless → ECS monolith
   - 90% cost reduction
   - Better performance

---

## Agent Notes 🤖

### Критичні концепції

1. **"Справжні" microservices** — 10,000+ RPS, терабайти даних
2. **Modular Monolith** — компроміс між simplicity і modularity
3. **Distributed Monolith** — антипатерн, уникати
4. **Start with Monolith** — split when needed
5. **Architecture follows needs** — не хайп

### Зв'язок з іншими темами

- **Domain-Driven Design** — bounded contexts = modules/services
- **12-Factor App** — stateless, config, logs
- **CI/CD** — deployment complexity
- **Kubernetes** — orchestration overhead
- **Event-Driven** — decoupling pattern
- **Spring Modulith** — framework for modular monoliths
