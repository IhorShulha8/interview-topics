# Row-Level Locking: Pessimistic vs Optimistic

## Metadata
- **Source:** proselyte.net/row-level-blocking
- **Topic:** Row-level locking, Pessimistic/Optimistic locking, JPA @Lock, @Version
- **Relevance:** Critical for concurrent data access, interview essential

---

## Concurrency Problems

### Без блокувань можливі:

| Problem | Description |
|---------|-------------|
| **Dirty Read** | Читання незакоммічених змін іншої TX |
| **Lost Update** | Одне оновлення "перетирає" інше |
| **Deadlock** | Взаємне блокування TX (циклічне очікування) |

### Lost Update Example (Race Condition)

```
TX A: READ stock = 1          TX B: READ stock = 1
TX A: stock = 0               TX B: stock = 0 (from its read)
TX A: COMMIT (stock = 0)      TX B: COMMIT (stock = 0)

Result: Both "sold" the item, but only 1 existed!
```

---

## Lock Granularity

| Level | Description | Concurrency |
|-------|-------------|-------------|
| **Table Lock** | Блокує всю таблицю | Низька |
| **Row Lock** | Блокує тільки конкретні рядки | Висока |

**PostgreSQL / InnoDB** використовують row-level locking за замовчуванням.

### MVCC (Multi-Version Concurrency Control)

**Принцип:** Читання НЕ блокує запис, запис НЕ блокує читання.

- Кожна TX бачить свій snapshot
- UPDATE створює нову версію рядка
- Readers бачать стару (committed) версію

```
TX A: UPDATE product SET stock = 0  (holds lock)
TX B: SELECT * FROM product         (sees old version, no wait!)
TX C: UPDATE product SET stock = 5  (WAITS for TX A to commit)
```

---

## Pessimistic Locking (SELECT ... FOR UPDATE)

### Принцип
**"Найгірший випадок"** — блокуємо рядок ПЕРЕД зміною, інші TX чекають.

### JPA Implementation

```java
@Repository
interface ProductRepository extends JpaRepository<Product, Long> {
    
    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("SELECT p FROM Product p WHERE p.id = :id")
    Product findByIdForUpdate(@Param("id") Long id);
}
```

**Генерує SQL:**
```sql
SELECT * FROM product WHERE id = ? FOR UPDATE;
```

### Service Usage

```java
@Service
public class ShopService {
    
    @Transactional
    public void purchaseProductSafe(Long productId) {
        // Блокуємо рядок до кінця транзакції
        Product product = productRepository.findByIdForUpdate(productId);
        
        if (product.getStock() > 0) {
            product.setStock(product.getStock() - 1);
            productRepository.save(product);
        }
    }
}
```

### Поведінка

```
TX A: SELECT ... FOR UPDATE (id=42) → LOCKED
TX B: SELECT ... FOR UPDATE (id=42) → WAITS...
TX A: COMMIT → Lock released
TX B: Proceeds, sees updated data (stock = 0)
```

### Lock Modes in JPA

| Mode | SQL | Use Case |
|------|-----|----------|
| `PESSIMISTIC_READ` | `FOR SHARE` | Дозволяє читання, блокує запис |
| `PESSIMISTIC_WRITE` | `FOR UPDATE` | Повна ексклюзивна блокировка |
| `PESSIMISTIC_FORCE_INCREMENT` | `FOR UPDATE` + version++ | З інкрементом версії |

---

## Optimistic Locking (@Version)

### Принцип
**"Оптимістичний"** — не блокуємо, але перевіряємо версію при COMMIT.

### JPA Implementation

```java
@Entity
class Product {
    @Id
    private Long id;
    private int stock;
    
    @Version
    private int version;  // Автоматично керується JPA
}
```

### Як працює

```sql
-- При читанні:
SELECT id, stock, version FROM product WHERE id = 42;
-- Повертає: id=42, stock=1, version=1

-- При збереженні JPA генерує:
UPDATE product 
SET stock = 0, version = 2 
WHERE id = 42 AND version = 1;

-- Якщо version вже не 1 → 0 rows updated → OptimisticLockException
```

### Conflict Scenario

```
TX A: READ (stock=1, version=1)     TX B: READ (stock=1, version=1)
TX A: UPDATE ... WHERE version=1    
TX A: COMMIT → version=2            TX B: UPDATE ... WHERE version=1
                                    TX B: 0 rows updated!
                                    TX B: OptimisticLockException!
```

### Exception Handling

```java
@Service
public class ShopService {
    
    @Transactional
    public void purchaseWithRetry(Long productId, int maxRetries) {
        for (int i = 0; i < maxRetries; i++) {
            try {
                Product product = productRepository.findById(productId)
                    .orElseThrow();
                if (product.getStock() > 0) {
                    product.setStock(product.getStock() - 1);
                    productRepository.save(product);
                }
                return; // Success
            } catch (OptimisticLockException | 
                     ObjectOptimisticLockingFailureException e) {
                log.warn("Optimistic lock conflict, retry #{}", i + 1);
                // Retry - перечитуємо актуальні дані
            }
        }
        throw new RuntimeException("Failed after " + maxRetries + " retries");
    }
}
```

---

## Comparison: Pessimistic vs Optimistic

| Aspect | Pessimistic | Optimistic |
|--------|-------------|------------|
| **Блокування** | Негайне (FOR UPDATE) | Немає (перевірка при commit) |
| **Конфлікт** | TX чекає | TX відкатується |
| **Deadlock ризик** | Так | Ні |
| **Throughput** | Нижче (очікування) | Вище (без блокувань) |
| **Best for** | Часті конфлікти, критичні дані | Рідкі конфлікти, багато читання |
| **Retry logic** | Не потрібна | Обов'язкова |

### Коли що використовувати

**Pessimistic (FOR UPDATE):**
- Фінансові операції (переказ коштів)
- Inventory management (останній товар)
- Бронювання (місця в літаку, готелі)
- Висока ймовірність конфлікту

**Optimistic (@Version):**
- CMS / документообіг
- E-commerce cart updates
- User profile edits
- Низька ймовірність конфлікту

---

## Deadlock Prevention

### Причина Deadlock

```
TX A: UPDATE product WHERE id=1  (lock id=1)
TX B: UPDATE product WHERE id=2  (lock id=2)
TX A: UPDATE product WHERE id=2  (WAIT for B)
TX B: UPDATE product WHERE id=1  (WAIT for A)
→ Circular wait → DEADLOCK!
```

### Рішення

1. **Фіксований порядок** — завжди блокувати ресурси в однаковому порядку
   ```java
   // Завжди спочатку менший ID
   List<Long> sortedIds = Arrays.asList(id1, id2);
   Collections.sort(sortedIds);
   for (Long id : sortedIds) {
       productRepo.findByIdForUpdate(id);
   }
   ```

2. **Короткі транзакції** — мінімізувати час тримання локів

3. **Lock timeout** — обмежити час очікування
   ```java
   @QueryHints(@QueryHint(name = "javax.persistence.lock.timeout", value = "3000"))
   @Lock(LockModeType.PESSIMISTIC_WRITE)
   Product findByIdForUpdate(Long id);
   ```

4. **Handle deadlock** — ловити і retry
   ```java
   catch (PessimisticLockException | LockTimeoutException e) {
       // Retry logic
   }
   ```

---

## Interview Focus

### Поширені питання:

**Q: Різниця між pessimistic та optimistic locking?**
A: Pessimistic блокує рядок відразу (SELECT FOR UPDATE), інші TX чекають. Optimistic не блокує, але перевіряє версію при commit — якщо змінилась, кидає OptimisticLockException. Pessimistic для критичних даних з частими конфліктами, Optimistic для рідких конфліктів.

**Q: Як працює @Version в JPA?**
A: При кожному UPDATE JPA додає умову WHERE version = N і інкрементує версію. Якщо version вже змінилась іншою TX, UPDATE поверне 0 rows → OptimisticLockException.

**Q: Що таке deadlock і як уникнути?**
A: Циклічне очікування: TX A тримає X, чекає Y; TX B тримає Y, чекає X. Уникнення: фіксований порядок блокувань, короткі TX, lock timeout, retry logic.

**Q: Чи блокує SELECT FOR UPDATE читання?**
A: У PostgreSQL/MVCC — ні. Readers бачать стару committed версію. Блокуються тільки інші FOR UPDATE та UPDATE/DELETE.

**Q: Коли використовувати PESSIMISTIC_READ vs PESSIMISTIC_WRITE?**
A: PESSIMISTIC_READ (FOR SHARE) — дозволяє іншим читати, блокує тільки запис. PESSIMISTIC_WRITE (FOR UPDATE) — повна ексклюзивна блокировка.

---

## Agent Notes

> **Interview tip:** Практичні приклади (oversell товару, подвійне списання) показують розуміння реальних проблем concurrency.

> **Common mistake:** Використання optimistic locking без retry logic — просто кидає exception користувачу.

> **Performance warning:** Pessimistic locking на hot data з високою concurrency може стати bottleneck.

> **Best practice:** Для критичних операцій (гроші, inventory) — pessimistic. Для user data, content — optimistic.
