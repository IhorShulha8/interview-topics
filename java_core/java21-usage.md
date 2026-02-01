# Java 21 Features — Практичне використання

## METADATA
- **Topic:** Ключові фічі Java 21 LTS, практичні приклади
- **Material Type:** Java Core / Modern Java
- **Tags:** `#java #java21 #virtual-threads #pattern-matching #record #structured-concurrency`
- **Interview Relevance:** High

---

## ОСНОВНИЙ КОНСПЕКТ

### 1. Record — immutable DTO

```java
public record Account(String id, String owner, double balance) {}

// Auto-generated: constructor, getters, equals, hashCode, toString
Account acc = new Account("ACC-42", "Elena", 3000.50);
acc.owner();  // getter без "get" prefix
```

**Переваги:**
- Менше boilerplate
- Immutable за замовчуванням → thread-safe
- Compact canonical constructor для validation

**JEP 395** | Final (Java 16+)

---

### 2. Virtual Threads — lightweight concurrency

```java
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    for (String id : transactionIds) {
        executor.submit(() -> processTransaction(id));
    }
}  // blocks until all complete
```

**Ключові моменти:**
- Мільйони virtual threads — OK
- Blocking I/O не блокує OS thread (unmount/mount)
- Carrier threads = platform threads у ForkJoinPool

```java
Thread.startVirtualThread(() -> doWork());
Thread.ofVirtual().name("worker").start(() -> doWork());
```

**JEP 444** | Final (Java 21)

---

### 3. Structured Concurrency (Preview)

```java
try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {
    Subtask<Double> balance = scope.fork(() -> fetchBalance(accountId));
    Subtask<Boolean> limitOk = scope.fork(() -> checkLimit(accountId, amount));
    
    scope.join();           // wait for all
    scope.throwIfFailed();  // propagate exceptions
    
    if (limitOk.get()) {
        return balance.get();
    }
}
```

**Policies:**
- `ShutdownOnFailure` — cancel all if one fails
- `ShutdownOnSuccess` — cancel rest when first succeeds

**JEP 453** | Preview

---

### 4. Pattern Matching in switch (Final)

```java
Object event = getEvent();

String result = switch (event) {
    case String s -> "Comment: " + s;
    case Integer i -> "Code: " + i;
    case Account a when a.balance() > 1000 -> "Premium account";
    case Account a -> "Standard account";
    case null -> "No event";
    default -> "Unknown";
};
```

**Guarded patterns:** `case X x when condition ->`

**JEP 441** | Final (Java 21)

---

### 5. Record Patterns — деструктуризація

```java
record Payment(String from, String to, double amount) {}

void process(Object obj) {
    if (obj instanceof Payment(String f, String t, double a)) {
        System.out.println("Transfer " + a + " from " + f + " to " + t);
    }
}

// Nested patterns
record Transaction(Payment payment, Instant timestamp) {}

if (tx instanceof Transaction(Payment(var from, var to, var amt), var ts)) {
    // direct access to nested fields
}
```

**JEP 440** | Final (Java 21)

---

### 6. Sequenced Collections

```java
SequencedSet<String> auditTrail = new LinkedHashSet<>();
auditTrail.add("START");
auditTrail.add("PROCESS");
auditTrail.add("END");

auditTrail.getFirst();   // "START"
auditTrail.getLast();    // "END"
auditTrail.reversed();   // reversed view

// Works with: List, Deque, SortedSet, LinkedHashSet, LinkedHashMap
```

**JEP 431** | Final (Java 21)

---

### 7. ScopedValue — замість ThreadLocal

```java
static final ScopedValue<String> USER_ID = ScopedValue.newInstance();

ScopedValue.where(USER_ID, "user-123")
    .run(() -> {
        processRequest();  // USER_ID.get() = "user-123"
    });
```

**Переваги над ThreadLocal:**
- Immutable в межах scope
- Автоматичне очищення
- Сумісний з virtual threads
- Нема memory leaks

**JEP 446** | Preview

---

### 8. Stream.toList() — immutable result

```java
List<String> clients = stream.toList();  // immutable!
// vs
List<String> mutable = stream.collect(Collectors.toList());
```

**Java 16+** | Final

---

### 9. String API enhancements

```java
// repeat (Java 11)
String masked = "*".repeat(12) + "1234";  // 1234

// stripIndent (Java 15)
String email = """
        Hello,
            Your order is ready.
        Thanks
        """.stripIndent();

// formatted (Java 15)
String msg = "User %s has balance %.2f".formatted(name, balance);
```

---

### 10. Foreign Function & Memory API (Preview)

```java
try (Arena arena = Arena.ofConfined()) {
    MemorySegment segment = arena.allocate(100);
    segment.set(ValueLayout.JAVA_INT, 0, 42);
    int value = segment.get(ValueLayout.JAVA_INT, 0);
}
```

**Use cases:**
- Native library calls (замість JNI)
- Off-heap memory management
- High-performance serialization

**JEP 442** | Preview

---

### 11. Smart instanceof

```java
if (obj instanceof String s) {
    System.out.println(s.length());  // s already casted
}

// Works in conditions
if (obj instanceof String s && s.length() > 5) {
    // ...
}
```

**JEP 394** | Final (Java 16+)

---

## Quick Reference Table

| Feature | JEP | Status (Java 21) |
|---------|-----|------------------|
| Record | 395 | Final |
| Virtual Threads | 444 | Final |
| Structured Concurrency | 453 | Preview |
| Pattern Matching switch | 441 | Final |
| Record Patterns | 440 | Final |
| Sequenced Collections | 431 | Final |
| ScopedValue | 446 | Preview |
| Foreign Function & Memory | 442 | Preview |
| Smart instanceof | 394 | Final |

---

## 🔹 TRADE-OFFS & SENIOR VIEW

**Virtual Threads не срібна куля:**
- `synchronized` blocks pin carrier thread
- Native code pins thread
- CPU-bound tasks — краще platform threads з bounded pool
- Не для parallel computation — для concurrent I/O

**Record limitations:**
- Не можна extend (implicit final)
- Всі поля final — нема setters
- Для entities з mutable state — звичайний class

**Pattern matching evolution:**
- Java 17: instanceof patterns
- Java 21: switch patterns + guarded patterns
- Future: destructuring everywhere

---

## 🔹 INTERVIEW FOCUS

**Типові питання:**
- "Що нового в Java 21?"
- "Як працюють Virtual Threads?"
- "В чому різниця record vs class?"
- "Що таке ScopedValue?"

**Follow-up:**
- "Коли virtual threads не допоможуть?"
- "Як structured concurrency покращує error handling?"
- "Чому ScopedValue краще ThreadLocal для virtual threads?"

**Де помиляються:**
- Думають що virtual threads = parallel execution
- Не знають що record immutable
- Плутають preview і final features

---

## 🔹 AGENT NOTES

> 🧠 **Додано агентом:**
> - **Enable preview:** `--enable-preview` для Structured Concurrency, ScopedValue, FFM
> - **String Templates (JEP 430):** preview в Java 21, withdrawn в 22
>   ```java
>   String msg = STR."Hello \{name}, balance: \{balance}";  // preview
>   ```
> - **Unnamed Patterns (JEP 443):** `case Point(int x, _) ->` — ігнорувати компоненти
> - **Virtual Thread pinning detection:** `-Djdk.tracePinnedThreads=full`
> - **Sequenced collections retrofit:** `List`, `Deque` тепер extends `SequencedCollection`
