# Spring Modulith: Modular Monolith Architecture

## Metadata
- **Source:** proselyte.net/spring-modulith
- **Topic:** Spring Modulith, Modular Monolith, Domain-Driven Design, Event-Driven Architecture
- **Relevance:** Architecture decisions, monolith vs microservices, senior-level interviews

---

## Technical Summary

### Що таке Spring Modulith

**Spring Modulith** — набір бібліотек та конвенцій для побудови **модульного моноліту** на Spring Boot.

**Ідея:** Розбити монолітний код на логічні модулі (bounded contexts), зберігаючи єдине застосунок. Отримуєте плюси декомпозиції без накладних витрат розподіленої системи.

### Проблеми, які вирішує

| Classic Monolith | Microservices | Modular Monolith |
|------------------|---------------|------------------|
| Spaghetti code | Network complexity | Logical isolation |
| High coupling | Eventual consistency | ACID transactions |
| Full redeploy | DevOps overhead | Single deploy |
| Hard to test | Service per team | Module per domain |

---

## Core Mechanisms

### 1. Package-based Module Convention

```
com.myapp/                    ← Application root
├── accounts/                 ← Module "Accounts"
│   ├── AccountService.java   ← Public API
│   ├── AccountController.java
│   └── internal/             ← Internal implementation
│       └── AccountValidator.java
├── transactions/             ← Module "Transactions"
│   ├── TransactionService.java
│   └── internal/
└── notifications/            ← Module "Notifications"
```

**Правила:**
- Кожен підпакет кореневого пакету = окремий модуль
- Класи в `internal/` — приватні для модуля
- Публічні класи в корені модуля — його API

### 2. Architecture Verification

```java
@Test
void verifyModuleStructure() {
    ApplicationModules modules = ApplicationModules.of(Application.class);
    modules.verify(); // Fails if boundaries violated
}
```

**Що перевіряє:**
- Немає циклічних залежностей між модулями
- Ніхто не звертається до internal класів інших модулів
- Дотримання явно оголошених залежностей

### 3. Explicit Module Dependencies

```java
// package-info.java в модулі transactions
@ApplicationModule(
    displayName = "Transactions",
    allowedDependencies = {"accounts", "notifications"}
)
package com.myapp.transactions;
```

### 4. Module Integration Testing

```java
@ApplicationModuleTest
class TransactionsModuleTest {
    // Запускає ТІЛЬКИ модуль transactions
    // Інші модулі не завантажуються
    
    @Test
    void shouldProcessPayment(@Autowired TransactionService service) {
        // Test in isolation
    }
}
```

---

## Event-Driven Communication

**Головний принцип:** Модулі комунікують через **події**, а не прямі виклики.

### Publishing Events

```java
@Service
public class TransactionService {
    private final ApplicationEventPublisher publisher;
    
    @Transactional
    public Transaction processPayment(Transaction tx) {
        txRepository.save(tx);
        
        // Публікуємо подію — не знаємо хто буде слухати
        publisher.publishEvent(new TransactionCompletedEvent(
            tx.getId(), tx.getAmount()
        ));
        
        return tx;
    }
}
```

### Listening Events

```java
@Service
public class AccountService {
    
    @TransactionalEventListener // Виконується ПІСЛЯ commit publisher'а
    public void onTransactionCompleted(TransactionCompletedEvent event) {
        accountRepository.updateBalance(
            event.getTransactionId(), 
            event.getAmount()
        );
    }
}
```

### Event Publication Registry

Spring Modulith зберігає події в таблицю `EVENT_PUBLICATION` (Transaction Outbox pattern):

- Якщо listener падає — подія не втрачається
- При рестарті — повторна доставка
- Гарантована доставка без distributed transactions

```properties
# Автоматично створює таблицю для журналу подій
spring.modulith.events.jdbc.enabled=true
```

---

## Observability

**Tracing між модулями** — як у мікросервісах, але в одному процесі:

```java
// Автоматично створює spans для міжмодульних викликів
// Видно в Zipkin/Jaeger
```

Корисно для:
- Профілювання — який модуль скільки часу займає
- Debug — трасування потоку через модулі
- Monitoring — метрики по модулях

---

## Documentation Generation

```java
@Test
void generateDocumentation() {
    ApplicationModules modules = ApplicationModules.of(Application.class);
    new Documenter(modules)
        .writeDocumentation()     // AsciiDoc
        .writeModuleDiagrams()    // PlantUML
        .writeAggregatedDiagrams(); // C4 diagrams
}
```

**Генерує:**
- C4 Container diagrams
- Module dependency graphs
- Canvas (паспорт модуля): компоненти, події, залежності

---

## Migration Strategy: Monolith → Modular Monolith

### Step 1: Identify Bounded Contexts
Аналізуємо бізнес-домени: Payments, Accounts, Clients, Reports...

### Step 2: Reorganize Packages
Переносимо класи в доменні пакети:
- `com.myapp.accounts.*`
- `com.myapp.transactions.*`

### Step 3: Break Direct Dependencies
Замінюємо прямі виклики на події:

```java
// ❌ Before: tight coupling
accountService.updateBalance(txId, amount);

// ✅ After: loose coupling
publisher.publishEvent(new TransactionCompletedEvent(txId, amount));
```

### Step 4: Add Modulith Verification
- `@ApplicationModule` анотації
- `ApplicationModules.verify()` тести
- CI fails якщо boundaries порушені

### Step 5: Extract to Microservice (коли потрібно)
Модуль вже ізольований — просто:
- Замінити локальний event на Kafka message
- Або REST call замість direct call

---

## Trade-offs Analysis

| Aspect | Modular Monolith | Microservices |
|--------|------------------|---------------|
| **Complexity** | Lower | Higher |
| **Data consistency** | ACID (single DB) | Eventual consistency |
| **Latency** | In-process calls | Network calls |
| **Scaling** | Whole app | Per service |
| **Team autonomy** | Shared codebase | Independent repos |
| **DevOps overhead** | Single deployment | Multiple deployments |
| **Testing** | Easier integration | More mocking needed |

### Коли Modular Monolith краще:

1. **Невеликі/середні проекти** — можна масштабувати як єдине ціле
2. **Маленькі команди** — немає ресурсів на DevOps для мікросервісів
3. **Критична консистентність** — фінанси, банкінг (ACID потрібен)
4. **Еволюційний рефакторинг** — підготовка до майбутніх мікросервісів

### Коли Microservices краще:

1. **Незалежне масштабування** частин системи
2. **Різні технології** для різних сервісів
3. **Великі розподілені команди**
4. **Extreme fault isolation**

---

## Interview Focus

### Поширені питання:

**Q: Що таке модульний моноліт і чим він відрізняється від звичайного моноліту?**
A: Модульний моноліт — єдиний deployment unit, але код розбитий на логічно ізольовані модулі з чіткими границями. Звичайний моноліт — spaghetti code без boundaries. Модульний моноліт дає переваги декомпозиції (low coupling, independent testing) без overhead мікросервісів.

**Q: Як Spring Modulith забезпечує ізоляцію модулів?**
A: Через convention over configuration: підпакети = модулі, internal підпакети = приватна імплементація. ApplicationModules.verify() використовує ArchUnit для перевірки відсутності заборонених залежностей. @ApplicationModule дозволяє явно оголосити дозволені залежності.

**Q: Чому події краще за прямі виклики між модулями?**
A: Events дають loose coupling: publisher не знає про listeners. Можна додавати/видаляти listeners без зміни publisher'а. Легше тестувати в ізоляції. Простіше мігрувати в мікросервіси (замінити local event на Kafka).

**Q: Як забезпечити надійну доставку подій?**
A: Spring Modulith використовує Event Publication Registry — Transaction Outbox pattern. Подія зберігається в таблицю `EVENT_PUBLICATION` в тій же транзакції. Якщо listener падає — подія залишається і буде повторена.

**Q: Коли обрати модульний моноліт замість мікросервісів?**
A: Коли потрібна ACID консистентність (фінанси), маленька команда без DevOps ресурсів, середній масштаб проекту, або як перший крок рефакторингу перед мікросервісами.

**Q: Як мігрувати модуль в окремий мікросервіс?**
A: Модуль вже ізольований через boundaries та events. Міграція: (1) Виносимо код модуля в окремий репозиторій, (2) Замінюємо ApplicationEventPublisher на KafkaTemplate, (3) Listeners в інших модулях слухають Kafka замість local events.

---

## Agent Notes

> **Architecture interview tip:** Spring Modulith — відмінна тема для senior-level обговорень. Показує розуміння trade-offs, еволюційного дизайну, DDD concepts.

> **Практична порада:** Завжди починайте з модульного моноліту навіть якщо плануєте мікросервіси. Якщо не можете виділити чіткі модулі в моноліті — мікросервіси будуть ще гірше.

> **Red flags у відповідях:**
> - "Мікросервіси завжди краще" — ні, є trade-offs
> - "Моноліт = legacy/погано" — модульний моноліт це сучасний підхід
> - Ігнорування data consistency проблем у мікросервісах

> **Ключова ідея:** "Спочатку декомпозуй, потім розподіляй" — Spring Modulith допомагає зробити правильну декомпозицію всередині одного процесу.
