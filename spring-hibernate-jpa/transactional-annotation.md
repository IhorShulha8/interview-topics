# Spring @Transactional: Complete Guide

## Metadata
- **Source:** proselyte.net/transactional-annotation
- **Topic:** Spring Transaction Management, @Transactional, Propagation, Isolation
- **Relevance:** Core Spring knowledge, data integrity, interview essential

---

## Technical Summary

### Як працює @Transactional

**AOP Proxy механізм:**
1. Spring створює proxy навколо bean з @Transactional
2. Proxy перехоплює виклики методів
3. **Before:** відкриває транзакцію (PlatformTransactionManager)
4. **Method execution:** ваш код працює в транзакції
5. **After:** commit (успіх) або rollback (exception)

```
Client → Proxy → begin TX → Your Method → commit/rollback TX → return
```

**Типи proxy:**
- **JDK Dynamic Proxy** — якщо bean implements interface
- **CGLIB Proxy** — якщо немає interface (створює subclass)

### Критичні обмеження

⚠️ **Тільки public методи** — private/protected/package-private ігноруються

⚠️ **Self-invocation не працює:**
```java
@Service
public class MyService {
    @Transactional
    public void methodA() {
        this.methodB(); // ❌ @Transactional на methodB НЕ спрацює!
    }
    
    @Transactional(propagation = REQUIRES_NEW)
    public void methodB() { ... }
}
```
Рішення: винести methodB в інший bean і викликати через @Autowired

---

## Propagation Levels

| Level | Existing TX | No TX | Use Case |
|-------|-------------|-------|----------|
| **REQUIRED** (default) | Join | Create new | Більшість операцій |
| **REQUIRES_NEW** | Suspend, create new | Create new | Незалежні операції (audit log) |
| **NESTED** | Create savepoint | Create new | Часткова відкатність |
| **SUPPORTS** | Join | Run without TX | Read operations |
| **NOT_SUPPORTED** | Suspend | Run without TX | Long operations |
| **MANDATORY** | Join | Throw exception | DAO methods |
| **NEVER** | Throw exception | Run without TX | Non-TX operations |

### REQUIRED vs REQUIRES_NEW

**REQUIRED (default):**
```
TX_A [begin] → methodA() → methodB() → [commit/rollback]
                    ↓
              Both in SAME transaction
```

**REQUIRES_NEW:**
```
TX_A [begin] → methodA() → [suspend TX_A]
                              ↓
                    TX_B [begin] → methodB() → [commit/rollback TX_B]
                              ↓
                         [resume TX_A] → [commit/rollback TX_A]
```

**Приклад REQUIRES_NEW для audit:**
```java
@Service
public class PaymentService {
    @Autowired AuditService auditService;
    
    @Transactional
    public void processPayment(Payment p) {
        paymentRepo.save(p);
        try {
            auditService.logPayment(p); // REQUIRES_NEW
        } catch (Exception e) {
            log.error("Audit failed", e); // Payment TX continues
        }
    }
}

@Service
public class AuditService {
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void logPayment(Payment p) {
        auditRepo.save(new AuditLog(p));
        // Commits independently, even if payment TX rolls back
    }
}
```

---

## Isolation Levels

| Level | Dirty Read | Non-Repeatable Read | Phantom Read |
|-------|------------|---------------------|--------------|
| **READ_UNCOMMITTED** | ✅ Yes | ✅ Yes | ✅ Yes |
| **READ_COMMITTED** | ❌ No | ✅ Yes | ✅ Yes |
| **REPEATABLE_READ** | ❌ No | ❌ No | ✅ Yes |
| **SERIALIZABLE** | ❌ No | ❌ No | ❌ No |

**Defaults:**
- PostgreSQL, Oracle, SQL Server: READ_COMMITTED
- MySQL (InnoDB): REPEATABLE_READ

```java
@Transactional(isolation = Isolation.SERIALIZABLE)
public void criticalFinancialOperation() { ... }
```

---

## Rollback Behavior

**Default rules:**
- **RuntimeException, Error** → ROLLBACK
- **Checked Exception** → NO ROLLBACK (commit)

**Customization:**
```java
// Rollback on checked exception
@Transactional(rollbackFor = IOException.class)

// Don't rollback on specific RuntimeException
@Transactional(noRollbackFor = CustomBusinessException.class)

// Programmatic rollback
TransactionAspectSupport.currentTransactionStatus().setRollbackOnly();
```

---

## Lazy Loading & Transaction Boundaries

**Problem:** LazyInitializationException — "no Session"

**Причина:** Hibernate Session закривається разом з транзакцією. Доступ до lazy fields після закриття TX = exception.

**Рішення:**
1. **Eager fetch в запиті:**
```java
@Query("SELECT u FROM User u JOIN FETCH u.roles WHERE u.id = :id")
User findByIdWithRoles(Long id);
```

2. **Ініціалізація в TX:**
```java
@Transactional
public User getUser(Long id) {
    User user = userRepo.findById(id).orElseThrow();
    user.getRoles().size(); // Force initialization
    return user;
}
```

3. **Open Session in View (OSIV)** — default в Spring Boot, але controversial

---

## Common Mistakes

### 1. @Transactional on private method
```java
@Transactional  // ❌ IGNORED!
private void helper() { ... }
```

### 2. Self-invocation
```java
public void outer() {
    this.inner(); // ❌ Proxy bypassed, no TX
}
@Transactional
public void inner() { ... }
```

### 3. Catching exception silently
```java
@Transactional
public void process() {
    try {
        riskyOperation();
    } catch (Exception e) {
        log.error(e); // ❌ TX will COMMIT despite error!
    }
}
```

### 4. Long operations in TX
```java
@Transactional
public void process() {
    dbOperation();
    externalApiCall(); // ❌ Holds DB connection during HTTP call!
    moreDbOperations();
}
```

### 5. Forgetting @EnableTransactionManagement
В Spring Boot не потрібно (auto-configured), але в чистому Spring — обов'язково!

---

## Trade-offs Analysis

| Aspect | Declarative (@Transactional) | Programmatic |
|--------|------------------------------|--------------|
| **Simplicity** | High | Low |
| **Flexibility** | Medium | High |
| **Readability** | Excellent | Poor |
| **Fine control** | Limited | Full |
| **Error-prone** | Lower | Higher |

**Use Programmatic when:**
- Need TX boundaries inside single method
- Complex conditional TX logic
- Non-Spring threads

---

## Interview Focus

### Поширені питання:

**Q: Як працює @Transactional під капотом?**
A: Spring створює AOP proxy навколо bean. Proxy перехоплює виклики public методів, відкриває транзакцію через PlatformTransactionManager перед методом, і робить commit/rollback після. Використовує JDK Dynamic Proxy (для interfaces) або CGLIB (для classes).

**Q: Чому self-invocation не працює?**
A: Виклик this.method() обходить proxy — йде напряму до target object. Proxy перехоплює тільки зовнішні виклики. Рішення: винести метод в інший bean.

**Q: Різниця між REQUIRED і REQUIRES_NEW?**
A: REQUIRED приєднується до існуючої TX або створює нову. REQUIRES_NEW завжди створює нову TX, призупиняючи існуючу. REQUIRES_NEW дає незалежний commit/rollback, але потребує додаткове DB connection.

**Q: Коли транзакція відкатується?**
A: За замовчуванням — при RuntimeException та Error. Checked exceptions НЕ викликають rollback. Можна змінити через rollbackFor/noRollbackFor.

**Q: Що таке LazyInitializationException?**
A: Спроба доступу до lazy-loaded даних після закриття Hibernate Session (= після закриття TX). Рішення: JOIN FETCH, ініціалізація в TX, або OSIV.

**Q: Як вибрати isolation level?**
A: READ_COMMITTED — баланс (default для більшості DB). REPEATABLE_READ — фінансові операції, де потрібна стабільність читань. SERIALIZABLE — критичні операції, готові до retry при конфліктах.

**Q: Що станеться, якщо внутрішній метод кине exception при REQUIRED?**
A: Вся TX буде помічена для rollback. Навіть якщо зовнішній метод catch-не exception, при спробі commit Spring кине UnexpectedRollbackException.

---

## Agent Notes

> **Interview tip:** @Transactional — must-know для будь-якого Spring developer. Питання про proxy, self-invocation, propagation — класика співбесід. Важливо показати розуміння "під капотом", а не тільки API.

> **Практична порада:** Завжди тестуйте TX behavior. Увімкніть logging: `logging.level.org.springframework.transaction=TRACE`

> **Типова помилка на співбесіді:** Сказати "checked exceptions rollback transaction" — це НЕПРАВДА за замовчуванням!

> **Red flags в коді:**
> - @Transactional на private методі
> - Self-invocation
> - Catch exception без re-throw всередині TX
> - Зовнішні виклики (HTTP, messaging) всередині TX
