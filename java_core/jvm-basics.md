# JVM Basics — Устройство и работа JVM

## METADATA
- **Topic:** Архітектура та принципи роботи Java Virtual Machine
- **Material Type:** Java Core / JVM Internals
- **Tags:** `#java #jvm #memory #gc #classloader #heap #stack`
- **Interview Relevance:** High

---

## ОСНОВНИЙ КОНСПЕКТ

### Архітектура JVM — ключові компоненти

**Class Loader Subsystem:**
- Завантажує `.class` файли, конвертує bytecode у внутрішні структури
- Три етапи: Loading → Linking (Verification, Preparation, Resolution) → Initialization
- Ієрархія делегування: Bootstrap → Platform/Extension → Application ClassLoader
- Bootstrap написаний на native code, завантажує `java.base`

**JVM Memory Areas:**

| Область | Scope | Що зберігає |
|---------|-------|-------------|
| **Heap** | Shared | Об'єкти, масиви, instance fields |
| **Stack** | Per-thread | Stack frames: локальні змінні, параметри, операнди |
| **Method Area / Metaspace** | Shared | Метадані класів, constant pool, static fields, bytecode |
| **Native Method Stack** | Per-thread | Frames для native методів (JNI) |
| **PC Register** | Per-thread | Адреса поточної bytecode інструкції |

**Heap structure (Generational):**
- **Young Generation:** Eden + Survivor (S0, S1) — короткоживучі об'єкти
- **Old Generation (Tenured):** довгоживучі об'єкти після кількох Minor GC
- Об'єкти створюються в Eden → Minor GC → виживають у Survivor → промоутяться в Old

**Metaspace (Java 8+):**
- Замінив PermGen, живе в native memory (не в heap)
- Зберігає: метадані класів, constant pool, static змінні, код методів
- Автоматично розширюється (немає фіксованого ліміту за замовчуванням)
- GC працює і тут — видаляє метадані невикористовуваних класів

### String Pool

- Механізм інтернування рядків для економії пам'яті
- Літерали автоматично потрапляють у pool
- `String.intern()` — явне додавання
- **З Java 8** переміщений з PermGen у Heap
- Порівняння `==` працює для інтернованих рядків (однакові reference)

**Пастка:** `new String("abc")` НЕ використовує pool — створює новий об'єкт

### Execution Engine

**Interpreter:**
- Виконує bytecode інструкція за інструкцією
- Швидкий старт, повільне виконнаня hot paths

**JIT Compiler:**
- Компілює hot methods у native code
- **C1 (Client):** швидка компіляція, базові оптимізації
- **C2 (Server):** агресивні оптимізації, повільніша компіляція
- **Tiered Compilation (default):** C1 → C2 для hot методів

### Garbage Collection — алгоритми

| GC | Характеристика | Use Case |
|----|----------------|----------|
| **Serial GC** | Single-thread, STW | Малі heap, embedded |
| **Parallel GC** | Multi-thread, STW, throughput-oriented | Batch processing |
| **CMS** | Concurrent mark-sweep, low pause | *Deprecated, removed in JDK 14* |
| **G1** | Region-based, predictable pauses, default | General purpose, великі heap |
| **ZGC** | Sub-millisecond pauses, concurrent | Ultra-low latency |
| **Shenandoah** | Concurrent compaction | Low latency alternative |

**G1 GC детальніше:**
- Heap ділиться на regions фіксованого розміру
- Збирає спочатку regions з найбільшим % garbage ("Garbage First")
- `-XX:MaxGCPauseMillis` — target pause time (не гарантія)
- Concurrent marking + incremental compaction

**GC Phases (Mark-Sweep-Compact):**
1. **Mark:** trace від GC roots, позначити reachable об'єкти
2. **Sweep:** видалити unreachable
3. **Compact:** ущільнити пам'ять (опціонально)

### JNI (Java Native Interface)

- Інтерфейс для виклику native code (C/C++) з Java і навпаки
- Native методи позначаються `native` keyword
- Пам'ять native об'єктів НЕ керується GC — треба явно звільняти
- Overhead на кожен JNI call — уникати в hot paths

---

## 🔹 TRADE-OFFS & SENIOR VIEW

**Generational Hypothesis:**
- "Більшість об'єктів помирають молодими" — емпірично вірно для ~90% workloads
- Якщо у вас багато long-lived об'єктів — Minor GC стає неефективним, все йде в Old Gen

**Metaspace vs PermGen:**
- PermGen мав фіксований розмір → часті OOM при динамічній генерації класів
- Metaspace — краще для frameworks з runtime class generation (Spring AOP, Hibernate proxies)
- **Ризик:** необмежений ріст Metaspace при class loader leaks

**Вибір GC:**
- G1 — safe default для більшості production систем
- ZGC/Shenandoah — коли SLA вимагає <10ms pauses
- Parallel GC — batch jobs, де throughput важливіший за latency

**String Pool pitfalls:**
- Надмірний `intern()` → OOM (pool росте в heap)
- `-XX:StringTableSize` — tuning для великої кількості унікальних рядків

---

## 🔹 INTERVIEW FOCUS

**Типові питання:**
- "Опишіть структуру пам'яті JVM" — знати всі області, що де зберігається
- "Як працює GC? Порівняйте G1 і ZGC"
- "Що таке Metaspace? Чим відрізняється від PermGen?"
- "Як String Pool працює? Де він зберігається?"
- "Що таке GC roots?"

**Follow-up:**
- "Як би ви діагностували memory leak?"
- "Коли об'єкт стає eligible для GC?"
- "Чому виникає STW pause? Як мінімізувати?"

**Де помиляються:**
- Плутають Stack і Heap (примітиви можуть бути і там, і там)
- Не знають про Metaspace (кажуть PermGen для Java 8+)
- Вважають, що `System.gc()` гарантує збірку

**Пастки інтерв'юерів:**
- "Чи можна уникнути GC повністю?" — Epsilon GC, але тоді OOM
- "Де зберігаються static змінні?" — Metaspace (метадані класу)

---

## 🔹 AGENT NOTES

> 🧠 **Додано агентом:** Стаття базова, варто знати додатково:
> - **GC Roots:** Stack frames, static fields, JNI references, active threads
> - **Safe points:** JVM може виконати STW тільки коли всі потоки в safe point
> - **Compressed OOPs:** `-XX:+UseCompressedOops` — економія пам'яті на 64-bit JVM для heap <32GB
> - **TLAB (Thread Local Allocation Buffer):** кожен потік має свій буфер в Eden для швидкої алокації без синхронізації
