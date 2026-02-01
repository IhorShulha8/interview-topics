# Every Java Developer Should Know About JVM

## METADATA
- **Topic:** Глибоке занурення в архітектуру JVM 21, GC, JIT, процес запуску
- **Material Type:** Java Core / JVM Internals (Advanced)
- **Tags:** `#java #jvm #gc #jit #classloading #memory #hotspot #tiered-compilation`
- **Interview Relevance:** High

---

## ОСНОВНИЙ КОНСПЕКТ

### Архітектура HotSpot JVM — три підсистеми

```
┌─────────────────────────────────────────────────────────┐
│                    HotSpot JVM                          │
├─────────────────┬─────────────────┬─────────────────────┤
│  Class Loader   │  Runtime Data   │  Execution Engine   │
│    Subsystem    │     Areas       │  (Interpreter+JIT)  │
└─────────────────┴─────────────────┴─────────────────────┘
```

### Runtime Data Areas — детальна карта пам'яті

| Область | Scope | Призначення | Tuning |
|---------|-------|-------------|--------|
| **Heap** | Shared | Об'єкти, масиви | `-Xms`, `-Xmx` |
| **Metaspace** | Shared (native) | Метадані класів, static | `-XX:MaxMetaspaceSize` |
| **JVM Stack** | Per-thread | Stack frames, локальні змінні | `-Xss` |
| **Native Stack** | Per-thread | JNI calls | OS-managed |
| **PC Register** | Per-thread | Поточна інструкція | — |
| **Code Cache** | Shared (native) | JIT-compiled code | `-XX:ReservedCodeCacheSize` |

**Stack Frame містить:**
- Local Variables Array
- Operand Stack
- Frame Data (reference to constant pool, return address)

### Class Loading — ієрархія та етапи

**Delegation Model:**
```
Bootstrap (native) → Platform → Application → Custom
         ↑_______________|___________|__________|
                   delegation chain
```

**Етапи завантаження:**
1. **Loading:** знайти .class, прочитати байти
2. **Linking:**
   - Verification — перевірка bytecode
   - Preparation — виділення пам'яті для static полів (default values)
   - Resolution — symbolic references → direct references
3. **Initialization:** виконання `<clinit>` (static initializers)

**Важливо:** ініціалізація — lazy, при першому active use класу

### Execution Engine — JIT Compilation

**Tiered Compilation (default in Java 8+):**

| Tier | Compiler | Профілювання | Оптимізації |
|------|----------|--------------|-------------|
| 0 | Interpreter | Збір профілю | — |
| 1-3 | C1 | Часткове | Базові |
| 4 | C2 | — | Агресивні |

**Типові JIT оптимізації:**
- **Inlining:** вбудовування коротких методів
- **Escape Analysis:** об'єкт не "втікає" з методу → stack allocation
- **Loop unrolling:** розгортання циклів
- **Dead code elimination**
- **Devirtualization:** virtual call → direct call для monomorphic sites

**Deoptimization:** JIT зробив спекулятивну оптимізацію (наприклад, inlined virtual call), але прийшов новий клас → fallback до interpreted

### Garbage Collectors в Java 21

| GC | Характеристика | Pause Target | Heap Size |
|----|----------------|--------------|-----------|
| **Serial** | Single-thread STW | High | Small |
| **Parallel** | Multi-thread STW, throughput | Medium | Medium-Large |
| **G1** (default) | Region-based, mixed GC | ~200ms | Large |
| **ZGC** | Concurrent, colored pointers | <10ms | TB-scale |
| **Shenandoah** | Concurrent compaction | <10ms | Large |
| **Epsilon** | No-op (no collection) | None | Any (OOM) |

**G1 GC internals:**
- Heap → regions (1-32MB each, ~2048 regions)
- Young/Old — логічні, не фізичні розділи
- **Concurrent Marking** — паралельно з application
- **Mixed GC** — збирає і Young, і частину Old regions
- **Humongous objects** — об'єкти >50% region size, спеціальна обробка

**ZGC Generational (Java 21):**
- Colored pointers для marking state
- Load barriers замість write barriers
- Тепер з generational support (JEP 439) — краща throughput

### JVM Startup Process

```
JNI_CreateJavaVM()
       │
       ▼
┌──────────────────┐
│ Parse arguments  │
│ Detect resources │
│ Select GC        │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Load CDS archive │ ← classes.jsa (pre-verified classes)
│ Init Metaspace   │
│ Start GC threads │
│ Start JIT threads│
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Load main class  │
│ Link & Verify    │
│ Initialize       │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Invoke main()    │
└──────────────────┘
```

**Class Data Sharing (CDS):**
- Pre-built archive з ~12K базових класів
- Memory-mapped при старті → швидший startup
- Класи вже verified — skip verification phase

### Cold Start vs Warm Start

**Cold Start проблеми:**
- Interpreter спочатку — повільно
- JIT ще не скомпілював hot methods
- Class loading overhead

**Способи покращення:**
- **CDS / AppCDS:** pre-load application classes
- **AOT (GraalVM Native Image):** compile ahead-of-time
- **CRaC (Coordinated Restore at Checkpoint):** snapshot прогрітої JVM

### AOT vs JIT — trade-offs

| Аспект | JIT (HotSpot) | AOT (Native Image) |
|--------|---------------|---------------------|
| Startup time | Slow (warmup) | Instant |
| Peak performance | Higher | Lower |
| Memory footprint | Higher | Lower |
| Dynamic features | Full support | Limited (reflection config) |
| Use case | Long-running services | Serverless, CLI |

**Java 21:** jaotc видалений (JEP 410), AOT тільки через GraalVM

---

## 🔹 TRADE-OFFS & SENIOR VIEW

**G1 vs ZGC вибір:**
- G1 — якщо можете толерувати 200ms pauses і хочете стабільну throughput
- ZGC — якщо SLA вимагає <10ms, але готові до ~15% throughput penalty

**Tiered Compilation trade-off:**
- `-XX:-TieredCompilation` (тільки C2) — для long-running, коли warmup не критичний
- Tiered — баланс між startup і peak

**Metaspace leaks:**
- Кожен classloader має свій chunk в Metaspace
- Якщо classloader не GC'd — його класи теж залишаються
- Типовий leak: frameworks що створюють classloaders динамічно

**Code Cache overflow:**
- Коли Code Cache повний — JIT зупиняється
- Симптом: performance degradation після тривалої роботи
- Monitor: `jcmd <pid> Compiler.codecache`

---

## 🔹 INTERVIEW FOCUS

**Типові питання:**
- "Опишіть процес завантаження класу" — всі етапи
- "Як працює Tiered Compilation?"
- "Порівняйте G1 і ZGC"
- "Що відбувається при виклику `java MyApp`?"
- "Як JIT вирішує що компілювати?"

**Follow-up:**
- "Що таке deoptimization? Коли відбувається?"
- "Як escape analysis допомагає performance?"
- "Чому ZGC має низькі паузи?"

**Де помиляються:**
- Не знають про Tiered Compilation
- Плутають Metaspace і Heap
- Не розуміють різницю між class loading і initialization

**Пастки:**
- "FileChannel завжди неблокуючий?" — НІ, файловий I/O блокуючий
- "Чи може JIT зробити код повільнішим?" — так, при невдалих спекуляціях

---

## 🔹 AGENT NOTES

> 🧠 **Додано агентом:** Стаття дуже повна, але варто знати:
> - **Safepoints:** точки в коді де JVM може зупинити потік (виклики методів, backward branches, allocation)
> - **Biased Locking:** видалено в Java 15 (JEP 374) — overhead не виправдовував
> - **Virtual Threads (Java 21):** mount/unmount на carrier threads, не впливають на GC roots напряму
> - **JFR (Java Flight Recorder):** <1% overhead, production profiling — обов'язково знати для troubleshooting
