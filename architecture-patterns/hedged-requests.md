# Hedged Requests — Боротьба з Tail Latency

## Metadata
- **Джерело:** proselyte.net/hedged-requests
- **Тема:** Distributed Systems, Latency Optimization, Performance
- **Дата:** July 2025
- **Рівень:** Middle/Senior

---

## Проблема: Tail Latency

```
Latency Distribution:
            ┌─────────────────────────────────────────┐
            │          ▲                              │
Requests    │         ███                             │
            │        █████                            │
            │       ███████                           │
            │      █████████         ← Long tail      │
            │     ███████████████████████████         │
            └─────────────────────────────────────────┘
                 p50  p95  p99  p99.9
                 
p50 = 10ms, p99 = 100ms, p99.9 = 1800ms 😱
```

**Причини tail latency:**
- Garbage Collection pause
- Network packet loss/retransmit
- Disk I/O spike
- CPU contention
- Cold cache

**Ефект fan-out:**
```
20 сервісів × p99 = 1s кожен
→ 18.2% шанс що запит займе > 1s
```

---

## Що таке Hedged Requests?

**Hedged Requests** — відправка паралельних запитів до різних реплік, використання першої відповіді.

```
┌────────────────────────────────────────────────────────┐
│ t=0ms      ──→ Request to Replica 1                    │
│ t=10ms     ──→ Request to Replica 2 (hedge)            │
│ t=15ms     ←── Response from Replica 2 ✅              │
│ t=?        ←── Response from Replica 1 (ignored/cancel)│
└────────────────────────────────────────────────────────┘
```

### Google BigTable Results

```
Без hedging:     p99.9 = 1,800 ms
З hedging (10ms): p99.9 = 74 ms  ← 24x покращення!
Overhead:        +2% requests
```

---

## Як це працює?

```
           ┌────────────────┐
           │    Client      │
           └────────┬───────┘
                    │
        ┌───────────┼───────────┐
        │           │           │
        ▼           ▼           ▼
   ┌────────┐  ┌────────┐  ┌────────┐
   │Replica1│  │Replica2│  │Replica3│
   │ (slow) │  │ (fast) │  │        │
   └────────┘  └────────┘  └────────┘
        │           │
        │     ✅ First!
        ▼           │
    [cancel]        │
                    ▼
              Return to client
```

**Алгоритм:**
1. Відправити запит на Replica 1
2. Якщо немає відповіді через `hedgingDelay` → запит на Replica 2
3. Отримати першу відповідь → cancel інші
4. Повернути результат клієнту

---

## Реалізація: Java CompletableFuture

```java
@Service
public class HedgedRequestService {
    
    private final ExecutorService executor = Executors.newFixedThreadPool(4);
    private final RestTemplate restTemplate = new RestTemplate();
    private final List<String> replicas = List.of(
        "http://service1.internal/api/",
        "http://service2.internal/api/"
    );

    public String fetchWithHedging(String endpoint) throws Exception {
        // Запускаємо паралельно до всіх реплік
        List<CompletableFuture<String>> futures = replicas.stream()
            .map(url -> CompletableFuture.supplyAsync(() -> {
                try {
                    return restTemplate.getForObject(url + endpoint, String.class);
                } catch (Exception e) {
                    return null;
                }
            }, executor))
            .toList();
        
        // Чекаємо на першу успішну відповідь
        CompletableFuture<Object> first = CompletableFuture.anyOf(
            futures.toArray(new CompletableFuture[0])
        );
        
        String result = (String) first.get(2, TimeUnit.SECONDS);
        
        // Cancel інші запити
        futures.forEach(f -> f.cancel(true));
        
        return result;
    }
}
```

### З затримкою (delayed hedging)

```java
public String fetchWithDelayedHedging(String endpoint) throws Exception {
    CompletableFuture<String> primary = CompletableFuture.supplyAsync(
        () -> restTemplate.getForObject(replicas.get(0) + endpoint, String.class),
        executor
    );
    
    // Якщо primary не відповів за 100ms → запускаємо hedge
    CompletableFuture<String> hedged = primary
        .orTimeout(100, TimeUnit.MILLISECONDS)
        .exceptionally(ex -> {
            // Timeout → запускаємо другий запит
            return restTemplate.getForObject(replicas.get(1) + endpoint, String.class);
        });
    
    return hedged.get(2, TimeUnit.SECONDS);
}
```

---

## Реалізація: Spring WebFlux

```java
@Component
public class HedgedWebClient {
    
    private final WebClient webClient = WebClient.create();
    private final List<String> replicas = List.of(
        "http://service1.internal/",
        "http://service2.internal/"
    );

    public Mono<Response> fetchWithHedging(String path) {
        List<Mono<Response>> calls = replicas.stream()
            .map(url -> webClient.get()
                .uri(url + path)
                .retrieve()
                .bodyToMono(Response.class)
                .timeout(Duration.ofMillis(500))
                .onErrorResume(e -> Mono.empty())
            )
            .toList();
        
        // Перша успішна відповідь
        return Mono.firstWithValue(calls);
    }
    
    // З затримкою
    public Mono<Response> fetchWithDelayedHedging(String path) {
        Mono<Response> primary = webClient.get()
            .uri(replicas.get(0) + path)
            .retrieve()
            .bodyToMono(Response.class);
        
        Mono<Response> hedged = webClient.get()
            .uri(replicas.get(1) + path)
            .retrieve()
            .bodyToMono(Response.class)
            .delaySubscription(Duration.ofMillis(100)); // Затримка 100ms
        
        return Mono.firstWithValue(primary, hedged)
            .timeout(Duration.ofSeconds(2));
    }
}
```

---

## gRPC Hedging Configuration

```json
{
  "methodConfig": [{
    "name": [{"service": "payment.PaymentService"}],
    "hedgingPolicy": {
      "maxAttempts": 3,
      "hedgingDelay": "100ms",
      "nonFatalStatusCodes": [
        "UNAVAILABLE",
        "RESOURCE_EXHAUSTED"
      ]
    }
  }],
  "retryThrottling": {
    "maxTokens": 10,
    "tokenRatio": 0.1
  }
}
```

**Параметри:**
| Параметр | Опис |
|----------|------|
| `maxAttempts` | Макс. паралельних запитів (≤5) |
| `hedgingDelay` | Затримка перед наступним запитом |
| `nonFatalStatusCodes` | Коди при яких продовжувати |

---

## Порівняння стратегій

| Стратегія | Latency | Reliability | Load Overhead |
|-----------|---------|-------------|---------------|
| **Timeout only** | Середня | Низька | Низький |
| **Retry** | Висока | Висока | Середній |
| **Hedged Requests** | **Найнижча** | Висока | **Високий** |

### Коли використовувати?

```
Hedging:
✅ Read operations (idempotent)
✅ Multiple replicas available
✅ Tail latency is the problem
✅ Low additional load is acceptable

❌ Write operations (non-idempotent)
❌ Single backend
❌ System already overloaded
❌ All replicas share same bottleneck (DB)
```

---

## Параметри налаштування

### Hedging Delay

```
                p50    p95    p99
                 │      │      │
                 ▼      ▼      ▼
Latency:     ████████████████████████
                      ↑
               hedgingDelay ≈ p95

Занадто короткий: +100% load
Занадто довгий: не допоможе tail latency
```

**Рекомендація:** `hedgingDelay ≈ p95 latency`

### Max Attempts

```
Attempts | Load Overhead | Benefit
---------|---------------|--------
    2    |    +5-10%     | Significant
    3    |    +15-20%    | Marginal
    4+   |    +30%+      | Diminishing
```

**Рекомендація:** Почніть з 2, рідко потрібно більше 3.

---

## Best Practices

### ✅ Рекомендації

| Практика | Опис |
|----------|------|
| **Idempotent only** | Тільки для операцій читання |
| **Cancel unused** | Скасовувати непотрібні запити |
| **Add jitter** | Рандомізувати delay |
| **Monitor overhead** | Метрики додаткового навантаження |
| **Dynamic disable** | Вимикати при перевантаженні |
| **Tag requests** | Позначати hedge запити |

### ❌ Антипатерни

| Антипатерн | Проблема |
|------------|----------|
| **Hedge writes** | Дублювання даних |
| **Too short delay** | Подвоєння навантаження |
| **No cancellation** | Марне споживання ресурсів |
| **Same backend** | Не допоможе якщо bottleneck один |
| **Always on** | Навантаження при пікових load |

---

## Моніторинг

### Метрики для відстеження

```java
// Micrometer metrics
@Timed(value = "hedged.request", percentiles = {0.5, 0.95, 0.99})
public Response fetchWithHedging(String id) { ... }

// Custom counters
Counter hedgedRequests = meterRegistry.counter("hedged.requests.total");
Counter cancelledRequests = meterRegistry.counter("hedged.requests.cancelled");
Counter primaryWins = meterRegistry.counter("hedged.primary.wins");
Counter hedgeWins = meterRegistry.counter("hedged.hedge.wins");
```

### Dashboard Queries (Prometheus)

```promql
# Overhead від hedging
sum(rate(hedged_requests_total[5m])) / sum(rate(primary_requests_total[5m]))

# Ефективність hedging
sum(rate(hedged_hedge_wins[5m])) / sum(rate(hedged_requests_total[5m]))

# Latency improvement
histogram_quantile(0.99, rate(request_duration_bucket{hedged="true"}[5m]))
vs
histogram_quantile(0.99, rate(request_duration_bucket{hedged="false"}[5m]))
```

---

## Альтернативи та комбінації

### Tied Requests

```
Відправити запит на 2 реплики одночасно,
перша що почне обробку — продовжує,
друга — скасовує.

Різниця: обидві реплики "знають" про конкуренцію.
```

### Adaptive Hedging

```java
// Динамічний delay на основі поточного p95
Duration hedgingDelay = latencyTracker.getPercentile(0.95);

// Вимкнути hedging при високому load
if (systemLoad > 0.8) {
    return primaryRequest();
}
```

### Circuit Breaker + Hedging

```java
@CircuitBreaker(name = "backend")
@TimeLimiter(name = "backend")
public Mono<Response> fetch(String id) {
    return fetchWithHedging(id);
}
```

---

## Interview Focus 🎯

### Часті питання

1. **Що таке Hedged Requests?**
   - Паралельні запити до реплік
   - Використання першої відповіді
   - Боротьба з tail latency

2. **Коли використовувати?**
   - Read-only операції
   - Є кілька реплік
   - Tail latency — проблема

3. **Як вибрати hedging delay?**
   - Приблизно p95 latency
   - Занадто короткий = подвоєння load
   - Занадто довгий = не допоможе

4. **Hedging vs Retry?**
   - Retry: після помилки, послідовно
   - Hedging: паралельно, превентивно

5. **Які ризики?**
   - Збільшення навантаження
   - Non-idempotent operations
   - Thundering herd при короткому delay

---

## Agent Notes 🤖

### Критичні концепції

1. **Tail latency** — p99.9 може бути в 100x більше за median
2. **Hedging = превентивний retry** — не чекати помилки
3. **Cancel is important** — інакше просто подвоєння load
4. **Idempotent only** — не хеджувати writes
5. **Delay ≈ p95** — оптимальний баланс

### Зв'язок з іншими темами

- **gRPC** — вбудована підтримка hedging
- **Load Balancing** — вибір реплік
- **Circuit Breaker** — захист від cascade failure
- **Distributed Tracing** — візуалізація parallel requests
- **SLO/SLA** — tail latency targets
- **Reactive** — WebFlux для async hedging
