# JWT (JSON Web Token) — Comprehensive Guide

## Metadata
- **Джерело:** proselyte.net/jwt-for-devs
- **Тема:** Security, Authentication, Authorization, Spring Security
- **Дата:** June 2025
- **Рівень:** Middle/Senior

---

## Що таке JWT?

**JWT (JSON Web Token)** — стандарт RFC 7519 для компактної, URL-safe передачі claims між сторонами у вигляді JSON-об'єкта.

**Ключові характеристики:**
- **Self-contained** — містить всю інформацію для верифікації
- **Cryptographically signed** — захищений цифровим підписом
- **Stateless** — сервер не зберігає сесію

**Де використовується:**
- REST API authentication
- Мікросервісні архітектури
- SPA та Mobile apps
- OAuth 2.0 / OpenID Connect (ID Token, Access Token)
- Single Sign-On (SSO)

---

## Session vs JWT — Порівняння підходів

### Session-based Authentication

```
[Client] --login--> [Server] --creates session--> [Session Store]
                              <--session_id cookie--
[Client] --request + cookie--> [Server] --lookup--> [Session Store]
```

| Характеристика | Session |
|----------------|---------|
| State | Server-side (stateful) |
| Storage | Memory / Redis / DB |
| Scalability | Потребує shared session store |
| Logout | Просто видалити сесію |
| Security | Cookie автоматично, HttpOnly |

### Token-based Authentication (JWT)

```
[Client] --login--> [Server] --signs JWT-->
                   <--JWT token--
[Client] --request + Authorization: Bearer JWT--> [Server] --verifies signature-->
```

| Характеристика | JWT |
|----------------|-----|
| State | Client-side (stateless) |
| Storage | Client (memory/localStorage/cookie) |
| Scalability | Будь-який сервер з ключем може верифікувати |
| Logout | Складно — немає вбудованого revocation |
| Security | Потрібна обережність з XSS |

### Коли що обирати?

| Сценарій | Рекомендація |
|----------|--------------|
| Traditional web app з SSR | Session (cookies) |
| REST API + SPA/Mobile | JWT |
| Microservices | JWT |
| Cross-domain auth | JWT |
| Потрібен instant logout | Session або JWT + blacklist |

---

## Структура JWT

JWT складається з трьох частин, розділених крапками:

```
Header.Payload.Signature
```

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.
eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4iLCJyb2xlIjoiYWRtaW4ifQ.
TJVA95OrM7E2cBab30RMHrHDcEfxjoYZgeFONFh7HgQ
```

### 1. Header

```json
{
  "alg": "HS256",    // Algorithm: HS256, RS256, ES256
  "typ": "JWT",      // Token type
  "kid": "key-123"   // Key ID (для JWKS)
}
```

### 2. Payload (Claims)

```json
{
  // Registered claims (RFC 7519)
  "iss": "myapp.example.com",     // Issuer
  "sub": "user12345",             // Subject (user ID)
  "aud": "api.example.com",       // Audience
  "exp": 1644768000,              // Expiration time
  "iat": 1644744000,              // Issued at
  "nbf": 1644744000,              // Not before
  "jti": "unique-token-id",       // JWT ID
  
  // Custom claims
  "role": "admin",
  "name": "John Doe",
  "permissions": ["read", "write"]
}
```

**⚠️ ВАЖЛИВО:** Payload НЕ шифрується — тільки кодується Base64. Не зберігайте секретні дані!

### 3. Signature

```
HMACSHA256(
  base64UrlEncode(header) + "." + base64UrlEncode(payload),
  secret_key
)
```

**Призначення:** гарантує цілісність та автентичність токена.

---

## JWS vs JWE

| Тип | Опис | Використання |
|-----|------|--------------|
| **JWS** (JSON Web Signature) | Підписаний JWT. Payload читабельний | 99% випадків |
| **JWE** (JSON Web Encryption) | Зашифрований JWT. Payload прихований | Чутливі дані |

**Типова практика:** JWS достатньо. Не зберігайте секрети в JWT.

---

## Алгоритми підпису

### Symmetric (HMAC)

| Алгоритм | Опис | Використання |
|----------|------|--------------|
| HS256 | HMAC + SHA-256 | Один сервіс (shared secret) |
| HS384 | HMAC + SHA-384 | |
| HS512 | HMAC + SHA-512 | |

**Плюс:** Швидкий
**Мінус:** Той хто верифікує може і генерувати токени

### Asymmetric (RSA/ECDSA)

| Алгоритм | Опис | Використання |
|----------|------|--------------|
| RS256 | RSA + SHA-256 | OAuth/OIDC провайдери |
| RS384/RS512 | RSA + SHA-384/512 | |
| ES256 | ECDSA + P-256 | Менший розмір ключа |

**Плюс:** Private key для підпису, Public key для верифікації
**Мінус:** Повільніший

---

## Реалізація в Spring Boot

### Залежності (Maven)

```xml
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-api</artifactId>
    <version>0.12.3</version>
</dependency>
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-impl</artifactId>
    <version>0.12.3</version>
    <scope>runtime</scope>
</dependency>
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-jackson</artifactId>
    <version>0.12.3</version>
    <scope>runtime</scope>
</dependency>
```

### Генерація JWT

```java
@Service
public class JwtService {
    
    @Value("${jwt.secret}")
    private String secret;
    
    @Value("${jwt.expiration:3600000}") // 1 hour default
    private long expiration;
    
    public String generateToken(UserDetails user) {
        return Jwts.builder()
            .subject(user.getUsername())
            .claim("roles", user.getAuthorities().stream()
                .map(GrantedAuthority::getAuthority)
                .toList())
            .issuedAt(new Date())
            .expiration(new Date(System.currentTimeMillis() + expiration))
            .signWith(getSigningKey(), Jwts.SIG.HS256)
            .compact();
    }
    
    private SecretKey getSigningKey() {
        return Keys.hmacShaKeyFor(secret.getBytes(StandardCharsets.UTF_8));
    }
}
```

### Валідація JWT

```java
public Claims validateToken(String token) {
    try {
        return Jwts.parser()
            .verifyWith(getSigningKey())
            .build()
            .parseSignedClaims(token)
            .getPayload();
    } catch (ExpiredJwtException e) {
        throw new AuthenticationException("Token expired");
    } catch (JwtException e) {
        throw new AuthenticationException("Invalid token");
    }
}

public String extractUsername(String token) {
    return validateToken(token).getSubject();
}

public boolean isTokenValid(String token, UserDetails user) {
    String username = extractUsername(token);
    return username.equals(user.getUsername()) && !isTokenExpired(token);
}
```

### JWT Filter

```java
@Component
@RequiredArgsConstructor
public class JwtAuthenticationFilter extends OncePerRequestFilter {
    
    private final JwtService jwtService;
    private final UserDetailsService userDetailsService;
    
    @Override
    protected void doFilterInternal(
            HttpServletRequest request,
            HttpServletResponse response,
            FilterChain chain) throws ServletException, IOException {
        
        String authHeader = request.getHeader("Authorization");
        
        if (authHeader == null || !authHeader.startsWith("Bearer ")) {
            chain.doFilter(request, response);
            return;
        }
        
        String token = authHeader.substring(7);
        String username = jwtService.extractUsername(token);
        
        if (username != null && 
            SecurityContextHolder.getContext().getAuthentication() == null) {
            
            UserDetails user = userDetailsService.loadUserByUsername(username);
            
            if (jwtService.isTokenValid(token, user)) {
                var authToken = new UsernamePasswordAuthenticationToken(
                    user, null, user.getAuthorities());
                authToken.setDetails(
                    new WebAuthenticationDetailsSource().buildDetails(request));
                SecurityContextHolder.getContext().setAuthentication(authToken);
            }
        }
        
        chain.doFilter(request, response);
    }
}
```

### Security Configuration

```java
@Configuration
@EnableWebSecurity
@RequiredArgsConstructor
public class SecurityConfig {
    
    private final JwtAuthenticationFilter jwtFilter;
    
    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        return http
            .csrf(csrf -> csrf.disable())
            .sessionManagement(session -> 
                session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/auth/**").permitAll()
                .requestMatchers("/api/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated())
            .addFilterBefore(jwtFilter, UsernamePasswordAuthenticationFilter.class)
            .build();
    }
}
```

---

## Валідація JWT від зовнішнього провайдера (OIDC)

### JWKS (JSON Web Key Set)

Провайдер публікує публічні ключі:
```
https://auth.example.com/.well-known/jwks.json
```

```json
{
  "keys": [
    {
      "kid": "key-123",
      "kty": "RSA",
      "alg": "RS256",
      "use": "sig",
      "n": "modulus_base64url...",
      "e": "AQAB"
    }
  ]
}
```

### Spring Boot OAuth2 Resource Server

```yaml
# application.yml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: https://auth.example.com/realms/myrealm
          # АБО
          jwk-set-uri: https://auth.example.com/.well-known/jwks.json
```

```java
@Configuration
@EnableWebSecurity
public class OAuth2ResourceServerConfig {
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        return http
            .authorizeHttpRequests(auth -> auth
                .anyRequest().authenticated())
            .oauth2ResourceServer(oauth2 -> oauth2
                .jwt(jwt -> jwt
                    .jwtAuthenticationConverter(jwtAuthenticationConverter())))
            .build();
    }
    
    @Bean
    public JwtAuthenticationConverter jwtAuthenticationConverter() {
        JwtGrantedAuthoritiesConverter grantedAuthoritiesConverter = 
            new JwtGrantedAuthoritiesConverter();
        grantedAuthoritiesConverter.setAuthoritiesClaimName("roles");
        grantedAuthoritiesConverter.setAuthorityPrefix("ROLE_");
        
        JwtAuthenticationConverter converter = new JwtAuthenticationConverter();
        converter.setJwtGrantedAuthoritiesConverter(grantedAuthoritiesConverter);
        return converter;
    }
}
```

### Що перевіряти у зовнішньому JWT

1. **Signature** — за допомогою публічного ключа з JWKS
2. **iss (issuer)** — чи співпадає з очікуваним провайдером
3. **aud (audience)** — чи токен призначений для нашого сервісу
4. **exp** — чи не просрочений
5. **nbf** — чи вже активний

---

## Реалізація в Go (Gin)

```go
import (
    "github.com/gin-gonic/gin"
    "github.com/golang-jwt/jwt/v5"
)

var secretKey = []byte(os.Getenv("JWT_SECRET"))

// Generate JWT
func GenerateToken(userID string, role string) (string, error) {
    claims := jwt.MapClaims{
        "sub":  userID,
        "role": role,
        "iat":  time.Now().Unix(),
        "exp":  time.Now().Add(time.Hour).Unix(),
    }
    
    token := jwt.NewWithClaims(jwt.SigningMethodHS256, claims)
    return token.SignedString(secretKey)
}

// Validate JWT Middleware
func JWTMiddleware() gin.HandlerFunc {
    return func(c *gin.Context) {
        authHeader := c.GetHeader("Authorization")
        if authHeader == "" || !strings.HasPrefix(authHeader, "Bearer ") {
            c.AbortWithStatusJSON(401, gin.H{"error": "Missing token"})
            return
        }
        
        tokenString := strings.TrimPrefix(authHeader, "Bearer ")
        
        token, err := jwt.Parse(tokenString, func(token *jwt.Token) (interface{}, error) {
            if _, ok := token.Method.(*jwt.SigningMethodHMAC); !ok {
                return nil, fmt.Errorf("unexpected signing method")
            }
            return secretKey, nil
        })
        
        if err != nil || !token.Valid {
            c.AbortWithStatusJSON(401, gin.H{"error": "Invalid token"})
            return
        }
        
        claims := token.Claims.(jwt.MapClaims)
        c.Set("userID", claims["sub"])
        c.Set("role", claims["role"])
        c.Next()
    }
}

// Usage
func main() {
    r := gin.Default()
    
    r.POST("/login", loginHandler)
    
    protected := r.Group("/api")
    protected.Use(JWTMiddleware())
    {
        protected.GET("/profile", profileHandler)
    }
    
    r.Run(":8080")
}
```

---

## Безпека JWT — Best Practices

### ✅ Рекомендації

| Практика | Опис |
|----------|------|
| **Короткий TTL** | Access token: 15-60 хв. Використовуйте Refresh Token |
| **HTTPS only** | Ніколи не передавайте JWT через HTTP |
| **Сильний секрет** | Мінімум 256 біт для HS256 |
| **Валідація claims** | Перевіряйте iss, aud, exp, nbf |
| **HttpOnly cookie** | Якщо зберігаєте в cookie — захист від XSS |
| **Алгоритм whitelist** | Явно вказуйте очікуваний alg при парсингу |

### ❌ Уразливості та антипатерни

| Уразливість | Опис | Захист |
|-------------|------|--------|
| **alg: none** | Атака з вимкненням підпису | Завжди перевіряйте alg |
| **Algorithm confusion** | RS256 → HS256 з public key як secret | Явно вказувати очікуваний алгоритм |
| **XSS + localStorage** | Крадіжка токена через XSS | HttpOnly cookie або memory |
| **No expiration** | Вічний токен | Завжди встановлюйте exp |
| **Sensitive data in payload** | Payload читабельний | Не зберігайте секрети |
| **Weak secret** | Brute-force HMAC | Сильний рандомний ключ |

### Refresh Token Pattern

```
[Access Token]  - короткий TTL (15 хв)
      |
      +--- використовується для API requests
      
[Refresh Token] - довгий TTL (7 днів)
      |
      +--- зберігається безпечно (HttpOnly cookie)
      +--- використовується тільки для отримання нового Access Token
```

```java
// Refresh endpoint
@PostMapping("/refresh")
public TokenResponse refresh(@CookieValue("refresh_token") String refreshToken) {
    // Validate refresh token
    // Generate new access token
    // Optionally rotate refresh token
}
```

---

## Token Revocation Strategies

Оскільки JWT stateless — немає вбудованого механізму відкликання.

| Стратегія | Опис | Trade-off |
|-----------|------|-----------|
| **Short TTL** | Токен швидко expires | Часті refresh |
| **Blacklist** | Зберігати revoked tokens в Redis | Частково stateful |
| **Token versioning** | `jti` + версія в DB | DB lookup |
| **Refresh token rotation** | При кожному refresh — новий refresh token | Складніша логіка |

---

## Interview Focus 🎯

### Часті питання

1. **Що таке JWT і з чого він складається?**
   - Header (alg, typ), Payload (claims), Signature
   - Base64 encoded, крапка-роздільник

2. **Різниця між Session і JWT authentication?**
   - Session: stateful, server-side storage
   - JWT: stateless, client-side, scalable

3. **Як захистити JWT від крадіжки?**
   - HttpOnly cookie, короткий TTL, HTTPS, Refresh tokens

4. **Як відкликати JWT до exp?**
   - Blacklist, short TTL + refresh, token versioning

5. **Різниця між HS256 і RS256?**
   - HS256: symmetric, shared secret
   - RS256: asymmetric, private/public keys

6. **Що таке JWKS?**
   - JSON Web Key Set — набір публічних ключів провайдера для верифікації

7. **Як працює валідація JWT від OIDC провайдера?**
   - Завантажити JWKS, знайти ключ по kid, перевірити підпис і claims

---

## Agent Notes 🤖

### Критичні моменти

1. **JWT payload НЕ шифрується** — тільки Base64. Не зберігайте секрети!
2. **Завжди валідуйте alg** — захист від algorithm confusion attack
3. **HttpOnly cookie** — найбезпечніший спосіб зберігання в браузері
4. **Refresh Token** — обов'язковий для production систем
5. **JWKS caching** — кешуйте публічні ключі, оновлюйте періодично

### Зв'язок з іншими темами

- **Spring Security** — JwtAuthenticationFilter, SecurityFilterChain
- **OAuth 2.0 / OIDC** — ID Token, Access Token
- **Keycloak** — Identity Provider
- **Microservices** — Token propagation між сервісами
- **API Gateway** — централізована валідація JWT
