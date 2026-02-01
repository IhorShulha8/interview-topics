# AOT Compilation — Ahead-of-Time компіляція

## METADATA
- **Topic:** AOT vs JIT компіляція, GraalVM Native Image
- **Material Type:** Java Core / JVM
- **Tags:** `#java #aot #jit #graalvm #native-image #compilation #performance`
- **Interview Relevance:** Medium

---

## ОСНОВНИЙ КОНСПЕКТ

### JIT vs AOT — базові концепції

| Аспект | JIT (Just-In-Time) | AOT (Ahead-Of-Time) |
|--------|---------------------|----------------------|
| **Коли** | Runtime | Build time |
| **Що** | Bytecode → Native | Source/Bytecode → Native |
| **Output** | Machine code в пам'яті | Executable file |
| **Startup** | Повільний (warmup) | Миттєвий |

### JIT Compilation (HotSpot)

```
.java → javac → .class (bytecode)
                    ↓
              JVM loads
                    ↓
         Interpreter executes
                    ↓
         Hot methods detected
                    ↓
         JIT compiles to native
                    ↓
         Optimized execution
```

**Характеристики JIT:**
- Профайлинг в runtime → адаптивні оптимізації
- Speculative optimizations (based on runtime data)
- Deoptimization якщо assumptions порушені

### AOT Compilation

```
.java → compiler → native executable
                        ↓
                   Run directly
```

**Характеристики AOT:**
- Немає bytecode interpretation
- Немає JIT warmup
- Всі оптимізації на етапі build

---

### GraalVM Native Image (сучасний AOT)

```bash
# Build native executable
native-image -jar myapp.jar

# Run
./myapp  # instant start
```

**Що відбувається:**
1. Static analysis всього коду
2. Closed-world assumption — всі класи відомі
3. Компіляція в native binary
4. SubstrateVM — мінімальний runtime

### Обмеження Native Image

| Feature | Підтримка |
|---------|-----------|
| Reflection | Потрібна конфігурація |
| Dynamic class loading | Обмежена |
| JNI | Потрібна конфігурація |
| Serialization | Потрібна конфігурація |
| Dynamic proxies | Потрібна конфігурація |

**reflect-config.json:**
```json
[
  {
    "name": "com.example.MyClass",
    "allDeclaredMethods": true,
    "allDeclaredFields": true
  }
]
```

---

### Порівняння Performance

| Метрика | JIT (HotSpot) | AOT (Native Image) |
|---------|---------------|---------------------|
| **Startup time** | Секунди | Мілісекунди |
| **Memory footprint** | Великий | Малий |
| **Peak performance** | Вищий | Нижчий |
| **Warmup needed** | Так | Ні |

**Графік performance over time:**
```
Performance
    ^
    |        JIT ─────────────────────
    |       /
    |      /
    |─────/  AOT ─────────────────────
    |    /
    └───────────────────────────────> Time
        startup    warmup    steady
```

---

### Use Cases

**AOT (Native Image) підходить:**
- Serverless functions (AWS Lambda, etc.)
- CLI utilities
- Microservices з частим scaling
- Embedded systems
- Containers з обмеженими ресурсами

**JIT (HotSpot) підходить:**
- Long-running services
- CPU-intensive applications
- Dynamic code (reflection-heavy frameworks)
- Max peak performance критична

---

### Java 21 Status

**Історія AOT в OpenJDK:**
- Java 9: `jaotc` tool (experimental, JEP 295)
- Java 17: AOT видалено (JEP 410)
- Java 21: AOT тільки через GraalVM

**Причина видалення:**
- Низька adoption
- Maintenance burden
- GraalVM — краща альтернатива

---

## 🔹 TRADE-OFFS & SENIOR VIEW

**GraalVM trade-offs:**
- Build time: хвилини замість секунд
- Binary size: може бути великим
- Debugging: складніше без JVM tooling

**Spring Native / Quarkus:**
- Frameworks з native image support
- Auto-configuration для reflection
- Trade-off: обмежені dynamic features

**Peak performance gap:**
- JIT може на 10-30% швидший at peak
- AOT не має runtime profiling
- Для batch jobs — JIT виграє

**Hybrid approach:**
- GraalVM CE/EE може використовувати JIT compiler
- Graal JIT as C2 replacement

---

## 🔹 INTERVIEW FOCUS

**Типові питання:**
- "Різниця між JIT і AOT?"
- "Переваги та недоліки Native Image?"
- "Коли використовувати AOT?"

**Follow-up:**
- "Чому AOT має нижчий peak performance?"
- "Як Spring підтримує Native Image?"
- "Що таке closed-world assumption?"

**Де помиляються:**
- Думають що AOT завжди швидший
- Не знають про reflection обмеження
- Плутають GraalVM і OpenJDK AOT

---

## 🔹 AGENT NOTES

> 🧠 **Додано агентом:** Стаття застаріла (2017), актуальна інформація:
> - **Project Leyden:** майбутнє AOT в OpenJDK
>   - Staged compilation
>   - Condensers for startup optimization
> - **CRaC (Coordinated Restore at Checkpoint):**
>   - Checkpoint running JVM
>   - Restore with instant warmup
>   - Alternative to AOT для startup
> - **GraalVM Native Image improvements:**
>   - Profile-Guided Optimization (PGO)
>   - G1 GC support
>   - Better reflection handling
> - **Micronaut, Quarkus** — frameworks optimized for AOT:
>   - Build-time DI
>   - Reflection-free operation
>   - Faster startup ніж Spring на JIT
