# Spring WebFlux: Reactive Web Framework

## Metadata
- **Source:** proselyte.net/spring-webflux-for-devs
- **Topic:** Spring WebFlux, Reactive Programming, Project Reactor
- **Relevance:** High-load systems, microservices, real-time applications

---

## Technical Summary

### Проблема blocking model
Spring MVC використовує модель "один запит — один thread". При I/O операціях (DB, external API) thread простоює заблокованим. Tomcat default pool = 200 threads. При high concurrency — черги, timeouts, thread exhaustion.

**Ключові проблеми:**
- Idle threads під час I/O wait
- Висока memory consumption (кожен thread ~1MB stack)
- Context switching overhead
- Обмежена scalability (pool конечний)

### WebFlux Architecture

**Event Loop Model (Netty):**
- ~4-8 threads обслуговують тисячі connections
- Non-blocking I/O через NIO
- Callback-based processing

**Reactive Types:**
```java
Mono<T>  // 0..1 element (аналог Optional/Future)
Flux<T>  // 0..N elements (аналог Stream)
```

**Ключова різниця:** потоки не чекають даних — дані чекають потоків.

### Reactive Streams Specification

**4 основні інтерфейси:**
- `Publisher<T>` — джерело даних (Mono/Flux implement)
- `Subscriber<T>` — споживач даних
- `Subscription` — зв'язок між ними, request(n)
- `Processor<T,R>` — проміжний обробник

**Backpressure:** Consumer контролює швидкість через `request(n)`. Producer не може надіслати більше, ніж запрошено.

### Project Reactor Operators

```java
// Transformation
.map(s -> s.toUpperCase())           // sync transform
.flatMap(s -> asyncCall(s))          // async transform, merges results

// Combination
Mono.zip(mono1, mono2, combiner)     // parallel execution + combine
Flux.merge(flux1, flux2)             // merge streams

// Error handling
.onErrorResume(e -> fallbackMono())  // alternative on error
.onErrorReturn(defaultValue)         // default value
.retry(3)                            // retry N times
.timeout(Duration.ofSeconds(5))      // timeout with exception

// Side effects
.doOnNext(item -> log(item))         // logging
.doOnError(e -> logError(e))         // error logging
```

### Cold vs Hot Publishers

**Cold (default):**
- Починає emit тільки при subscribe
- Кожен subscriber отримує дані з початку
- Приклад: `Flux.fromIterable(list)`

**Hot:**
- Генерує дані незалежно від subscriptions
- Новий subscriber отримує тільки поточні/майбутні
- Приклад: WebSocket, SSE, `Flux.interval()`

### Schedulers

```java
Schedulers.immediate()        // поточний thread
Schedulers.single()           // один reusable thread
Schedulers.parallel()         // CPU-bound tasks (cores count)
Schedulers.boundedElastic()   // blocking I/O fallback

// Переключення контексту
.publishOn(Schedulers.boundedElastic())  // downstream operations
.subscribeOn(Schedulers.boundedElastic()) // subscription context
```

**Правило:** НІКОЛИ не блокуй event loop thread!

### WebClient (Reactive HTTP Client)

```java
WebClient client = WebClient.create("https://api.example.com");

Mono<User> user = client.get()
    .uri("/users/{id}", userId)
    .retrieve()
    .bodyToMono(User.class);

// Parallel requests
Flux.fromIterable(urls)
    .flatMap(url -> client.get().uri(url).retrieve().bodyToMono(String.class))
    .collectList();  // Mono<List<String>>
```

### Controller Examples

```java
@RestController
@RequestMapping("/users")
public class UserController {
    
    @GetMapping("/{id}")
    public Mono<User> getById(@PathVariable String id) {
        return userService.findById(id);  // returns Mono directly
    }
    
    @GetMapping
    public Flux<User> getAll() {
        return userService.findAll();  // streaming response
    }
}
```

### Testing

```java
// StepVerifier for Mono/Flux
StepVerifier.create(mono)
    .expectNext("expected")
    .expectComplete()
    .verify();

// WebTestClient for controllers
webTestClient.get().uri("/users/1")
    .exchange()
    .expectStatus().isOk()
    .expectBody(User.class);
```

---

## Trade-offs Analysis

| Aspect | WebFlux | MVC + Virtual Threads |
|--------|---------|----------------------|
| **Code complexity** | High (operators, reactive thinking) | Low (imperative) |
| **Debugging** | Hard (async stack traces) | Easy (sequential) |
| **Library support** | Limited (needs R2DBC, reactive drivers) | Full (JDBC, JPA, all) |
| **Learning curve** | Steep | Minimal |
| **Scalability** | Excellent for I/O-bound | Excellent with Loom |
| **Streaming/SSE** | Native support | Manual implementation |
| **Backpressure** | Built-in | Manual |
| **Memory** | Lower per connection | Higher (virtual thread stack) |

### WebFlux доцільний коли:
- Real-time streaming (WebSocket, SSE)
- Мільйони одночасних connections (IoT, trading)
- Event-driven architecture (Kafka, RabbitMQ integration)
- Вже є reactive stack (R2DBC, reactive MongoDB)
- Gateway/proxy services

### WebFlux НЕ потрібен коли:
- Typical CRUD REST API
- CPU-bound tasks (вони блокують event loop!)
- Команда без reactive досвіду
- Blocking-only бібліотеки (JPA/Hibernate)
- Existing MVC codebase

---

## Interview Focus

### Поширені питання:

**Q: Різниця між Mono і Flux?**
A: Mono — 0 або 1 елемент (single result). Flux — 0..N елементів (stream). Обидва lazy — нічого не виконується до subscribe.

**Q: Що таке backpressure?**
A: Механізм контролю швидкості потоку. Subscriber запитує N елементів через request(n), Publisher не може надіслати більше. Запобігає OOM при швидкому producer / повільному consumer.

**Q: Чому не можна викликати .block() у WebFlux контролері?**
A: Block заблокує event loop thread, який обслуговує тисячі connections. Це знищить scalability — один blocked thread зупиняє обробку всіх запитів на ньому.

**Q: Cold vs Hot publisher?**
A: Cold — запускається при кожному subscribe з початку. Hot — генерує незалежно, subscriber отримує тільки нові дані. HTTP request = cold, WebSocket = hot.

**Q: Як обробляти blocking код у WebFlux?**
A: `.subscribeOn(Schedulers.boundedElastic())` — виносить blocking операцію на окремий thread pool. Але краще — використовувати reactive драйвери.

**Q: Virtual Threads vs WebFlux?**
A: Virtual Threads (Java 21) дозволяють писати blocking код з scalability reactive. Для 80-90% задач MVC + Virtual Threads достатньо. WebFlux залишається для streaming, backpressure, екстремальної concurrency.

**Q: Коли вибрати WebFlux?**
A: Real-time (SSE, WebSocket), мільйони connections, event-driven systems, повністю reactive stack. НЕ для типового REST API — overhead не виправданий.

---

## Agent Notes

> **Interview tip:** WebFlux часто питають для senior позицій. Важливо розуміти не тільки API, а й WHY — проблему thread-per-request, event loop model, backpressure. Порівняння з Virtual Threads показує сучасне розуміння.

> **Практична порада:** Якщо на співбесіді питають "як би ви реалізували...", починайте з MVC + Virtual Threads як baseline, і переходьте до WebFlux тільки якщо є конкретна потреба (streaming, backpressure).

> **Типова помилка:** Вибір WebFlux "бо модно" без розуміння trade-offs. Interviewer чекає обґрунтування рішення.
