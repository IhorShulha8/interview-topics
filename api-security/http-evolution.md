# HTTP/1.1 vs HTTP/2.0 — Еволюція протоколів

## Metadata
- **Джерело:** proselyte.net/http-evolution
- **Тема:** HTTP Protocols, Web Performance, Networking
- **Дата:** June 2025
- **Рівень:** Middle/Senior

---

## Еволюція HTTP

| Версія | Рік | Ключові зміни |
|--------|-----|---------------|
| **HTTP/0.9** | 1991 | Тільки GET, без заголовків, тільки HTML |
| **HTTP/1.0** | 1996 | Headers, Content-Type, методи POST/HEAD |
| **HTTP/1.1** | 1997 | Keep-alive, Host header, chunked encoding |
| **HTTP/2** | 2015 | Binary framing, multiplexing, HPACK |
| **HTTP/3** | 2022 | QUIC (UDP), 0-RTT, no TCP HOL blocking |

---

## HTTP/1.1 — Архітектура

### Структура запиту

```http
GET /api/users HTTP/1.1
Host: example.com
User-Agent: Mozilla/5.0
Accept: application/json
Connection: keep-alive

[body якщо POST/PUT]
```

### Структура відповіді

```http
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 123
Connection: keep-alive

{"users": [...]}
```

### Ключові особливості HTTP/1.1

| Фіча | Опис |
|------|------|
| **Persistent Connection** | Keep-alive за замовчуванням |
| **Host Header** | Обов'язковий → virtual hosting |
| **Chunked Transfer** | Streaming без Content-Length |
| **Pipelining** | Теоретично є, практично не працює |

### Проблеми HTTP/1.1

```
❌ Head-of-Line Blocking:
Request 1 ─────────────────────→ Response 1
                Request 2 ─────→ [WAIT] ─────→ Response 2
                                        Request 3 → Response 3

❌ Багато з'єднань:
Browser → 6 TCP connections per domain (workaround)

❌ Дублювання заголовків:
Кожен запит повторює User-Agent, Cookies, etc.
```

---

## HTTP/2 — Архітектура

### Бінарний фреймінг

```
HTTP/2 Frame Structure:
┌─────────────────────────────────────┐
│ Length (24 bits)                    │
├─────────────────────────────────────┤
│ Type (8 bits) │ Flags (8 bits)      │
├─────────────────────────────────────┤
│ R │ Stream Identifier (31 bits)     │
├─────────────────────────────────────┤
│ Frame Payload                       │
└─────────────────────────────────────┘
```

**Типи фреймів:**
| Type | Призначення |
|------|-------------|
| HEADERS | HTTP заголовки |
| DATA | Тіло запиту/відповіді |
| PRIORITY | Пріоритет потоку |
| RST_STREAM | Скасування потоку |
| SETTINGS | Конфігурація з'єднання |
| PUSH_PROMISE | Server Push |
| PING | Keep-alive |
| GOAWAY | Закриття з'єднання |
| WINDOW_UPDATE | Flow control |

### Мультиплексування

```
HTTP/2 Multiplexing:
┌─────────────────────────────────────────────┐
│           Single TCP Connection             │
├─────────────────────────────────────────────┤
│ Stream 1: [HEADERS][DATA][DATA]             │
│ Stream 3: [HEADERS][DATA]                   │
│ Stream 5: [HEADERS][DATA][DATA][DATA]       │
│ Stream 7: [HEADERS]                         │
└─────────────────────────────────────────────┘

Frames interleaved: [H1][H3][D1][H5][D3][D1][D5][H7][D5][D5]
```

**Переваги:**
- Всі запити через 1 TCP з'єднання
- Паралельна передача без блокування
- Можливість скасувати окремий stream (RST_STREAM)

### HPACK — Стиснення заголовків

```
HTTP/1.1 (кожен запит):
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64)...
Accept: text/html,application/xhtml+xml,application/xml...
Cookie: session=abc123; preferences=dark_mode...

HTTP/2 (після першого запиту):
[index: 62] [index: 57] [index: 23]  ← ~30-50% економія
```

**Як працює HPACK:**
1. Static table — 61 попередньо визначених заголовків
2. Dynamic table — заголовки з поточної сесії
3. Huffman encoding — для нових значень

### Server Push

```
Client: GET /index.html

Server responds:
1. PUSH_PROMISE: /styles.css
2. PUSH_PROMISE: /app.js  
3. HEADERS + DATA: /index.html
4. HEADERS + DATA: /styles.css (pushed)
5. HEADERS + DATA: /app.js (pushed)

← Клієнт отримує CSS/JS ДО того як парсить HTML
```

**⚠️ На практиці:** Server Push рідко використовується, краще `<link rel="preload">`.

### Приоритизація потоків

```java
// Вага від 1 до 256
Stream 1 (HTML):  weight=256  ← найвищий пріоритет
Stream 3 (CSS):   weight=220
Stream 5 (JS):    weight=200
Stream 7 (Image): weight=50   ← найнижчий пріоритет
```

---

## Порівняння HTTP/1.1 vs HTTP/2

| Аспект | HTTP/1.1 | HTTP/2 |
|--------|----------|--------|
| **Формат** | Текстовий | Бінарний |
| **З'єднання** | 6+ TCP per domain | 1 TCP per origin |
| **Паралелізм** | Multiple connections | Multiplexing |
| **HOL Blocking** | На рівні HTTP | Тільки на TCP рівні |
| **Заголовки** | Plain text, дублюються | HPACK стиснення |
| **Server Push** | ❌ | ✅ |
| **Пріоритети** | ❌ | ✅ |
| **TLS** | Опціонально | Практично обов'язково (h2) |

### Візуальне порівняння

```
HTTP/1.1 (6 connections):
Conn 1: ───Request 1───Response 1───Request 7───
Conn 2: ───Request 2───Response 2───
Conn 3: ───Request 3───Response 3───
Conn 4: ───Request 4───────Response 4 (slow)───
Conn 5: ───Request 5───Response 5───
Conn 6: ───Request 6───Response 6───

HTTP/2 (1 connection, multiplexed):
───[R1][R2][R3][R4][R5][R6]───[Resp1][Resp2][Resp5][Resp3][Resp6][Resp4]───
    All requests sent immediately, responses arrive as ready
```

---

## Практична реалізація

### Java HTTP/2 Client

```java
// Java 11+ HttpClient з HTTP/2 підтримкою
HttpClient client = HttpClient.newBuilder()
    .version(HttpClient.Version.HTTP_2)  // Prefer HTTP/2
    .connectTimeout(Duration.ofSeconds(10))
    .build();

HttpRequest request = HttpRequest.newBuilder()
    .uri(URI.create("https://api.example.com/data"))
    .header("Accept", "application/json")
    .GET()
    .build();

// Синхронний запит
HttpResponse<String> response = client.send(request, 
    HttpResponse.BodyHandlers.ofString());

// Асинхронний запит
CompletableFuture<HttpResponse<String>> future = 
    client.sendAsync(request, HttpResponse.BodyHandlers.ofString());
```

### Go HTTP/2 Client

```go
import (
    "net/http"
    "golang.org/x/net/http2"
)

// HTTP/2 автоматично для HTTPS
client := &http.Client{
    Transport: &http2.Transport{},
}

resp, err := client.Get("https://api.example.com/data")
if err != nil {
    log.Fatal(err)
}
defer resp.Body.Close()

// Перевірка протоколу
fmt.Println("Protocol:", resp.Proto) // "HTTP/2.0"
```

### Spring Boot HTTP/2 Server

```yaml
# application.yml
server:
  http2:
    enabled: true
  ssl:
    enabled: true
    key-store: classpath:keystore.p12
    key-store-password: secret
    key-store-type: PKCS12
```

### Nginx HTTP/2

```nginx
server {
    listen 443 ssl http2;
    server_name example.com;
    
    ssl_certificate /etc/ssl/cert.pem;
    ssl_certificate_key /etc/ssl/key.pem;
    
    # HTTP/2 Server Push
    location = /index.html {
        http2_push /styles.css;
        http2_push /app.js;
    }
}
```

---

## HTTP/2 для мікросервісів

### gRPC поверх HTTP/2

```
gRPC використовує HTTP/2:
✅ Multiplexing → багато RPC calls через 1 з'єднання
✅ Binary framing → Protocol Buffers
✅ Bidirectional streaming
✅ Flow control
```

```java
// gRPC використовує HTTP/2 by design
ManagedChannel channel = ManagedChannelBuilder
    .forAddress("localhost", 50051)
    .usePlaintext()  // або withSsl() для production
    .build();
```

### h2c (HTTP/2 Cleartext) для internal services

```yaml
# Внутрішня мережа без TLS
server:
  http2:
    enabled: true
  ssl:
    enabled: false  # h2c mode
```

---

## Best Practices

### ✅ Рекомендації

| Практика | Опис |
|----------|------|
| **Використовуйте HTTP/2** | Підтримується 95%+ браузерів |
| **Один домен** | Не потрібен domain sharding |
| **Не конкатенуйте** | Окремі файли краще з multiplexing |
| **Preload hints** | `<link rel="preload">` замість Server Push |
| **gRPC для services** | HTTP/2 by design |
| **h2c внутрішньо** | Без TLS overhead у trusted network |

### ❌ Застарілі практики (HTTP/1.1 hacks)

| Hack | Чому не потрібно в HTTP/2 |
|------|---------------------------|
| Domain sharding | Multiplexing краще |
| CSS sprites | Окремі файли OK |
| JS/CSS concatenation | Granular caching краще |
| Inline small resources | Окремі файли + caching |

---

## HTTP/3 (QUIC) — Майбутнє

```
HTTP/3 переваги над HTTP/2:
✅ QUIC (UDP) замість TCP
✅ 0-RTT connection establishment
✅ No TCP Head-of-Line blocking
✅ Connection migration (WiFi → 4G)
✅ Built-in encryption
```

```
HTTP/2 проблема (TCP HOL):
Packet loss → ALL streams wait for retransmit

HTTP/3 рішення (QUIC):
Packet loss → Only affected stream waits
```

---

## Interview Focus 🎯

### Часті питання

1. **Головні відмінності HTTP/1.1 від HTTP/2?**
   - Binary vs text
   - Multiplexing vs sequential
   - HPACK compression
   - Server Push

2. **Що таке Head-of-Line Blocking?**
   - HTTP/1.1: один повільний запит блокує інші
   - HTTP/2: вирішено на рівні HTTP, залишилось на TCP

3. **Як працює мультиплексування?**
   - Streams з унікальними ID
   - Frames чергуються в одному з'єднанні
   - Receiver збирає по stream ID

4. **Що таке HPACK?**
   - Стиснення заголовків
   - Static + Dynamic tables
   - Huffman encoding

5. **Чому HTTP/2 потребує TLS?**
   - Браузери вимагають (h2)
   - ALPN для protocol negotiation
   - h2c існує, але рідко використовується

---

## Agent Notes 🤖

### Критичні моменти

1. **HTTP/2 = 1 TCP connection** — найважливіша зміна
2. **Multiplexing** усуває HTTP-level HOL blocking
3. **HPACK** — значна економія на заголовках
4. **Server Push** — існує, але рідко корисний
5. **gRPC** використовує HTTP/2 нативно

### Зв'язок з іншими темами

- **gRPC** — RPC framework поверх HTTP/2
- **TLS/ALPN** — protocol negotiation
- **Load Balancing** — L7 balancers для HTTP/2
- **API Gateway** — HTTP/2 підтримка
- **Performance** — latency optimization
