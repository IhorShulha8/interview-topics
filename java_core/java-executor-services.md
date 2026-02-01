# ExecutorService в Java

## METADATA
- **Topic:** Thread pools, ExecutorService реалізації, task scheduling
- **Material Type:** Java Core / Concurrency
- **Tags:** `#java #concurrency #executor #threadpool #forkjoin #scheduling`
- **Interview Relevance:** High

---

## ОСНОВНИЙ КОНСПЕКТ

### ExecutorService — базова абстракція

```java
ExecutorService executor = Executors.newFixedThreadPool(4);
executor.submit(() -> doWork());    // Runnable
Future<Result> future = executor.submit(() -> compute());  // Callable
executor.shutdown();                 // graceful
executor.shutdownNow();             // interrupt all
```

### Реалізації ExecutorService

| Тип | Створення | Характеристика |
|-----|-----------|----------------|
| **Fixed** | `newFixedThreadPool(n)` | n потоків, unbounded queue |
| **Cached** | `newCachedThreadPool()` | 0→∞ потоків, 60s keepalive |
| **Single** | `newSingleThreadExecutor()` | 1 потік, guaranteed ordering |
| **Scheduled** | `newScheduledThreadPool(n)` | Delayed/periodic tasks |
| **ForkJoin** | `new ForkJoinPool()` | Work-stealing, divide-conquer |

---

### ThreadPoolExecutor — під капотом

```java
ThreadPoolExecutor(
    int corePoolSize,      // мінімум потоків
    int maximumPoolSize,   // максимум потоків
    long keepAliveTime,    // час життя idle потоків
    TimeUnit unit,
    BlockingQueue<Runnable> workQueue,
    ThreadFactory threadFactory,
    RejectedExecutionHandler handler
)
```

**Логіка роботи:**
```
Task submitted
    │
    ▼
┌─────────────────────────┐
│ threads < corePoolSize? │──YES──► Create new thread
└───────────┬─────────────┘
            │NO
            ▼
┌─────────────────────────┐
│ queue has space?        │──YES──► Add to queue
└───────────┬─────────────┘
            │NO
            ▼
┌─────────────────────────┐
│ threads < maxPoolSize?  │──YES──► Create new thread
└───────────┬─────────────┘
            │NO
            ▼
     RejectedExecutionHandler
```

**Rejection policies:**
- `AbortPolicy` — throw RejectedExecutionException (default)
- `CallerRunsPolicy` — execute in caller thread (backpressure)
- `DiscardPolicy` — silently drop
- `DiscardOldestPolicy` — drop oldest, retry

---

### ScheduledThreadPoolExecutor

```java
ScheduledExecutorService scheduler = Executors.newScheduledThreadPool(2);

// One-time delayed
scheduler.schedule(() -> task(), 5, TimeUnit.SECONDS);

// Fixed rate (period from START of each execution)
scheduler.scheduleAtFixedRate(() -> task(), 0, 10, TimeUnit.SECONDS);

// Fixed delay (period from END of each execution)
scheduler.scheduleWithFixedDelay(() -> task(), 0, 10, TimeUnit.SECONDS);
```

**scheduleAtFixedRate vs scheduleWithFixedDelay:**

```
scheduleAtFixedRate (period=10s, task takes 3s):
|--3s--|-------7s-------|--3s--|-------7s-------|
  task      wait          task      wait

scheduleWithFixedDelay (delay=10s, task takes 3s):
|--3s--|--------10s--------|--3s--|--------10s--------|
  task       wait            task       wait
```

**Важливо:** якщо task кидає exception — наступні execution скасовуються

---

### ForkJoinPool

**Концепція:** divide-and-conquer + work-stealing

```java
class FactorialTask extends RecursiveTask<BigInteger> {
    private final int n;
    
    @Override
    protected BigInteger compute() {
        if (n <= 1) return BigInteger.ONE;
        
        FactorialTask subtask = new FactorialTask(n - 1);
        subtask.fork();  // async execution
        
        return BigInteger.valueOf(n).multiply(subtask.join());  // wait
    }
}

ForkJoinPool pool = ForkJoinPool.commonPool();
BigInteger result = pool.invoke(new FactorialTask(10));
```

**Work-stealing:**
```
Thread 1 queue: [T1, T2, T3, ...]  ← own tasks (LIFO)
Thread 2 queue: []                  → steal from Thread 1 (FIFO)
```

**RecursiveTask vs RecursiveAction:**
- `RecursiveTask<V>` — returns result
- `RecursiveAction` — no return value

**Common pool:**
- `ForkJoinPool.commonPool()` — shared instance
- Parallelism = Runtime.availableProcessors() - 1
- Використовується `parallel()` streams

---

### CachedThreadPool — коли використовувати

**Плюси:**
- Автоматичне масштабування
- Reuse idle threads

**Мінуси:**
- Unbounded thread creation → можливий OOM
- Немає backpressure

**Підходить для:**
- Short-lived async tasks
- I/O-bound operations з непередбачуваним навантаженням

**НЕ підходить для:**
- CPU-bound tasks
- Контрольоване навантаження

---

### Lifecycle management

```java
try (ExecutorService executor = Executors.newFixedThreadPool(4)) {
    // Java 19+ AutoCloseable
} // calls shutdown() + awaitTermination()

// Pre-Java 19
executor.shutdown();  // no new tasks, finish existing
try {
    if (!executor.awaitTermination(60, TimeUnit.SECONDS)) {
        executor.shutdownNow();  // interrupt all
    }
} catch (InterruptedException e) {
    executor.shutdownNow();
    Thread.currentThread().interrupt();
}
```

---

## 🔹 TRADE-OFFS & SENIOR VIEW

**Fixed vs Cached:**
| Сценарій | Вибір |
|----------|-------|
| CPU-bound, known parallelism | Fixed (= CPU cores) |
| I/O-bound, variable load | Cached або bounded pool |
| Strict resource control | Fixed з bounded queue |

**Queue type matters:**
- `LinkedBlockingQueue` (unbounded) — може накопичувати tasks → OOM
- `ArrayBlockingQueue(n)` — bounded, backpressure через rejection
- `SynchronousQueue` — no buffering, direct handoff

**Common pool pitfalls:**
- Blocking operations в `parallel()` stream блокують common pool
- Весь JVM використовує один common pool
- **Рішення:** custom ForkJoinPool для blocking operations

**Virtual Threads (Java 21):**
```java
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    executor.submit(() -> blockingIO());  // millions of tasks OK
}
```
Virtual threads змінюють парадигму — thread-per-task знову можливий

---

## 🔹 INTERVIEW FOCUS

**Типові питання:**
- "Як працює ThreadPoolExecutor?" — core/max size, queue, rejection
- "В чому різниця Fixed vs Cached?"
- "Як правильно shutdown executor?"
- "Що таке work-stealing у ForkJoinPool?"

**Follow-up:**
- "Яку queue обрати для ThreadPoolExecutor?"
- "Як би реалізували rate-limited executor?"
- "Коли CallerRunsPolicy корисна?"

**Де помиляються:**
- Не знають про rejection policies
- Забувають про shutdown
- Використовують Cached для CPU-bound tasks

**Задача на дошці:**
```java
// Process list of URLs with max 10 concurrent connections
// with timeout 30s per request
```

---

## 🔹 AGENT NOTES

> 🧠 **Додано агентом:**
> - **ThreadFactory:** завжди використовуйте named threads для debugging
>   ```java
>   ThreadFactory factory = r -> {
>       Thread t = new Thread(r);
>       t.setName("worker-" + counter.incrementAndGet());
>       t.setDaemon(true);
>       return t;
>   };
>   ```
> - **Monitoring:** `ThreadPoolExecutor` має методи `getActiveCount()`, `getCompletedTaskCount()`, `getQueue().size()`
> - **Pre-start:** `executor.prestartAllCoreThreads()` — запустити всі core threads одразу
> - **Allow core timeout:** `executor.allowCoreThreadTimeOut(true)` — core threads теж можуть завершитись
> - **CompletableFuture:** використовує ForkJoinPool.commonPool() за замовчуванням для async operations
