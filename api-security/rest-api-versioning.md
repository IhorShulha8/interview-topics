# REST API Versioning in Spring Boot

## Metadata
- **Джерело:** proselyte.net/rest-api-versioning
- **Тема:** API Design, Spring Boot, Backward Compatibility
- **Дата:** December 2025
- **Рівень:** Middle/Senior

---

## Ключові концепції

### Навіщо потрібне версіонування API?

**Breaking changes** — зміни, які ламають контракт:
- Зміна формату JSON response
- Перейменування/видалення полів
- Зміна URL endpoints
- Обов'язкові параметри, які раніше були опціональні

**Переваги версіонування:**
- Еволюція API без поломки існуючих клієнтів
- Незалежність клієнтів (mobile v1, web v2)
- Backward compatibility — нові версії обслуговують старі запити
- Forward compatibility — клієнти ігнорують нові поля
- Deprecation cycle — керований процес виводу старих версій

---

## Способи версіонування REST API

### 1. Path Versioning (URL)

```
/api/v1/items
/api/v2/items
```

**Spring Boot реалізація:**
```java
@RestController
@RequestMapping("/api/v1/items")
public class ItemsControllerV1 {
    @GetMapping
    public List<ItemDtoV1> listItems() { ... }
}

@RestController
@RequestMapping("/api/v2/items")
public class ItemsControllerV2 {
    @GetMapping
    public List<ItemDtoV2> listItems() { ... }
}
```

| Плюси | Мінуси |
|-------|--------|
| Простота і наглядність | Дублювання коду |
| Легко тестувати в браузері | "All or nothing" — версіонується весь API |
| Явна сегрегація версій | Важка міграція клієнтів |
| Зручно для API Gateway | Кеш дублюється для кожної версії |

**Коли використовувати:** Публічні API, максимальна ізоляція версій.

---

### 2. Query Parameter Versioning

```
GET /api/items?version=1
GET /api/items?version=2
```

**Spring Boot реалізація:**
```java
@RestController
@RequestMapping("/api")
public class ItemsController {
    
    @GetMapping(value = "/items", params = "version=1")
    public List<ItemDtoV1> getItemsV1() { ... }
    
    @GetMapping(value = "/items", params = "version=2")
    public List<ItemDtoV2> getItemsV2() { ... }
}
```

| Плюси | Мінуси |
|-------|--------|
| Чистий URL без версії | Неявність — потрібна документація |
| Default version при відсутності параметра | Не REST-стандартно |
| Легка реалізація | Проблеми з кешуванням |

**Коли використовувати:** Внутрішні/приватні API, експериментальний режим.

---

### 3. Header Versioning

#### 3.1 Custom Header (X-API-Version)

```http
GET /api/items HTTP/1.1
X-API-Version: 2
```

**Spring Boot реалізація:**
```java
@RestController
@RequestMapping("/api")
public class ItemsController {
    
    @GetMapping(value = "/items", headers = "X-API-Version=1")
    public List<ItemDtoV1> getItemsV1() { ... }
    
    @GetMapping(value = "/items", headers = "X-API-Version=2")
    public List<ItemDtoV2> getItemsV2() { ... }
}
```

#### 3.2 Content Negotiation (Accept Header)

```http
GET /api/items HTTP/1.1
Accept: application/vnd.myapp.v2+json
```

**Spring Boot реалізація:**
```java
@GetMapping(value = "/items", produces = "application/vnd.myapp.v1+json")
public List<ItemDtoV1> getItemsV1() { ... }

@GetMapping(value = "/items", produces = "application/vnd.myapp.v2+json")
public List<ItemDtoV2> getItemsV2() { ... }
```

| Плюси | Мінуси |
|-------|--------|
| Чистий URL | Складніше тестувати |
| HATEOAS-compliant (URI не змінюється) | Неочевидність для новачків |
| Вибіркове версіонування ресурсів | Content Negotiation потребує vendor MIME types |
| HTTP-кешування з Vary header | Потрібна хороша документація |

**Коли використовувати:** Мікросервіси, внутрішні API, де важливо зберегти URI.

---

## Архітектура реалізації в Spring Boot

### Структура контролерів

```
com.example.api/
├── v1/
│   ├── ItemsControllerV1.java
│   └── dto/ItemDtoV1.java
└── v2/
    ├── ItemsControllerV2.java
    └── dto/ItemDtoV2.java
```

### DTO для різних версій

```java
// V1: повертає birthDate
public class PersonDtoV1 {
    private String name;
    private LocalDate birthDate;
}

// V2: повертає age (обчислюється на сервері)
public class PersonDtoV2 {
    private String name;
    private int age;
}
```

### Сервісний шар — стратегії

**Якщо зміни тільки в DTO:**
```java
@Service
public class PersonService {
    public Person getPerson(Long id) { ... } // Один метод
}

// Контролер V2 конвертує результат
@GetMapping("/{id}")
public PersonDtoV2 getPerson(@PathVariable Long id) {
    Person person = personService.getPerson(id);
    return mapper.toV2(person); // MapStruct
}
```

**Якщо зміни в бізнес-логіці:**
- Додати новий метод: `savePersonV2()`
- Уникати if(version) — антипатерн

### @ControllerAdvice для різних версій

```java
@ControllerAdvice(basePackages = "com.example.api.v1")
public class V1ExceptionHandler {
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorV1> handle(Exception e) { ... }
}

@ControllerAdvice(basePackages = "com.example.api.v2")
public class V2ExceptionHandler {
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorV2> handle(Exception e) { ... }
}
```

---

## Spring Cloud Gateway для версіонування

### Маршрутизація по Header

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: payment-v1
          uri: lb://payment-service
          predicates:
            - Path=/api/payments/**
            - Header=X-API-Version, 1
          filters:
            - RewritePath=/api/payments/(?<segment>.*), /api/v1/payments/${segment}
            - AddResponseHeader=X-API-Version, 1
            
        - id: payment-v2
          uri: lb://payment-service
          predicates:
            - Path=/api/payments/**
            - Header=X-API-Version, 2
          filters:
            - RewritePath=/api/payments/(?<segment>.*), /api/v2/payments/${segment}
            
        # Default route (без header → v1)
        - id: payment-default
          uri: lb://payment-service
          predicates:
            - Path=/api/payments/**
          filters:
            - RewritePath=/api/payments/(?<segment>.*), /api/v1/payments/${segment}
```

**Принцип роботи:**
1. Зовнішній URL: `/api/payments/123` (без версії)
2. Gateway перевіряє header `X-API-Version`
3. Переписує URL на `/api/v1/payments/123` або `/api/v2/payments/123`
4. Проксує на backend

---

## OpenAPI/Swagger для кількох версій

### Springdoc (Spring Boot 3.x)

```java
@Configuration
public class OpenApiConfig {
    
    @Bean
    public GroupedOpenApi v1Api() {
        return GroupedOpenApi.builder()
            .group("api-v1")
            .pathsToMatch("/api/v1/**")
            .build();
    }
    
    @Bean
    public GroupedOpenApi v2Api() {
        return GroupedOpenApi.builder()
            .group("api-v2")
            .pathsToMatch("/api/v2/**")
            .build();
    }
}
```

**Swagger UI:** Dropdown для вибору версії API.

### Позначення deprecated методів

```java
@Deprecated
@Operation(deprecated = true, 
           summary = "Use PUT /v1.2/{id} instead")
@PutMapping("/v1.0")
public PersonOld update(@RequestBody PersonOld person) { ... }
```

---

## Клієнтська сторона

### Стратегії міграції

1. **Graceful degradation** — fallback на стару версію при помилці
2. **Feature detection** — перевірка наявності полів у response
3. **Version negotiation** — клієнт запитує останню підтримувану версію

### Retrofit/OkHttp з версійним header

```java
OkHttpClient client = new OkHttpClient.Builder()
    .addInterceptor(chain -> {
        Request request = chain.request().newBuilder()
            .addHeader("X-API-Version", "2")
            .build();
        return chain.proceed(request);
    })
    .build();
```

---

## Best Practices

### ✅ Рекомендації

1. **Семантичне версіонування** — MAJOR.MINOR (v1, v2, не v1.2.3)
2. **Deprecation policy** — попередження за 6+ місяців
3. **Документація** — чітко вказувати зміни між версіями
4. **Тестування** — E2E тести для всіх підтримуваних версій
5. **Моніторинг** — метрики використання версій
6. **Sunset header** — `Sunset: Sat, 31 Dec 2025 23:59:59 GMT`

### ❌ Антипатерни

1. **Версія в тілі запиту** — порушує REST
2. **if(version)** в сервісах — замість цього окремі методи
3. **Занадто багато версій** — підтримка максимум 2-3
4. **Breaking changes без нової версії**

---

## Trade-offs

| Підхід | Простота | Чистота URL | Кешування | Гнучкість |
|--------|----------|-------------|-----------|-----------|
| Path | ⭐⭐⭐ | ⭐ | ⭐⭐ | ⭐⭐ |
| Query | ⭐⭐⭐ | ⭐⭐ | ⭐ | ⭐⭐ |
| Header | ⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ |
| Content-Type | ⭐ | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ |

---

## Interview Focus 🎯

### Часті питання

1. **Які є способи версіонування REST API?**
   - Path, Query param, Custom header, Accept header (Content Negotiation)

2. **Який підхід найкращий?**
   - Залежить від контексту. Публічні API → Path. Мікросервіси → Header.

3. **Як підтримувати backward compatibility?**
   - Не видаляти поля, тільки deprecate
   - Нові поля optional
   - Default values для нових обов'язкових полів

4. **Як реалізувати версіонування в Spring Boot?**
   - @RequestMapping з різними paths/headers/params
   - Окремі контролери для версій
   - DTO mappers (MapStruct)

5. **Роль API Gateway у версіонуванні?**
   - Маршрутизація по header/path
   - Rewrite URL
   - Centralized version management

---

## Agent Notes 🤖

### Критичні моменти для запам'ятовування

1. **Path versioning** — найпростіший, найпоширеніший для публічних API
2. **Header versioning** — чистіші URL, складніше тестувати
3. **Gateway** може приховати версіонування від клієнтів (зовнішній URL без версії)
4. **OpenAPI grouping** — обов'язково для документування кількох версій
5. **Deprecation** — відзначати застарілі методи @Deprecated + Swagger annotation

### Зв'язок з іншими темами

- **Spring Cloud Gateway** — маршрутизація версій
- **OpenAPI/Swagger** — документування
- **MapStruct** — конвертація між DTO версій
- **Contract Testing** — перевірка сумісності версій
