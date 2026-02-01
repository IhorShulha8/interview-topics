# Hibernate Caching: L1, L2, Query Cache, EHCache, Redis

## Metadata
- **Source:** proselyte.net/hibernate-caching
- **Topic:** Hibernate Caching, L1/L2 Cache, Query Cache, EHCache, Redis
- **Relevance:** Performance optimization, high-load systems, distributed architecture

---

## Technical Summary

### Рівні кешування в Hibernate

#### L1 Cache (First Level Cache)
- **Scope:** Session / Persistence Context
- **Lifetime:** живе поки Session відкрита
- **Activation:** завжди увімкнений за замовчуванням
- **Storage:** HashMap у пам'яті Session

**Механізм:**
```
Session.find(User.class, 1L)  // 1st call → SQL SELECT
Session.find(User.class, 1L)  // 2nd call → returns from L1, NO SQL
Session.close()               // L1 cleared
```

**Гарантії L1:**
- Identity: один id = один Java object в межах Session
- No repeatable reads to DB within transaction
- Automatic dirty checking

#### L2 Cache (Second Level Cache)
- **Scope:** SessionFactory / EntityManagerFactory (глобальний)
- **Lifetime:** живе поки SessionFactory існує
- **Activation:** потребує явного включення + провайдер
- **Storage:** dehydrated state (Object[] полів), НЕ живі об'єкти

**Lookup order:** L1 → L2 → Database

**Включення L2:**
```properties
hibernate.cache.use_second_level_cache=true
hibernate.cache.region.factory_class=org.hibernate.cache.jcache.JCacheRegionFactory
hibernate.javax.cache.provider=org.ehcache.jsr107.EhcacheCachingProvider
```

**Entity annotation:**
```java
@Entity
@Cacheable
@org.hibernate.annotations.Cache(usage = CacheConcurrencyStrategy.READ_WRITE)
public class User { ... }
```

#### Cache Concurrency Strategies

| Strategy | Use Case | Consistency | Performance |
|----------|----------|-------------|-------------|
| **READ_ONLY** | Immutable data (справочники) | Perfect | Best |
| **NONSTRICT_READ_WRITE** | Rare updates, eventual consistency OK | Eventual | Good |
| **READ_WRITE** | Regular updates, strict consistency | Strict (soft locks) | Medium |
| **TRANSACTIONAL** | XA transactions required | ACID | Slow |

**READ_WRITE soft lock mechanism:**
1. Transaction starts update
2. Hibernate puts "soft lock" on cache entry
3. Other sessions skip cache, go to DB
4. After commit: new value written, lock released

#### Query Cache
- Зберігає **ID результатів** запитів (не об'єкти!)
- Потребує включеного L2 для ефективності
- Кожна комбінація query + parameters = окремий entry

```java
// Enable
hibernate.cache.use_query_cache=true

// Mark query cacheable
Query q = em.createQuery("SELECT u FROM User u WHERE u.age > :age");
q.setHint("org.hibernate.cacheable", true);
```

**Invalidation:** автоматично при INSERT/UPDATE/DELETE в таблицях запиту

---

### EHCache Configuration

**XML конфігурація (ehcache.xml):**
```xml
<config xmlns="http://www.ehcache.org/v3">
    <cache-template name="entityCache">
        <expiry>
            <ttl unit="minutes">30</ttl>
        </expiry>
        <resources>
            <heap unit="entries">1000</heap>
        </resources>
    </cache-template>
    
    <cache alias="com.app.User" uses-template="entityCache"/>
    <cache alias="com.app.User.orders" uses-template="entityCache"/>
</config>
```

**Expiry policies:**
- **TTL (Time-To-Live):** фіксований час життя з моменту створення
- **TTI (Time-To-Idle):** час без доступу до entry

**Eviction:** LRU (Least Recently Used) за замовчуванням

---

### Spring Cache vs Hibernate L2

| Aspect | Spring Cache (@Cacheable) | Hibernate L2 |
|--------|--------------------------|--------------|
| **Level** | Method return values | Entity by ID |
| **Trigger** | Method call | Session.find(), lazy load |
| **Invalidation** | Manual (@CacheEvict) | Automatic on entity change |
| **What to cache** | DTOs, aggregates, API results | Entities |

**⚠️ NEVER cache Entities with Spring @Cacheable** - they are mutable, managed by ORM lifecycle!

---

### Cluster Environment

**Проблема локального L2 в кластері:**
- Кожен node має свій окремий кеш
- Update на Node A не інвалідує кеш на Node B
- → Stale data reads

**Рішення:**

1. **Disable L2 in cluster** - найпростіше, втрачаємо performance
2. **EHCache replication** (RMI, Terracotta) - складна конфігурація
3. **Distributed cache** (Redis, Hazelcast) - один кеш для всіх nodes

---

### Redis як External Cache

**Переваги:**
- Централізований кеш для всього кластера
- Великий об'єм (окремий сервер з 64+ GB RAM)
- Persistence (RDB/AOF snapshots)
- Pub/Sub для invalidation
- Масштабування (Redis Cluster)

**Недоліки:**
- Network latency (ms vs ns для local)
- Serialization overhead
- Additional infrastructure to maintain
- No XA transaction support

**Comparison Table:**

| Aspect | EHCache (Local) | Redis (External) |
|--------|-----------------|------------------|
| **Latency** | Nanoseconds | Milliseconds |
| **Cluster consistency** | None by default | Built-in |
| **Memory limit** | JVM heap | Separate server |
| **Complexity** | Low | Higher (infra) |
| **Best for** | Single node, low latency | Microservices, cluster |

---

## Trade-offs Analysis

### Коли використовувати L2 Cache:
- Read-heavy workload (>80% reads)
- Rarely changing data (справочники, configs)
- Frequently accessed same entities
- High DB latency (remote DB)

### Коли НЕ використовувати L2:
- Write-heavy workload
- Unique queries (low hit rate)
- Highly concurrent updates
- Data changes outside Hibernate (direct SQL)

### Коли Redis vs EHCache:
- **EHCache:** монолит, 1-2 nodes, latency-critical
- **Redis:** microservices, кластер, shared state between services

---

## Interview Focus

### Поширені питання:

**Q: Різниця між L1 і L2 cache?**
A: L1 — Session-scoped, автоматичний, зберігає живі об'єкти. L2 — SessionFactory-scoped, потребує включення, зберігає dehydrated state (поля), shared між sessions.

**Q: Чому L2 зберігає dehydrated state, а не об'єкти?**
A: Для ізоляції між sessions. Якби зберігались живі об'єкти, зміни в одній session впливали б на інші. Dehydrated state дозволяє кожній session "hydrate" власний екземпляр.

**Q: Що таке soft lock в READ_WRITE strategy?**
A: Механізм забезпечення consistency. При update Hibernate ставить "м'яке блокування" на cache entry. Інші sessions бачать це і йдуть в DB замість cache. Після commit — lock знімається, нове значення записується.

**Q: Query Cache зберігає що саме?**
A: Тільки IDs результатів + query parameters як ключ. Самі об'єкти беруться з L2 cache. Тому Query Cache ефективний тільки якщо L2 увімкнений для цих entities.

**Q: Проблеми L2 cache в кластері?**
A: Кожен node має локальний cache. Update на одному node не інвалідує cache на інших → stale data. Рішення: distributed cache (Redis, Hazelcast) або disable L2.

**Q: Spring @Cacheable vs Hibernate L2?**
A: Різні рівні. Spring Cache — на рівні методів, для будь-яких даних. Hibernate L2 — на рівні ORM, для entities by ID. Не кешуйте entities через Spring Cache — вони mutable і managed ORM.

**Q: Коли Query Cache шкодить?**
A: При частих updates (постійна invalidation), при різноманітних parameters (низький hit rate), при великих result sets (пам'ять).

---

## Agent Notes

> **Interview tip:** Кешування — улюблена тема на senior позиціях. Важливо показати розуміння trade-offs: consistency vs performance, local vs distributed. Часто питають про проблеми в production (stale data, cache stampede, memory leaks).

> **Практична порада:** Завжди починайте з питання "які дані?" READ_ONLY для справочників, READ_WRITE для user data, НЕ кешуйте часто змінювані дані.

> **Типова помилка:** Увімкнути L2 без @Cacheable анотацій на entities — нічого не буде кешуватись.

> **Production checklist:**
> 1. Встановити TTL/TTI (не вічний кеш)
> 2. Обмежити heap size (eviction policy)
> 3. Моніторити hit/miss ratio (>80% hits = добре)
> 4. Тестувати invalidation scenarios
