# CAS та FAA механізми в Java

## METADATA
- **Topic:** Compare-And-Swap, Fetch-And-Add, lock-free алгоритми
- **Material Type:** Java Core / Concurrency
- **Tags:** `#java #concurrency #cas #faa #atomic #lock-free #cpu-instructions`
- **Interview Relevance:** High

---

## ОСНОВНИЙ КОНСПЕКТ

### CAS (Compare-And-Swap)

**Семантика:**
```
CAS(address V, expected A, new B):
    atomically:
        if V == A:
            V = B
            return true
        else:
            return false (or current value)
```

**Апаратна реалізація:**

| Архітектура | Інструкція |
|-------------|------------|
| x86/x64 | `CMPXCHG` |
| ARM | `LDREX` + `STREX` |
| PowerPC | `LWARX` + `STWCX` |
| SPARC | `CASA` |

**Принцип роботи:**
1. Читаємо поточне значення
2. Обчислюємо нове
3. Атомарно: якщо значення не змінилось — записуємо
4. Якщо змінилось — retry (spin)

### CAS у Java — AtomicInteger

```java
AtomicInteger counter = new AtomicInteger(0);

// Атомарний increment
int newValue = counter.incrementAndGet();

// Explicit CAS
boolean success = counter.compareAndSet(expected, newValue);
```

**CAS loop pattern:**
```java
public void increment() {
    int current, next;
    do {
        current = counter.get();
        next = current + 1;
    } while (!counter.compareAndSet(current, next));
}
```

### FAA (Fetch-And-Add)

**Семантика:**
```
FAA(address V, delta S):
    atomically:
        old = V
        V = V + S
        return old
```

**Апаратна реалізація:**

| Архітектура | Інструкція |
|-------------|------------|
| x86 (Pentium+) | `XADD` |
| ARM (v6K+) | `LDREX` + `STREX` combo |

**FAA у Java:**
```java
AtomicInteger counter = new AtomicInteger(0);

int oldValue = counter.getAndAdd(5);    // FAA семантика
int newValue = counter.addAndGet(5);    // return new value
```

### Порівняння CAS vs FAA

| Аспект | CAS | FAA |
|--------|-----|-----|
| Операція | Conditional write | Unconditional add |
| Retry loop | Потрібен | Не потрібен |
| Use case | Flexible updates | Counters, aggregators |
| ABA problem | Вразливий | Невразливий |
| Hardware | Всюди | Не всюди оптимально |

### ABA Problem (тільки CAS)

```
Thread 1: read A
Thread 2: change A → B
Thread 2: change B → A
Thread 1: CAS(A, A, C) → SUCCESS! (але стан змінювався)
```

**Рішення:**
- `AtomicStampedReference<V>` — версійний counter
- `AtomicMarkableReference<V>` — boolean mark

```java
AtomicStampedReference<Integer> ref = 
    new AtomicStampedReference<>(100, 0);

int[] stampHolder = new int[1];
Integer current = ref.get(stampHolder);
ref.compareAndSet(current, newValue, stampHolder[0], stampHolder[0] + 1);
```

### Progress Guarantees

| Guarantee | Означає |
|-----------|---------|
| **Wait-free** | Кожна операція завершується за O(1) кроків |
| **Lock-free** | Хоча б один потік прогресує |
| **Obstruction-free** | Потік прогресує якщо виконується ізольовано |

**CAS/FAA:** obstruction-free за замовчуванням  
**Lock-free:** потребує додаткових алгоритмів

### LongAdder — high-contention optimization

**Проблема AtomicLong:**
- При високій contention — багато CAS failures
- Retry loops → CPU overhead

**LongAdder рішення:**
```
┌─────────────────────────────────────┐
│           LongAdder                  │
├───────┬───────┬───────┬─────────────┤
│ base  │ cell0 │ cell1 │ ... cellN   │
└───────┴───────┴───────┴─────────────┘
        Thread hashing to cells
```

- Кожен потік пише в свою cell (based on thread hash)
- `sum()` агрегує всі cells
- Менше contention → менше CAS failures

```java
LongAdder adder = new LongAdder();
adder.increment();          // thread-local update
long total = adder.sum();   // aggregate
```

**Trade-off:** більше пам'яті, `sum()` не atomic snapshot

### AtomicReferenceFieldUpdater

Atomic операції на полях існуючих об'єктів (без wrapping):

```java
class BankAccount {
    private volatile double balance;  // MUST be volatile
    
    private static final AtomicReferenceFieldUpdater<BankAccount, Double> 
        BALANCE = AtomicReferenceFieldUpdater.newUpdater(
            BankAccount.class, Double.class, "balance");
    
    public boolean withdraw(double amount) {
        double current, next;
        do {
            current = balance;
            next = current - amount;
            if (next < 0) return false;
        } while (!BALANCE.compareAndSet(this, current, next));
        return true;
    }
}
```

---

## 🔹 TRADE-OFFS & SENIOR VIEW

**CAS contention:**
- Low contention → CAS швидший за locks
- High contention → багато retries, worse than lock
- **Правило:** якщо >50% CAS fail — розглянути LongAdder або lock

**CAS vs synchronized:**
```
Low contention:    CAS wins (no context switch)
High contention:   synchronized wins (no spinning)
```

**Lock-free не завжди краще:**
- Складніший код
- Важче дебажити
- Можливі livelock сценарії

**VarHandle (Java 9+):**
```java
VarHandle handle = MethodHandles.lookup()
    .findVarHandle(MyClass.class, "field", int.class);

handle.compareAndSet(instance, expected, newValue);
handle.getAndAdd(instance, delta);
```
Більш гнучкий ніж Atomic* класи, доступ до різних memory modes

---

## 🔹 INTERVIEW FOCUS

**Типові питання:**
- "Що таке CAS? Як працює на апаратному рівні?"
- "В чому різниця між CAS і FAA?"
- "Що таке ABA problem? Як вирішити?"
- "Коли LongAdder краще за AtomicLong?"

**Follow-up:**
- "Які progress guarantees дає CAS?"
- "Чому CAS loop може бути неефективним?"
- "Як би реалізували lock-free stack?"

**Де помиляються:**
- Плутають CAS і FAA
- Не знають про ABA
- Думають що CAS завжди краще за synchronized

**Код на дошці:**
```java
// Implement thread-safe counter with CAS
public class CASCounter {
    private AtomicInteger value = new AtomicInteger(0);
    
    public int incrementAndGet() {
        int curr, next;
        do {
            curr = value.get();
            next = curr + 1;
        } while (!value.compareAndSet(curr, next));
        return next;
    }
}
```

---

## 🔹 AGENT NOTES

> 🧠 **Додано агентом:** 
> - **CAS на x86:** `lock cmpxchg` instruction з bus lock або cache lock
> - **False sharing з Atomic*:** кілька AtomicInteger поруч → одна cache line → contention
>   ```java
>   @Contended  // JDK internal, padding
>   AtomicLong counter;
>   ```
> - **Striped64:** базовий клас для LongAdder/DoubleAdder, використовує `@Contended` cells
> - **Spin-wait hints:** `Thread.onSpinWait()` (Java 9+) — hint для CPU в spin loops
> - **Lock-free queue:** `ConcurrentLinkedQueue` використовує CAS для head/tail manipulation
