# Spring Data JPA: Comprehensive Guide

## Metadata
- **Source:** proselyte.net/spring-data-jpa-bascis-and-above
- **Topic:** Spring Data JPA, Repositories, Query Methods, Projections, Specifications
- **Relevance:** Core Spring knowledge, data access layer, interview essential

---

## Technical Summary

### Що таке Spring Data JPA

**Spring Data JPA** — абстракція над JPA/Hibernate, що усуває boilerplate код для CRUD операцій.

**Ключові можливості:**
- Готові CRUD методи без написання реалізації
- Автоматична генерація запитів по імені методу
- Pagination та sorting з коробки
- Інтеграція зі Spring Boot (auto-configuration)

### Repository Hierarchy

```
Repository (marker)
    └── CrudRepository (save, findById, delete, count)
            └── PagingAndSortingRepository (findAll(Pageable), findAll(Sort))
                    └── JpaRepository (flush, saveAll, batch delete)
                            └── JpaSpecificationExecutor (dynamic queries)
```

**Рекомендація:** Використовуйте `JpaRepository` як універсальний варіант.

```java
public interface AccountRepository extends JpaRepository<Account, Long> {
    // Spring автоматично генерує реалізацію в runtime!
}
```

---

## Query Methods (Запити по імені методу)

Spring Data парсить ім'я методу та генерує JPQL автоматично.

### Основні keywords

| Keyword | Приклад | JPQL еквівалент |
|---------|---------|-----------------|
| `findBy` | `findByName(String)` | `WHERE name = ?` |
| `And/Or` | `findByNameAndStatus` | `WHERE name = ? AND status = ?` |
| `Between` | `findByAgeBetween(int, int)` | `WHERE age BETWEEN ? AND ?` |
| `LessThan/GreaterThan` | `findByBalanceGreaterThan` | `WHERE balance > ?` |
| `Like/Containing` | `findByNameContaining` | `WHERE name LIKE %?%` |
| `IsNull/IsNotNull` | `findByEmailIsNull` | `WHERE email IS NULL` |
| `OrderBy` | `findByStatusOrderByNameAsc` | `ORDER BY name ASC` |
| `Top/First` | `findTop5ByStatus` | `LIMIT 5` |
| `IgnoreCase` | `findByNameIgnoreCase` | `LOWER(name) = LOWER(?)` |

### Приклад складного методу

```java
List<Account> findTop5ByStatusAndBalanceBetweenOrderByBalanceDesc(
    String status, BigDecimal min, BigDecimal max);
```
Генерує: SELECT ... WHERE status = ? AND balance BETWEEN ? AND ? ORDER BY balance DESC LIMIT 5

---

## Pagination & Sorting

```java
// Sorting
List<Account> accounts = repo.findAll(Sort.by(Direction.DESC, "balance"));

// Pagination
Pageable pageable = PageRequest.of(0, 20, Sort.by("name"));
Page<Account> page = repo.findAll(pageable);

// Page metadata
page.getContent();      // List<Account>
page.getTotalElements(); // total count
page.getTotalPages();    // total pages
page.getNumber();        // current page (0-based)
```

**Page vs Slice:**
- `Page<T>` — включає COUNT запит для total
- `Slice<T>` — без COUNT, ефективніше для infinite scroll

---

## @Query Annotation

Для складних запитів, які не виражаються через ім'я методу:

```java
// JPQL
@Query("SELECT a FROM Account a WHERE a.balance > :min")
List<Account> findRichAccounts(@Param("min") BigDecimal min);

// Native SQL
@Query(value = "SELECT * FROM accounts WHERE balance > ?1", nativeQuery = true)
List<Account> findRichAccountsNative(BigDecimal min);

// Modifying queries
@Modifying
@Query("UPDATE Account a SET a.status = :status WHERE a.id = :id")
int updateStatus(@Param("id") Long id, @Param("status") String status);
```

⚠️ **@Modifying** обов'язковий для UPDATE/DELETE запитів!

---

## Projections (Проекції)

Вибірка тільки потрібних полів — оптимізація для звітів.

### Interface-based Projection

```java
// Define projection
interface AccountSummary {
    String getOwnerName();
    BigDecimal getBalance();
}

// Use in repository
List<AccountSummary> findByStatus(String status);
```
SQL: `SELECT owner_name, balance FROM account WHERE status = ?`

### DTO Projection (Constructor Expression)

```java
@Query("SELECT new com.app.dto.BalanceInfo(a.ownerName, a.balance) FROM Account a")
List<BalanceInfo> fetchBalanceInfo();
```

### Dynamic Projection

```java
<T> List<T> findByStatus(String status, Class<T> type);

// Usage
repo.findByStatus("ACTIVE", AccountSummary.class);
repo.findByStatus("ACTIVE", Account.class); // full entity
```

---

## Specifications (Dynamic Queries)

Для гнучких фільтрів, коли умови визначаються в runtime.

### Setup

```java
public interface TransferRepository extends JpaRepository<Transfer, Long>,
                                           JpaSpecificationExecutor<Transfer> {
}
```

### Creating Specifications

```java
public class TransferSpecs {
    
    public static Specification<Transfer> hasMinAmount(BigDecimal min) {
        return (root, query, cb) -> 
            min != null 
                ? cb.greaterThanOrEqualTo(root.get("amount"), min) 
                : cb.conjunction(); // no-op if null
    }
    
    public static Specification<Transfer> hasSenderName(String name) {
        return (root, query, cb) -> {
            if (name == null) return cb.conjunction();
            Join<Transfer, Account> sender = root.join("fromAccount");
            return cb.like(cb.lower(sender.get("ownerName")), 
                          "%" + name.toLowerCase() + "%");
        };
    }
}
```

### Combining Specifications

```java
Specification<Transfer> spec = Specification
    .where(TransferSpecs.hasMinAmount(minAmount))
    .and(TransferSpecs.hasSenderName(senderName))
    .and(TransferSpecs.hasDateRange(from, to));

List<Transfer> results = transferRepo.findAll(spec);
```

---

## @EntityGraph (N+1 Problem Solution)

Явне завантаження зв'язків одним запитом:

```java
@EntityGraph(attributePaths = {"outgoingTransfers", "outgoingTransfers.toAccount"})
Optional<Account> findWithTransfersById(Long id);
```

Замість N+1 запитів — один JOIN запит.

---

## Auditing (Автоматичний аудит)

### Setup

```java
@Configuration
@EnableJpaAuditing
public class JpaConfig {
    @Bean
    public AuditorAware<String> auditorProvider() {
        return () -> Optional.ofNullable(SecurityContextHolder.getContext())
            .map(ctx -> ctx.getAuthentication().getName());
    }
}
```

### Entity

```java
@Entity
@EntityListeners(AuditingEntityListener.class)
public class Account {
    @CreatedDate
    private LocalDateTime createdAt;
    
    @LastModifiedDate
    private LocalDateTime updatedAt;
    
    @CreatedBy
    private String createdBy;
    
    @LastModifiedBy
    private String modifiedBy;
}
```

---

## How It Works (Under the Hood)

1. **При старті:** Spring сканує інтерфейси, що extends JpaRepository
2. **Proxy creation:** Для кожного інтерфейсу створюється JDK/CGLIB proxy
3. **Method interception:** Proxy перехоплює виклики методів
4. **Standard methods:** Делегуються на `SimpleJpaRepository`
5. **Custom methods:** Парсяться через `PartTree` → генерується JPQL
6. **@Query methods:** Використовується текст з анотації
7. **Transaction:** Автоматично `@Transactional(readOnly=true)` для читання

---

## Security: SQL Injection Protection

**Безпечно (параметризовані запити):**
```java
@Query("SELECT a FROM Account a WHERE a.name = :name")
List<Account> findByName(@Param("name") String name);
// PreparedStatement з параметрами — injection неможлива
```

**Небезпечно (конкатенація):**
```java
// ❌ НІКОЛИ так не робіть!
@Query("SELECT a FROM Account a WHERE a.name = '" + name + "'")
```

**Правило:** Завжди використовуйте параметри `:name` або `?1`

---

## Trade-offs Analysis

| Aspect | Spring Data JPA | Pure JDBC/JdbcTemplate |
|--------|-----------------|------------------------|
| **Boilerplate** | Мінімум | Багато |
| **Learning curve** | Середня | Низька |
| **Control** | Абстрагований | Повний |
| **Performance** | Good (з оптимізацією) | Excellent |
| **Complex queries** | Specifications/Native | Нативний SQL |
| **Debugging** | Складніше | Простіше |

**Коли НЕ використовувати JPA:**
- Дуже складні аналітичні запити
- Bulk operations на мільйонах записів
- Потрібен повний контроль над SQL

---

## Common Mistakes

### 1. N+1 Problem
```java
// ❌ Lazy loading в циклі
List<Account> accounts = repo.findAll();
for (Account a : accounts) {
    a.getTransfers().size(); // N додаткових запитів!
}

// ✅ Використовуйте JOIN FETCH або @EntityGraph
@Query("SELECT a FROM Account a JOIN FETCH a.transfers")
List<Account> findAllWithTransfers();
```

### 2. Забута @Transactional на сервісі
```java
// ❌ Кожен save() в окремій транзакції
public void transfer() {
    accountRepo.save(from); // TX1
    accountRepo.save(to);   // TX2 - якщо падає, TX1 вже committed!
}

// ✅ Одна транзакція
@Transactional
public void transfer() { ... }
```

### 3. Open Projections з SpEL
```java
// ⚠️ Може завантажити всю entity
interface Summary {
    @Value("#{target.firstName + ' ' + target.lastName}")
    String getFullName();
}
// Краще: closed projection з конкатенацією в SQL
```

---

## Interview Focus

### Поширені питання:

**Q: Як Spring Data генерує реалізацію репозиторію?**
A: При старті Spring сканує інтерфейси, створює JDK/CGLIB proxy. Proxy перехоплює виклики: стандартні методи делегує на SimpleJpaRepository, кастомні — парсить ім'я через PartTree і генерує JPQL.

**Q: Що таке N+1 problem і як вирішити?**
A: При lazy loading зв'язків: 1 запит на головну entity + N запитів на зв'язки. Рішення: JOIN FETCH в JPQL, @EntityGraph, або batch fetching (@BatchSize).

**Q: Різниця між Page і Slice?**
A: Page виконує додатковий COUNT запит для total elements. Slice — ні, тільки перевіряє чи є наступна сторінка. Slice ефективніше для infinite scroll.

**Q: Коли використовувати Specification?**
A: Для динамічних запитів з багатьма опціональними фільтрами. Specification дозволяє комбінувати умови programmatically замість десятків методів у репозиторії.

**Q: Як захиститись від SQL injection?**
A: Spring Data автоматично параметризує запити через PreparedStatement. Використовуйте @Param з іменованими параметрами. НІКОЛИ не конкатенуйте рядки в @Query.

**Q: Що таке проекція?**
A: Вибірка тільки потрібних полів замість повної entity. Interface-based (Spring створює proxy) або DTO (constructor expression). Оптимізує пам'ять та трафік.

---

## Agent Notes

> **Interview tip:** Spring Data JPA — must-know для будь-якого Java backend. Питання про N+1, proxy mechanism, Specifications — класика. Покажіть розуміння trade-offs.

> **Практична порада:** Завжди вмикайте SQL logging при розробці: `spring.jpa.show-sql=true` + `spring.jpa.properties.hibernate.format_sql=true`

> **Performance checklist:**
> - Чи є N+1? → JOIN FETCH / @EntityGraph
> - Чи потрібні всі поля? → Projections
> - Чи потрібні всі записи? → Pagination
> - Чи read-only? → @Transactional(readOnly=true)

> **Red flags в коді:**
> - Repository method з 5+ keywords в імені → використовуйте @Query
> - Lazy loading в циклі → N+1 problem
> - Native query без крайньої необхідності → краще JPQL
