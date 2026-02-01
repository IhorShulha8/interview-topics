# How Volatile Works in Java

## METADATA
- **Topic:** Механізм volatile, memory visibility, cache coherence
- **Material Type:** Java Core / Concurrency
- **Tags:** `#java #concurrency #volatile #memory-model #cache #mesi #visibility`
- **Interview Relevance:** High

---

## ОСНОВНИЙ КОНСПЕКТ

### Що вирішує volatile

**Основна задача:** забезпечення **visibility** змін між потоками

Без volatile:
- Потік може читати значення з CPU cache (L1/L2)
- Зміни іншого потоку можуть бути невидимі
- Compiler/JIT може reorder операції

### Як насправді працює volatile (НЕ "не кешується")

**Поширене misconception:** "volatile змінні не кешуються"  
**Реальність:** volatile змінні КЕШУЮТЬСЯ, але з гарантіями coherence

**Механізм на апаратному рівні:**

```
Thread 1 (CPU 1)         Thread 2 (CPU 2)
     │                         │
  L1 Cache                  L1 Cache
     │                         │
  L2 Cache                  L2 Cache
     └──────────┬──────────────┘
                │
           L3 Cache / RAM
```

**Cache Coherence Protocol (MESI):**

| State | Modified | Exclusive | Shared | Invalid |
|-------|----------|-----------|--------|---------|
| Значення | Змінено локально | Тільки тут, чисте | Копії в інших cache | Невалідне |

**Що відбувається при записі volatile:**
1. Thread 1 записує в `volatile counter`
2. Значення пишеться в cache L1 → state = **Modified**
3. **Cache coherence протокол** сповіщає інші CPU
4. Cache L1 Thread 2 отримує сигнал → state = **Invalid**
5. При читанні Thread 2 бачить Invalid → fetch з пам'яті/L3

### Приклад з проблемою

```java
private volatile int counter = 0;

public void increment() {
    counter++;  // НЕ АТОМАРНО!
}
```

**Операція `counter++` розпадається на:**
1. READ counter
2. ADD 1
3. WRITE counter

**Race condition можливий:**
```
T1: READ counter = 0
T2: READ counter = 0
T1: ADD → 1, WRITE → counter = 1
T2: ADD → 1, WRITE → counter = 1  // Lost update!
```

**Результат:** може бути від 2 до 10 при двох потоках по 5 інкрементів

### Що volatile гарантує і НЕ гарантує

| Гарантує | НЕ гарантує |
|----------|-------------|
| Visibility | Atomicity |
| Happens-before ordering | Mutual exclusion |
| No compiler reordering | Compound operations |

### Memory Barriers

volatile запис/читання вставляє **memory barriers:**

```
volatile write:
    StoreStore barrier  // всі попередні stores завершені
    [write]
    StoreLoad barrier   // write видимий перед наступними reads

volatile read:
    [read]
    LoadLoad barrier    // наступні reads після цього
    LoadStore barrier   // наступні writes після цього
```

### Коли використовувати volatile

**Підходить:**
- **Flag pattern:** один потік пише, інші читають
  ```java
  private volatile boolean stopped = false;
  
  public void stop() { stopped = true; }
  public void run() { while (!stopped) { /* work */ } }
  ```
- **Double-checked locking** (з обмеженнями)
- Publication of immutable objects

**НЕ підходить:**
- Counter increment/decrement → `AtomicInteger`
- Check-then-act → synchronized або CAS
- Compound operations

### Альтернативи для атомарності

| Задача | Рішення |
|--------|---------|
| Atomic increment | `AtomicInteger.incrementAndGet()` |
| Atomic reference update | `AtomicReference.compareAndSet()` |
| Multiple atomic updates | `synchronized` block |
| High-contention counter | `LongAdder` |

---

## 🔹 TRADE-OFFS & SENIOR VIEW

**volatile vs synchronized:**
- volatile — дешевший, але обмежений (тільки visibility)
- synchronized — дорожчий, але повна atomicity + visibility

**volatile vs AtomicXxx:**
- volatile — якщо тільки читання або single write
- AtomicXxx — якщо потрібні atomic compound operations (CAS)

**Performance:**
- volatile read — практично як звичайний read
- volatile write — дорожчий через memory barriers
- Все одно швидший за synchronized на 1-2 порядки

**False sharing:**
- Якщо volatile змінні близько в пам'яті — можуть бути на одній cache line
- Оновлення однієї інвалідує cache для іншої
- `@Contended` annotation для padding

---

## 🔹 INTERVIEW FOCUS

**Типові питання:**
- "Що робить volatile?" — visibility + ordering, НЕ atomicity
- "Чи кешується volatile?" — ТАК, але з coherence
- "Чи можна замінити synchronized на volatile?"
- "Як реалізувати thread-safe counter?"

**Follow-up:**
- "Що таке happens-before?"
- "Як працює MESI протокол?"
- "Чому `counter++` не атомарний?"

**Де помиляються:**
- Думають що volatile = не кешується
- Думають що volatile = atomic
- Використовують volatile для compound operations

**Пастки інтерв'юерів:**
```java
volatile int[] array = new int[10];
array[0] = 5;  // Чи це thread-safe?
```
**Відповідь:** НІ! volatile застосовується до reference, не до елементів масиву

---

## 🔹 AGENT NOTES

> 🧠 **Додано агентом:** Стаття добре пояснює механізм, але додатково:
> - **VarHandle (Java 9+):** більш гнучкий контроль над memory ordering
>   ```java
>   VarHandle.acquireFence();
>   VarHandle.releaseFence();
>   ```
> - **Happens-before правила:**
>   - volatile write happens-before subsequent volatile read
>   - unlock happens-before subsequent lock
>   - Thread.start() happens-before першої дії в потоці
> - **volatile long/double:** атомарні на 64-bit JVM (specification guarantee з Java 5)
> - **@Stable annotation (internal):** JIT hint для "effectively final" volatile fields
