# API Gateway Pattern — Шлюз для мікросервісів

## Metadata
- **Джерело:** proselyte.net/api-gateway
- **Тема:** API Gateway, Microservices, System Design
- **Дата:** July 2025
- **Рівень:** Middle/Senior

---

## Що таке API Gateway?

**API Gateway** — єдина точка входу для всіх зовнішніх запитів до мікросервісної системи. Працює як reverse proxy + aggregator + security layer.

```
                    ┌─────────────────┐
   Mobile App ────→ │                 │ ────→ Service A
   Web App ───────→ │   API Gateway   │ ────→ Service B
   3rd Party ─────→ │                 │ ────→ Service C
                    └─────────────────┘
                           │
                    ┌──────┴──────┐
                    │ Cross-cutting│
                    │  concerns:   │
                    │ • Auth       │
                    │ • Rate Limit │
                    │ • Logging    │
                    │ • Transform  │
                    └─────────────┘
```

---

## Проблеми без API Gateway

| Проблема | Наслідки |
|----------|----------|
| **Tight coupling** | Клієнт знає всі endpoints сервісів |
| **Multiple requests** | N сервісів = N HTTP calls |
| **Security exposure** | Всі сервіси відкриті назовні |
| **Duplicated logic** | Auth, logging в кожному сервісі |
| **Protocol mismatch** | Клієнт REST, сервіс gRPC |

---

## Основні функції API Gateway

### 1. Routing (Маршрутизація)

```yaml
# Приклад маршрутів
/api/products/** → product-service:8080
/api/orders/**   → order-service:8081
/api/users/**    → user-service:8082
```

### 2. Aggregation (Агрегація)

```
Client Request: GET /api/product/123

Gateway internally calls:
├── product-service/products/123  → product info
├── pricing-service/price/123     → price
├── review-service/reviews/123    → reviews
└── inventory-service/stock/123   → availability

Gateway Response: Combined JSON with all data
```

**Результат:** 1 request замість 4 → менше latency для клієнта.

### 3. Authentication & Authorization

```
┌─────────────────────────────────────────────┐
│ Request with JWT Token                      │
└─────────────────┬───────────────────────────┘
                  ▼
┌─────────────────────────────────────────────┐
│ API Gateway:                                │
│ 1. Validate JWT signature                   │
│ 2. Check token expiration                   │
│ 3. Extract roles/permissions                │
│ 4. Apply authorization rules                │
└─────────────────┬───────────────────────────┘
                  ▼
┌─────────────────────────────────────────────┐
│ Backend Service (trusted request)           │
└─────────────────────────────────────────────┘
```

### 4. Rate Limiting

```yaml
rate_limit:
  requests_per_second: 100
  burst: 150
  key: client_ip  # або api_key, user_id
```

### 5. Protocol Translation

```
External: REST/JSON (HTTP/1.1)
         ↓
    [API Gateway]
         ↓
Internal: gRPC/Protobuf (HTTP/2)
```

### 6. Request/Response Transformation

```json
// Backend response
{ "user_id": 123, "full_name": "John Doe", "internal_score": 95 }

// Gateway transforms for mobile client
{ "id": 123, "name": "John Doe" }  // internal_score removed
```

---

## Архітектурні варіанти

### Single Gateway

```
All Clients → [Single API Gateway] → All Services
```
**Pros:** Простота
**Cons:** Single point of failure, може стати bottleneck

### Backend for Frontend (BFF)

```
Mobile App → [Mobile Gateway] → Services
Web App    → [Web Gateway]    → Services  
Admin      → [Admin Gateway]  → Services
```

**Pros:** Оптимізовані responses для кожного клієнта
**Cons:** Більше коду, дублювання

### Gateway + Service Mesh

```
External: [API Gateway] → Internal: [Service Mesh (Istio)]
                                    ↓
                              Service-to-Service
                              communication
```

---

## Spring Cloud Gateway

### Залежності

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-gateway</artifactId>
</dependency>
```

### Конфігурація маршрутів

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: products_route
          uri: http://product-service:8081
          predicates:
            - Path=/api/products/**
          filters:
            - StripPrefix=1
            - AddRequestHeader=X-Gateway, SpringCloud
            
        - id: orders_route
          uri: lb://ORDER-SERVICE  # Load balanced via Eureka
          predicates:
            - Path=/api/orders/**
            - Method=GET,POST
          filters:
            - CircuitBreaker=name=orderCB,fallbackUri=forward:/fallback
            - RequestRateLimiter=redis-rate-limiter
```

### Custom Filter

```java
@Component
public class AuthFilter implements GlobalFilter, Ordered {
    
    @Override
    public Mono<Void> filter(ServerWebExchange exchange, 
                             GatewayFilterChain chain) {
        String token = exchange.getRequest()
            .getHeaders()
            .getFirst("Authorization");
            
        if (token == null || !validateToken(token)) {
            exchange.getResponse().setStatusCode(HttpStatus.UNAUTHORIZED);
            return exchange.getResponse().setComplete();
        }
        
        // Add user info to headers for downstream services
        ServerHttpRequest request = exchange.getRequest()
            .mutate()
            .header("X-User-Id", extractUserId(token))
            .build();
            
        return chain.filter(exchange.mutate().request(request).build());
    }
    
    @Override
    public int getOrder() {
        return -1; // Run before other filters
    }
}
```

### Rate Limiting з Redis

```yaml
spring:
  cloud:
    gateway:
      filter:
        request-rate-limiter:
          redis-rate-limiter:
            replenishRate: 10    # requests/second
            burstCapacity: 20
            requestedTokens: 1
```

```java
@Bean
public KeyResolver userKeyResolver() {
    return exchange -> Mono.just(
        exchange.getRequest().getHeaders().getFirst("X-API-Key")
    );
}
```

---

## KrakenD (Go)

### Конфігурація

```json
{
  "version": 3,
  "name": "My API Gateway",
  "port": 8080,
  "timeout": "3000ms",
  "endpoints": [
    {
      "endpoint": "/api/product/{id}",
      "method": "GET",
      "backend": [
        {
          "host": ["http://product-service:8080"],
          "url_pattern": "/products/{id}",
          "mapping": { "product": "data" }
        },
        {
          "host": ["http://pricing-service:8080"],
          "url_pattern": "/prices/{id}",
          "mapping": { "price": "amount" }
        }
      ],
      "extra_config": {
        "auth/validator": {
          "alg": "RS256",
          "jwk_url": "https://auth.example.com/.well-known/jwks.json"
        },
        "qos/ratelimit/router": {
          "max_rate": 100,
          "client_max_rate": 10,
          "strategy": "ip"
        }
      }
    }
  ]
}
```

### Docker Compose

```yaml
services:
  krakend:
    image: devopsfaith/krakend:2.6
    volumes:
      - ./krakend.json:/etc/krakend/krakend.json
    ports:
      - "8080:8080"
    command: ["run", "-c", "/etc/krakend/krakend.json"]
```

---

## Amazon API Gateway

### Типи API

| Тип | Use Case |
|-----|----------|
| **REST API** | Full-featured, caching, WAF |
| **HTTP API** | Simpler, cheaper, faster |
| **WebSocket API** | Real-time, bidirectional |

### Інтеграції

```
API Gateway → Lambda (serverless)
API Gateway → ECS/EKS (containers)
API Gateway → EC2/ALB (VMs)
API Gateway → Step Functions (workflows)
API Gateway → S3 (static content)
```

### Terraform приклад

```hcl
resource "aws_apigatewayv2_api" "main" {
  name          = "my-api"
  protocol_type = "HTTP"
}

resource "aws_apigatewayv2_integration" "lambda" {
  api_id             = aws_apigatewayv2_api.main.id
  integration_type   = "AWS_PROXY"
  integration_uri    = aws_lambda_function.handler.invoke_arn
  integration_method = "POST"
}

resource "aws_apigatewayv2_route" "products" {
  api_id    = aws_apigatewayv2_api.main.id
  route_key = "GET /products/{id}"
  target    = "integrations/${aws_apigatewayv2_integration.lambda.id}"
}
```

---

## Порівняння рішень

| Аспект | Spring Cloud Gateway | KrakenD | AWS API Gateway |
|--------|---------------------|---------|-----------------|
| **Мова** | Java | Go | Managed |
| **Performance** | Добра | Відмінна | Залежить від типу |
| **Екосистема** | Spring Cloud | Standalone | AWS |
| **Service Discovery** | Eureka, Consul | Зовнішній | Cloud Map |
| **Aggregation** | Через код | Декларативно | Lambda |
| **Вартість** | Self-hosted | Self-hosted | Pay-per-request |
| **Learning Curve** | Середня | Низька | Середня |

### Інші популярні Gateway

| Gateway | Особливості |
|---------|-------------|
| **Kong** | Plugin ecosystem, Lua extensibility |
| **Traefik** | Auto-discovery, Let's Encrypt |
| **NGINX Plus** | High performance, battle-tested |
| **Envoy** | Service mesh ready, gRPC native |
| **Zuul 2** | Netflix, async I/O |

---

## Best Practices

### ✅ Рекомендації

| Практика | Опис |
|----------|------|
| **Keep it thin** | Мінімум бізнес-логіки в gateway |
| **Horizontal scaling** | Stateless gateway за load balancer |
| **Circuit Breaker** | Resilience4j для fault tolerance |
| **Health checks** | /health endpoint для orchestration |
| **Centralized config** | Spring Cloud Config або Consul |
| **Observability** | Metrics + Distributed tracing |
| **API versioning** | /v1/, /v2/ через gateway routes |

### ❌ Антипатерни

| Антипатерн | Проблема |
|------------|----------|
| **Fat Gateway** | Надто багато логіки → монолит |
| **Single instance** | No HA → single point of failure |
| **Sync aggregation** | Blocking calls → poor performance |
| **No rate limiting** | DDoS vulnerability |
| **Hardcoded URLs** | No service discovery → tight coupling |

---

## Cross-Cutting Concerns Checklist

```
□ Authentication (JWT, OAuth2, API Keys)
□ Authorization (RBAC, ABAC)
□ Rate Limiting (per IP, per user, per API key)
□ Request Validation (schema validation)
□ Response Caching (Redis, in-memory)
□ Logging (structured logs, correlation IDs)
□ Metrics (Prometheus, Micrometer)
□ Tracing (Jaeger, Zipkin)
□ CORS Configuration
□ SSL/TLS Termination
□ Request/Response Transformation
□ Error Handling (consistent error format)
□ Circuit Breaker (fallback responses)
□ Load Balancing (round-robin, weighted)
```

---

## Interview Focus 🎯

### Часті питання

1. **Що таке API Gateway і навіщо він потрібен?**
   - Єдина точка входу
   - Aggregation, routing, security
   - Cross-cutting concerns

2. **Переваги та недоліки?**
   - ✅ Спрощує клієнти, централізує безпеку
   - ❌ Single point of failure, додаткова latency

3. **API Gateway vs Load Balancer?**
   - LB: L4/L7 traffic distribution
   - Gateway: Application-level logic (auth, transform, aggregate)

4. **API Gateway vs Service Mesh?**
   - Gateway: North-South traffic (external → internal)
   - Mesh: East-West traffic (service → service)

5. **Як забезпечити HA для Gateway?**
   - Multiple instances
   - Load balancer перед gateway
   - Stateless design

6. **Backend for Frontend (BFF)?**
   - Окремий gateway для кожного типу клієнта
   - Оптимізовані responses

---

## Agent Notes 🤖

### Критичні концепції

1. **Gateway = Facade pattern** для distributed systems
2. **Aggregation** зменшує chatty communication
3. **Security centralization** — головна перевага
4. **Thin gateway** — не перетворювати на монолит
5. **Combine with Service Mesh** для повного рішення

### Зв'язок з іншими темами

- **Microservices** — основний use case
- **JWT/OAuth2** — authentication layer
- **Circuit Breaker** — fault tolerance
- **Service Discovery** — dynamic routing
- **Distributed Tracing** — observability
- **Load Balancing** — traffic distribution
