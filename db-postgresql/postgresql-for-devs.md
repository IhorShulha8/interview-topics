# PostgreSQL for Backend Developers

## Metadata
- **Source:** proselyte.net/postgres-for-devs
- **Topic:** PostgreSQL internals, MVCC, WAL, Indexes, Transactions, Performance Tuning
- **Relevance:** Essential database knowledge, interview must-have, production experience

---

## Key Terms

| Term | Definition |
|------|------------|
| **ACID** | Atomicity, Consistency, Isolation, Durability — гарантії транзакцій |
| **MVCC** | Multi-Version Concurrency Control — багатоверсійний контроль паралелізму |
| **WAL** | Write-Ahead Log — журнал попереднього запису |
| **Vacuum** | Процес очищення "мертвих" версій рядків |
| **Deadlock** | Взаємне блокування транзакцій |

---

## MVCC: Multi-Version Concurrency Control

### Як працює

```
Transaction A (XID=100)     Transaction B (XID=101)
        │                           │
        ▼                           ▼
    [Snapshot: XID≤100]       [Snapshot: XID≤101]
        │                           │
    Бачить дані               Бачить дані
    committed до XID=100      committed до XID=101
```

**Принцип:**
- Кожна транзакція отримує **метку (XID)** і бачить snapshot даних на момент старту
- UPDATE не перезаписує рядок — створює нову версію, стара позначається xmax
- **"Читання ніколи не блокує запис, запис не блокує читання"**

### Ціна MVCC — "мертві" рядки

При UPDATE/DELETE старі версії залишаються в таблиці → **table bloat**

**Рішення:** VACUUM — очищує невидимі версії, звільняє простір

```sql
-- Перевірка dead tuples
SELECT relname, n_dead_tup, n_live_tup, 
       round(n_dead_tup::numeric / nullif(n_live_tup, 0) * 100, 2) as dead_ratio
FROM pg_stat_user_tables
ORDER BY n_dead_tup DESC;
```

---

## WAL: Write-Ahead Log

**Принцип:** Зміни записуються в WAL **до** внесення в основні дані.

**Гарантії:**
- При crash — відновлення з WAL (REDO/UNDO)
- Транзакція committed тільки після запису в WAL на диск

**Використання:**
- **Репликация** — WAL передається на replicas
- **PITR** — Point-In-Time Recovery (відновлення на конкретний момент)

---

## Autovacuum

**Autovacuum demon** автоматично запускає VACUUM/ANALYZE коли:
- Доля dead tuples перевищує поріг (default ~20%)

**Конфігурація:**
```properties
autovacuum_vacuum_scale_factor = 0.2   # 20% змінених рядків
autovacuum_vacuum_threshold = 50       # мінімум рядків
maintenance_work_mem = 256MB           # пам'ять для vacuum
```

⚠️ **Ніколи не вимикайте autovacuum!** Може призвести до XID wraparound.

---

## Indexes

### Типи індексів

| Type | Use Case | Example |
|------|----------|---------|
| **B-Tree** | Default, =, >, <, BETWEEN, ORDER BY | `CREATE INDEX idx ON t(col)` |
| **Hash** | Тільки = (рідко використовується) | `CREATE INDEX idx ON t USING hash(col)` |
| **GIN** | Full-text search, JSONB, Arrays | `CREATE INDEX idx ON t USING gin(jsonb_col)` |
| **GiST** | Геометрія, PostGIS, IP-ranges | `CREATE INDEX idx ON t USING gist(geo_col)` |
| **BRIN** | Величезні таблиці з природною кластеризацією | `CREATE INDEX idx ON t USING brin(timestamp_col)` |

### Спеціальні індекси

**Partial Index:**
```sql
CREATE INDEX idx_active ON orders (status) WHERE status = 'ACTIVE';
```

**Expression Index:**
```sql
CREATE INDEX idx_lower_email ON users (LOWER(email));
```

**Covering Index (Index Only Scan):**
```sql
CREATE INDEX idx_covering ON orders (customer_id) INCLUDE (total, status);
```

### Коли індекс НЕ допоможе

- **Низька селективність** (>10-15% рядків) → Seq Scan швидше
- **LIKE '%suffix'** → потрібен pg_trgm
- **Функція від колонки** → потрібен expression index
- **Маленькі таблиці** (<1000 рядків)

### Моніторинг використання

```sql
SELECT indexrelname, idx_scan, idx_tup_read
FROM pg_stat_user_indexes
WHERE idx_scan = 0;  -- Невикористовувані індекси
```

---

## Transaction Isolation Levels

| Level | Dirty Read | Non-Repeatable | Phantom | PostgreSQL |
|-------|------------|----------------|---------|------------|
| Read Uncommitted | ❌ | ✅ | ✅ | = Read Committed |
| **Read Committed** | ❌ | ✅ | ✅ | **Default** |
| Repeatable Read | ❌ | ❌ | ❌* | Snapshot Isolation |
| Serializable | ❌ | ❌ | ❌ | SSI (може rollback) |

*PostgreSQL Repeatable Read = Snapshot Isolation (без фантомів, але можливий write skew)

### Практичні рекомендації

- **Read Committed** — для більшості випадків
- **Serializable** — фінанси, інвентар (готуйтесь до retry при 40001)

```java
@Transactional(isolation = Isolation.SERIALIZABLE)
public void criticalOperation() {
    // При serialization_failure — retry
}
```

---

## Deadlocks

### Причина
Транзакція A тримає X, чекає Y. Транзакція B тримає Y, чекає X.

### Рішення PostgreSQL
Через ~1 сек детектує deadlock → відкатує одну транзакцію (ERROR: deadlock detected)

### Як уникнути

1. **Фіксований порядок блокувань** — завжди оновлювати таблиці/рядки в однаковому порядку
2. **Короткі транзакції** — мінімізувати час утримання локів
3. **Обробка помилки** — catch SQLState 40P01, retry

```java
try {
    performTransaction();
} catch (DataAccessException ex) {
    if ("40P01".equals(getSQLState(ex))) {
        log.warn("Deadlock, retrying...");
        performTransaction(); // retry
    }
}
```

---

## Performance Tuning

### Ключові параметри

| Parameter | Default | Recommendation |
|-----------|---------|----------------|
| `shared_buffers` | 128MB | 25% RAM (до 8-16GB) |
| `work_mem` | 4MB | 64-256MB для аналітики |
| `effective_cache_size` | 4GB | 70-80% RAM |
| `random_page_cost` | 4.0 | 1.1-1.5 для SSD |
| `max_connections` | 100 | Тримати низьким, використовувати pool |

### EXPLAIN ANALYZE

```sql
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT)
SELECT * FROM orders WHERE customer_id = 123;
```

**Що дивитись:**
- Seq Scan на великій таблиці з селективним фільтром → потрібен індекс
- Nested Loop з великою кількістю iterations → можливо Hash Join краще
- Buffers: read vs hit ratio

### pg_stat_statements

```sql
-- TOP 5 найдорожчих запитів
SELECT query, total_exec_time/1000 as total_sec, calls, 
       total_exec_time/calls as avg_ms
FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 5;
```

---

## ORM Pitfalls (Hibernate/JPA)

### N+1 Problem

```java
// ❌ N+1: 1 query for authors + N queries for posts
List<Author> authors = authorRepo.findAll();
for (Author a : authors) {
    a.getPosts().size(); // Lazy load = additional query!
}

// ✅ Solution: JOIN FETCH
@Query("SELECT a FROM Author a JOIN FETCH a.posts")
List<Author> findAllWithPosts();
```

### LazyInitializationException

```java
// ❌ Session closed, can't load lazy collection
Author author = authorService.getAuthor(1L); // TX closed
author.getPosts(); // Exception!

// ✅ Load within transaction or use JOIN FETCH
```

### Batch Operations

```properties
# Enable batching
spring.jpa.properties.hibernate.jdbc.batch_size=50
spring.jpa.properties.hibernate.order_inserts=true
```

---

## High Availability

### Streaming Replication

```
Primary (Master)                Replica (Standby)
      │                               │
      └──── WAL stream ──────────────►│
                                      │
                             Read-only queries
```

**Sync vs Async:**
- **Async** (default): швидше, але можлива втрата останніх TX при crash
- **Sync**: нульове відставання, але повільніше

### Patroni + etcd

Автоматичний failover:
1. Patroni моніторить master через etcd
2. При падінні master → promote replica
3. Downtime ~10-30 секунд

### Connection Pooling

```
Application ──► HikariCP ──► PgBouncer ──► PostgreSQL
                (app-level)   (db-level)
```

**Рекомендації:**
- HikariCP: 10-50 connections per app instance
- PgBouncer: transaction pooling mode
- PostgreSQL max_connections: 100-200

---

## Production Checklist

- [ ] Backup налаштований і **протестований restore**
- [ ] Autovacuum включений
- [ ] pg_stat_statements увімкнений
- [ ] Логування повільних запитів (log_min_duration_statement = 500ms)
- [ ] Індекси на всі часті WHERE/JOIN умови
- [ ] Connection pool налаштований (HikariCP/PgBouncer)
- [ ] Моніторинг (Prometheus + postgres_exporter)
- [ ] SSL для зовнішніх підключень
- [ ] statement_timeout для захисту від runaway queries

---

## Interview Focus

### Поширені питання:

**Q: Що таке MVCC і навіщо він потрібен?**
A: Multi-Version Concurrency Control — PostgreSQL зберігає кілька версій рядка при оновленнях. Дозволяє читанням працювати без блокування записів і навпаки. Кожна транзакція бачить свій snapshot даних. Ціна — накопичення dead tuples, потрібен VACUUM.

**Q: Як працює WAL?**
A: Write-Ahead Log — журнал змін, який записується на диск ДО внесення змін в основні дані. Гарантує durability: при crash відновлюємось з WAL. Також використовується для реплікації (streaming replication).

**Q: Різниця між рівнями ізоляції в PostgreSQL?**
A: Read Committed (default) — кожен SELECT бачить свій snapshot. Repeatable Read — транзакція бачить один snapshot на весь час. Serializable — повна ізоляція через SSI, можливі rollback при конфліктах.

**Q: Що таке deadlock і як уникнути?**
A: Взаємне блокування — TX A тримає X, чекає Y; TX B тримає Y, чекає X. PostgreSQL детектує і відкатує одну TX. Уникнення: фіксований порядок блокувань, короткі транзакції, retry logic.

**Q: Коли Seq Scan краще за Index Scan?**
A: Коли вибірка >10-15% таблиці — sequential read ефективніше ніж random access по індексу. Оптимізатор вирішує на основі статистики.

**Q: Що таке N+1 problem?**
A: 1 запит на головну entity + N запитів на lazy-loaded зв'язки. Рішення: JOIN FETCH, @EntityGraph, @BatchSize.

**Q: Як налаштувати PostgreSQL для production?**
A: shared_buffers ~25% RAM, work_mem для аналітики, random_page_cost для SSD, connection pooling, autovacuum enabled, моніторинг через pg_stat_statements.

---

## Agent Notes

> **Interview tip:** PostgreSQL internals (MVCC, WAL, Vacuum) — показує глибину знань. Більшість junior/middle не знають як це працює "під капотом".

> **Практична порада:** Завжди перевіряйте EXPLAIN ANALYZE перед production. Один поганий запит може покласти всю базу.

> **Red flags:**
> - Вимкнений autovacuum
> - max_connections = 1000 без pooler
> - Індекси на кожну колонку
> - FetchType.EAGER всюди

> **Production must-have:**
> - pg_stat_statements для profiling
> - Logging slow queries
> - Connection pooling
> - Regular backup + tested restore
