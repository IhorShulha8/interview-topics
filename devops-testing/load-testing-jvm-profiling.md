# Load Testing та JVM Profiling

## Metadata
- **Джерело:** proselyte.net/load-testing-and-jvm-profiling
- **Тема:** Performance Testing, JVM, Spring Boot, DevOps
- **Дата:** September 2025
- **Рівень:** Middle/Senior

---

## Основи нагрузочного тестування

**Нагрузочне тестування** — імітація різних рівнів активності користувачів для оцінки продуктивності під навантаженням.

### Види тестів

| Тип | Мета | Сценарій |
|-----|------|----------|
| **Load Testing** | Перевірка при очікуваному навантаженні | Поступове зростання до N users |
| **Spike Testing** | Різкий стрибок запитів | 0 → 1000 users за секунди |
| **Soak Testing** | Тривале навантаження | 8+ годин під стабільним load |
| **Stress Testing** | Навантаження вище очікуваного | Пошук точки відмови |
| **Ramp-Up Testing** | Поступове нарощування | 10 → 50 → 100 → 200 users |

---

## Ключові метрики продуктивності

### Throughput & Latency

| Метрика | Опис | Цільові значення |
|---------|------|------------------|
| **RPS (Requests/sec)** | Пропускна здатність | Залежить від SLA |
| **Avg Response Time** | Середній час відповіді | < 200ms для API |
| **p50 (median)** | 50% запитів швидше за | Baseline |
| **p95** | 95% запитів швидше за | SLA зазвичай тут |
| **p99** | 99% запитів швидше за | Tail latency |
| **Error Rate** | % невдалих запитів | < 0.1% |

### JVM & System Metrics

| Метрика | Опис | Red flags |
|---------|------|-----------|
| **CPU Usage** | Використання процесора | > 80% sustained |
| **Heap Memory** | Пам'ять JVM heap | Постійний ріст (leak) |
| **GC Pause Time** | Паузи garbage collector | > 500ms |
| **GC Overhead** | % часу на GC | > 5% |
| **Thread Count** | Кількість потоків | Безконтрольний ріст |
| **DB Connection Pool** | Використання пулу з'єднань | = max size |

---

## Інструменти для Load Testing

### Apache JMeter

**Найпоширеніший** open-source інструмент.

**Переваги:**
- GUI для створення сценаріїв
- Підтримка HTTP, JDBC, SOAP, JMS
- Багаті можливості аналізу
- Плагіни та розширення

**Базова структура Test Plan:**
```
Test Plan
├── Thread Group (users: 100, ramp-up: 10s, loops: 1)
│   ├── HTTP Request Sampler (/api/items)
│   ├── HTTP Header Manager (Authorization)
│   └── Response Assertion (status=200)
└── Listeners
    ├── Summary Report
    └── Graph Results
```

**Запуск з командного рядка:**
```bash
jmeter -n -t test_plan.jmx -l results.jtl -e -o ./report
```

| Параметр | Опис |
|----------|------|
| `-n` | Non-GUI режим (точніші результати) |
| `-t` | Шлях до test plan |
| `-l` | Файл для результатів (JTL) |
| `-e -o` | Генерація HTML звіту |

### Gatling

**Високопродуктивний** інструмент на Scala.

```scala
class BasicSimulation extends Simulation {
  val httpProtocol = http.baseUrl("http://localhost:8080")
  
  val scn = scenario("Load Test")
    .exec(http("Get Items")
      .get("/api/items")
      .check(status.is(200)))
  
  setUp(
    scn.inject(
      rampUsers(100).during(10.seconds),
      constantUsersPerSec(50).during(5.minutes)
    )
  ).protocols(httpProtocol)
}
```

### Інші інструменти

| Інструмент | Мова | Особливості |
|------------|------|-------------|
| **Locust** | Python | Простий DSL, distributed |
| **k6** | JavaScript | Modern, cloud-native |
| **Apache Benchmark (ab)** | C | Простий, швидкий для базових тестів |
| **wrk** | C | Lightweight, high throughput |

---

## Моніторинг під час тесту

### Spring Boot Actuator + Micrometer

```yaml
# application.yml
management:
  endpoints:
    web:
      exposure:
        include: health,metrics,prometheus
  metrics:
    export:
      prometheus:
        enabled: true
    distribution:
      percentiles-histogram:
        http.server.requests: true
      percentiles:
        http.server.requests: 0.5,0.95,0.99
      sla:
        http.server.requests: 100ms,500ms,1s
```

**Ключові ендпоінти:**
- `/actuator/metrics` — всі метрики
- `/actuator/prometheus` — формат для Prometheus
- `/actuator/health` — стан здоров'я

### Prometheus + Grafana Stack

```yaml
# docker-compose.yml
services:
  prometheus:
    image: prom/prometheus
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
    ports:
      - "9090:9090"
      
  grafana:
    image: grafana/grafana
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
```

**PromQL приклади:**
```promql
# RPS
rate(http_server_requests_seconds_count[1m])

# p95 response time
histogram_quantile(0.95, 
  sum(rate(http_server_requests_seconds_bucket[5m])) by (le))

# Error rate
sum(rate(http_server_requests_seconds_count{status=~"5.."}[1m])) /
sum(rate(http_server_requests_seconds_count[1m]))
```

---

## Профілювання JVM

### Два підходи

| Підхід | Опис | Overhead | Використання |
|--------|------|----------|--------------|
| **Instrumentation** | Впровадження коду в методи | Високий | Точні виміри |
| **Sampling** | Періодичний опит стеків | Низький | CPU hot spots |

### Java Flight Recorder (JFR)

**Вбудований** в JVM профілювальник з мінімальним overhead (~1-2%).

**Запуск з JVM опціями:**
```bash
java -XX:+FlightRecorder \
     -XX:StartFlightRecording=filename=app.jfr,dumponexit=true,settings=profile \
     -jar app.jar
```

**Керування через jcmd:**
```bash
# Почати запис
jcmd <pid> JFR.start name=LoadTest duration=300s filename=test.jfr

# Зупинити запис
jcmd <pid> JFR.stop name=LoadTest

# Dump поточних даних
jcmd <pid> JFR.dump name=LoadTest filename=dump.jfr
```

**Аналіз:** JDK Mission Control (JMC) або Liberica Mission Control

**Що показує JFR:**
- Hot Methods — топ методів по CPU
- Memory — ріст/спади heap
- GC Events — паузи, типи збірок
- Thread States — блокування, очікування
- I/O Events — файлові та мережеві операції

### VisualVM

**Безкоштовний** GUI профілювальник.

**Можливості:**
- Real-time графіки CPU, Memory, GC
- Thread dump та аналіз
- Heap dump та аналіз об'єктів
- CPU/Memory profiling (sampling/instrumentation)
- Плагіни (Visual GC, etc.)

**Використання:**
```bash
# Локально — автоматично бачить Java процеси
visualvm

# Віддалено — потрібен JMX
java -Dcom.sun.management.jmxremote \
     -Dcom.sun.management.jmxremote.port=9010 \
     -Dcom.sun.management.jmxremote.authenticate=false \
     -jar app.jar
```

### JProfiler (Commercial)

**Потужний** комерційний профілювальник.

**Ключові фічі:**
- CPU Profiler — call tree, hot spots
- Memory Profiler — allocations, leaks, heap walker
- Thread Profiler — deadlock detection, contention
- **JDBC Profiling** — SQL queries, N+1 detection
- **HTTP Profiling** — request tracing

---

## Аналіз JVM: На що звертати увагу

### Heap Memory & Garbage Collector

**Структура Heap (Generational GC):**
```
+------------------+------------------+------------------+
|     Young Gen    |                  |                  |
|  +-----+------+  |    Old Gen       |    Metaspace     |
|  | Eden| S0|S1|  |                  |                  |
+------------------+------------------+------------------+
```

**Вибір GC:**

| GC | Опис | Коли використовувати |
|----|------|---------------------|
| **G1GC** | Default з Java 9. Балансований | Більшість випадків |
| **ZGC** | Ultra-low pause (< 10ms) | Великий heap, low latency |
| **Shenandoah** | Low pause, concurrent | Similar to ZGC |
| **ParallelGC** | Throughput-oriented | Batch processing |

**JVM опції для G1:**
```bash
java -XX:+UseG1GC \
     -XX:MaxGCPauseMillis=200 \
     -XX:G1HeapRegionSize=16m \
     -Xms2g -Xmx2g \
     -jar app.jar
```

**JVM опції для ZGC:**
```bash
java -XX:+UseZGC \
     -XX:+ZGenerational \
     -Xms4g -Xmx4g \
     -jar app.jar
```

**Red flags у GC:**
- Full GC частіше ніж раз на хвилину
- GC pause > 500ms
- GC overhead > 5% CPU
- Heap постійно на max після GC (OOM скоро)

### Потоки та асинхронність

**Thread states:**
```
RUNNABLE    — виконується або готовий
BLOCKED     — чекає на monitor lock
WAITING     — чекає на notify/join
TIMED_WAIT  — чекає з timeout (sleep, wait)
```

**Проблеми:**
- **Thread starvation** — всі потоки зайняті
- **Deadlock** — взаємне блокування
- **Thread leak** — потоки створюються і не завершуються

**Thread dump:**
```bash
jstack <pid> > thread_dump.txt
```

**Що шукати в thread dump:**
```
"http-nio-8080-exec-42" BLOCKED on 0x000000076b3e8f80
   - waiting to lock <0x000000076b3e8f80> (a java.lang.Object)
   - locked <0x000000076b3e8f90> (a java.lang.Object)
```

### Database & External Services

**Типові проблеми:**
- **N+1 queries** — 1 + N запитів замість JOIN
- **Connection pool exhaustion** — всі з'єднання зайняті
- **Slow queries** — запити без індексів
- **External service latency** — повільні зовнішні API

**Hibernate SQL logging:**
```yaml
spring:
  jpa:
    show-sql: true
    properties:
      hibernate:
        format_sql: true
        generate_statistics: true
logging:
  level:
    org.hibernate.SQL: DEBUG
    org.hibernate.stat: DEBUG
```

**Connection pool monitoring:**
```yaml
spring:
  datasource:
    hikari:
      maximum-pool-size: 20
      minimum-idle: 5
      connection-timeout: 30000
      metrics-tracker-factory: prometheus
```

---

## Практичні поради

### Checklist перед Load Test

- [ ] Визначити SLA (p95 < 500ms, error rate < 0.1%)
- [ ] Підготувати тестове середовище (ізольоване)
- [ ] Налаштувати моніторинг (Actuator, Prometheus)
- [ ] Включити JFR або інший профілювальник
- [ ] Зробити warm-up (прогрів JIT)
- [ ] Встановити baseline з малим навантаженням

### Типові bottlenecks та рішення

| Проблема | Симптоми | Рішення |
|----------|----------|---------|
| **CPU bound** | CPU 100%, latency росте лінійно | Оптимізація коду, кешування |
| **Memory leak** | Heap росте, часті Full GC | Heap dump, знайти leak |
| **Thread starvation** | Потоки BLOCKED/WAITING | Збільшити pool, async |
| **DB bottleneck** | Slow queries, pool exhausted | Індекси, кешування, read replicas |
| **External API** | Timeout errors | Circuit breaker, async calls |

### Оптимізації для Spring Boot

**1. Connection Pool:**
```yaml
spring.datasource.hikari.maximum-pool-size: 20
```

**2. Caching:**
```java
@Cacheable(value = "items", key = "#id")
public Item getItem(Long id) { ... }
```

**3. Async processing:**
```java
@Async
public CompletableFuture<Result> processAsync() { ... }
```

**4. WebFlux для I/O-bound:**
```java
@GetMapping("/items")
public Flux<Item> getItems() {
    return itemRepository.findAll();
}
```

---

## Interview Focus 🎯

### Часті питання

1. **Які типи load testing ви знаєте?**
   - Load, Spike, Soak, Stress, Ramp-up

2. **Які метрики важливі при load testing?**
   - RPS, latency (p50/p95/p99), error rate, CPU, memory, GC

3. **Як профілювати Java додаток в production?**
   - JFR (низький overhead), Actuator metrics

4. **Різниця між G1 і ZGC?**
   - G1: balanced, default; ZGC: ultra-low pause (< 10ms)

5. **Як знайти memory leak?**
   - Heap dump → аналіз в VisualVM/MAT → знайти retained objects

6. **Що таке p99 latency?**
   - 99% запитів виконуються швидше за це значення

---

## Agent Notes 🤖

### Критичні моменти

1. **JFR** — найкращий вибір для production profiling (1-2% overhead)
2. **p95/p99** важливіші за average — показують реальний user experience
3. **GC tuning** — починати з G1, переходити на ZGC при потребі low latency
4. **Thread dump** — перший крок при "зависанні" додатку
5. **Connection pool** — часта причина bottleneck при високому навантаженні

### Зв'язок з іншими темами

- **Spring Boot Actuator** — метрики та health checks
- **Prometheus/Grafana** — візуалізація
- **JVM internals** — GC, memory model
- **Database optimization** — індекси, кешування
- **Microservices** — distributed tracing, circuit breakers
